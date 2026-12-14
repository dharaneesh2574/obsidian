# GKE Pod Scheduling and Autoscaling

Scheduling answers **which node can run this Pod?** Kubernetes filters out nodes that fail hard requirements, scores the viable nodes, and assigns the Pod to one. GKE’s cluster autoscaler can add a node when an unschedulable Pod would fit the new capacity. Kubernetes applies the Pod’s rules each time it schedules a replacement, so a pool change can surface an old constraint at the next rollout. This expands the placement checklist in [[Google Kubernetes Engine]]. [Assigning Pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [GKE cluster autoscaler](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)

## 1. Choose an eligible pool

| Mechanism | Effect | How to read it |
| --- | --- | --- |
| `nodeSelector` | Hard filter | All listed key-value pairs must match the node’s labels. `nodepool: high-cpu` works for a custom label the team added. Standard node pools also have the GKE label `cloud.google.com/gke-nodepool`. |
| `nodeAffinity` | Hard filter or soft preference | `requiredDuringSchedulingIgnoredDuringExecution` must match. `preferredDuringSchedulingIgnoredDuringExecution` increases a suitable node’s score. With both a selector and required affinity, the node must satisfy both. Within required affinity, terms are ORed and expressions within a term are ANDed. The `IgnoredDuringExecution` suffix means a later label change by itself does not evict the Pod. |
| Taint on a node, toleration on a Pod | Repels workloads without a matching toleration | `NoSchedule` blocks new placements, `PreferNoSchedule` makes placement less desirable, and `NoExecute` can also evict running Pods without a matching toleration. A toleration opens an otherwise restricted pool. Combine it with a label rule when the workload belongs specifically on that pool. |
| `runtimeClassName` | Selects a configured container runtime class | A RuntimeClass may add node selection, tolerations, and Pod overhead. For example, `gvisor` selects GKE Sandbox in a supported configuration. Check which handler the class selects and where it is available. A Pod’s own selector still applies. |
| GPU and architecture | Add a hardware requirement | A GPU workload can request `nvidia.com/gpu` if that resource is exposed by the nodes. With GPU limits only, Kubernetes uses the limit as the request. Check device and driver support, any accelerator selector, and the eligible pool. For Arm, check each image’s architecture and the pool’s placement rules. |
| ComputeClass | Describes GKE compute choices for a workload | Read the class’s capacity priorities and any matching node pool or node auto-creation configuration. It can express preferences such as machine family, Spot capacity, and fallback. |

[Kubernetes node assignment](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) · [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/) · [GKE Sandbox](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/sandbox-pods) · [GPU scheduling](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/) · [GKE node pools](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/node-pools) · [GKE custom ComputeClasses](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-custom-compute-classes) · [[GKE Spot Nodes and C4A Arm Migration]]

## 2. Fit the Pod and place replicas

- **Fit is based on requests.** Compare the incoming Pod’s effective resource requests with the node’s allocatable resources and the requests already assigned to it. For example, if a node can allocate 4 CPU and existing requests total 3.5 CPU, another Pod requesting 1 CPU cannot fit there even if current CPU usage is low. Include sidecars, init containers, and overhead when they apply. Limits are enforced at runtime. A CPU limit can cause throttling, and exceeding a memory limit can result in `OOMKilled`. [Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- **Spread measures imbalance.** `topologySpreadConstraints` counts matching Pods across eligible topology domains such as `topology.kubernetes.io/zone` or `kubernetes.io/hostname`. `maxSkew` sets the permitted imbalance, and `whenUnsatisfiable` controls whether the scheduler enforces it (`DoNotSchedule`) or treats it as a preference (`ScheduleAnyway`). Check how many eligible domains exist and whether `minDomains` is configured before assuming the workload spans several zones. [Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- **Pod anti-affinity keeps Pods apart.** A rule can say that a replica cannot share a host with a matching replica, or merely prefers a different host. A hard one-per-host rule for three replicas needs at least three suitable hosts. Combine it with the actual storage access and failure model for a StatefulSet. [Inter-Pod affinity and anti-affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) · [[Kubernetes StatefulSets on GKE]]
- **Priority can free capacity on a suitable node.** A `PriorityClass` can put a Pod ahead in the scheduling queue and allow eviction of lower-priority Pods if removing them makes the pending Pod fit. A class can set `preemptionPolicy: Never` for queue priority without preemption. Priority cannot satisfy a missing label, change a disk’s zone, or create a GPU. [Pod priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)

## 3. Read an example Pod template

This is the `spec.template` excerpt of a hypothetical SIEM worker Deployment. It assumes nodes labeled `nodepool=high-cpu` and tainted `dedicated=siem:NoSchedule`. The labels and values are illustrative. Verify actual Trench values in the workload and node pool configuration.

```yaml
template:
  metadata:
    labels:
      app: event-worker
  spec:
    nodeSelector:
      nodepool: high-cpu
    tolerations:
      - key: dedicated
        operator: Equal
        value: siem
        effect: NoSchedule
    topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app: event-worker
    containers:
      - name: worker
        image: example.invalid/siem/event-worker:1.0.0
        resources:
          requests:
            cpu: "1"
            memory: 512Mi
          limits:
            cpu: "2"
            memory: 1Gi
```

The Pod requires the `high-cpu` label and tolerates the designated taint. The scheduler checks that its requests fit and favors an eligible zone with fewer matching workers. A selector typo keeps the Pod Pending even if large general-purpose nodes are idle. A missing toleration keeps it out of the tainted pool. A zone with available CPU can still be unusable if a worker needs a bound disk from another zone.

## 4. Align the autoscalers with the rules

| Control loop | Changes | What to check together |
| --- | --- | --- |
| **Horizontal Pod Autoscaler (HPA)** | Replica count based on configured metrics. | Does the selected metric reflect the bottleneck? CPU utilization targets depend on CPU requests. For a SIEM worker, lag may be useful if you can expose it and there are enough partitions and downstream capacity to use more workers. |
| **Vertical Pod Autoscaler (VPA)** | Recommendations or updates for resource requests depending on configuration. | Request changes alter scheduling fit and can trigger workload disruption depending on mode and cluster support. Review its interaction with an HPA that uses the same resource metric. |
| **GKE cluster autoscaler** | Node count in eligible pools. Node pool auto-creation can provision new pool types when configured. | Check that expanding a pool could satisfy the Pod, what the pool’s configured minimum and maximum mean per zone or across the pool, and whether quota, IP addresses, machine types, and capacity permit scale-up. |

For example, an HPA can increase workers from three to six while the last three remain Pending. Find whether the high-CPU pool is already at its maximum, eligible nodes in the necessary zone are unavailable, or no configured capacity matches the Pod’s hard rules. For a stateful service, also inspect PVC provisioning and topology. [GKE HPA](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler) · [GKE VPA](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler) · [GKE cluster autoscaler](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler) · [Troubleshoot scale-up](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/cluster-autoscaler-scale-up)

## Diagnose `FailedScheduling`

```bash
kubectl describe pod POD -n NAMESPACE
kubectl get pod POD -n NAMESPACE -o yaml
kubectl get nodes -L cloud.google.com/gke-nodepool,topology.kubernetes.io/zone,kubernetes.io/arch
kubectl describe node NODE
kubectl get pvc -n NAMESPACE
```

1. **Read the event.** A Pod with no assigned node and a `FailedScheduling` event needs a placement investigation. A Pod with an assigned node can also be Pending while waiting for images, volumes, or container startup. [[GKE Operations and Troubleshooting]]
2. **Compare the effective Pod with the intended pool.** Read the live Pod, since admission can add settings. Match its selectors, affinities, tolerations, runtime, requests, and volume topology against node labels, taints, and allocatable resources.
3. **If no current node fits, check scale-up.** Ask whether any pool or ComputeClass can create a matching node, then inspect autoscaler diagnostics for pool bounds, quotas, unavailable capacity, or volume and placement conflicts. A preemption message also tells you whether displacing lower-priority workloads could help. [Troubleshoot GKE scale-up](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/cluster-autoscaler-scale-up)
