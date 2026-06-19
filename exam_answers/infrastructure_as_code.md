# Exam Coach — Infrastructure as Code

Ideal answers for the Infrastructure as Code topic, built by `/exam-coach`. Source bank: `Interview Question Bank 2026.pdf`.

---------------

## Infrastructure as Code — What is Infrastructure as Code, why is it essential, and what does it solve compared to manual provisioning? (Cover the manual-provisioning problems it solves, the key benefits, declarative vs imperative, and when IaC is worth the upfront investment.)

**What it is:** Infrastructure as Code (IaC) is managing infrastructure — servers, networks, clusters — by writing it in version-controlled config files instead of clicking consoles or running ad-hoc CLI commands.
**How it works:** You declare the desired end state in code (declarative — the tool figures out the steps; vs imperative, where you script them), and the tool provisions/updates real resources to match, idempotently (re-running changes nothing if already correct). Being in git gives reproducibility, peer review, an audit trail, consistent environments, and disaster recovery by re-applying — at the cost of upfront effort, so it's worth it for anything long-lived or repeated, less so for a true one-off.
**Example:** `terraform apply` standing up an entire VPC + EKS cluster identically every morning, instead of a human re-clicking the console.

---------------

## Infrastructure as Code — What is immutable infrastructure? (Cover the concept vs mutable infrastructure, the benefits, the patterns that enable it, and where it doesn't fit well.)

**What it is:** Immutable infrastructure means you never modify a running server in place — to change anything you build a fresh image/instance and replace the old one.
**How it works:** Instead of SSH-ing in to patch a live server (the *mutable* way), you bake a new version — a container image or machine image (AMI) — and replace the old instances wholesale. That eliminates configuration drift and "snowflake" servers (hand-tweaked, unreproducible boxes), makes rollback trivial (redeploy the previous image), and guarantees every instance is identical; it fits stateless/containerized workloads, less so stateful ones like a database you can't just throw away.
**Example:** shipping a new app version by building a fresh Docker image and replacing the pods — not editing files in a running container; your nightly EKS destroy/rebuild is immutable infra.

---------------

## Infrastructure as Code — What will happen if you'll run 'terraform apply' (on the same workspace) again and again and again? (Cover how Terraform identifies differences between current and desired state.)

**What it is:** `terraform apply` is idempotent — it converges real infrastructure to match your code, so running it repeatedly on unchanged code does nothing.
**How it works:** Terraform keeps a state file (the recorded current state, usually in S3) and compares it against your desired config and the real cloud, producing a plan (diff) of what to add, change, or destroy. If nothing in the code changed, the diff is empty and apply is a no-op; only edits to the code trigger the minimal changes needed to reconcile.
**Example:** run `terraform apply` three times on unchanged code → the 2nd and 3rd report "No changes. Infrastructure is up-to-date."

---------------

## Infrastructure as Code — You and your team-mate are working on the same project and you don't want to get out of sync regarding the state of your environment. What should you do? (Cover how to implement remote backends, particularly S3 on AWS.)

**What it is:** Move Terraform's state file off local disk into a shared **remote backend** so the whole team reads/writes the same state, with locking to stop simultaneous applies.
**How it works:** On AWS you configure an S3 bucket to hold the shared `terraform.tfstate` and a DynamoDB table to provide a lock, so only one person can `apply` at a time (the second waits) — preventing two people from racing and corrupting the state. You also enable bucket versioning (recover a bad/lost state) and encryption (state can contain secrets).
**Example:** a `backend "s3"` block pointing at a state bucket + a DynamoDB lock table — your bootstrap layer — so you and a teammate never overwrite each other's state.

---------------

## Infrastructure as Code — Compare Terraform vs CloudFormation vs Pulumi. (Cover each tool's strengths and what drives the choice — team skills, multi-cloud needs, ecosystem.)

**What it is:** Three IaC tools that differ mainly in language and cloud scope.
**How it works:** **Terraform** uses its own declarative language (HCL), is cloud-agnostic (one tool across AWS/GCP/Azure and many providers) with the biggest community, but you manage state yourself. **CloudFormation** is AWS-native — AWS manages the state for you and integrates deeply with IAM/services, but it's AWS-only; **Pulumi** lets you write infra in real programming languages (Python, TypeScript, Go) with type-safety and testing.
**Example:** Terraform for multi-cloud portability and community (your choice); CloudFormation for an all-in AWS shop that wants no state to manage; Pulumi for a dev-heavy team that prefers real code over a DSL (domain-specific language).

---------------

## Infrastructure as Code — How do you structure Terraform modules? (Cover module composition and reusability patterns, and module versioning/registry usage.)

**What it is:** A Terraform module is a reusable, parameterized folder of resources with a clear input/output interface, and you build your infra from a root module that calls child modules.
**How it works:** Each module has `variables.tf` (inputs), `main.tf` (the resources), and `outputs.tf` (values it exposes), so you parameterize it once and reuse it across environments by passing different variables, feeding one module's outputs into another's inputs. You keep it DRY and stable by pinning modules to a version — a git tag or a module registry (public Terraform Registry or a private one) — so an upstream change can't silently break you.
**Example:** a reusable `modules/vpc` and `modules/eks` called by a root config that passes the VPC's subnet IDs (outputs) into the EKS module (inputs) — your infra layout.

---------------

## Infrastructure as Code — How do you manage configuration across environments? (Cover workspace strategies vs directory structure, and variable precedence / .tfvars files.)

**What it is:** You keep each environment's state isolated and feed the same code different values per environment, via either separate directories or Terraform workspaces.
**How it works:** The common, safer approach is a directory (or repo) per environment, each with its own S3 backend/state — strong isolation, a dev apply can't touch prod; the lighter alternative is **workspaces** (one config, multiple named states) but it's riskier since it's easy to apply to the wrong one. Either way you parameterize with per-env `.tfvars` files (`dev.tfvars`/`prod.tfvars`) passed via `-var-file`, and Terraform resolves variable precedence (CLI flag > tfvars > env vars > defaults).
**Example:** `envs/dev` and `envs/prod` directories, each with its own S3 state key and a `prod.tfvars` setting larger instance sizes.

---------------

## Infrastructure as Code — What should and shouldn't go in your Terraform code? (Cover what types of resources belong, what doesn't — secrets, fast-changing data, app config — why secrets in state are a problem, and when other tools fit better like Ansible/Helm.)

**What it is:** Terraform should own long-lived infrastructure, and stay out of secrets, fast-changing values, and app deployment.
**How it works:** In Terraform: the stable foundation — VPC, EKS, IAM roles, S3, RDS, security groups, DNS. Out of Terraform: **secrets** (Terraform writes resource attributes to its **state in plaintext**, so a secret in code leaks into the S3 state file — use Secrets Manager + ESO instead), **fast-changing data** (image tags, scale counts — TF would just fight whatever changes them), and **app config** (settings/env vars/flags — that's Helm values + GitOps). Other tools: Ansible for configuring software *inside* existing servers, Helm/ArgoCD for deploying apps into Kubernetes.
**Example:** Terraform builds the EKS cluster + IAM, ArgoCD/Helm deploys the app and its config, and ESO injects the DB password — never a secret in `.tf`.
