# Secrets & Credentials Inventory

> Where every secret in the project lives, and how each consumer reaches it.
> Verified against the code on 2026-06-19. **No secret values are recorded here — only storage locations and access mechanisms.**

## Golden rule

**No secret value is ever committed to git.** Every real value lives in exactly one of:

- **AWS Secrets Manager** (i-do app + TLS cert) — region `ap-south-1`, account `547268988187`
- **The Jenkins EC2 box** — Jenkins credential store (JCasC, snapshot-backed) + the box's IAM instance-profile role
- **In-cluster Kubernetes Secrets** — all either synced from Secrets Manager by ESO, or generated in-cluster by cert-manager
- **The Nexara EC2 box** — a gitignored `.env` + tool credentials encrypted at rest in Nexara's own database
- **Gitignored local files** — `terraform.tfvars`, `*.env`, `*.pem`, `.reconnect.env` (developer machine / the boxes only)

Access to AWS is **identity-based wherever possible** (IRSA in-cluster, EC2 instance profile on the Jenkins box) — there are **no static AWS access keys** anywhere in the project.

---

## Quick reference

| Secret / credential | What it is | Stored where | How it's accessed |
|---|---|---|---|
| **ECR push (Jenkins)** | Permission to push images to ECR | **IAM role + instance profile `i-do-eks-jenkins-ci`** on the Jenkins EC2 box (bootstrap) | Box reads short-lived creds from EC2 instance metadata (IMDS); `aws ecr get-login-password`. No stored key. |
| **GitHub access (Jenkins)** | PAT to clone + push the gitops bump | **Jenkins credential `github-token`** (stored inside Jenkins on the box) | `withCredentials(...)` → `git clone https://$GH_USER:$GH_TOKEN@github.com/...` |
| **Anthropic key (Jenkins CI)** | Real Claude key for the main-only live test | **Jenkins credential `anthropic-api-key`** (on the box) | `withCredentials(string(...))` → pytest env |
| **Slack token (Jenkins)** | Build-notification token | **Jenkins credential `slack-token`** (on the box) | Slack plugin (`slackSend`) |
| **i-do app secrets** | `SECRET_KEY`, `DB_PASSWORD`, `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `GITHUB_TOKEN`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | **AWS Secrets Manager `i-do-eks/ido`** → ESO → k8s Secret `ido-backend-secrets` (ns `prod`) | Backend/migrate pods: `envFrom: secretRef`. ESO reads SM via IRSA. |
| **Backend → S3 uploads** | Read/write the uploads bucket | **IRSA role `i-do-eks-ido-s3-irsa`** (no stored value) | SA `prod/ido-backend` assumes the role; boto3 default chain |
| **ESO → Secrets Manager** | Read SM, read/write the TLS backup | **IRSA role `i-do-eks-eso-irsa`** (no stored value) | SA `external-secrets/external-secrets` assumes the role |
| **EBS CSI driver** | Manage EBS volumes | **IRSA role `i-do-eks-ebs-csi-irsa`** | SA `kube-system/ebs-csi-controller-sa` |
| **TLS cert (`ido.ddns.net`)** | Let's Encrypt cert `tls.crt`/`tls.key` | k8s Secret `ido-tls` (ns `prod`); **backed up in AWS Secrets Manager `i-do-eks/ido-tls`** (bootstrap, `prevent_destroy`) | ESO restore/PushSecret + cert-manager; consumed by the nginx Ingress |
| **Internal CA + ACME account keys** | `ido-root-ca-tls`, `letsencrypt-prod-account` | k8s Secrets, **generated in-cluster by cert-manager** (not in git, not in SM) | cert-manager ClusterIssuers |
| **ArgoCD → private gitops repo** | Fine-grained read PAT | **k8s repo-credential Secret in ns `argocd`**, created by **Terraform** at bootstrap (var `argocd_github_token`) | ArgoCD repo-server (HTTPS, `x-access-token`) |
| **ArgoCD admin password** | bcrypt hash | Injected by Helm from TF var `argocd_admin_password_bcrypt` (or chart-random) | ArgoCD server |
| **Grafana admin** | admin password | **Chart-generated in-cluster each rebuild** (not externalized); anonymous Viewer enabled | kube-prometheus-stack |
| **Nexara → cluster** | 24h ServiceAccount token kubeconfig | **Minted per bring-up** by `startup/up/cluster/nexara-kubeconfig.sh`; scp'd to the box; re-saved into Nexara's DB | SA `prod/nexara` (read cluster-wide, write only in `prod`, **no secrets access**) |
| **Nexara tool connections** | kubeconfig, AWS role ARN, prometheus, jenkins token, **gitops write-PAT**, grafana/ES/kibana | **Nexara's database** — Fernet-encrypted `connections.encrypted_config` (per project) | `connector_factory` decrypts on demand |
| **Nexara app secrets** | `ANTHROPIC_API_KEY`, `JWT_SECRET`, `ALERTS_INGEST_TOKEN`, `DATABASE_URL`/`POSTGRES_PASSWORD`, `GITHUB_TOKEN`, `GOOGLE_CLIENT_SECRET` | **`src/backend/.env` on the Nexara box** (gitignored, scp'd by hand) | pydantic-settings; docker-compose `env_file` |
| **Terraform state** | Infra state (contains resolved secrets) | **S3 bucket `i-do-eks-tfstate-547268988187`** + DynamoDB lock `i-do-eks-tflock` (bootstrap) | `backend "s3"` block; never destroyed |
| **Terraform inputs** | All the sensitive vars above | **`terraform.tfvars`** (gitignored, local only) | `terraform apply` reads them into SM / Helm |
| **SSH to Nexara box** | Deploy key | **`~/.ssh/nexara-key.pem`** on the developer machine (gitignored) | `deploy.sh` / `reconnect.sh` over SSH |

---

## By storage location

### 1. AWS Secrets Manager (region `ap-south-1`, account `547268988187`)

Two secrets only:

- **`i-do-eks/ido`** — the i-do app's runtime bundle (one JSON). Keys: `SECRET_KEY`, `DB_PASSWORD`, `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `GITHUB_TOKEN`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`. Written by Terraform (`modules/secrets/`) from `terraform.tfvars`. **Daily-destroyed and recreated** with the same name + values each morning.
- **`i-do-eks/ido-tls`** — backup of the Let's Encrypt cert (`tls.crt`, `tls.key`). **Bootstrap / persistent** (`prevent_destroy = true`) so rebuilds never re-hit ACME. Tag `managed-by = external-secrets` is required before ESO will write to it. Defined `bootstrap/letsencrypt-cert-backup.tf`.

ESO is the only reader/writer, authenticating via the `i-do-eks-eso-irsa` IRSA role. The root Terraform never `data`-looks-up the TLS secret (it builds the ARN as a string) so a missing secret can't crash apply/destroy.

### 2. The Jenkins EC2 box (shared bootcamp box, external to the cluster)

Jenkins survives the nightly cluster destroy on purpose, so its secrets live on the box, not in the cluster.

- **ECR push** → **IAM role + instance profile `i-do-eks-jenkins-ci`** (bootstrap, `bootstrap/jenkins-ecr-push-role.tf`). Grants `ecr:GetAuthorizationToken` + the push actions scoped to the bootstrap ECR repos. The box gets short-lived creds from instance metadata — **no static AWS keys**.
- **Jenkins credential store** (JCasC config lives on the box, snapshot-backed — *not* in the `pipelines` repo, which only references credential IDs):
  - `github-token` — username+PAT, used by `vars/bumpGitopsTag.groovy` to clone + push the gitops image-tag bump.
  - `anthropic-api-key` — secret-text, real Claude key for the main-only live drift test (`vars/buildBackend.groovy`).
  - `slack-token` — secret-text, build notifications to `#i-do-pipeline` (`vars/notifySlack.groovy`).
