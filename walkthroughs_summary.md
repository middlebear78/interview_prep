# Walkthroughs — Summary

## TLS + CA

**Simply** — TLS is the browser padlock: it encrypts the traffic and proves the site is really ours. A CA (Certificate Authority) is the trusted signer that vouches for that proof; Let's Encrypt is a free public one browsers already trust.

**How it works**
- cert-manager (our automatic cert-getter) asks Let's Encrypt for a certificate for `ido.ddns.net`.
- Let's Encrypt makes us prove we own the address, then signs + issues it → saved into the stored credential `ido-tls`.
- A browser checks that signature against its trusted-signer list → padlock; the front-door web server serves the traffic encrypted.

**Why we need it** — So we can show a real padlock instead of a "not secure" warning, and keep traffic — including logins — encrypted instead of readable in transit.

**In our project** — cert-manager auto-gets a Let's Encrypt certificate for `ido.ddns.net` into the credential `ido-tls`, served by the nginx front-door; we back it up to AWS's secrets store and restore it each nightly rebuild → no repeat Let's Encrypt calls. Files: `gitops/apps/cert-manager.yaml`, `gitops/cert-manager/*`, `gitops/external-secrets-cert/`.

---------------

## Migration Job

**Simply** — A one-time task that updates the database's table layout to match the code (runs the versioned database-update scripts) once at deploy time, separate from the app. Safe to re-run.

**How it works**
- ArgoCD waits for the database to be healthy.
- It runs the one-time migrate Job: update the table layout (Alembic) → reload the vendor catalogue → re-create the staff login.
- Only after the Job succeeds does the backend start; a failure stops the deploy.

**Why we need it** — So we can update the database safely in one place: if every copy of the backend tried to update it on startup they'd collide, and the new code must never run against a half-updated database. (Our database is also wiped and rebuilt empty every night, so something must reliably re-create its layout.)

**In our project** — ArgoCD Job `ido-backend-migrate`, run in order after the database and before the backend: update (Alembic) → `seed_vendors` → `ensure_admin`. File: `gitops/prod/i-do/charts/backend/templates/migrate-job.yaml`.

---------------

## Bandit + pip-audit (CI Code Scan)

**Simply** — Two automatic security checks on the backend in CI: **bandit** scans our own Python for risky code patterns (hardcoded secrets, unsafe calls); **pip-audit** checks our dependencies against the public list of known vulnerabilities (CVEs).

**How it works**
- On push, right after checkout, a throwaway `uv` container runs the scan (before any tests).
- bandit scans our source (MEDIUM+ fails); then pip-audit checks the locked deps (`uv.lock`) against known CVEs.
- Either failure stops the build before any image is published.

**Why we need it** — Catches security bugs in our code and known-vulnerable libraries automatically, before an image is ever built or shipped — instead of finding out in production. A serious finding fails the build.

**In our project** — Backend "Code scan" stage (B6), `pipelines/vars/codeScanPython.groovy` (run from `buildBackend.groovy`): `bandit -r . -ll` (MEDIUM+ fails) + `pip-audit` over an export of `uv.lock`. Runs first, before tests/build; Trivy separately scans the final image.

---------------

## RBAC + IRSA

**Simply** — Two permission systems that both attach to the same identity a pod runs as (a ServiceAccount — like an ID badge): RBAC controls what it may do **inside** the cluster (Kubernetes checks it); IRSA lets it use **AWS** services with temporary keys and no permanent keys stored anywhere (AWS checks it).

**How it works**
- IRSA: Terraform tells AWS to trust identities from our cluster; an AWS permission set ("IAM role") is locked to one exact pod identity.
- IRSA: the pod's badge is tagged with that role; the pod shows AWS its signed proof of identity and gets temporary AWS keys back.
- RBAC: we write a rule listing the in-cluster actions an identity may take and bind it to the badge; Kubernetes checks every request against it.

**Why we need it** — So we can give pods AWS access with **no permanent keys** sitting in the cluster (the badge proves who they are), and so we can keep Nexara tightly limited — read everything to investigate, but change only the `prod` things it's approved for, never secrets.

