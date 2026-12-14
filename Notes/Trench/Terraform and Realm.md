# Terraform and Realm

[[Briefing - infra]] names **Realm** as a Terraform practice project. Use it to learn how the team describes Google Cloud resources, reviews plans, and tracks which live resources the configuration manages. Confirm where Realm’s repository, practice environment, and review process live. [[Trench Infrastructure]]

## Configuration, state, and live infrastructure

| Item | What it means when reviewing a change |
| --- | --- |
| **Configuration** | The `.tf` files declare resources and reference modules that can group related settings. Find the root module for the environment and the inputs that set project, region, or node pool. |
| **Provider** | The Google provider lets Terraform read and manage Google Cloud resources. Check which identity it uses and which project the configuration targets. |
| **State** | Terraform records bindings between configuration addresses and remote resources. Inspect the configured backend and expected ownership. A GCS backend can hold shared state and supports locking. Plans and state can contain sensitive values even when CLI output masks them. |
| **Plan** | Terraform reads the current situation and proposes changes. Look for creates, updates, deletes, and replacements, plus which resource attributes cause them. |
| **Import** | Adoption of an existing resource into a Terraform address. Match the live resource with its intended configuration and review the subsequent plan for changes it would introduce. |

[Terraform state](https://developer.hashicorp.com/terraform/language/state) · [GCS backend](https://developer.hashicorp.com/terraform/language/backend/gcs) · [Sensitive values](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) · [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) · [Import overview](https://developer.hashicorp.com/terraform/language/import)

## A practice exercise

1. Find one non-production resource represented in Realm, such as a service account or a node pool if one exists there. Identify its resource address, provider, project, and backend.
2. Locate the equivalent live resource in the approved project and compare its attributes with the inputs in code. Find the plan output for one proposed change.
3. Explain what would be created, updated, or replaced, who or what depends on it, and what evidence would show the change worked. Confirm who runs the apply and where it runs.

For the US work, read a node-pool plan alongside the workload manifests. Check how a C4A or location change affects scheduling rules, eligible images, and current node capacity. Review any resource marked for replacement and identify what would happen to the Pods and attached volumes during the transition. For IAM changes, check the principal and scope and see whether the configuration owns the full policy, a role’s bindings, or one member. [[GKE Spot Nodes and C4A Arm Migration]] · [[Google Cloud IAM for Trench]]
