# Cloud Run and External Traffic

[[Briefing - infra]] places internet-facing traffic in the **External** division and mentions the portal, Cloud Run, and an item transcribed as “map goblet.” Confirm which Cloud Run services serve the portal and what that item refers to. [[Trench Infrastructure]]

## Cloud Run’s role

A Cloud Run service runs a container on managed infrastructure and serves requests over HTTPS. It can deploy an existing image or build an image from source. Each deployment creates a revision. Inspect revision traffic allocation and instance scaling when comparing behavior before and after a change. In [[Google Kubernetes Engine]], the team can inspect Kubernetes Pods and scheduling directly. In Cloud Run, revisions, instances, requests, and runtime configuration are the operational objects you inspect. [Cloud Run overview](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run) · [Managing Cloud Run revisions](https://docs.cloud.google.com/run/docs/managing/revisions)

## Trace the request and the identity

```text
Client → public entry point → Cloud Run service and revision → downstream dependency
```

This is a checklist for mapping the actual route. Find the hostname and where DNS points, then identify any load balancer, the Cloud Run service, and the revision receiving traffic. Trace which internal API or database the handler calls to complete a representative request. Confirm the route from configuration or request logs.

| Layer | Question to answer |
| --- | --- |
| **Ingress** | Which paths can reach Cloud Run? Its ingress setting controls whether access is unrestricted, internal only, or internal plus external Application Load Balancer traffic. Find where the public hostname and TLS terminate. |
| **Invocation** | Who can call the service? When Cloud Run invocation authentication is required, the caller needs the appropriate IAM permission and an identity token. The portal may also have its own end-user authentication and authorization. |
| **Service identity** | As whom does the service call another API? Check the runtime service account and the receiver’s required role. The runtime identity and caller identity serve different parts of the request. |
| **Downstream networking** | How does the service reach private dependencies? Check the workload’s configured VPC egress mechanism, DNS, firewall rules, and expected destination. Direct VPC egress is one Cloud Run option to reach VPC networks. |

[Cloud Run ingress](https://docs.cloud.google.com/run/docs/securing/ingress) · [Service-to-service authentication](https://docs.cloud.google.com/run/docs/authenticating/service-to-service) · [Direct VPC egress](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc) · [[Google Cloud IAM for Trench]]

If users report errors, correlate the request time and revision with the service logs, request status, and latency. A routing or authorization problem can stop a request before the application handles it. A downstream timeout usually requires following the request from application logs to the dependency. Record the owning project, region, service, revision, ingress path, and runtime identity for the team’s chosen example. [[Distributed Tracing]]