**In our project** — IRSA: `portfolio/infra/modules/irsa/main.tf` — roles for ESO (read app secret + HTTPS-cert backup), backend (`i-do-eks-ido-s3-irsa` → its storage bucket), Jenkins (push images); badge tags in gitops; created at each `terraform apply` rebuild. RBAC: `portfolio/gitops/prod/i-do/templates/nexara_rbac.yaml` — `nexara` identity, read-everything + change-only-in-prod; applied by ArgoCD; Nexara uses a 24-hour pass minted per bring-up.

---------------

## Kubernetes Services

**Simply** — A Service is a small Kubernetes config file that gives a changing group of pods one fixed name and address, so other pods reach them by name (e.g. `ido-backend`) instead of by an IP that changes every restart. Kubernetes makes it work behind the scenes; it's not a program.

**How it works**
- We declare a Service that picks pods by a label (e.g. `app: ido-backend`) plus a port.
- Kubernetes keeps a live list of the addresses of all pods matching that label.
- The Service gets one fixed address + name; the cluster's phone book (DNS) turns the name into the address, and a traffic-router spreads requests across the live pods.
- A "LoadBalancer" Service also gets a public AWS load balancer in front of it.

**Why we need it** — So we can connect the pieces by name even though pods constantly restart and change IPs: it's how the website finds the API, the API finds the database, and the public load balancer finds the app.

**In our project** — `ido-backend` (8000), `ido-frontend` (80→8080), `ido-postgresql` (5432) are internal-only Services in the i-do app (`gitops/prod/i-do/charts/*/templates/service.yaml`); the ingress-nginx controller is a LoadBalancer Service → the single public AWS load balancer (`gitops/apps/ingress-nginx.yaml`); the path router (Ingress) sends `/api…`→backend, `/`→frontend.

---------------

## Kubernetes CNI

**Simply** — CNI (Container Network Interface) is the piece that gives every pod its networking — an IP address and the wiring to reach everything else. Kubernetes hands this job to a plugin; on our cluster it's the AWS VPC CNI, which gives each pod a real address on our AWS network.

**How it works**
- We turn on "prefix delegation" (handing out addresses in big blocks instead of one at a time) in the AWS VPC CNI add-on.
- The add-on runs as one helper pod on every machine.
- When a new pod lands on a machine, the CNI gives it a real AWS network address from a pre-grabbed block and wires it up.
- Grabbing whole blocks lets one machine run ~110 pods instead of ~17.

**Why we need it** — So we can fit enough pods on each machine: without a CNI pods have no networking at all, and without prefix delegation our machines hit a hard ~17-pod limit that the logging stack blew past ("Too many pods").

**In our project** — `aws_eks_addon.vpc_cni` (prefix delegation on) in `portfolio/infra/modules/cluster/main.tf`, installed **before** the machines (`i-do-eks-ng`, `t3a.medium`) so every daily rebuild boots with the ~110-pod limit; added 2026-06-09.

---------------

## Secrets

**Simply** — "Secrets" = the app's passwords, API keys, and logins. The rule is they never go in git: the real values sit in AWS Secrets Manager (a vault Amazon runs), and a cluster helper called ESO copies them into the cluster so the app can read them as normal settings.

**How it works**
- We put the values into AWS Secrets Manager once (written by Terraform from a gitignored file, never from git).
- ESO (running in the cluster) proves its identity to AWS with a borrowed permission set — no stored keys — and reads them.
- ESO writes them into an in-cluster credential (`ido-backend-secrets`); the backend reads it as environment variables.
- ESO re-checks the vault hourly, so changes flow through.

**Why we need it** — So we can keep every password and key out of git and off disk, managed in one place, with identity-based access (no static AWS keys to leak) — while pods still get exactly what they need automatically.

**In our project** — App-secrets bundle `i-do-eks/ido` in AWS Secrets Manager (`infra/modules/secrets`) → ESO (`gitops/external-secrets/`: `ClusterSecretStore aws-secrets-manager` + `ExternalSecret ido-backend-secrets`) → Kubernetes Secret in `prod`, read by the backend; ESO authenticates with the `i-do-eks-eso-irsa` permission set. Full map: `secrets_inventory.md`.

---------------

## Why Sealed Secrets Isn't Good Enough