- **`pipelines/.env`** (gitignored, local/reference): `JENKINS_URL`, `JENKINS_USER`, `JENKINS_API_TOKEN`, `GITHUB_TOKEN`, `ECR_REGISTRY`, `AWS_REGION`. The Jenkins `/prometheus` endpoint is intentionally **unauthenticated** — no Prometheus token.

### 3. In-cluster Kubernetes Secrets (namespace in parentheses)

All are either ESO-synced from Secrets Manager or cert-manager-generated — none hold values that originate in git.

- **`ido-backend-secrets`** (`prod`) — synced by ESO `ExternalSecret` from `i-do-eks/ido` (whole-JSON extract, 1h refresh). Consumed by the backend Deployment + migrate Job (`envFrom: secretRef`) and the Postgres StatefulSet (`DB_PASSWORD` → `POSTGRES_PASSWORD`). Defined `gitops/external-secrets/ido-external-secret.yaml`.
- **`ido-tls`** (`prod`) — restored from SM `i-do-eks/ido-tls` by a one-shot ExternalSecret, renewed by cert-manager (ClusterIssuer `letsencrypt-prod`), and pushed back up by a `PushSecret`. Consumed by the Ingress. Defined under `gitops/external-secrets-cert/` (its own isolated ArgoCD app `cert-backup`).
- **`ido-root-ca-tls`** (`cert-manager`) — the internal self-signed CA (used by ClusterIssuer `ido-ca`; demonstrated but no longer on the app path). Generated in-cluster.
- **`letsencrypt-staging-account` / `letsencrypt-prod-account`** (`cert-manager`) — ACME account private keys, generated by cert-manager.
- **ESO `ClusterSecretStore` `aws-secrets-manager`** — holds no credential itself; auth is the ESO SA's IRSA role.

