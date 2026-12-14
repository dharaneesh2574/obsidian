# GKE Networking and Traffic

Use this note to trace a request to an internal Trench application. Start with the name or IP the caller actually uses. Then work through DNS, the Service or load balancer, the ready backend, and any downstream dependency. [[Google Kubernetes Engine]] · [[Trench Infrastructure]]

## The things a request can pass through

| Object or layer | What it does | What to inspect |
| --- | --- | --- |
| **VPC, subnet, and IP ranges** | Provide network reachability and addressing for a GKE cluster. In a VPC-native cluster, Pods use IPs from secondary subnet ranges. Service addressing depends on the cluster configuration. | Cluster network and subnet, Pod and Service IP allocation, firewall controls, and routing to other networks or projects. |
| **Pod IP** | Identifies a running Pod on the network. A replacement can receive a new IP. | Pod IP, listening port, and any network policy affecting the caller or destination. |
| **Service** | Gives callers a stable endpoint for a set of backends. A common `ClusterIP` Service provides an internal virtual IP. The `port` is what clients dial, and `targetPort` identifies the Pod’s listening port. | Service type, ports, selector, and associated EndpointSlices. |
| **DNS** | Resolves Service names within the cluster. A normal Service resolves to its cluster IP. A headless Service can resolve directly to backend addresses. | Caller namespace, service name, and whether DNS gives an address for the intended Service or Pod. StatefulSets can use headless Service DNS for stable peer names. |
| **Gateway or Ingress** | Describes HTTP routing that GKE can implement with Cloud Load Balancing. Gateway API commonly pairs `Gateway` with `HTTPRoute`. Ingress records host/path rules and their Service backends. | Assigned address, hostname, TLS configuration, route status, referenced Service, and cloud backend health. |
| **NetworkPolicy and VPC firewall controls** | NetworkPolicy controls selected Pod communication when enforced by the cluster. VPC firewall controls and routes operate at the Google Cloud networking layer. | Policies that isolate both caller and destination, plus the network or firewall policy that governs the route. |

[GKE VPC-native clusters](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/alias-ips) · [GKE Kubernetes Services](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service) · [Kubernetes DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) · [GKE Gateway API](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/gateway-api) · [GKE Ingress](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/ingress) · [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

## Trace traffic inside the cluster

Suppose an event worker calls `enrichment.NAMESPACE.svc.cluster.local:80`, using `cluster.local` as an example cluster domain. DNS resolves the Service. The Service routes to backends discovered through EndpointSlices. Its `targetPort: 8080` means the chosen Pod receives traffic on port 8080. EndpointSlice conditions show whether available backends are ready. Check that the Service selector matches the Pod labels and that the process listens on the target port. [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/) · [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

```text
Caller Pod → Service DNS name and port → ready endpoint (Pod IP and target port) → process
```

A StatefulSet can use a headless Service for peer discovery. In that setup, an address such as `enrichment-0.enrichment.NAMESPACE.svc.cluster.local` identifies a particular replica through its stable name. Read the StatefulSet’s `serviceName` and check whether the Service publishes unready addresses for peer bootstrap. [[Kubernetes StatefulSets on GKE]]

## Trace traffic through a cloud load balancer

Start at the hostname and match it to the route configuration. Some GKE Ingress or Gateway configurations use network endpoint groups (NEGs) so the load balancer can target Pods directly. Compare both Kubernetes readiness and cloud backend health. A health check configured for a different path or port can fail even when the workload’s readiness probe succeeds. For traffic served by the Trench portal, confirm the actual entry point through [[Cloud Run and External Traffic]]. [GKE Ingress architecture](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/ingress) · [GKE Gateway API](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/gateway-api)

## Debug from the caller’s point of view

```bash
kubectl get svc SERVICE -n NAMESPACE -o yaml
kubectl get endpointslices -n NAMESPACE -l kubernetes.io/service-name=SERVICE -o wide
kubectl get pods -n NAMESPACE -o wide --show-labels
kubectl get networkpolicy -n NAMESPACE
```

| Symptom | Compare next |
| --- | --- |
| DNS lookup fails | The caller’s namespace and the Service name, then the cluster’s DNS configuration and whether policies allow DNS traffic. |
| Service has no ready backends | Selector, Pod labels, readiness probes, and EndpointSlice conditions. |
| Connection refused or times out | A refusal can point to a target port or listener mismatch. A timeout can point to network policy, routing, firewall, or a slow backend. Check the same request from the intended caller and inspect the corresponding logs. |
| Internal calls work but public calls fail | Gateway or Ingress route status, host and path, TLS, cloud backend health, and any controls on the public entry point. |
| App reaches an endpoint but receives `401` or `403` | Which identity and authorization the endpoint expects. [[Google Cloud IAM for Trench]] |

For one Trench service, write down the caller and destination namespaces, DNS name, Service port, target port, and backend readiness. When crossing a cluster boundary, also record the load balancer or private route in use. [[GKE Operations and Troubleshooting]]
