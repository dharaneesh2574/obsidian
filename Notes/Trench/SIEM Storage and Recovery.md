# SIEM Storage and Recovery

The Store division holds the data the security information and event management (SIEM) system analyzes and the databases that support the product. The [[Briefing - infra|infra briefing]] names self-hosted ClickHouse, MongoDB, and ClickHouse Keeper, plus cloud-managed MySQL. It associates **Cortex** with SIEM data in ClickHouse and **Scala** with product data in ClickHouse. [[Trench Infrastructure|Back to the infrastructure overview]].

## What each component does

| Component | What to understand |
| --- | --- |
| **ClickHouse** | Analytical SQL database built for scanning, filtering, and aggregating large event datasets. Cortex and Scala are associations from the briefing. Confirm whether they are separate clusters, databases, or workloads. [ClickHouse overview](https://clickhouse.com/docs/get-started/about/intro) |
| **ClickHouse Keeper** | Coordinates ClickHouse replication and distributed schema changes. In a replicated table, ClickHouse replicas store the event data. Keeper maintains coordination state such as replication metadata. [ClickHouse Keeper](https://clickhouse.com/docs/guides/oss/deployment-and-scaling/keeper) |
| **MongoDB** | Document database. A replica set, where configured, maintains copies of the same data and can elect a new primary. Confirm which Trench applications use MongoDB and how it is deployed. [MongoDB replication](https://www.mongodb.com/docs/manual/replication/) |
| **Managed MySQL** | Relational database for application records and transactions. Cloud SQL for MySQL is Google Cloud’s managed MySQL service and is the likely match for the briefing. Confirm the service, instance settings, and owners. [Cloud SQL for MySQL](https://docs.cloud.google.com/sql/docs/mysql/introduction) |
| **Apache Iceberg** | Open table format for analytical datasets. Its metadata tracks data files and table snapshots, enabling queries against retained historical versions. The briefing mentions “backup in iceberg format.” Confirm what is exported, where it is kept, and what can be recovered from it. [Apache Iceberg overview](https://iceberg.apache.org/docs/latest/) |

## ClickHouse through a SIEM query

Imagine a dashboard counting authentication failures by source over the last hour. A column-oriented engine reads the timestamp, source, and event type columns needed by that query. In a MergeTree-family table, the sorting key gives the engine a way to skip blocks outside matching ranges. A time-based partitioning scheme can also rule out whole partitions when the filter matches the partition key. The actual table definition decides which of these advantages a query gets. [ClickHouse columnar storage](https://clickhouse.com/docs/get-started/about/intro), [MergeTree storage and query analysis](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/mergetree)

A **shard** holds a slice of the dataset. A **replica** holds another copy of the same shard. If ClickHouse is slow, distinguish slow reads from delayed writes. For slow reads, check which time window and tables the query touches, how much data it scans, and whether CPU or disk is saturated. For delayed writes, check the latest event visible in ClickHouse alongside consumer lag and insert errors in the [[SIEM Processing Pipeline]]. Compare ingestion time with event time when both are available, since a delayed event can arrive successfully and still have an old timestamp. [ClickHouse replication](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/replication), [MergeTree query analysis](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/mergetree#query-analysis)

In a self-hosted stack the team owns capacity, upgrades, replication health, backup scheduling, and restore drills. A managed MySQL instance shifts routine database administration toward the provider while the team still owns instance configuration, access, retention choices, and recovery validation. If any self-hosted database runs on [[Google Kubernetes Engine|GKE]], find the workload, volume claims, and storage class before drawing conclusions about where data persists. [Cloud SQL overview](https://docs.cloud.google.com/sql/docs/mysql/introduction), [Kubernetes persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

## Replication, backups, and recovery

- **Replication** helps keep the system available when a member fails. A bad data change can propagate to healthy replicas. [MongoDB replication](https://www.mongodb.com/docs/manual/replication/), [ClickHouse backup and restore](https://clickhouse.com/docs/concepts/features/backup-restore/overview)
- **Database backup** captures a recovery point. A backup policy specifies coverage, frequency, retention, and location. A restore drill checks how long restoration takes and whether the recovered database serves its intended workload. Cloud SQL supports automated backups and can support point-in-time recovery when configured. [Cloud SQL backups](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backups), [Disaster recovery planning](https://docs.cloud.google.com/architecture/dr-scenarios-planning-guide)
- **Iceberg export or archive** may preserve records for historical queries or replay. Verify coverage through the export job and catalog. Recovery from a historical snapshot depends on the needed metadata and data files still being available. Restoring a serving database also requires a procedure for reconstructing schema and loading the recovered records. [Apache Iceberg overview](https://iceberg.apache.org/docs/latest/), [Iceberg snapshot retention](https://iceberg.apache.org/docs/latest/maintenance/#expire-snapshots)

**RPO** (recovery point objective) is the acceptable window of data loss. **RTO** (recovery time objective) is the acceptable time to restore service. For example, if an incident starts at 10:20, the newest usable copy is from 10:00, and service is restored at 11:05, the recovery point gap is 20 minutes and downtime is 45 minutes. With targets of 15 minutes for RPO and 60 minutes for RTO, this example misses the data-loss target and meets the downtime target. [Disaster recovery planning](https://docs.cloud.google.com/architecture/dr-scenarios-planning-guide)

## What to confirm with the Store owners

- Where do Cortex and Scala live, who writes to each, and which services query them?
- Where do ClickHouse, Keeper, and MongoDB run, and which failures can their current replica placement tolerate?
- Which dashboards show stale events, failed inserts, replica lag, disk pressure, and backup freshness?
- What exactly is written to Iceberg, which snapshots are retained, and can the team reconstruct SIEM queries from an archived interval?
- Where is the latest restore drill recorded, what RPO and RTO did it achieve, and which region or failure scenario did it cover?
