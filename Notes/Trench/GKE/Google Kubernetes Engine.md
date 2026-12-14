# Google Kubernetes Engine

GKE is the primary runtime for Trench’s internal containerized applications, according to [[Briefing - infra]]. Learn to follow an application from its manifest to the Pod running on a node, then follow its connections to the rest of the SIEM. See [[Trench Infrastructure]] for where GKE fits alongside storage and Cloud Run.

| What you want to understand | Read next |
| --- | --- |
| Why a Pod landed in one node pool or remained Pending | [[GKE Pod Scheduling and Autoscaling]] |
| How Dragonfly or another stateful workload keeps an identity and disk | [[Kubernetes StatefulSets on GKE]] |
| How requests reach a Pod and how Pods reach dependencies | [[GKE Networking and Traffic]] |
| Where to look when a rollout, worker, or node fails | [[GKE Operations and Troubleshooting]] |
| What changes when nodes use Spot capacity or move to Arm | [[GKE Spot Nodes and C4A Arm Migration]] |

## What runs where

| Layer | What it does | What to look for |
| --- | --- | --- |
| **Control plane** | Google manages the Kubernetes API server, scheduler, and other control-plane components. The API accepts workload specifications and controllers work to maintain that desired state. | The cluster and location you are connected to, and whether its control plane is regional or zonal. |
| **Worker node** | A Compute Engine VM runs the Pods assigned to it. Standard node pools group nodes with shared machine and provisioning settings. | Node pool, CPU architecture, zone, Spot status, node labels, and taints. |
| **Pod** | Kubernetes schedules a Pod as a unit. It can contain the application container and helper containers that share its network identity and can share mounted volumes. | Image, resource settings, service account, readiness, restarts, and node placement. |
| **Workload controller** | A Deployment maintains interchangeable replicas and manages rollouts. A StatefulSet gives each replica a stable identity and supports dedicated persistent volume claims. A Job runs work to completion. | The resource that owns the Pod and the desired versus ready replica counts. |
| **Service** | Gives a changing set of Pods a stable name and endpoint. A selector commonly matches Pod labels, and EndpointSlices describe the backends. | Service selector, target port, and endpoint readiness. |

