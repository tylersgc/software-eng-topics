SystemDesign.DistributedSystems

## CAP Theorem

**id:** sd-cap-theorem

**question:** What does CAP actually say, and why is “pick two” misleading?

**answer:** Under a network partition, a replicated read/write system cannot guarantee both linearizability (C) and successful responses to every operation on a non-failing node (A). Partitions are a potential fault, not a property to opt out of.

**mechanism:**
- C = linearizable operations, respecting real-time order.
- A = each operation on a non-failing node eventually responds successfully (no fixed latency bound).
- P = communication between nodes can fail or be arbitrarily delayed.

**caveat:** CAP is a genuine impossibility result but its assumptions are narrow. “CP/AP database” labels obscure latency, partial availability, operation-specific guarantees, and failure models.

**example:** Disconnected datacenters cannot each accept conflicting writes to one register while both promising a single up-to-date value.

**related:** sd-linearizability, sd-cap-acid-consistency, db-acid-transactions

**source:** https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html

---

SystemDesign.Consistency

## Linearizability

**id:** sd-linearizability

**question:** How does linearizability differ from serializability?

**answer:** Each operation appears instantaneous between invocation and response and respects real-time ordering. Serializability concerns multi-operation transactions and does not necessarily respect real-time order.

**mechanism:**
- A read starting after an acknowledged write must see that write or a newer value, assuming no intervening overwrite.
- Concurrent operations may be ordered either way.
- A stale replica read can violate linearizability.

**tradeoffs:** Real-time coordination may cost latency and availability during communication failures.

**caveat:** Strict serializability combines both real-time ordering and transaction serializability.

**related:** db-serializability, sd-cap-theorem

**source:** https://jepsen.io/consistency/models/linearizable

---

SystemDesign.Consistency

## CAP vs ACID: Consistency

**id:** sd-cap-acid-consistency

**question:** Do the C and A in CAP mean the same things as in ACID?

**answer:** No. CAP C means linearizability (real-time visibility); ACID C means application/data invariants. CAP A means availability; ACID A means atomicity (all-or-nothing).

**caveat:** ACID isolation, particularly serializability, is more closely related to transaction concurrency than ACID consistency is.

**example:** A correct bank transfer may preserve total money, even while a replica temporarily returns an outdated balance.

**related:** sd-cap-theorem, db-acid-transactions, db-serializability

**source:** https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html

---

SystemDesign.Messaging

## Kafka vs RabbitMQ

**id:** sd-kafka-vs-rabbitmq

**question:** When should you choose Kafka rather than RabbitMQ?

**answer:** Kafka is primarily a partitioned, durable event log for independently replayable event streams, large fan-out and data pipelines. RabbitMQ's traditional queues emphasize broker-side routing, distributing jobs to workers, message acknowledgments, retries and dead-letter handling.

**mechanism:**
- Kafka: producers append to topic partitions; ordinary consumer groups track offsets; reading does not delete records, which remain until retention/compaction removes them.
- RabbitMQ queues: producers publish to exchanges that route into queues; workers consume and ack or reject messages; acknowledged messages can be removed from queues.
- Kafka guarantees log order within a partition, not a topic-wide total order. RabbitMQ queue delivery order can diverge from processing/completion order with concurrent workers or redelivery.
- Kafka partitions scale conventional consumer groups; RabbitMQ queues scale competing workers and can route copies to multiple queues.

**tradeoffs:** Prefer Kafka for CDC, audit/event history, replay, stream processing and many independent downstream consumers. Prefer RabbitMQ queues for task dispatch, routing rules, delayed retries, priorities and job-oriented backpressure.

**caveat:** Not an absolute split: RabbitMQ Streams/Superstreams offer durable replayable logs; modern Kafka share groups provide queue-like per-record acknowledgment and shared consumption. Exactly-once business side effects aren't automatic on either system.

**example:** `OrderPlaced` consumed by analytics, warehouse and email independently -> Kafka. Dispatch a specific image-conversion task to one worker with retry/DLQ -> RabbitMQ queue.

**related:** sd-message-delivery, sd-consumer-groups

**source:**
- https://www.rabbitmq.com/docs/compare/kafka
- https://kafka.apache.org/44/design/design/

---

SystemDesign.Messaging

## Consumer Groups vs Competing Consumers

**id:** sd-consumer-groups

**question:** How does one message reach multiple services in Kafka vs RabbitMQ?

**answer:** In Kafka's standard model, each consumer group has its own progress for each topic-partition; different groups each process the same event. In RabbitMQ's queue model, workers on one queue compete for messages; to fan out to services, route one publication into multiple queues via an exchange.