### 4. IRSA roles (identity, not stored secrets) — region/account as above

OIDC-bound roles assumed by specific ServiceAccounts via `AssumeRoleWithWebIdentity`. No keys stored anywhere. All defined in `infra/modules/irsa/`.

| Role | ServiceAccount | Allows |
|---|---|---|
| `i-do-eks-eso-irsa` | `external-secrets/external-secrets` | Read `i-do-eks/ido`; read+write+tag `i-do-eks/ido-tls` |
| `i-do-eks-ido-s3-irsa` | `prod/ido-backend` | R/W the uploads S3 bucket |
| `i-do-eks-ebs-csi-irsa` | `kube-system/ebs-csi-controller-sa` | `AmazonEBSCSIDriverPolicy` |
| `i-do-eks-jenkins-ecr-irsa` | `jenkins/jenkins`, `jenkins/jenkins-agent` | ECR push (in-cluster Jenkins variant; distinct from the external box's instance-profile role) |

### 5. ArgoCD credentials (Terraform-created, not in the gitops repo)

- **gitops repo PAT** — fine-grained read-only PAT on `i-do-platform/gitops`. Fed by TF var `argocd_github_token`, written by the argo-cd Helm chart into a repo-credential Secret in ns `argocd`. (Distinct from the `GITHUB_TOKEN` in the app bundle.) Defined `infra/modules/argocd/`.
- **admin password** — bcrypt hash from TF var `argocd_admin_password_bcrypt` (or chart-random if empty).

### 6. The Nexara EC2 box (own account `998225682074`, us-east-1; no CI by design)

Two distinct stores:

**(a) `src/backend/.env` on the box** — gitignored, scp'd by hand, loaded by docker-compose `env_file`:
- `ANTHROPIC_API_KEY` — Claude key for both agents (incident + chat). The only data-bearing `.env` value still required.
- `JWT_SECRET` — signs Nexara login JWTs **and** seeds the Fernet key that encrypts all tool connections (see gap #2).
- `ALERTS_INGEST_TOKEN` — optional bearer for the Alertmanager webhook (`/api/alerts/ingest`). Unset = endpoint open (see gap #1).
- `DATABASE_URL` / `POSTGRES_PASSWORD` — Nexara's own Postgres (compose `db` service).
- `GITHUB_TOKEN` — legacy PAT for the read-only `/api/github/*` endpoints (separate from the per-project gitops write-token).
- `GOOGLE_CLIENT_SECRET` — Google OAuth for Nexara login (`GOOGLE_CLIENT_ID` is public).
- `CORS_ORIGINS` — config, not a secret. `NEXARA_API_URL` is the box's public IP baked into the frontend build — not a secret.

**(b) Nexara's database — `connections` table, Fernet-encrypted `encrypted_config`** (one row per project + tool type). This is where every per-project tool credential lives at runtime:
- `kubernetes` — base64 kubeconfig (the daily-minted SA token).
- `aws` — IAM **Role ARN** + region; Nexara does STS `assume_role` (cross-account `nexara-cost-read`). **No keys.**
- `prometheus` — direct URL or proxy-mode `{}` (reached through the k8s API service proxy, reusing the k8s token).
- `jenkins` — URL + user + API token.
- `gitops` — repo URL + **fine-grained GitHub write-PAT** scoped to the one repo/branch (used by `git_revert`; redacted from all logs).
- `grafana` / `elasticsearch` / `kibana` — URL + basic-auth / API key.

**(c) The daily-minted cluster kubeconfig** — `startup/up/cluster/nexara-kubeconfig.sh` runs `kubectl -n prod create token nexara --duration=24h`, builds a kubeconfig, scp's it to `~/Nexara/kubeconfig/ido.yaml` (chmod 600), and the content is re-saved into the DB connection. Nothing long-lived; the nightly destroy invalidates it.

**(d) `.reconnect.env`** (gitignored, repo root) — holds only `NEXARA_EMAIL` / `NEXARA_PASSWORD` (the web-UI login used by `reconnect.sh` to re-POST connections after a rebuild).

**(e) SSH** — `deploy.sh` / `reconnect.sh` connect via `~/.ssh/nexara-key.pem` (developer machine, gitignored). `deploy.sh` itself pushes no secrets; the repo is pulled on the box with a read-only deploy key.

### 7. Terraform state & inputs

- **State**: S3 bucket `i-do-eks-tfstate-547268988187` (versioned, SSE, public-access-blocked) + DynamoDB lock `i-do-eks-tflock`. Bootstrap / never destroyed. Treat state as secret-bearing (it contains resolved values). Note: `bootstrap/terraform.tfstate` is currently local-only — a recorded gap.
- **Inputs**: `terraform.tfvars` (gitignored) holds every sensitive var. `.example` files contain only `REPLACE_ME` placeholders.

### 8. i-do frontend

**No secrets.** Runtime `/config.js` is written at container start from env and exposes only `API_URL` (relative `/api`) and `GOOGLE_CLIENT_ID` (a public OAuth client ID). One image serves any environment.

---

## Known gaps (security-relevant)

1. **Alertmanager → Nexara webhook has no bearer token wired.** `ALERTS_INGEST_TOKEN` is supported by Nexara's ingest, but gitops does not deliver a matching token to Alertmanager. The endpoint is protected only by network scoping (the Nexara box SG admits port 8001 from the cluster NAT IP, refreshed each bring-up). Durable fix: ESO → Alertmanager secret via `alertmanagerSpec.secrets` + `http_config.authorization`.
2. **Nexara's connection-encryption key is derived from `JWT_SECRET`.** One secret guards both login tokens and every stored tool credential (kubeconfig, gitops write-PAT, jenkins token). Single point of compromise; not a dedicated KMS key.
3. **Nexara k8s bootstrap tokens are in process memory** (`_bootstrap_tokens` dict, no TTL/persistence) — flagged in-code as needing Redis/DB.
4. **`bootstrap/terraform.tfstate` is local-only** — should move to the S3 backend like the root stack.
5. **EKS public API endpoint is open** (`endpoint_public_access = true`, no `public_access_cidrs` restriction).
6. **`CLOUDINARY_*` placeholders** in `backend/.env.example` have no consumer in code — not real secrets, just leftover scaffold.

---

## Doc-drift notes (filenames, not wiring)

- `infra/CLAUDE.md` calls the cert-backup file `tls_backup.tf`; actual file is `bootstrap/letsencrypt-cert-backup.tf`.
- `infra/CLAUDE.md` calls the Jenkins role file `jenkins.tf`; actual file is `bootstrap/jenkins-ecr-push-role.tf`.
- `gitops/CLAUDE.md` refers to the ArgoCD bootstrap module as `modules/addons`; it was renamed to `modules/argocd`.