**Simply** — Sealed Secrets lets you safely commit secrets to git by locking (encrypting) them so only your cluster can unlock them. We don't use it: the encrypted value still sits in git forever, and the one key that unlocks it lives in the cluster — which we wipe and rebuild every night.

**How it works**
- You lock a secret on your laptop with the cluster's public lock and commit the locked file to git.
- ArgoCD applies it; the cluster's helper pod unlocks it with its private key into a normal secret.
- Changing a secret means re-locking it and committing a new file.

**Why we avoid it** — So we can keep **zero** secret values in git (not even encrypted ones) and not hang everything on a single in-cluster key that our nightly rebuild would wipe — plus get central rotation and one access model shared with Jenkins and Terraform, which Sealed Secrets (in-cluster only) can't give us.

**In our project** — Not used (no `sealed-secrets`/`kubeseal` anywhere). We use ESO + AWS Secrets Manager instead — `gitops/external-secrets/`, `infra/modules/secrets`, role `i-do-eks-eso-irsa`. See the **Secrets** entry.

---------------

## Audit Trail

**Simply** — "Audit" is the record of who did what, when, and who approved it. We don't run a separate audit tool — it falls out of how the platform works: Nexara logs every AI-proposed fix and its human approval, git history records every cluster change, and AWS CloudTrail records every AWS action.

