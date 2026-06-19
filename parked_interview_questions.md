# Parked Interview Questions

Questions set aside during `/interview-drill` runs to revisit later. These are NOT logged
to the drill tracker, so they stay fresh and can be re-asked.

## Parked

### TROUBLE-4 · Troubleshooting — creeping memory / DEMO_3
*Parked 2026-06-19.*

DEMO_3: the i-do backend has a slow memory leak. Working-set creeps up over minutes,
crossing ~90% of the pod's limit, but it hasn't OOM-killed yet — no restart, no crash,
just degrading. Walk through how you'd investigate a creeping-memory pod in this cluster:
what you look at first, the actual commands/signals, and how you tell a genuine leak apart
from normal load. Then the tuning question the demo hit: the gap between "fires the alert"
and "gets OOM-killed" is only ~100 MiB — why is that band dangerous for a demo, and what
would you watch to keep the balloon from tipping into an actual OOM?

### GITOPS-3 · GitOps — drift reconciliation vs git_revert / self-heal
*Parked 2026-06-19.*

The i-do cluster runs ArgoCD with self-heal ON across the app-of-apps. A bad commit lands
in the gitops repo, a pod goes CrashLoopBackOff, and Nexara's fix is `git_revert` — reverts
the bad sha and pushes. (a) How does ArgoCD detect and reconcile drift in general — what is
it comparing, and what does self-heal actually do? (b) With self-heal on, why can't Nexara
just `kubectl` the cluster back to health — why does the fix have to go through git? Explain
how self-heal would fight a `kubectl` edit but cooperates with the revert.

### TROUBLE-1 · Troubleshooting — backend can't reach Postgres
*Parked 2026-06-19.*

The i-do backend comes up but `/readyz` returns 503 — it runs `SELECT 1` and can't reach
Postgres. The DB is an in-cluster Postgres 16 StatefulSet in the `prod` namespace, its
password arrives via ESO into `ido-backend-secrets`, and there's a migrate Job at sync-wave 1.
Walk through troubleshooting "backend can't connect to its database" in this topology —
ordered steps and real `kubectl` commands. Name the failure modes specific to the StatefulSet,
the ESO-delivered secret, and the sync-wave ordering. Isolate DNS vs auth vs "DB isn't up yet".

### NETSEC-8 · Networking & Security — Let's Encrypt provisioning/renewal across nightly rebuilds
*Parked 2026-06-19.*

The i-do app serves real browser-trusted HTTPS via Let's Encrypt on `ido.ddns.net` (No-IP),
issued by cert-manager's `letsencrypt-prod` ClusterIssuer with an HTTP-01 solver — but the
cluster is destroyed and rebuilt every night. (a) How does a cert get provisioned and renewed
here — the HTTP-01 challenge flow, what cert-manager does, who renews it. (b) If you re-issued
from scratch every morning you'd hit Let's Encrypt's rate limit (5 duplicate certs / 7 days).
How does the setup survive the nightly destroy without re-hitting ACME — what's persisted,
where (SM + ESO), and how does cert-manager adopt the restored cert instead of re-issuing?

### K8S-22 · Kubernetes — persistent storage (gp3 PVC vs emptyDir)
*Parked 2026-06-19.*

The in-cluster Postgres 16 StatefulSet keeps wedding data on a gp3 PVC. The default
StorageClass is `gp3` (`ebs.csi.aws.com`, `WaitForFirstConsumer`, `reclaimPolicy: Delete`),
while Prometheus and Elasticsearch run on emptyDir. (a) Walk the chain — PVC → StorageClass →
dynamic provisioning → the actual EBS volume; what does `WaitForFirstConsumer` change about
when/where the volume is created, and why does it matter in a 3-AZ cluster? (b) Why is
`reclaimPolicy: Delete` a deliberate choice given the nightly destroy? (c) The trade-off:
why does Postgres get a real PVC but Prometheus/ES get emptyDir — and what do you lose nightly?

### AWS-6 · AWS — pod writes to S3 via IRSA (vs Jenkins instance-profile)
*Parked 2026-06-19.*

The backend pod writes uploaded files to an S3 uploads bucket (step 2 of A3 ingestion) with
no AWS keys anywhere in the pod or image. Walk through the full IRSA chain that makes the
write legal: ServiceAccount → annotation → OIDC provider → IAM role + trust policy → how the
SDK in the pod gets credentials at call time. Then contrast: the Jenkins box also pushes to
ECR keyless but does NOT use IRSA — what does it use (EC2 instance-profile role), and why is
the mechanism different?

### LOG-5 · Logging & Monitoring — Prometheus pull model + ServiceMonitor label gotcha
*Parked 2026-06-19.*

Prometheus (kube-prometheus-stack) scrapes the backend's `/metrics` via a ServiceMonitor
named `ido-backend`, which must carry the label `release: kube-prometheus-stack` or it's
silently ignored. (a) Explain the pull model — who scrapes whom, and what the ServiceMonitor
does vs a raw scrape config. (b) Why does the `release:` label matter — what is the operator's
ruleSelector/serviceMonitorSelector using it for, and what's the failure mode if it's missing
(no error, just no target)? (c) The Jenkins box is off-cluster — a ServiceMonitor can't reach
it, so how do its metrics get into the same Prometheus (additionalScrapeConfigs job)?

### IAC-3 · IaC — repeated apply/destroy idempotency + the destroy-time data-source trap
*Parked 2026-06-19.*

The root stack is `terraform apply`'d every morning and `destroy`'d every night. (a) What does
idempotency actually guarantee when you apply the same config repeatedly — the role of state in
making the Nth apply a no-op rather than a duplicate-create? (b) Name two things that make a
fresh apply land cleanly each morning — e.g. why `recovery_window_in_days = 0` on the Secrets
Manager secret, and why the TLS-backup secret is read by a constructed ARN instead of a `data`
source. (c) The `data`-source choice came from a real incident — what breaks at destroy time if
you use a `data` lookup for a secret that's already gone (the 2026-06-16 teardown crash)?