A regional GKE cluster replicates the control plane across zones in one region. Application availability also depends on replica placement, capacity, storage, and dependencies. Standard gives the operator direct node-pool control. Autopilot delegates node management to Google. Check Trench’s cluster configuration for the mode and locations in use. [GKE cluster architecture](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-architecture) · [GKE regional clusters](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/regional-clusters) · [GKE modes](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/choose-cluster-mode) · [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) · [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

## Follow the manifest to a running workload

Start from the manifest in the deployment repository and compare it with the live resource. This simplified Deployment represents a hypothetical event worker and uses a placeholder image.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: event-worker
spec:
  replicas: 2
  selector:
    matchLabels:
      app: event-worker
  template:
    metadata:
      labels:
        app: event-worker
    spec:
      serviceAccountName: event-worker
      containers:
        - name: worker
          image: example.invalid/siem/event-worker:1.0.0
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              memory: 512Mi
```

1. **Controller.** The Deployment creates a ReplicaSet, which maintains two matching Pods. The Deployment selector must match the template labels. Changes to the stored Pod template create a rollout.
2. **Scheduling.** The scheduler chooses an eligible node for each Pod, using resource requests and placement rules. In this example each Pod requests one quarter of a CPU and 256 MiB of memory. The memory limit is a separate runtime constraint. A container that exceeds it can be terminated as `OOMKilled`.
3. **Startup and health.** The kubelet on the selected node manages starting the containers and reporting status. A startup probe gives a slow application time to initialize. A readiness probe controls eligibility for regular Service traffic. Repeated liveness probe failures trigger a container restart. For a Kafka-like consumer, also check application metrics such as consumer lag and processing errors. A Ready Pod alone does not establish that it is keeping up.
4. **Identity and config.** `serviceAccountName` selects the Pod’s Kubernetes service account. Look at `env`, `envFrom`, `volumeMounts`, and `volumes` for runtime configuration. For access to Google Cloud APIs, trace [[Google Cloud IAM for Trench]]. Treat a referenced secret name as sufficient for the diagram.
5. **Networking and storage.** For a network service, match the Service selector to Pod labels and confirm an endpoint exists on the expected port. For a stateful workload, follow the Pod’s persistent volume claim (PVC) to its bound volume and check zone placement. Replication and recovery depend on the application and storage design. [[GKE Networking and Traffic]] · [[Kubernetes StatefulSets on GKE]] · [[SIEM Storage and Recovery]]

[Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Resource requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) · [Kubernetes Services and EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/service/)

## Read the scheduling fields from the briefing

Kubernetes uses these settings when selecting a worker node for each Pod. It checks which nodes can legally run the Pod, scores eligible nodes, and can leave the Pod Pending when no node fits. GKE can add eligible capacity if autoscaling permits it. [[GKE Pod Scheduling and Autoscaling]]

| What the team sent | What it means in a manifest |
| --- | --- |
| `nodeSelector` | Require a simple node label match, such as `nodepool: high-cpu` when the team has attached that label to its nodes. |
| `nodeAffinity` | Express more detailed label rules, including required matches and preferences. |
| Taints and tolerations | A taint reserves a pool from ordinary placement. A matching toleration makes the Pod eligible for that pool. Add a selector or required affinity when the Pod must land there. |
| Resource requests and limits | The scheduler uses **requests** to check available CPU and memory. Limits control runtime usage. |
| `topologySpreadConstraints` and Pod anti-affinity | Spread replicas across zones or hosts, or keep matching Pods apart. Strict rules can block placement if a domain is unavailable. |
| `PriorityClass` and preemption | Give important Pods scheduling precedence. Kubernetes can evict lower-priority Pods when doing so would make a suitable node available and the incoming Pod permits preemption. |
| `RuntimeClass` and GPU resources | `runtimeClassName` selects a configured container runtime class. A GPU resource such as `nvidia.com/gpu` requests hardware capacity. Read selectors, taints, and the cluster’s runtime and GPU setup alongside these fields. |
| Autoscaling alignment | The cluster autoscaler needs a possible node that satisfies the Pod, room under pool limits, and cloud capacity. The Horizontal Pod Autoscaler adjusts replicas. |

For a stuck workload, start with its scheduling event and one intended node pool. Compare the Pod’s labels, selectors, requests, tolerations, and zone or volume requirements with that pool. Continue with the annotated YAML and Pending Pod examples in [[GKE Pod Scheduling and Autoscaling]]. For Spot availability and Arm compatibility, see [[GKE Spot Nodes and C4A Arm Migration]].

## Inspect a workload with `gcloud` and `kubectl`

Use `gcloud` to select or query Google Cloud resources and `kubectl` for Kubernetes objects. With the team’s approved access, run these with the real project and cluster details. `get-credentials` updates your local kubeconfig and selects the cluster, so check the context before running the namespace commands. Use the cluster’s actual region or zone with `--location`. [GKE cluster access](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl) · [Debugging Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)

```bash
gcloud container clusters list --project=PROJECT_ID
gcloud container clusters get-credentials CLUSTER --location=LOCATION --project=PROJECT_ID
kubectl config current-context
kubectl get deployments,statefulsets,services,pods -n NAMESPACE -o wide
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE -c CONTAINER --tail=100
kubectl get endpointslices -n NAMESPACE -l kubernetes.io/service-name=SERVICE
```

| Symptom | First evidence to inspect |
| --- | --- |
| Pod `Pending` | Scheduling events in `describe`. Look for insufficient requested resources, unmatched labels, an untolerated taint, or an unbound volume. |
| `ImagePullBackOff` | Pod events and the image reference. Check that the image exists and that the runtime has pull access. |
| `CrashLoopBackOff` or `OOMKilled` | Last container termination reason and prior container logs (`kubectl logs POD -n NAMESPACE -c CONTAINER --previous`). On Arm, also check whether each image supports `linux/arm64`. |
| Service has no ready backends | Compare its selector with Pod labels, then inspect the EndpointSlices and Pod readiness. |
| Workers are Ready, but events arrive late | Compare consumer lag, restart rate, and downstream write errors across the same time window. [[SIEM Processing Pipeline]] |

For your first walkthrough, record the project, cluster, namespace, workload owner, image, service account, node pool, and one upstream and downstream dependency. This gives you a concrete reference for reading the next manifest. [[GKE Operations and Troubleshooting]]