**mechanism:**
- Kafka: partition offsets are retained independently per group; within one standard group, a partition is assigned to at most one consumer at a time.
- RabbitMQ: a queue delivers work among competing consumers; an exchange's bindings can route copies to multiple distinct queues.
- Kafka share groups can share records more flexibly, including per-record acknowledgment, while RabbitMQ Streams support multiple independent readers and replay.

**caveat:** Replication, partitioning and logical subscription are separate concerns. Parallel handling may reorder completions even if source ordering is preserved.

**related:** sd-kafka-vs-rabbitmq, sd-message-delivery

**source:**
- https://kafka.apache.org/44/design/design/
- https://www.rabbitmq.com/docs/streams

---

SystemDesign.Messaging

## Delivery Guarantees, Acks, and Retries

**id:** sd-message-delivery

**question:** Do Kafka or RabbitMQ guarantee that a business operation executes exactly once?

**answer:** No general end-to-end exactly-once guarantee for arbitrary external side effects. Network failures can happen between processing and acknowledging progress, causing redelivery; build idempotent handlers and deliberate retry behavior.

**mechanism:**
- RabbitMQ queue: manual ack after processing; if connection closes before ack, unacked messages can be requeued. Use publisher confirms for broker acceptance, and DLQs/retry policies for poison messages.
- Kafka standard groups: consumer commits an offset/checkpoint; crash after processing but before committing may replay the event.
- Kafka transactional/exactly-once semantics can cover supported Kafka read-process-write workflows, not arbitrary external databases/emails without additional coordination.
- Modern Kafka share groups also support individual record ack/release/reject handling.

**example:** Before sending a payment, record a unique operation/idempotency key to prevent a duplicate charge on retry.

**related:** sd-kafka-vs-rabbitmq, sd-consumer-groups

**source:**
- https://www.rabbitmq.com/docs/confirms
- https://kafka.apache.org/44/design/design/

---

SystemDesign.Reliability

## Thundering Herd Problem

**id:** sd-thundering-herd

**question:** What is a thundering herd, and where does it appear?

**answer:** Many clients, threads, or workers become active together and compete for the same constrained resource, causing redundant work and a sharp load spike. Examples include simultaneous cache misses, synchronized retries after an outage, and multiple processes waking for a single ready socket.

**mechanism:**
- A shared trigger (cache TTL, recovery, timer, lock release or I/O readiness) synchronizes many actors.
- All attempt the same downstream work or contend for a bottleneck.
- Resource saturation can lead to latency spikes and a positive feedback loop of retries and timeouts.

**tradeoffs:** Mitigate with singleflight/request coalescing, rate limits, bounded concurrency, load shedding and backoff with jitter. Choose mitigation for the trigger: locks/coalescing for one hot cache key, jitter for synchronized retries, exclusive wakeups for certain OS waiters.

**caveat:** The term is broader than cache stampede. Reducing synchronization does not necessarily reduce total underlying demand; overload controls may still be needed.

**example:** Thousands of clients retry a recovered API at the same fixed 1-second interval and overwhelm it again.

**related:** sd-cache-stampede, sd-message-delivery

**source:**
- https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html
- https://man7.org/linux/man-pages/man2/epoll_ctl.2.html

---

SystemDesign.Caching

## Cache Stampede

**id:** sd-cache-stampede

**question:** How does a hot-key cache expiration create a thundering herd, and how can it be prevented?

**answer:** If a popular key expires, many concurrent requests miss the cache and independently regenerate the same value from the database/origin. Prevent redundant recomputation with per-key singleflight or distributed locking; where safe, serve stale data while one request refreshes it.

**mechanism:**
- Requests hit an expired or absent cache key simultaneously.
- Naive implementations send one expensive origin lookup per request.
- Singleflight coalesces concurrent misses into one regeneration; waiting callers share its result.
- Stale-while-revalidate returns an old value during background refresh, if bounded staleness is acceptable.

**tradeoffs:** Distributed locks need leases/timeouts and failure recovery. Serving stale data trades freshness for availability. Rate limits cap overload but may reject requests.

**caveat:** TTL jitter primarily spreads expirations of **different keys** and does not by itself prevent a stampede on one extremely hot key. Distinguish this from retry storms, which are better handled with exponential backoff **plus jitter**.

**example:** 10,000 requests arrive just after a popular product page's cache TTL expires, overwhelming the database unless the refresh is coalesced.

**related:** sd-thundering-herd

**source:**
- https://developers.cloudflare.com/cache/concepts/revalidation/
- https://developers.cloudflare.com/cache/concepts/cache-control/
- https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/

---
