# Google Cloud IAM for Trench

IAM setup is an internship work item in [[Briefing - infra]]. An access request is easier to reason about when you can name the **principal**, the **permission or role**, and the **resource** it applies to. Work through the examples below in the context of the project, cluster, and namespace you are asked to use. [[Trench Infrastructure]]

## Which layer answers the question?

| Situation | What grants access |
| --- | --- |
| A person needs to list GKE clusters or inspect a Cloud Run service in a project. | Google Cloud IAM roles on the relevant resource or an ancestor. Check the identity used by `gcloud` and the target project. |
| A person needs to read Pods or logs in a Kubernetes namespace. | Kubernetes authorization in the selected cluster. Namespace RBAC uses a Role or ClusterRole bound by a RoleBinding. GKE can also authorize some Kubernetes actions through Google Cloud IAM. Review the team’s existing grants before proposing any change. |
| A Pod needs to access a secret, bucket, or other Google Cloud resource. | Workload Identity Federation for GKE can give the Kubernetes workload a short-lived identity to use with Google Cloud APIs. IAM must grant the right permissions on the destination resource. Depending on the integration, the grant can target the federated principal or use an IAM service account through impersonation. |
| A Cloud Run service calls another private service. | Its runtime service account authenticates the outbound call. For a private Cloud Run destination, check the caller’s invocation permission and token audience as well as network reachability. |

[Google Cloud IAM overview](https://docs.cloud.google.com/iam/docs/overview) · [GKE RBAC](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/role-based-access-control) · [Workload Identity Federation for GKE](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity) · [Cloud Run service-to-service authentication](https://docs.cloud.google.com/run/docs/authenticating/service-to-service)

## Work through one access example

Imagine a collector Pod needs to read a broker credential from Secret Manager. Read the Deployment’s `serviceAccountName`, identify the namespace and cluster, and check which identity the Pod presents to Google Cloud. Look up the destination secret’s IAM policy in its owning project, including any applicable inherited grant. Check that the runtime principal can access the required secret version. The cluster’s node service account has its own role in running the node. The identity chosen for the Pod is the one to trace for the application’s request. [[SIEM Processing Pipeline]] · [[Google Kubernetes Engine]] · [Secret Manager](https://docs.cloud.google.com/secret-manager/docs/overview)

For a person who needs to look at that collector, verify the gcloud identity, Kubernetes context, and namespace. These example commands query local settings and check the current identity’s Kubernetes authorization. [GKE cluster access](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl) · [kubectl auth can-i](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/)

```bash
gcloud auth list --filter=status:ACTIVE
kubectl config current-context
kubectl auth can-i get pods -n NAMESPACE
kubectl auth can-i get pods --subresource=log -n NAMESPACE
```

For an access request, record the principal, environment, resource, exact operation, and how to verify it. Use the minimum scope supported by the service, such as a namespace or an individual secret. Confirm how Trench grants intern access, who owns cross-project bindings, and whether the infrastructure repository manages the policy. [Using IAM securely](https://docs.cloud.google.com/iam/docs/using-iam-securely) · [[Terraform and Realm]]
