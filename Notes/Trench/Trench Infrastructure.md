# Trench Infrastructure

Start here for the DevOps internship. This is a working map of the infrastructure described in [[Briefing - infra]]. A SIEM (security information and event management) platform collects security telemetry, makes it searchable, and uses it to investigate events and detect suspicious activity. The infrastructure has to keep that data flowing and available while serving the product and its public entry points.

## India and USA

| Deployment | What the briefing says | What to verify |
| --- | --- | --- |
| India | The established setup is organized into **Process**, **Store**, and **External**. | The exact project and cluster map, and whether these division names denote projects, networks, or functional groupings. The region shorthand appears to refer to `asia-south1` (Mumbai). |
| USA | There are three projects. The briefing mentions moving from `us-central1` toward `us-east1` and moving US workloads to C4A. | Which workloads and projects the location and Arm changes cover, their current status, and whether they share a cutover. |

A **project** is a Google Cloud resource and policy boundary. A **region** is a geographic location that contains zones. A **cluster** runs Kubernetes, and a **namespace** scopes resources inside a cluster. Knowing all four helps you find the right workload when division names are used as shorthand. [Google Cloud resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy) · [Compute Engine regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones)

## India’s three divisions

```mermaid
flowchart TB
    I[India SIEM infrastructure]
    I --- P[Process: internal applications and event pipelines]
    I --- S[Store: databases and recovery data]
    I --- E[External: internet-facing applications and traffic]
```

| Division     | What it owns                                                                                                                                                                                                                  | What to read                                                |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Process**  | Internal workloads run as containers on GKE. The briefing mentions Kafka-like messaging, secrets, data-processing nodes, and Dragonfly with StatefulSets. The exact messaging and data-processing products need confirmation. | [[Google Kubernetes Engine]] · [[SIEM Processing Pipeline]] |
| **Store**    | Self-hosted ClickHouse, MongoDB, and Keeper. The briefing associates ClickHouse with Cortex (SIEM) and Scala (product), describes MySQL as managed, and mentions backups in Iceberg format.                                   | [[SIEM Storage and Recovery]]                               |
| **External** | Internet-facing traffic. The briefing mentions the portal and Cloud Run. The role of the item labeled “map goblet” needs confirmation.                                                                                        | [[Cloud Run and External Traffic]]                          |

The diagram shows the three responsibilities. For an orientation exercise, trace one security event from entry to search. Identify the producer, the first durable write, the GKE consumer, the searchable store, and the service that reads it. Then trace a portal request separately. This gives you the actual handoff points and helps distinguish a delayed event from a user-facing outage. [[SIEM Processing Pipeline]] · [[Cloud Run and External Traffic]]

## Where to start as an intern

1. **Read a GKE manifest.** Pick one known internal service and trace its Deployment or StatefulSet, Pod, Service, and dependencies. Compare the manifest with the live objects in the approved context. [[Google Kubernetes Engine]]
2. **Understand placement and interruptions.** For that same service, check its node pool, labels, tolerations, and ComputeClass if present. Then identify what happens to work in flight if the node is reclaimed. The briefing describes the GKE nodes as Spot. Confirm the scope by project, cluster, and pool. [[GKE Pod Scheduling and Autoscaling]] · [[GKE Spot Nodes and C4A Arm Migration]]
3. **Map access before changing it.** Identify the cloud project, the human or workload identity, its Kubernetes namespace, and the Google Cloud resources it needs. [[Google Cloud IAM for Trench]]
4. **Locate the infrastructure code.** The briefing identifies Realm as a Terraform practice project. Use it to learn how configuration, state, and plan review fit together. [[Terraform and Realm]]

## Questions for the next walkthrough

- Which approved inventory maps projects, regions, clusters, and owners for each division in India and the USA?
- Which manifest repository or deployment pipeline is authoritative for an internal service, and where are its logs and alerts?
- For one representative SIEM event, where can we see lag, ingestion failure, and successful indexing? What evidence confirms the event is searchable?
- What scope and success criteria apply to the US location change and the C4A work?
