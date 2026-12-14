# GKE Spot Nodes and C4A Arm Migration

[[Briefing - infra]] describes the GKE nodes as Spot and identifies moving US workloads to C4A as an internship work item. Verify the scope by cluster and node pool. Think about **purchasing model** (Spot or standard), **CPU architecture** (Arm or x86), and **location** (region and zone) as three independent choices. [[Google Kubernetes Engine]] · [[GKE Pod Scheduling and Autoscaling]] · [[Trench Infrastructure]]

## Spot nodes and scheduling

Spot VMs use spare Compute Engine capacity at a discount. Google Cloud can reclaim them, and replacement capacity may be unavailable for a time. When a Spot node disappears, a workload controller can recreate its Pod on another eligible node. The application decides how to recover unfinished work, and a persistent workload also needs its storage to be available there. Google’s GKE guidance calls for a standard VM pool when tainting Spot pools so critical components such as DNS have reliable placement. Check how each Trench cluster handles those components. [GKE Spot VMs](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/spot-vms)

| Mechanism | What it answers |
| --- | --- |
| **Node label and selector** | A label describes a node. A Pod’s `nodeSelector` requires matching labels, while node affinity can express required or preferred placement. `kubernetes.io/arch=arm64` describes Arm node architecture. |
| **Taint and toleration** | A `NoSchedule` taint blocks Pods without a matching toleration. A toleration permits placement. Use a selector or affinity when placement on that pool is required. |
| **GKE ComputeClass** | A compute policy selected by a workload. Custom `ComputeClass` rules can define ordered capacity choices, such as machine series and Spot preferences. Read the class and matching node configuration to understand whether fallback capacity exists. |
| **Compute Engine network tag** | VM metadata that VPC firewall rules can use to match instances. Google Cloud firewall-purpose tags are a separate mechanism. Kubernetes placement uses labels, affinity, and taints. |

[Kubernetes taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) · [GKE custom ComputeClasses](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-custom-compute-classes) · [VPC firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls) · [GKE firewall tags](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/tags-firewall-policies)

For a pipeline worker, ask what happens if it is processing an event when its node is reclaimed. If the write succeeds and the worker dies before committing its offset, the next worker can repeat the write. If it marks the event complete before the write survives, a restart can skip work. Review restart behavior, idempotency, and how fast replicas recover. A PodDisruptionBudget limits certain voluntary evictions. Node loss can still take replicas down together. [Kubernetes disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) · [[SIEM Processing Pipeline]] · [[Idempotency]]

## What changes on C4A

`C4A` is a Compute Engine machine series powered by Google Axion Arm processors. An Arm node needs an image for `linux/arm64`. A multi-platform image can publish both `linux/arm64` and `linux/amd64` behind a single image reference. Check application images, init containers, sidecars, node agents, and native dependencies. GKE Standard typically taints Arm nodes with `kubernetes.io/arch=arm64:NoSchedule`. Read the workload’s architecture selection and cluster behavior before assuming it can shift across pools. [Compute Engine C4A machine series](https://docs.cloud.google.com/compute/docs/general-purpose-machines#c4a_series) · [GKE Arm workload preparation](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/prepare-arm-workloads-for-deployment)

| Check | Evidence to collect |
| --- | --- |
| **Capacity** | Target project, location and pool, supported C4A machine types, quota, Spot availability expectations, and an agreed fallback. A machine type appearing in the zone catalog establishes catalog support. Current allocation still depends on capacity and quota. |
| **Compatibility** | Image architecture for every container, node-agent support, and any native package or storage constraints. |
| **Staged validation** | An agreed canary with readiness, container restarts, backlog, throughput, p95 processing latency, write errors, and cost per unit of work compared against the existing pool. |
| **Rollback** | The placement and image configuration to return to, capacity available on the previous pool, and who owns the decision. Include volume placement and recovery dependencies for stateful services. |

Example catalog query, using the approved project and target zone. [Machine type listing reference](https://docs.cloud.google.com/sdk/gcloud/reference/compute/machine-types/list)

```bash
gcloud compute machine-types list --project=PROJECT_ID --zones=ZONE --filter='name~^c4a-'
```

Track the `us-central1` to `us-east1` change separately when reading the plan. A region move can affect network latency, storage and dependencies. A C4A move changes compute compatibility. If both are scheduled together, ask what measurements will help isolate a regression. [[SIEM Storage and Recovery]] · [[Terraform and Realm]]