**How it works**
- Nexara proposes a fix and records what + why + risk.
- A human approves or rejects it; Nexara stamps who and when.
- It runs the fix and saves the result; the Reports page rolls it all up.
- Cluster changes are git commits (Nexara's reverts too, authored as "nexara"); AWS actions are logged by CloudTrail.

**Why we need it** — So we can show exactly who changed what and when — and prove the AI never acted without a human approving — which is what makes the human-in-the-loop story trustworthy and lets us reconstruct an incident afterwards.

**In our project** — Nexara's `Proposal` record (`incident_agent/models.py`: status / approved_by / approved_at / executed_at / execution_output / audit_log), rolled up on the Reports page (`reports.tsx`, `/api/agent/sessions`); plus git history (reverts authored as "nexara", `gitops_client.py`) and AWS CloudTrail.

---------------

## NAT Gateway and Subnets

**Simply** — Subnets are slices of our private cloud network, one set in each of 3 data-centre buildings, split into public (internet-facing) and private (hidden). The NAT Gateway is a one-way outbound door that lets the hidden machines reach the internet (to pull updates and images) without being reachable from it.

**How it works**
- The network (`10.0.0.0/16`) is split into 3 public + 3 private subnets — one pair per building.
- Public subnets route to the Internet Gateway (two-way); the public load balancer lives there.
- Worker machines run in the private subnets (no public addresses); their outbound traffic goes through the NAT Gateway sitting in a public subnet.
- The NAT relays it out under its own public address and nothing can connect inward. (Traffic to AWS storage skips the NAT via a free S3 route.)

**Why we need it** — So we can keep the worker machines off the public internet (unreachable from outside) while still letting them pull images and call out — and spread them across 3 buildings for resilience.

**In our project** — `portfolio/infra/modules/networking/main.tf`: VPC `10.0.0.0/16`, 3 private (`10.0.1–3.0/24`) + 3 public (`10.0.101–103.0/24`) subnets across 3 AZs, one Internet Gateway, **exactly one** NAT Gateway (deliberate cost single-point-of-failure, D9), plus a free S3 gateway route to keep image pulls off the NAT. Built at bring-up, rebuilt daily.

---------------

## Public vs Private Subnet — the difference

**Simply** — A subnet isn't born public or private — the difference is purely which routing rules it's wired to. Public = its "to the internet" rule points at the Internet Gateway (two-way) and new machines get a public address; private = that rule points at the NAT Gateway instead (outbound only, nothing comes in).

**How it works**
- Each subnet is attached to a route table (a list of where to send traffic).
- Public subnet: route table sends `0.0.0.0/0` → Internet Gateway, and auto-assigns public addresses.
- Private subnet: route table sends `0.0.0.0/0` → NAT Gateway, no public addresses.
- To tell them apart, look at where the route table sends internet traffic — not at the subnet itself.

**Why we need it** — So we can keep the worker machines and database hidden (private, unreachable from the internet) while exposing only the load balancer (public), using identical building blocks that differ only by which route table they're wired to.

**In our project** — `portfolio/infra/modules/networking/main.tf`: public subnets → public route table (`0.0.0.0/0` → Internet Gateway) + `map_public_ip_on_launch=true`; private subnets → private route table (`0.0.0.0/0` → NAT Gateway). The route-table association is the deciding factor; workers + DB sit private, the load balancer sits public.

---------------

## ArgoCD Lifecycle

**Simply** — ArgoCD is a controller in the cluster whose only job is to keep the cluster matching the gitops git repo. The lifecycle is the loop it runs forever: read git → compare to the live cluster → apply the differences → repeat. Git is the source of truth; ArgoCD never improvises.

**How it works**
- Terraform installs ArgoCD + one "root app" (it can't start itself).
- The root app points at the `apps/` folder → one child Application per component.
- Each Application applies its component's config from git, in sync-wave order.
- ArgoCD then continuously compares git vs the cluster and re-syncs any difference — self-heal reverts hand-edits, prune deletes whatever's removed from git.

**Why we need it** — So we can deploy and manage everything from git (one source of truth, full history, no manual `kubectl`) and trust the cluster can't silently drift — which is also why fixes go through a git commit (e.g. Nexara's git-revert), never a live patch.

**In our project** — Terraform installs ArgoCD + the root app-of-apps (`infra/modules/argocd`); child Applications in `gitops/apps/*.yaml` (cert-manager, ESO, ingress-nginx, monitoring, EFK, storage, i-do) all run `prune`+`selfHeal`. New app versions ship by Jenkins committing an image tag; ArgoCD rolls it out. Bootstrapped every daily rebuild, reconciling continuously.

---------------

## Security Groups (AWS)

**Simply** — A security group is a per-machine firewall in AWS: an allow-list of who may reach a specific server and on which port. Everything not listed is blocked, and it's stateful (a reply to an allowed request is automatically let back out). Route tables decide *where* traffic can go; security groups decide *who* may talk to a machine.

**How it works**
- Attach a security group to a machine; by default it blocks all incoming traffic.
- Add allow-rules like "port 8001 from this IP."
- AWS checks every packet and allows only what a rule matches (replies auto-allowed back).
- Change who can reach the machine by adding/removing rules — no restart.

**Why we need it** — So we can expose each machine only to the exact sources that should reach it (e.g. Nexara only to the cluster's webhook IP + Uri's home IP) instead of the open internet — a tight, per-machine network boundary.

**In our project** — The EKS cluster/nodes use EKS-managed security groups (the cluster API is currently open to any IP — a noted gap, `endpoint_public_access=true`). The one we manage is the Nexara box SG `sg-0b7f9e38af950966e`: port 8001 open only to (1) the cluster's daily-changing outbound/NAT IP (for the alert webhook) and (2) Uri's home IP — refreshed each bring-up by `nexara/ops/reconnect.sh` + `refresh-my-ip.sh`.

---------------

## Storage Class

**Simply** — A StorageClass is a recipe for making disks on demand: it names which driver creates the disk and what type. When a pod asks for storage, Kubernetes uses the named class to actually produce a real cloud disk. Ours (`gp3`, the default) makes AWS gp3 disks.

**How it works**
- We define a class naming the driver (EBS CSI) + disk type (gp3), and mark it the default.
- A pod requests storage by class name (or just gets the default).
- The class waits until a pod actually needs it, then has the driver create a real AWS disk in the pod's building.
- The class also fixes its policies: disks can be grown, and are deleted when the request is deleted.

**Why we need it** — So we can let pods get real, correctly-typed cloud disks on demand without anyone pre-creating or hand-picking disks — one named recipe the platform reuses, with disk type, expansion, and cleanup all decided in one place.

**In our project** — One class, `gp3` (the cluster default), in `gitops/storage/gp3-storageclass.yaml`: provisioner `ebs.csi.aws.com` (the EBS CSI driver from `infra/main.tf`), `WaitForFirstConsumer`, `reclaimPolicy: Delete`. The in-cluster Postgres uses it; the Delete policy fits the nightly rebuild (disk wiped, DB rebuilt each morning).
