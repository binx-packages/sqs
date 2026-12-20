# sqs

[Amazon SQS](https://aws.amazon.com/sqs/) for [BinX](https://binx-lang.org), written in BinX: standard and FIFO queues, messages with attributes, batches, long polling, visibility, dead-letter queues and moving their messages back, tags and permissions. All 23 operations of SQS's API.

```
import sqs

fn main() -> ! {
  let q = sqs.connect()?                 // region and credentials as the AWS SDKs find them
  let url = q.queue_url("emails")?

  q.send(url, "welcome ana@example.com")?

  for m in q.receive(url, sqs.receiving().wait(20_000))? {
    print(m.body)
    q.delete(url, m.receipt)?
  }
}
```

**Every message is checked.** SQS gives the MD5 sum of what it received and of what it hands out; each is compared with the message's own, body and attributes, as the AWS SDKs do. A message changed on the way is a failure, never read.

## Contents

- [Connecting](#connecting)
- [Sending](#sending)
- [Receiving](#receiving)
- [Queues](#queues)
- [Dead-letter queues](#dead-letter-queues)
- [Tags and permissions](#tags-and-permissions)
- [Failures](#failures)
- [Tracing](#tracing)
- [Compared with Go and Rust](#compared-with-go-and-rust)
- [Tests](#tests)

## Connecting

`sqs.connect()` finds the region and credentials as the AWS SDKs do: the environment, profiles, SSO, roles, ECS, EKS and EC2 (see the [aws](https://github.com/binx-packages/aws) package, which this one is built on). `sqs.client(session)` takes a session you made.

| Setting | Means |
|---|---|
| `q.in_region(region)` | Another region. |
| `q.with_timeout(ms)` | Each attempt waits at most `ms` milliseconds (30 s by default; a long poll adds its wait). |
| `q.with_attempts(n)` | How many times in all a call is tried when throttled, or when AWS or the network fails (3 by default). |
| `q.with_session(s)` | Any other session setting. |
| `q.traced(start, end)` | Calls reported to your tracer. |

**Locally:** set `AWS_ENDPOINT_URL=http://localhost:9324` to use [ElasticMQ](https://github.com/softwaremill/elasticmq) or LocalStack instead of AWS.

## Sending

```
q.send(url, "hello")?

let s = sqs.sending()
  .delay(30_000)
  .attribute("city", sqs.text_attribute("Montreal"))
  .attribute("cents", sqs.number_attribute(1250))
q.send_with(url, "order 1043", s)?

// FIFO queues: a group (received in order, one at a time) and a deduplication id.
let sent = q.send_with(fifo_url, "order 1043", sqs.sending().group("customer-7").dedup("order-1043"))?
print(sent.sequence)
```

| Function | Does |
|---|---|
| `q.send(url, body)` | Sends a message (text, up to 1 MiB with its attributes): its id. |
| `q.send_with(url, body, settings)` | With settings: gives a `Sent` (`id`, and `sequence` on a FIFO queue). |
| `q.send_batch(url, messages)` | Up to 10 at once (`sqs.outgoing(id, body)`, `sqs.outgoing_with(id, body, settings)`), each with an id of its own in the batch. A batch can partly succeed: `sent` and `failed` say which. |

| Setting | Means |
|---|---|
| `delay(ms)` | Hidden for a while after sending (up to 15 minutes). |
| `group(id)`, `dedup(id)` | FIFO queues: the message group, and the deduplication id (not needed when the queue deduplicates by content). |
| `attribute(name, value)` | Up to 10: `sqs.text_attribute`, `sqs.number_attribute`, `sqs.binary_attribute`, or `sqs.Attribute("Number.cents", "1250", ...)` for a type of your own. |
| `trace_header(header)` | An AWS X-Ray trace header, given to the receiver in `system["AWSTraceHeader"]`. |

A body is checked before it's sent: not empty, at most 1 MiB, and only the characters SQS accepts.

## Receiving

```
let messages = q.receive(url, sqs.receiving().max(10).wait(20_000).visibility(60_000))?
for m in messages {
  print("{m.body} from {m.text("city") ?? "?"}, received {m.receive_count} times")
  q.delete(url, m.receipt)?
}
```

A received message stays hidden from others for the queue's visibility timeout. Delete it when done, or it comes back to be tried again.

| Setting | Means |
|---|---|
| `max(n)` | Up to `n` messages at once (1 to 10; 1 by default). |
| `wait(ms)` | Long polling: waits up to `ms` (at most 20 s) for a message to arrive. SQS answers as soon as one does. Fewer empty answers, lower cost. |
| `visibility(ms)` | How long these messages stay hidden, instead of the queue's setting. |
| `attempt_id(id)` | FIFO queues: retrying a receive after a network failure gives the same messages. |

| Function | Does |
|---|---|
| `q.delete(url, receipt)`, `q.delete_batch(url, receipts)` | Done: deleted, never to come back. |
| `q.change_visibility(url, receipt, ms)` | More time to finish it, or 0 to hand it back at once. |
| `q.change_visibility_batch(url, receipts, ms)` | The same for up to 10. |
| `m.id`, `m.body`, `m.receipt`, `m.receive_count` | The message, and what deletes it. |
| `m.text(name)`, `m.attributes` | Its attributes. |
| `m.group`, `m.sequence`, `m.system` | Its FIFO group and sequence number, and what SQS adds (`SentTimestamp`, `SenderId`...). |

## Queues

```
let dlq = q.create_queue("emails-failed", sqs.queue())?
let url = q.create_queue("emails", sqs.queue().visibility(60_000).dead_letters(q.arn(dlq)?, 5))?
```

| Function | Does |
|---|---|
| `q.create_queue(name, settings)` | Creates a queue (a name ending in `.fifo` makes a FIFO queue): its address. The same name with the same settings gives the same address. |
| `q.queue_url(name)`, `q.queue_url_of(name, account)` | A queue's address, in this account or another. |
| `q.queues(prefix)` | Every queue whose name starts with `prefix`, across every page. |
| `q.attributes(url, names)`, `q.set_attributes(url, settings)` | A queue's attributes (`["All"]` for every one), and changing them. |
| `q.counts(url)` | Messages waiting, in flight and delayed (approximate, as SQS counts). |
| `q.arn(url)` | The queue's ARN. |
| `q.purge(url)` | Deletes every message (once per 60 s). |
| `q.delete_queue(url)` | Deletes the queue. |

| Queue setting | Means |
|---|---|
| `visibility(ms)`, `retention(ms)`, `delay(ms)`, `wait(ms)`, `max_size(bytes)` | The queue's defaults. |
| `dead_letters(arn, tries)` | After `tries` receives without a delete, a message moves to that dead-letter queue. |
| `allow_sources("allowAll" \| "denyAll" \| "byQueue", arns)` | On a dead-letter queue: which queues may use it. |
| `dedup_by_content()`, `high_throughput()` | FIFO: deduplicate by the body's SHA-256; high throughput per message group. |
| `encrypted()`, `encrypted_with(kms_key, reuse_ms)` | Encrypted with SQS's keys, or with a KMS key. |
| `policy(json)`, `tag(key, value)`, `set(name, value)` | The access policy, tags, any other attribute. |

## Dead-letter queues

| Function | Does |
|---|---|
| `q.dead_letter_sources(url)` | The queues whose dead-letter queue this is. |
| `q.move_messages(source_arn, destination_arn, per_second)` | Moves a dead-letter queue's messages back to where they came from (`""`), or elsewhere: the task's handle. |
| `q.cancel_move(handle)` | Stops it: how many moved. |
| `q.moves(source_arn)` | The latest moves, with their status and counts. |

## Tags and permissions

`q.tag(url, tags)`, `q.untag(url, keys)` and `q.tags(url)`. `q.allow(url, label, accounts, actions)` lets other AWS accounts send or receive (`"SendMessage"`, `"*"`...), and `q.disallow(url, label)` takes it back.

## Failures

The [aws](https://github.com/binx-packages/aws#failures) package's kinds: `NotFound` (no such queue), `Conflict` (a queue name taken with other settings, a purge under way), `Invalid` (a parameter, a body or a batch id that isn't right, a FIFO message without its group), `Unauthorized`, `Forbidden`, `Unavailable` (throttled, or AWS or the network failed, after the retries), and `Failed`. The latter includes a message whose MD5 doesn't match, with the field `broken`. AWS's error code is in the field `code`, and SQS's older one in `query_code`.

## Tracing

`q.traced(start, end)` reports each call with OpenTelemetry's attributes (`rpc.system` `aws-api`, `rpc.service` `sqs`, `rpc.method`, `cloud.region`, `server.address`), and on failure `error.type`, `error.message` and AWS's request id. The [observe](https://github.com/binx-packages/observe) package turns them into spans.

## Compared with Go and Rust

With Go's [aws-sdk-go-v2/service/sqs](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/service/sqs) and Rust's [aws-sdk-sqs](https://crates.io/crates/aws-sdk-sqs):

| | sqs (BinX) | Go | Rust |
|---|---|---|---|
| All 23 operations of SQS's API | ✅ | ✅ | ✅ |
| Standard and FIFO queues, attributes, batches, long polling | ✅ | ✅ | ✅ |
| Dead-letter queues and moving messages back | ✅ | ✅ | ✅ |
| MD5 of bodies and attributes checked | ✅ always | ✅ by default | not in its documentation |
| Pages read for you (`queues`, `dead_letter_sources`) | ✅ | ✅ with a paginator | ✅ with a paginator |
| Settings checked before sending (body, batch ids, names) | ✅ | ❌ left to SQS | ❌ left to SQS |
| Credentials, regions, retries, endpoints | see [aws](https://github.com/binx-packages/aws#compared-with-go-and-rust) | ✅ | ✅ |
| Failures matched by kind | ✅ | ✅ by error type | ✅ by error type |
| Tracing | ✅ OpenTelemetry attributes | ✅ middleware | ✅ interceptors |
| Extended client (bodies over 1 MiB through S3) | ❌ | ❌ (Java only) | ❌ |

## Tests

```
./test.sh            # ElasticMQ 1.7.1 in Docker
./test.sh --all      # ElasticMQ 1.6.16 and 1.7.1
```

SQS itself can't run on a laptop, so the tests run against [ElasticMQ](https://github.com/softwaremill/elasticmq), an implementation of SQS's API. Pretend servers play what ElasticMQ can't: AWS's own errors, throttling, answers changed on the way, and the settings ElasticMQ ignores. Every line of the package runs (100% coverage) on both versions, on every push and once a week. The example in `examples/` runs too.

## License

[Apache-2.0](LICENSE).
