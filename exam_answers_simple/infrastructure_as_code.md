# Infrastructure as Code — Rule of Thumb

Memory-friendly cheat-sheet. Full answers in `exam_answers/infrastructure_as_code.md`.

---------------

## What is IaC and why?
Manage infra by writing it in version-controlled files instead of clicking consoles. You declare the end state (declarative); the tool makes reality match, idempotently. Git gives reproducibility, peer review, an audit trail, and disaster recovery.

**How:** write resources in `.tf` files, keep them in git, run `terraform plan` / `apply`.

**Example:** `terraform apply` stands up a whole VPC + EKS cluster every morning instead of clicking the console.

**Rule of thumb:** Infra as code in git — the console replaced by `terraform apply`. Repeatable, reviewable, recoverable.

## What is immutable infrastructure?
Never patch a running server — build a fresh image and replace it. Kills config drift and "snowflake" servers, makes rollback trivial (redeploy the old image). Fits stateless/containers, less so databases.

**How:** bake a new image/AMI and replace instances wholesale instead of SSH-ing in to patch.

**Example:** ship a new version by building a fresh Docker image and replacing pods — your nightly EKS rebuild.

**Rule of thumb:** Don't fix the box — replace it.

## Run `terraform apply` again and again?
It's idempotent. Terraform compares its state file vs your code vs the real cloud; if nothing changed, the plan is empty and apply is a no-op.

**How:** Terraform diffs its state file against your code and the cloud, then applies only the diff.

**Example:** run apply 3× on unchanged code → the 2nd and 3rd say "No changes."

**Rule of thumb:** Same code, repeated applies = "No changes." It only acts on a diff.

## You and a teammate sharing state — what to do?
Move state off local disk to a **remote backend**: S3 holds the shared `terraform.tfstate`, DynamoDB provides a lock so only one `apply` runs at a time. Add bucket versioning + encryption.

**How:** add a `backend "s3"` block plus a DynamoDB lock table to your Terraform config.

**Example:** your bootstrap layer — an S3 state bucket + DynamoDB lock so two applies can't race.

**Rule of thumb:** Shared state in S3 + a DynamoDB lock = no two applies corrupting state.

## Terraform vs CloudFormation vs Pulumi?
| | |
|---|---|
| **Terraform** | own language (HCL), multi-cloud, biggest community, you manage state |
| **CloudFormation** | AWS-only, AWS manages the state for you |
| **Pulumi** | real languages (Python/TS/Go), type-safe |

**How:** choose the tool, then write its config (HCL / a template / real code).

**Example:** Terraform for multi-cloud portability and community — your choice.

**Rule of thumb:** Multi-cloud → Terraform. All-in AWS → CloudFormation. Devs who want real code → Pulumi.

## How do you structure Terraform modules?
A module = a reusable folder with inputs (`variables.tf`), resources (`main.tf`), and outputs (`outputs.tf`). A root module calls child modules, feeding one's outputs into another's inputs. Pin module versions so an upstream change can't silently break you.

**How:** split each module into `variables.tf` / `main.tf` / `outputs.tf`; a root module calls children and pins versions.

**Example:** a `modules/vpc` feeding subnet IDs (outputs) into a `modules/eks` (inputs).

**Rule of thumb:** Modules = reusable folders with inputs/outputs. Root wires children together; pin versions.

## Config across environments?
Directory-per-env (each with its own state) = strong isolation, a dev apply can't touch prod — preferred. Workspaces (one config, many states) = lighter but riskier. Either way, per-env `.tfvars` files feed different values.

**How:** keep a directory per env, each with its own S3 state, fed `dev.tfvars`/`prod.tfvars` via `-var-file`.

**Example:** `envs/dev` and `envs/prod` dirs, each with its own state key and a `prod.tfvars` setting bigger instances.

**Rule of thumb:** Separate dir + state per env beats workspaces. Same code, different `.tfvars`.

## What should / shouldn't go in Terraform?
IN: long-lived infra — VPC, EKS, IAM, S3, RDS, security groups, DNS. OUT: secrets (TF writes them to state in *plaintext* — use Secrets Manager + ESO), fast-changing data (image tags, scale counts), and app config (Helm + GitOps).

**How:** keep infra in `.tf`; pull secrets from Secrets Manager via ESO, and deploy app config via Helm/GitOps.

**Example:** TF builds EKS + IAM; ArgoCD/Helm deploys the app; ESO injects the DB password — never a secret in `.tf`.

**Rule of thumb:** TF owns the stable foundation. Secrets, image tags, and app config stay out.
