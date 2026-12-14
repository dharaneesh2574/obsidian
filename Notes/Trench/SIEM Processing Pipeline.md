# SIEM Processing Pipeline

The **Process** division in [[Briefing - infra]] covers internal services on GKE, Kafka-like messaging, secrets, data-processing nodes, and Dragonfly under StatefulSets. Use this note to follow an event from ingestion through processing to storage. [[Trench Infrastructure]] · [[Google Kubernetes Engine]]

## An example event path

```text
Producer → durable event stream → GKE consumer → normalized event → searchable store
```

Treat this as a tracing exercise. Find a representative test event and locate its producer, topic or queue, consumer workload, and destination table. Confirm the exact broker, delivery guarantees, and whether a separate enrichment or detection stage runs before the final write.

## Components mentioned in the briefing

| Component | What it can do in a pipeline | What to confirm at Trench |
| --- | --- | --- |
| **GKE workers** | Long-running containers can read telemetry, parse and normalize it, enrich it, evaluate rules, or write processed events. Each stage has a measurable input rate, output rate, and error rate. | Which Deployment or StatefulSet owns each stage and where to see its metrics. |
| **Kafka-like messaging** | A partitioned log buffers events. In Kafka, consumers in a group split partitions, and offsets record their position. Ordering is per partition, so the partition key matters for records that must be processed in sequence. | The broker product, topic and consumer group for a representative workload, retention, and when offsets are committed. |
| **Data-processing nodes** | The wording could refer to Google Cloud’s cluster-based managed service for Spark, historically Dataproc, or to an internal node group that runs data processing. Managed Spark clusters can run batch work, such as an aggregation or backfill. | Whether Dataproc/Spark is used and which jobs or workloads own these nodes. |
| **Secrets** | Workers can use credentials for brokers, databases, and external APIs. Secret Manager is a Google Cloud service for storing secret versions and controlling access. | Whether the team uses Secret Manager, Kubernetes Secrets, or another delivery mechanism, and which identity reads each secret. |
| **Dragonfly** | A multithreaded, Redis-compatible in-memory datastore. A pipeline can use it for fast lookups, cache entries, counters, or short-lived state. The briefing associates it with a StatefulSet, which provides stable Pod identity and can attach persistent storage. See [[Kubernetes StatefulSets on GKE]]. | Which workloads depend on it, whether it is a cache or holds recovery-critical state, and whether persistence is configured. |

[Apache Kafka concepts](https://kafka.apache.org/41/getting-started/introduction/) · [Google Cloud managed Spark clusters](https://docs.cloud.google.com/managed-spark/docs/concepts/clusters-overview) · [Secret Manager](https://docs.cloud.google.com/secret-manager/docs/overview) · [Dragonfly documentation](https://www.dragonflydb.io/docs) · [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

## Follow the backlog and the write

- **Backpressure.** If inputs arrive faster than workers or the database can accept them, an event stream can absorb the difference for a limited time. Check lag by partition, input and completion rates, and output write latency together. A single hot partition can lag even when overall CPU is low. [[Partitioned Log]] · [[Parallel Processing]]
- **Retries and replay.** A worker can finish a write and crash before recording its position. The same event may be processed again. Find the stable event ID or deduplication key, and check whether replay preserves it. Confirm how parse failures are recorded and whether a quarantine or dead-letter mechanism exists. [[Idempotency]] · [[GKE Spot Nodes and C4A Arm Migration]]
- **Event time and ingest time.** Event time says when the source observed the event. Ingest time says when the platform received it. Comparing both helps tell a delayed producer from a backed-up pipeline when records appear late. [[Microsoft - Detecting Late Arriving Events in Sentinel]]
- **Visibility to users.** A successful consumer run and a successful write describe different points in the flow. Find the query or dashboard that verifies the final event is available to the intended user. [[SIEM Storage and Recovery]]
