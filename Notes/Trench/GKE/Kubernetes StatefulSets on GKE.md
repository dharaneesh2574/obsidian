# Kubernetes StatefulSets on GKE

A StatefulSet gives every Pod a durable identity. Think of `event-store-1` as a named member of an application. If its Pod is replaced, the new Pod keeps the name `event-store-1` and can mount the same persistent volume. Its Pod UID, IP address, and node can change. In a Deployment, the replicas are generally interchangeable and clients reach them through a Service. Use a StatefulSet when the application needs a stable per-member name, a per-member disk, or ordered startup and updates. [[Google Kubernetes Engine]] · [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#pod-identity)

The [[Briefing - infra|Trench briefing]] mentions Dragonfly alongside StatefulSets. For that workload, find the live controller, Service, and claims, then check whether Dragonfly is a cache or holds recovery-critical data. Its role determines what to verify about persistence, replication, and recovery. [[SIEM Processing Pipeline]] · [[SIEM Storage and Recovery]]

## Follow the Pod identity and DNS

For three replicas, the default names are `event-store-0`, `event-store-1`, and `event-store-2`. The numeric suffix is the **ordinal**. Set the StatefulSet’s `serviceName` to its governing headless Service and use matching labels on the Service and Pod template. A headless Service has `clusterIP: None`. Its DNS records point to endpoints, enabling peers to address a member directly, such as `event-store-1.event-store-peer.processing.svc.cluster.local` for namespace `processing` and cluster domain `cluster.local`. Use the actual cluster domain in the live environment. [[GKE Networking and Traffic]] · [StatefulSet network identity](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#stable-network-id) · [Kubernetes DNS records](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

DNS normally publishes a Pod’s record after it becomes Ready. If members need to discover one another *before* they can become Ready, a dedicated peer Service can use `publishNotReadyAddresses: true`. Keep a separate, readiness-aware Service for client traffic if the application needs one. Also check startup order. With `OrderedReady`, the controller waits for each Pod to become Ready before creating its successor. If member 0 needs member 1 to pass readiness, early DNS publication alone cannot break that dependency. A system designed for parallel startup can use `podManagementPolicy: Parallel`. Recently failed DNS lookups can also be cached briefly. [Kubernetes DNS readiness and publication](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-hostname-and-subdomain-fields) · [StatefulSet Pod management](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#pod-management-policies)

## Follow the claim to the disk

```text
StatefulSet volumeClaimTemplates[name=data]
  → PVC data-event-store-1 → bound PV → Compute Engine disk
  → Pod event-store-1 mounts that claim at /var/lib/event-store
```

1. The **volume claim template** creates a separate namespaced PersistentVolumeClaim (PVC) for each ordinal. A claim describes the capacity, access mode, and StorageClass the application needs.
2. The **StorageClass** specifies how to provision storage. For GKE’s Persistent Disk CSI driver it can specify the disk type and provisioning behavior. A **PersistentVolume (PV)** is a cluster-scoped object bound to the claim that refers to the backing disk.
3. A **volume mount** exposes that volume at the container path. Verify that the application writes its persistent files to that path. With `ReadWriteOnce`, writable mounts are limited to one node at a time. Multiple Pods on that same node can still access the volume, so this access mode alone provides no per-Pod exclusivity. [Kubernetes PersistentVolumes and access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) · [GKE persistent storage](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)

**Placement and binding.** `WaitForFirstConsumer` waits until a Pod needs the claim so binding or provisioning can account for scheduling constraints such as zone, node selection, taints, and resources. Once a zonal disk is bound, a replacement Pod needs an eligible node in that disk’s zone. GKE can provision regional Persistent Disk storage with synchronous replication across two zones in one region. The new Pod still needs capacity and compatible placement in an available disk zone. A regional GKE control plane can run workloads backed by either zonal or regional disks, depending on the StorageClass. [[GKE Pod Scheduling and Autoscaling]] · [Kubernetes volume binding modes](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode) · [Regional disk provisioning on GKE](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/regional-pd) · [Compute Engine replicated disks](https://docs.cloud.google.com/compute/docs/disks/high-availability-regional-persistent-disk)

**Retention and reclaim.** The StatefulSet’s `persistentVolumeClaimRetentionPolicy` determines what happens to its template-created PVCs when replicas are scaled down or the StatefulSet is deleted. The default retains them for both events. The PV’s **reclaim policy** determines what happens after its claim is deleted. On dynamically provisioned disks, `Delete` can remove both the PV and the backing disk, while `Retain` leaves them for manual recovery or cleanup. For example, scaling down with claim retention `Retain` keeps the PVC so the same ordinal can reuse it when scaled back up. A scale-down policy of `Delete` paired with a PV reclaim policy of `Delete` can remove that replica’s disk. Check both policies before interpreting the effect of a scale-down or uninstall. [StatefulSet claim retention](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#persistentvolumeclaim-retention) · [GKE persistent storage](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)

## What the controller handles during changes

| Change | What to expect |
| --- | --- |
| Scale under the default `OrderedReady` policy | Start from the lowest ordinal on scale-up and wait for readiness before starting the next one. On scale-down, terminate the highest ordinal first. `Parallel` lets Pods start or terminate without waiting for adjacent ordinals during scaling. |
| Default `RollingUpdate` | Replace Pods from the highest ordinal down, pausing for readiness under the default settings. A partition can restrict an update to ordinals at or above the chosen value. |
| `OnDelete` update | Apply the new template when a Pod is subsequently replaced. Existing Pods keep running with their original settings until replacement. |
| Pod or node failure | The controller can recreate the same ordinal and reuse its existing claim. Scheduling, volume attachment, and the application’s own recovery are each separate steps. |

Scaling changes the number of members Kubernetes runs. Whether a new member joins a replication group, catches up, or takes over as leader is determined by the application or a purpose-built operator. Likewise, a running Pod and an attached disk only establish that the infrastructure came up. Inspect application health, replication lag, or quorum where applicable. A regional disk replicates its current blocks, including accidental changes. A retained snapshot or application backup provides a recovery point, and a restore drill tests recoverability. [[SIEM Storage and Recovery]] · [StatefulSet scaling and update strategies](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#deployment-and-scaling-guarantees) · [GKE Persistent Disk snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/backup-pd-volume-snapshots)

## Read an illustrative manifest

This example uses a placeholder image. It shows the controller, peer DNS, and disk relationship. Use `kubectl get storageclass` to identify which class the real workload uses. `standard-rwo` is a documented GKE Persistent Disk class that uses `WaitForFirstConsumer`. Its presence and parameters should be checked on the cluster, and the workload’s requirements may call for a different class. [GKE persistent disk provisioning](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: event-store-peer
spec:
  clusterIP: None
  selector:
    app: event-store
  ports:
    - name: peer
      port: 7000
      targetPort: peer
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: event-store
spec:
  serviceName: event-store-peer
  replicas: 3
  selector:
    matchLabels:
      app: event-store
  template:
    metadata:
      labels:
        app: event-store
    spec:
      containers:
        - name: store
          image: example.invalid/siem/event-store:1.0.0
          ports:
            - name: peer
              containerPort: 7000
          volumeMounts:
            - name: data
              mountPath: /var/lib/event-store
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        storageClassName: standard-rwo
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 20Gi
```

Find three things in the example. `serviceName` refers to the Service above it. Both selectors match the template’s `app: event-store` label. The `data` claim template matches the mount name, so `event-store-1` gets its own claim named `data-event-store-1`. [StatefulSet walkthrough](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)

## Inspect a live StatefulSet

Substitute the actual context, namespace, and resource names before reading live objects. These commands are read-only. PVs, nodes, and StorageClasses are cluster-scoped, so your account may need separate read permission to inspect them. [[Google Cloud IAM for Trench]] · [StatefulSet inspection examples](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)

```bash
kubectl config current-context
kubectl get statefulset STATEFULSET -n NAMESPACE -o yaml
kubectl get pods,pvc -n NAMESPACE -o wide
kubectl describe pod POD -n NAMESPACE
kubectl describe pvc PVC -n NAMESPACE
kubectl get pv PV -o yaml
kubectl get storageclass STORAGE_CLASS -o yaml
kubectl get endpointslices -n NAMESPACE -l kubernetes.io/service-name=PEER_SERVICE
```

| Symptom | First evidence to inspect |
| --- | --- |
| First Pod or its claim is `Pending` | Read both Pod and PVC events. Check for an invalid class, a disk provisioning or quota error, or a scheduler constraint. A `WaitForFirstConsumer` claim can be Pending until there is a possible placement. |
| Claim is `Bound`, replacement Pod is `Pending` | Compare the PV node affinity with the available nodes and the Pod’s constraints. A new node in another zone cannot mount the same zonal disk. |
| Pod is assigned but stuck before startup | Read attach or mount events. Check whether a previous node still holds the disk attachment and whether the destination meets the disk’s requirements. |
| Scale or rollout has stopped | Find the ordinal blocking progress. Check Pod readiness, logs, dependency discovery, and the controller’s `currentRevision`, `updateRevision`, and `readyReplicas` fields. |
| Service discovery or data looks wrong after a restart | Check the endpoints and readiness of the named member, then verify the Pod is using the intended PVC and the application is writing to its mounted path. |

If an old member is stuck terminating after a node failure, follow the application owner’s recovery runbook. The API can lose track of a force-deleted Pod while the old process still runs, leading to duplicate member identity and possibly data loss. [Kubernetes guidance on StatefulSet Pod deletion](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/)
