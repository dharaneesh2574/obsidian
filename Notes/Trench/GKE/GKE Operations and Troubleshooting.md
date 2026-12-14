# GKE Operations and Troubleshooting

Start with one symptom, one workload, and one time window. For a SIEM worker, compare infrastructure evidence such as container restarts and node events with application evidence such as consumer lag, insert errors, and the freshest searchable event. [[Google Kubernetes Engine]] · [[SIEM Processing Pipeline]]

## Identify where the workload is stuck

| What you observe | What to inspect first |
| --- | --- |
| Pod has no node and events show `FailedScheduling` | Effective requests, placement constraints, PVC topology, and eligible pool capacity. [[GKE Pod Scheduling and Autoscaling]] |
| Pod is assigned to a node, containers are waiting | Pod events for image pulls, secrets or config references, volume attachment, or sandbox creation. Check that the image supports the node’s architecture if the pool changed. [[GKE Spot Nodes and C4A Arm Migration]] |
| `CrashLoopBackOff` or `OOMKilled` | Container’s last termination reason, prior logs, memory limits, and startup or liveness probes. `CrashLoopBackOff` describes the restart backoff. The termination reason and application log help identify the cause. |
| Pod is Running, but its `Ready` condition is false | Readiness probe errors and downstream dependencies. Check the target port and whether the Service considers any backends ready. [[GKE Networking and Traffic]] |
| Stateful replica is Pending after node loss | PVC and PV status, disk topology, attachment events, and capacity in an appropriate zone. Check application replica health and data recovery while the Pod is down. [[Kubernetes StatefulSets on GKE]] |
| Pods are Ready, but SIEM data is stale | Partition lag, processing rate, downstream insert errors, and ingest timestamps. Compare these with deployment and node events in the same time window. [[SIEM Storage and Recovery]] |

`Pending` is a Pod phase and can include time before or after node assignment. `CrashLoopBackOff` and `ImagePullBackOff` can appear in the output’s `STATUS` column while describing container startup or restart behavior. Check both Pod conditions and individual container states. [Kubernetes Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) · [GKE workload troubleshooting](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/deployed-workloads) · [GKE CrashLoopBackOff guide](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/crashloopbackoff-events)

## Collect evidence with read-only commands

Check your current context and the workload namespace first. Substitute the names from that environment. Kubernetes events and previous-container logs provide immediate context. Use Cloud Logging and Monitoring for historical correlation when they’re configured for the relevant signals. [GKE logging](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs)

```bash
kubectl config current-context
kubectl get deployment,replicaset,statefulset,pod -n NAMESPACE -o wide
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE -c CONTAINER --since=30m --tail=200
kubectl logs POD -n NAMESPACE -c CONTAINER --previous --tail=200
kubectl rollout history deployment/DEPLOYMENT -n NAMESPACE
```

`--previous` reads the previous instance of that container in the same Pod when its logs are available. For a replaced Pod, use logs retained in the configured backend. Record the timestamps, project, cluster, namespace, workload, container image or revision, and the node pool of the affected Pods.

## Different changes leave different evidence

| Change | Evidence to correlate with the incident |
| --- | --- |
| **Application rollout** | Deployment history, ReplicaSet creation time, changed container image or settings, and whether old and new versions served or processed events simultaneously. |
| **Node loss or Spot reclamation** | Node and Pod event timestamps, replacements on eligible nodes, and interrupted work or changes in backlog on the application side. [[GKE Spot Nodes and C4A Arm Migration]] |
| **Cluster or node upgrade** | GKE operation history, control-plane and node versions, release channel, maintenance configuration, and events for disrupted or rescheduled Pods. |
| **Downstream dependency degradation** | Service and client metrics, events or errors from the destination, lag growth, and whether latency or failures began before the workload changed. |

Release channels determine when supported GKE versions become available to a cluster. Maintenance configuration can influence the timing of eligible automatic maintenance. For workloads, replicas, topology placement, and PodDisruptionBudgets affect how voluntary disruptions are handled. A PodDisruptionBudget can help regulate voluntary evictions, while surviving a sudden node loss depends on available replicas and recoverable application state. [GKE release channels](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/release-channels) · [GKE Standard upgrades](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-upgrades) · [Kubernetes Pod disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

## Practice with one event worker

Pick an approved workload and record its current node pool, number of Ready replicas, last rollout, and metric for processed events or lag. For a hypothetical worker outage, trace what happens to an event whose database write succeeded just before the worker stopped. Identify where the consumer records progress, what another replica would replay, and how you would confirm the backlog is draining. [[Idempotency]] · [[SIEM Processing Pipeline]]
