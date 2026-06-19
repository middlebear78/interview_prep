# Walkthroughs

## TLS + CA

**What it is** — These are three different *kinds* of thing — don't lump them together:
- **TLS** is a *set of rules* (a standard), **not a program**. The software that actually *does* TLS is the user's **web browser** on one end and our **front-door web server** (the "ingress" — the one pod that all outside traffic hits first) on the other; the front-door is where the encryption is unwrapped.
- A **CA (Certificate Authority — a trusted signer that vouches for a website)** is an *outside service run by someone else* — here **Let's Encrypt** (a free public one, run by a nonprofit out on the internet). **We don't run it**; we just ask it to sign a certificate for us.
- **cert-manager** is the actual **software we run**: a helper (a few pods) inside our cluster that automatically asks for, stores, and renews the certificate from Let's Encrypt.

Together they give the browser its padlock: TLS scrambles the traffic so nobody in between can read it, and the signer's mark on the certificate proves the site is really `ido.ddns.net`. Browsers come with a built-in list of signers they trust; Let's Encrypt is on that list.

**How it works**
- cert-manager (our automatic cert-getter) asks Let's Encrypt for a certificate for `ido.ddns.net`.
- Let's Encrypt makes us prove we really own that address — it tells us to place a specific token at a URL on our site that only we could set up, and checks it through our front-door (this proof step is called an "HTTP-01 challenge").
- Once we pass, Let's Encrypt signs and issues the certificate; cert-manager saves it into a stored credential (a Kubernetes "Secret") named `ido-tls`.
- A browser visits https://ido.ddns.net and the front-door presents that certificate.
- The browser checks the signer's mark against its built-in trusted-signer list → padlock (a self-made certificate would fail this and show a "not trusted" warning).
- The two sides then set up an encrypted channel; everything after that is private.

**In our project** — The public app lives at **https://ido.ddns.net** and we want a real padlock (no scary warning) for the demo. **cert-manager** is the robot inside the cluster that gets and auto-renews the certificate. We use two signers: `letsencrypt-prod` (the real public one → a browser-trusted certificate for `ido.ddns.net`) and `ido-ca`, our own self-made signer for internal-only use. The signed certificate lands in a stored credential named **`ido-tls`**, which the front-door web server uses to serve HTTPS and to send plain-http visitors to https. Because we destroy and rebuild the cluster every night and Let's Encrypt only allows 5 certificates a week for the same address, we back the certificate up to AWS's secrets store and restore it on every bring-up — so a normal rebuild needs **zero** new Let's Encrypt requests.

**Where & when it's implemented**
- **The cert-manager software** — `gitops/apps/cert-manager.yaml` (cert-manager **v1.20.2**). Installed by ArgoCD during cluster bring-up.
- **The signers (cert-manager calls them "issuers")** — `gitops/cert-manager/letsencrypt-clusterissuer.yaml` (`letsencrypt-staging` + `letsencrypt-prod`, email urisham@gmail.com, ownership proof done through the nginx front-door), `gitops/cert-manager/ca-clusterissuer.yaml` (`ido-ca`, our own self-made signer), plus `selfsigned-clusterissuer.yaml` + `ca-certificate.yaml`.
- **Who uses the certificate** — `gitops/prod/i-do/templates/ingress.yaml` + `gitops/prod/i-do/values.yaml` (`host: ido.ddns.net`, `tlsSecret: ido-tls`, send-to-https on). The front-door only *uses* `ido-tls`; it deliberately doesn't request a new one itself, to avoid clashing with the restore on bring-up.
- **Backup + restore (so a rebuild makes no new Let's Encrypt calls)** — `gitops/external-secrets-cert/` plus its own ArgoCD app `gitops/apps/cert-backup.yaml`, backed by the saved copy in AWS's secrets store (`i-do-eks/ido-tls`, infra `bootstrap/...`) and the ESO permissions (infra `modules/irsa/main.tf`).
- **When** — every `up.sh` bring-up: ArgoCD installs cert-manager → the signers → ESO restores the saved certificate → cert-manager adopts it (no new request to Let's Encrypt) → the front-door serves HTTPS on `ido.ddns.net`. cert-manager auto-renews before expiry. (Proven with zero new Let's Encrypt calls on a full rebuild 2026-06-17.)

---------------

## Migration Job

**What it is** — It's a **Kubernetes Job** — first a *config file* we ship with the app, then, when it runs, a **one-time task pod**. ArgoCD creates it during a deploy → Kubernetes starts one pod for it → it runs **our backend image**, but instead of starting the web server it runs the database-update command and then exits. So it's *our* code (the database-update scripts in the backend repo) run once in a throwaway pod that stops when done — unlike the app itself, which runs forever. Its purpose: bring the database's table layout up to match the code (a new table, a new column) **before** the new app starts serving.

**How it works**
- A deploy starts; ArgoCD first waits until the database is up and healthy.
- ArgoCD then runs the migrate Job — a single one-time pod, separate from the app.
- The Job runs the database-update tool (Alembic): it checks the database's current version and applies only the missing update scripts to reach the latest. If the database is already current, it does nothing.
- The Job then reloads the vendor catalogue (`seed_vendors`) and re-creates the staff login (`ensure_admin`) — both safe to run repeatedly (they update-or-insert, never duplicate).
- The Job exits successfully; only then does ArgoCD start the actual backend.
- If any step fails, the Job fails (and retries a few times) and the deploy stops — the backend never starts against a half-updated database.

**In our project** — Because we rebuild the cluster (and its database) every night, the database starts empty each morning and must be rebuilt to the current layout before the backend boots. ArgoCD runs the migrate job **in strict order: after the database is healthy and before the backend starts** (ArgoCD calls this ordering "sync waves" — database first, then this job, then the backend). It does three safe-to-repeat things: update the table layout (Alembic), reload the vendor catalogue, re-create the staff login. This is also why updating the database is its own separate step — the app's own startup only launches the web server, never the database update, so multiple copies of the app never fight over the table layout.

**Where & when it's implemented**
- **The job** — `gitops/prod/i-do/charts/backend/templates/migrate-job.yaml` (Job `ido-backend-migrate`): runs the Alembic update → `seed_vendors` → `ensure_admin`.
- **Ordering** — ArgoCD settings make it run during the deploy after the database and before the backend, re-run on every deploy. Deliberately not run earlier — that would start before the database is up and deadlock the nightly rebuild.
- **Config** — database host/name/user/port passed in directly; the password comes from the `ido-backend-secrets` credential (synced by ESO); the admin login details come from that same credential. Retries a few times, then gives up.
- **The update scripts themselves** — Alembic (a database-migration tool), in the backend repo (FastAPI app).
- **When** — every deploy / every `up.sh` bring-up, once, between database-ready and backend-start. (Note: `Chart.yaml` still says "Django backend" — stale wording; it's FastAPI + Alembic now.)

---------------

## Bandit + pip-audit (CI Code Scan)

**What it is** — Yes, these are **software** — two open-source Python command-line tools (`bandit` from PyCQA, `pip-audit` from PyPA). **Who runs them:** **Jenkins**, during the backend pipeline, on the Jenkins **EC2 box** (not in the cluster, not on a developer's laptop) — Jenkins spins up a throwaway `uv` container and runs `uvx bandit` and `uvx pip-audit` against the freshly-checked-out code. They are purely a **CI-time check**: they never become part of the running app and never reach the cluster. **Bandit** reads our own Python source for risky coding patterns (a hardcoded password, an unsafe shell call, weak crypto) — like a spell-checker for security mistakes. **pip-audit** checks the third-party libraries we depend on against a public database of known vulnerabilities (CVEs).

**How it works**
- A push triggers the backend pipeline; right after checkout the Code-scan stage starts (before any tests, no DB needed).
- Jenkins spins up a throwaway `uv` container that shares the build workspace.
- bandit scans our Python source (`uvx bandit -r . -x ./tests,./.venv -ll`); a MEDIUM+ finding fails the stage (low-severity findings print but don't fail).
- If bandit passes, `uv export` turns the locked dependency graph (`uv.lock`) into a pinned requirements list — the right audit target, since `pyproject.toml` only has version ranges.
- pip-audit checks every pinned package against the known-CVE database; any known vulnerability fails the stage.
- If both pass, the pipeline moves on to the test stages; if either fails, the build stops before any image is built or published.

**In our project** — This is the **Code scan** stage (B6), backend pipeline only — one of the two security-scan gates in CI: this one checks our own source code and our libraries, and the other (Trivy) scans the finished container image. The split is deliberate: bandit + pip-audit catch problems in *our code and our dependencies* before we even build, and Trivy later catches problems in the *final container image* (OS packages etc.). Both run inside a throwaway `uv` container on the Jenkins box via `uvx` (so the tool version is always current rather than a pinned-stale one), sharing the workspace with `--volumes-from`. It fits the pipeline's "cheap/free checks first" ordering — a CVE or a security bug fails the run long before any paid LLM call or ECR push.

**Where & when it's implemented**
- **The stage logic** — `pipelines/vars/codeScanPython.groovy`: runs `uvx bandit -r . -x ./tests,./.venv -ll` then `uv export --frozen --no-hashes --format requirements-txt --no-emit-project` → `uvx pip-audit -r /tmp/req-pinned.txt --no-deps --disable-pip`, all inside `ghcr.io/astral-sh/uv:python3.12-bookworm-slim`.
- **Where it's wired** — `pipelines/vars/buildBackend.groovy`, stage `Code scan (bandit + pip-audit)` (calls `codeScanPython(jenkinsCtr)`), positioned right after `Checkout SCM` and before the test stages.
- **Scope** — backend only (the frontend has no equivalent source-code security scan; it relies on the Trivy image scan `vars/scanImage.groovy`).
- **When** — every branch, every push, at the start of the backend pipeline (before Unit/Mock-LLM/Integration tests, before build/Trivy/E2E, and well before the main-only paid Real-LLM test and ECR publish).

---------------

## RBAC + IRSA

**What it is** — Two separate permission systems that both attach to the same thing: a **ServiceAccount** (the identity, like an ID badge, that a pod runs as). Neither is a program you run — each is just a set of rules a gatekeeper checks.
- **RBAC (Role-Based Access Control)** is *Kubernetes'* own permission system. It decides what an identity may do **inside** the cluster — e.g. read pods, restart an app, delete a pod. It's plain rules that the Kubernetes control center checks on every request.
- **IRSA (IAM Roles for Service Accounts — "IAM" is AWS's permission system)** is the **AWS** side. It lets a pod's identity borrow an AWS permission set and get **temporary** AWS keys, so the pod can use AWS services (file storage, the secrets store, the image registry) with **no permanent keys stored in the cluster**. AWS does the checking.
- Analogy: the ServiceAccount is an employee badge. RBAC is the building's own door system (which rooms inside you may enter). IRSA is a separate arrangement with an outside bank (AWS) that lets the same badge withdraw from specific accounts — checked by the bank, not the building.

**How it works**
- (IRSA) At cluster start, Terraform tells AWS to **trust identities issued by our cluster**.
- (IRSA) We create an AWS permission set (an "IAM role") whose rule says "only the badge for this one exact pod identity may use me."
- (IRSA) We tag that ServiceAccount with the role's name; the cluster then hands every pod using that badge a short-lived, signed proof of identity.
- (IRSA) The pod shows that proof to AWS; AWS checks it's the right badge and hands back temporary AWS keys — no permanent keys ever stored in the cluster.
- (RBAC) Separately, we write a rule listing exactly which in-cluster actions a badge may take, and bind that rule to the ServiceAccount.
- (RBAC) On every request to the Kubernetes control center, it checks the request against those rules and allows or denies it.

**In our project** — IRSA is how our in-cluster pods reach AWS with no stored keys: **ESO** (the tool that syncs secrets into the cluster) borrows the role `i-do-eks-eso-irsa` to read our app secret and to back up/restore the HTTPS certificate in AWS's secrets store; the **i-do backend** borrows `i-do-eks-ido-s3-irsa` to write uploaded files to its AWS storage bucket; **Jenkins** borrows one role to push built images to the AWS image registry (ECR). Each role trusts only one exact pod identity, so a stray pod elsewhere can't use it. RBAC is how **Nexara** (our AI operator, which runs on its own separate server outside the cluster) is allowed to act on the cluster, with a deliberately lopsided grant: it can **read everything** cluster-wide (pods, logs, events, machines, apps — to investigate problems) but can **change things only in the `prod` area**, and only the few actions its approved fixes need (restart or scale an app, delete a stuck pod). It can **never read secrets**.

**Where & when it's implemented**
- IRSA trust setup: `portfolio/infra/modules/cluster/main.tf:143` (`aws_iam_openid_connect_provider.oidc` — registers our cluster as an identity source AWS will trust) — created at cluster bring-up, right after the cluster's control center.
- IRSA roles: `portfolio/infra/modules/irsa/main.tf` — `i-do-eks-eso-irsa`, `i-do-eks-ido-s3-irsa`, and the Jenkins image-push role. Wired in `portfolio/infra/main.tf:64`, each locked to one pod identity (`external-secrets:external-secrets`, `prod:ido-backend`, `jenkins:{jenkins,jenkins-agent}`). Created on every daily `terraform apply`. AWS account `547268988187`.
- IRSA tags (cluster side): `portfolio/gitops/prod/i-do/charts/backend/templates/serviceaccount.yaml` (the `ido-backend` badge, tagged with its AWS role) and `portfolio/gitops/apps/external-secrets.yaml` (the ESO badge) — applied by ArgoCD.
- RBAC: `portfolio/gitops/prod/i-do/templates/nexara_rbac.yaml` — the `nexara` identity, a cluster-wide **read** rule, and a `prod`-only **change** rule. Nexara logs in with a 24-hour pass minted for that identity at each bring-up (the up.sh nexara-kubeconfig step; the file's comment still cites the old `infra/scripts/...` path).

---------------

## Kubernetes Services

**What it is** — A *Service* is a small Kubernetes config file, not a program. Kubernetes makes it work behind the scenes (a traffic-router on each machine, plus the cluster's internal phone book that turns names into addresses — its DNS). It gives a changing group of pods **one fixed name and address**, so other pods can reach them without knowing which pod is where or what its IP is.
- The problem it fixes: pods are disposable — they restart, move between machines, and get a new IP every time, so you can never hard-code a pod's address. A Service is a permanent front-door name (e.g. `ido-postgresql`) that always points at whichever matching pods are alive right now.
- Analogy: a Service is the company's main phone number with a receptionist. You always dial the same number; the receptionist connects you to whoever is in today — you never dial individual desk extensions.

**How it works**
- We declare a Service that says "find every pod labelled `app: ido-backend`" plus a port.
- Kubernetes keeps a live list of the addresses of all pods matching that label, updating it automatically as pods come and go.
- The Service gets one fixed internal address and a name; the cluster's phone book (DNS) turns the name (e.g. `ido-backend`) into that address.
- A traffic-router on every machine sends anything aimed at that address to one of the live pods, spreading the load.
- A client just connects to `name:port` (e.g. `ido-postgresql:5432`); pods can be replaced underneath and the caller never notices.
- A Service marked **type: LoadBalancer** also gets a public entry point on AWS (a network load balancer) that forwards internet traffic into it.

**In our project** — Every internal hop in the i-do app is a Service:
- **`ido-backend`** (internal-only, port 8000) — the API; the website and the front-door router reach it by this name.
- **`ido-frontend`** (internal-only, port 80 → container 8080) — the website; port 80 maps to 8080 because the web server runs as a non-root user on 8080.
- **`ido-postgresql`** (internal-only, port 5432) — gives the database a stable name; the backend connects with `DB_HOST=ido-postgresql`.
- **ingress-nginx controller Service** (type LoadBalancer → one public AWS load balancer) — the **single** public entry point; the Ingress (the path router in front of it) then sends `/api`,`/healthz`,`/readyz`,`/metrics` → `ido-backend:8000` and `/` → `ido-frontend:80`. The load balancer's address changes on every rebuild.
- Services also wire monitoring: Prometheus finds the `ido-backend` Service to collect its metrics, and Nexara reads the in-cluster Prometheus by tunnelling through the Kubernetes control center (so Prometheus needs no public address of its own).

**Where & when it's implemented**
- `portfolio/gitops/prod/i-do/charts/backend/templates/service.yaml` — `ido-backend`, internal-only, port 8000, picks pods labelled `app: ido-backend`.
- `portfolio/gitops/prod/i-do/charts/frontend/templates/service.yaml` — `ido-frontend`, internal-only, 80→8080.
- `portfolio/gitops/prod/i-do/charts/postgresql/templates/service.yaml` — `ido-postgresql`, internal-only, 5432; it's the stable name the database pod uses.
- `portfolio/gitops/prod/i-do/templates/ingress.yaml` — the path router mapping `/api`,`/healthz`,`/readyz`,`/metrics`→`ido-backend:8000` and `/`→`ido-frontend:80`.
- `portfolio/gitops/apps/ingress-nginx.yaml` — sets the ingress Service to type LoadBalancer (the one public AWS load balancer).
- Lifecycle: the app Services come up when ArgoCD installs the i-do app (after the database and the one-time migrate job); the public load balancer is created when its ArgoCD app installs — on every daily rebuild.

---------------

## Kubernetes CNI

**What it is** — CNI (Container Network Interface) is the piece that gives every pod (a running container) its networking — an IP address and the wiring to talk to everything else. Kubernetes itself doesn't do this; it hands the whole job to a CNI plugin. On our cluster that plugin is the **AWS VPC CNI** — software Amazon ships and that runs as one small helper pod on every machine (node) in the cluster.
- What it does for us: it gives each pod a **real address on our private AWS network** (the same kind of IP an ordinary AWS server gets), so pods can be reached directly with no extra translation layer in between. The catch: a machine can only hold so many of these addresses, which caps how many pods fit on it.
- Analogy: Kubernetes is the building manager who decides which tenant (pod) goes in which apartment (machine). The CNI is the utility company that runs the wiring and gives each apartment a real street address so mail can reach it.

**How it works**
- We switch on a setting called **prefix delegation** (handing out network addresses in big blocks instead of one at a time) in the AWS VPC CNI add-on.
- The add-on runs as one helper pod on every machine, owning that machine's networking.
- When Kubernetes places a new pod on a machine, it asks that machine's CNI helper to set the pod up.
- The CNI gives the pod a real network address out of a block (16 addresses at a time) it already grabbed for that machine.
- It connects the pod's networking to the machine so the pod can reach other pods, services, and the internet.
- Because each machine grabs whole blocks of addresses, one machine can run up to ~110 pods instead of the old ~17.

**In our project** — Our pod networking is the AWS VPC CNI add-on with prefix delegation (addresses handed out in blocks) turned on, so each of our 3 machines (`t3a.medium` servers) can run up to ~110 pods instead of the old ~17. We turned this on 2026-06-09 after the logging stack (Elasticsearch + Kibana + Fluent-Bit) pushed a machine past the old address limit — a Fluent-Bit pod got stuck `Pending` with "Too many pods." The important detail: the add-on must be installed **before** the machines are created, because a machine decides its pod limit the moment it boots — if the setting weren't there first, the morning's fresh machines would come up with the old limit of 17. Giving pods real network addresses is also why our Services and the public load balancer work with no extra translation layer. (We still run **no autoscaler** — we always keep 3 machines; separate gap.)

**Where & when it's implemented**
- `portfolio/infra/modules/cluster/main.tf:94` — `aws_eks_addon.vpc_cni`: turns on prefix delegation via `env.ENABLE_PREFIX_DELEGATION = "true"`.
- `portfolio/infra/modules/cluster/main.tf:111` — `aws_eks_node_group.main` (our machines: `i-do-eks-ng`, `t3a.medium`, 3 of them) has `depends_on = [..., aws_eks_addon.vpc_cni]`, which forces the CNI add-on to exist before any machine is created.
- Runtime: the CNI runs as the `aws-node` set (one helper pod per machine) — installed by EKS, not by our gitops.
- When: at cluster bring-up — every daily rebuild — the add-on installs first, then the machines launch already knowing the higher pod limit (~110).

---------------

## Secrets

**What it is** — "Secrets" here means the sensitive values the app needs — the database password, API keys (Claude, Tavily), the GitHub token, the admin login, the app's signing key. This isn't one program; it's a **rule plus a few pieces working together**. The rule: **a secret value never goes into git.** The real values live in **AWS Secrets Manager** (a locked vault that Amazon runs for us). A piece of software we run inside the cluster — **ESO (External Secrets Operator — a helper that copies secrets from the vault into the cluster)** — fetches them and hands them to the app. The app just reads them as normal settings (environment variables) and never knows where they came from.
- Analogy: AWS Secrets Manager is a bank vault. ESO is a trusted courier with its own ID badge who each morning fetches the sealed envelope from the vault and drops it in the app's mailbox. The app reads its mail — and the values are never written on a postcard (git) that anyone could read.

**How it works**
- We put the real values into AWS Secrets Manager once, as a single bundle named `i-do-eks/ido` — written there by Terraform from a local, gitignored file, never from git.
- ESO (the courier — pods running in the cluster) proves its identity to AWS using a borrowed permission set (so there are no passwords/keys stored to do this) and reads that bundle.
- ESO writes the values into a Kubernetes "Secret" (a stored credential kept inside the cluster) called `ido-backend-secrets`.
- The backend pods load that credential as environment variables (settings) when they start.
- ESO re-checks the vault every hour, so if a value changes in the vault the in-cluster copy updates too.

**In our project** — Every sensitive value the i-do app needs (database password, the Claude + Tavily API keys, the GitHub token, the admin login, the app signing key) lives as one bundle named `i-do-eks/ido` in AWS Secrets Manager, written by Terraform from our local `terraform.tfvars` (gitignored). In the cluster, ESO reads it using the borrowed permission set `i-do-eks-eso-irsa` and turns it into the Kubernetes Secret `ido-backend-secrets` in the `prod` area; the backend and the one-time migrate job read that Secret as environment variables. Two small ESO config files do this: a connection profile (`ClusterSecretStore` `aws-secrets-manager`, which points ESO at the vault in `ap-south-1`) and the actual copy order (`ExternalSecret` `ido-backend-secrets`). The same identity-based, never-store-a-key approach is used everywhere: the HTTPS certificate is backed up in a second vault entry `i-do-eks/ido-tls`, Jenkins keeps its own logins on its server (GitHub token, Claude key, Slack token) and pushes images using a borrowed AWS permission set, and Nexara keeps its tool logins encrypted in its own database. The golden rule across all of it: **no secret value is ever committed to git** — there's a full map in `secrets_inventory.md`.

**Where & when it's implemented**
- Vault entry: `portfolio/infra/modules/secrets/main.tf` — `aws_secretsmanager_secret.app` (`i-do-eks/ido`), filled from `terraform.tfvars` at every `terraform apply` (re-created daily).
- ESO connection profile: `portfolio/gitops/external-secrets/cluster-secret-store.yaml` — `ClusterSecretStore aws-secrets-manager` (Secrets Manager, `ap-south-1`); installed early (sync-wave -2, before anything that needs it).
- ESO copy order: `portfolio/gitops/external-secrets/ido-external-secret.yaml` — `ExternalSecret ido-backend-secrets` (ns `prod`), pulls the `i-do-eks/ido` bundle, refreshes hourly; installed at sync-wave -1, before the app.
- ESO's AWS permission: the borrowed permission set `i-do-eks-eso-irsa` (`portfolio/infra/modules/irsa/main.tf`), tied to ESO's identity `external-secrets/external-secrets`.
- Certificate backup: vault entry `i-do-eks/ido-tls` (bootstrap, never deleted) + its ESO restore/save files in `portfolio/gitops/external-secrets-cert/`.
- Full inventory of every secret + where it lives: `secrets_inventory.md` (workspace root).
- When: the vault is filled at `terraform apply`; ESO copies it into the cluster on every ArgoCD bring-up, before the app starts, and re-checks hourly.

---------------

## Why Sealed Secrets Isn't Good Enough

**What it is** — Sealed Secrets is a popular open-source tool (originally from Bitnami) for putting secrets into git **safely**. It's two parts: a small command-line tool (`kubeseal`) you run on your laptop, and a helper pod running in the cluster. The idea: on your laptop you scramble (encrypt) a secret into a locked blob that **only that one cluster can unlock**, then you commit that locked blob to git; the helper pod in the cluster unlocks it back into a normal usable secret. So unlike a plain secret, the thing in git is encrypted — **but the secret value is still in git, just locked.** (We don't use it — we use ESO + AWS Secrets Manager, see the **Secrets** entry above; this explains why.)
- Analogy: Sealed Secrets is mailing a padlocked box through the post (git) — safe in transit, but the box still sits in the postal archive forever, and everything depends on never losing the one key that opens it. ESO instead keeps the valuables in a bank vault and only ships a claim ticket.

**How it works** (how Sealed Secrets itself works)
- On your laptop you run `kubeseal`, which locks the secret using the cluster's public lock (a lock anyone can click shut, but only the cluster's private key can open).
- You commit the resulting locked file (a "SealedSecret") to git.
- ArgoCD applies that file to the cluster like any other config.
- The cluster's helper pod unlocks it with its private key and produces a normal Kubernetes Secret the app can read.
- To change a secret, you re-lock it on your laptop and commit a new locked file.

**In our project** — We deliberately chose **ESO + AWS Secrets Manager** instead. For our setup Sealed Secrets falls short on several counts:
- **The encrypted value still lives in git, forever.** Our golden rule is *no secret value in git at all* — not even an encrypted one. If the unlock key ever leaks (or an old copy is kept), the whole git history becomes openable. ESO keeps zero secret material in git — the repo only holds a *reference* (the name `i-do-eks/ido`).
- **The unlock key lives in the cluster, and we wipe the cluster every night.** Sealed Secrets' helper pod holds the one private key that opens everything. Since we rebuild the cluster daily, that key would be regenerated each morning and every locked file in git would become un-openable — unless we carefully back up and restore the master key on every rebuild. That's a fragile, high-stakes version of the exact backup dance we already do for the HTTPS certificate.
- **No central rotation.** Changing a secret means re-locking it on a laptop and committing a new blob, then redeploying. With Secrets Manager the value lives in one vault, changes in place, and ESO refreshes it hourly — no commit, no redeploy.
- **It only solves the in-cluster case.** Our secrets are also needed by Jenkins (on its own separate server) and by Terraform. Secrets Manager + AWS identity is one consistent model across cluster pods, the Jenkins box, and Terraform; Sealed Secrets only handles secrets inside the cluster.
- **Weaker access control + audit.** Secrets Manager has per-identity access rules and an access log; with Sealed Secrets, anyone who can read the repo holds the locked blob.
- Fair counterpoint: Sealed Secrets is simpler, free, and works on any cloud — a great fit if you *don't* rebuild the cluster nightly and have no out-of-cluster consumers. Our specific mix (nightly rebuild + multiple consumers + central rotation + zero-value-in-git) is what makes ESO the better fit.

**Where & when it's implemented**
- **Not implemented — chosen against.** Searching the repos finds no `sealed-secrets` / `kubeseal` anywhere.
- What we use instead: `portfolio/gitops/external-secrets/` (`ClusterSecretStore aws-secrets-manager` + `ExternalSecret ido-backend-secrets`), the vault in `portfolio/infra/modules/secrets/`, and ESO's borrowed permission set `i-do-eks-eso-irsa` (`portfolio/infra/modules/irsa/main.tf`). See the **Secrets** walkthrough.
- The constraint that drives the decision: the cluster is destroyed and recreated **every day** — the same reason even our HTTPS certificate needs an explicit backup/restore (`portfolio/gitops/external-secrets-cert/`).

---------------

## Audit Trail

**What it is** — "Audit" isn't a single program — it's the **record of who did what, when, and who approved it**, kept so that afterwards you can prove (or investigate) every change. In our platform that record lives in three places, and each falls out of how the system already works rather than being a bolted-on extra:
- **Nexara's action log** — our AI operator records every fix it proposes and every human decision on it (software we run; stored in Nexara's own database).
- **Git history** — because cluster changes are made by editing git (the GitOps approach), the git log *is* the change record — even the robot's own fixes are normal commits.
- **AWS CloudTrail** — Amazon automatically logs every action taken against our AWS account (a service AWS runs for us).
- Analogy: like a shop's combination of a signed approvals book, a CCTV tape, and the till receipts — three independent records that together let you reconstruct exactly what happened.

**How it works** (the main one — Nexara's record, end to end)
- An alert fires; Nexara investigates and **proposes** a specific fix, recording what it wants to do, its reasoning, and a risk level.
- A human **approves or rejects** it; Nexara stamps who approved it and at what time.
- If approved, Nexara runs the fix and records when it ran and the full result (the output, and whether it succeeded).
- All of that is kept as a permanent record on the proposal, and rolled up on the Reports page: what fired, what the agent found, what it proposed, who approved, and the verified outcome.
- In parallel: any change Nexara makes by editing git (e.g. undoing a bad commit) is itself a normal git commit authored as "nexara", so it also shows up in the git history; and any AWS action is recorded by CloudTrail.

**In our project** — The headline is **Nexara's human-in-the-loop record**: the AI never acts on its own, and every proposed action is stored with its approval and result — a complete trail of "the agent suggested X, [person] approved it at [time], it ran and produced Y." Each proposal keeps the command, the reasoning, a status (pending / approved / rejected), who approved it, when it was approved and executed, the output, and a structured action log (the risk level, the kind of action, which tool ran it, the arguments, and the exit code/result). The Reports page ("Incident summary") rolls these up over any time window. Separately, the GitOps approach gives us a second trail for the cluster's actual state: every change is a git commit, and Nexara's own fixes (e.g. a git revert) are committed **authored as "nexara"**, so even automated changes are attributable in the git log. And AWS CloudTrail records every AWS API call — and because AWS access is identity-based (no shared keys), each action traces back to a specific identity.

**Where & when it's implemented**
- Nexara's action record: `nexara/src/backend/app/incident_agent/models.py` — the `Proposal` row (`status` pending/approved/rejected, `approved_by`, `approved_at`, `executed_at`, `execution_output`, `audit_log`); filled through its lifecycle in `nexara/src/backend/app/incident_agent/service.py`; table created by migration `nexara/src/backend/alembic/versions/be884645d3ff_create_agent_tables.py`.
- Where it's shown: `nexara/src/frontend/src/pages/reports.tsx` — "Incident summary … the audit trail, rolled up" (source `/api/agent/sessions`).
- Git as a trail: every gitops change is a commit; Nexara's reverts are authored as "nexara" in `nexara/src/backend/app/services/integrations/gitops_client.py`.
- AWS trail + identity-based access (no static keys): documented in `secrets_inventory.md`.
- When: Nexara's record is written live during every incident (at propose → approve → execute); git commits happen on every cluster change; CloudTrail logs continuously.

---------------

## NAT Gateway and Subnets

**What it is** — Both are parts of our private slice of AWS's network (a "VPC"), set up by Terraform — they're config, not programs we run (AWS does the actual routing).
- **Subnets** are slices of that private network's address range, each one pinned to a single data-centre building (AWS calls these "Availability Zones"). We split them into **public** subnets (allowed to talk to the internet directly) and **private** subnets (hidden — no direct internet).
- A **NAT Gateway** is an AWS managed service (Amazon runs it) that acts as a **one-way outbound door**: machines in the private subnets can reach OUT to the internet through it (to download updates and container images), but nothing on the internet can reach IN to them.
- Analogy: the private subnets are a secure back office with no public entrance; the NAT Gateway is the staff-only side door they use to step out for supplies — deliveries can't come in through it.

**How it works**
- We carve the network's address range into 6 subnets — a public one and a private one in each of 3 data-centre buildings.
- The public subnets get a routing rule pointing at the **Internet Gateway** (the network's two-way door to the internet), so things there can be reached from the internet — this is where our public load balancer sits.
- The cluster's worker machines run in the **private** subnets, with no public addresses, so they can't be reached from the internet at all.
- When a private machine needs to reach out (pull a container image, call an API), its routing rule sends that internet-bound traffic to the **NAT Gateway**, which lives in a public subnet.
- The NAT Gateway forwards the request to the internet under its own fixed public address and relays the reply back — but it refuses any connection that the internet tries to start inward.
- Cost trick: traffic to AWS's own file storage (S3) takes a separate **free** route (an "S3 gateway") instead of the NAT, because the NAT charges per gigabyte and our container images (pulled every rebuild) are stored in S3.

**In our project** — Our network is `10.0.0.0/16` spread across **3 data-centre buildings** (chosen automatically, not hardcoded). Three **private** subnets (`10.0.1.0/24`, `.2.0/24`, `.3.0/24`) hold the EKS worker machines; three **public** subnets (`10.0.101.0/24`, `.102`, `.103`) hold the internet-facing load balancer. The subnets are labelled so Kubernetes knows where to place a public load balancer vs an internal one. We deliberately run **exactly one** NAT Gateway (in the first public subnet) — a known single point of failure: if that building's NAT went down, all private machines would lose their way out. We accept that to save money (a NAT in each of the 3 buildings would triple the cost, ~$33/month each) on a platform that's rebuilt daily anyway. The free S3-gateway route keeps the heavy image-pull traffic off the NAT so each daily rebuild doesn't rack up per-gigabyte charges.

**Where & when it's implemented**
- `portfolio/infra/modules/networking/main.tf` — the whole thing: `aws_vpc.main` (`10.0.0.0/16`); `aws_subnet.private` ×3 (`10.0.1–3.0/24`, labelled for internal load balancers) and `aws_subnet.public` ×3 (`10.0.101–103.0/24`, auto-assign public address, labelled for public load balancers); `aws_internet_gateway.main`; `aws_eip.nat` + `aws_nat_gateway.main` (exactly one, in `public[0]`); the public routing rules → Internet Gateway and the private routing rules → NAT Gateway; `aws_vpc_endpoint.s3` (the free S3 route, attached to the private routing rules).
- When: created at cluster bring-up by `terraform apply`, before the EKS cluster (its worker machines launch into the private subnets). Torn down and rebuilt every day; the 3 buildings are picked dynamically from whatever's available in the region.

---------------

## Public vs Private Subnet — the difference

**What it is** — This is the **actual technical difference** between a public and a private subnet. The key thing: a subnet is **not** inherently one or the other — an AWS subnet is just a slice of network addresses, and what makes it "public" or "private" is purely **which routing rules it's wired to** and whether new machines in it get a public address. There's no "public" switch on the subnet itself.
- Plainly: same kind of box — the only difference is the door it's wired to. A public subnet is wired so internet traffic can flow both ways; a private subnet is wired so traffic can only go out (through the NAT), and nothing comes in. (See also the **NAT Gateway and Subnets** entry.)

**How it works** (what actually decides it)
- Every subnet is attached to a **route table** — a short list of "to reach address range X, send the traffic to Y."
- A subnet is **public** when its route table has the rule "anything bound for the internet (`0.0.0.0/0`) → the **Internet Gateway**" (the two-way internet door).
- A subnet is **private** when that same internet rule points to the **NAT Gateway** instead (outbound only) — so there's no path in from the internet.
- A public subnet also turns on **auto-assign-a-public-address**, so machines launched there get a public address; private subnets leave it off, so their machines have internal addresses only.
- So to tell them apart you don't inspect the subnet — you look at **where its route table sends `0.0.0.0/0`** (Internet Gateway = public, NAT Gateway = private).

**In our project** — We have three of each, one pair per data-centre building, and the difference comes down to exactly two settings in Terraform:
1. **Which route table it's attached to.** Public subnets are tied to the public route table, whose `0.0.0.0/0` route points at the **Internet Gateway**. Private subnets are tied to the private route table, whose `0.0.0.0/0` points at the **NAT Gateway**. That one association is what makes them public vs private.
2. **Public-address-on-launch.** Public subnets set `map_public_ip_on_launch = true`; private ones don't.
On top of that, tags label them for Kubernetes: public subnets carry `kubernetes.io/role/elb` (put public load balancers here) and private carry `kubernetes.io/role/internal-elb`. Our worker machines and the database live in the **private** subnets (internal addresses only, unreachable from the internet); only the internet-facing load balancer lives in the **public** subnets.

**Where & when it's implemented**
- `portfolio/infra/modules/networking/main.tf`:
  - `aws_subnet.public` — `map_public_ip_on_launch = true`, tag `kubernetes.io/role/elb = 1`.
  - `aws_subnet.private` — no public address, tag `kubernetes.io/role/internal-elb = 1`.
  - `aws_route_table.public` — route `0.0.0.0/0 → aws_internet_gateway.main`; `aws_route_table_association.public` ties it to the 3 public subnets.
  - `aws_route_table.private` — route `0.0.0.0/0 → aws_nat_gateway.main`; `aws_route_table_association.private` ties it to the 3 private subnets.
- The **association** is the deciding factor — a subnet with no route-table association silently falls back to the VPC's default route table, so getting this wiring right is what actually makes the public/private split real.
- When: created at `terraform apply`, rebuilt daily.

---------------

## ArgoCD Lifecycle

**What it is** — ArgoCD is software we run inside the cluster (a set of controller pods in the `argocd` area). Its one job: keep the cluster matching what's written in our gitops git repo. It's the delivery half of the system — git is the single source of truth for what *should* be running, and ArgoCD continuously makes reality match it. The "lifecycle" is the loop it runs forever: read git → compare to the live cluster → apply any difference → repeat.
- Analogy: ArgoCD is a tireless caretaker holding a master blueprint (git). It constantly walks the building (the cluster) checking everything matches the blueprint; if a wall's been moved or a room's gone missing, it puts it back — and it never improvises, it only ever builds what's on the blueprint.

**How it works**
- Terraform installs ArgoCD and **one** starter Application called the "root app" (ArgoCD can't start itself — until something points it at the repo, nothing is watching).
- The root app points at the gitops repo's `apps/` folder, which holds one small **Application** file per component (cert-manager, secrets, ingress, monitoring, logging, the i-do app, …).
- ArgoCD reads each Application file and applies that component's config from git into the cluster, in a deliberate order (it calls the ordering "sync waves").
- From then on ArgoCD **continuously compares** what git says (the desired state) against what's actually live in the cluster — every few minutes, and whenever a new commit lands.
- If they differ, ArgoCD **syncs**: it applies the change so the cluster matches git again.
- Two automatic behaviours: **self-heal** (if someone changes the cluster by hand, ArgoCD reverts it back to git) and **prune** (if something is deleted from git, ArgoCD deletes it from the cluster). A failed sync is retried with growing back-off.

**In our project** — ArgoCD is how *everything* above the bare cluster gets deployed — we never `kubectl apply` by hand. Terraform owns both the install and the **root app** (it has to: nothing watches the repo until that first Application exists — this is the "app-of-apps" pattern). The root app fans out to the child Applications in `apps/`: cert-manager, external-secrets (ESO), ingress-nginx, the monitoring stack, the EFK logging trio, storage, and the i-do app itself. Every child Application runs with `prune: true` + `selfHeal: true`, so the cluster can never quietly drift from git — a hand-edit is reverted, a deleted file is removed. To ship a new app version, Jenkins commits a new image tag to the gitops repo and ArgoCD rolls it out — no manual deploy. A direct consequence of self-heal: you **can't** fix a problem with a live `kubectl` change (ArgoCD just reverts it) — the correct fix is a git commit. That's exactly why Nexara remediates by committing a **git revert**, not by patching the cluster live.

**Where & when it's implemented**
- ArgoCD install + root app: `portfolio/infra/modules/argocd/main.tf` — a Helm install of ArgoCD plus the root/app-of-apps (via the `argocd-apps` Helm chart); the gitops repo URL + branch it tracks are Terraform variables. Created by Terraform at cluster bring-up, before any app exists.
- Child Applications: `portfolio/gitops/apps/*.yaml` — one `kind: Application` per component (`i-do.yaml`, `cert-manager.yaml`, `external-secrets.yaml`, `ingress-nginx.yaml`, `kube-prometheus-stack.yaml`, `elasticsearch.yaml`/`fluent-bit.yaml`/`kibana.yaml`, `storage.yaml`, `cert-backup.yaml`, the `-config` apps).
- Sync policy (e.g. `apps/i-do.yaml`): `automated: { prune: true, selfHeal: true }`, `syncOptions: CreateNamespace=true`, `retry: limit 5` (15s back-off, doubling, up to 5m).
- Ordering: sync-wave annotations across the manifests (e.g. the ESO store at wave -2, the app secret at wave -1).
- When: bootstrapped on every daily cluster rebuild (Terraform → ArgoCD → it syncs everything in), then reconciling continuously, and on every new gitops commit (e.g. an image-tag bump from Jenkins).

---------------

## Security Groups (AWS)

**What it is** — A security group is an AWS config object — a **per-machine firewall** that AWS enforces on the traffic going in and out of one specific thing (an EC2 server, a load balancer, etc.). It's not a program; AWS applies the rules for you. Two key traits: it's **allow-only** (you list what's permitted; everything not listed is blocked), and it's **stateful** (if you allow a request in, the reply is automatically allowed back out — you don't write a matching outbound rule).
- Difference from the subnet/route-table stuff: route tables decide *where* traffic is allowed to go; a security group decides *who* is allowed to talk to a specific machine, and on which port.
- Analogy: a security group is the guest list on one room's door. The bouncer (AWS) only lets in names on the list and turns everyone else away; each machine can have its own list.

**How it works**
- You attach a security group to a machine; by default it blocks all incoming traffic.
- You add **inbound allow-rules**, e.g. "allow TCP port 8001 from this one IP address."
- You add outbound rules too (often just "allow everything out").
- AWS checks every packet against the rules — it's allowed if a rule matches, dropped otherwise.
- Because it's stateful, the reply to an allowed incoming request is automatically allowed back out.
- To change who can reach a machine, you add or remove rules — no restart needed.

**In our project** — The **EKS cluster and its worker machines** use **EKS-managed security groups** — AWS auto-creates them when the cluster is built, so we don't hand-write any. (Known gap: the cluster's control API is currently reachable from *any* IP — `endpoint_public_access = true` with no IP allow-list yet; the code notes it should be tightened once the operator's IP is fixed.) The one security group **we actively manage** is the **Nexara box's** (`sg-0b7f9e38af950966e`, in the separate personal AWS account). Nexara's backend listens on port 8001, and we keep its door deliberately narrow — only two source addresses are allowed in on 8001:
- The **cluster's outbound address** (its NAT), so the i-do cluster's alert system can POST a webhook to Nexara when something breaks. That address changes on every cluster rebuild, so a bring-up script revokes yesterday's rule and adds today's.
- **Uri's home IP**, so he can reach the Nexara UI. Refreshed whenever his IP changes.
So instead of exposing Nexara to the whole internet, only those two known sources can reach it, and the daily refresh keeps the cluster's rule pointing at the right (changing) address.

**Where & when it's implemented**
- EKS endpoint access: `portfolio/infra/modules/cluster/main.tf` `vpc_config` — `endpoint_private_access = true`, `endpoint_public_access = true` (comment: tighten later via `public_access_cidrs`). The cluster/node security groups are EKS-auto-created — there are **no** `aws_security_group` resources in our Terraform.
- Nexara box security group: `sg-0b7f9e38af950966e` (personal account, `us-east-1`). Its rules are managed by scripts, not Terraform:
  - `nexara/ops/reconnect.sh` — each bring-up: revokes the stale "nat" rule on port 8001 and authorizes today's cluster outbound IP (`$nat_ip/32`), then verifies it (warns if the webhook rule doesn't match today's NAT).
  - `nexara/ops/refresh-my-ip.sh` — updates the home-IP rule to the current IP.
- When: the cluster-webhook rule is refreshed on **every daily bring-up** (the cluster's outbound IP changes each rebuild); the home-IP rule whenever Uri's IP changes. The security group itself persists — the Nexara box isn't destroyed nightly.

---------------

## Storage Class

**What it is** — A StorageClass is a Kubernetes config object — a **recipe for making disks on demand**. It's not a program; it just names *how* a disk should be created when something asks for one: which driver to use and what type of disk. When a pod requests storage, Kubernetes reads the StorageClass to know how to actually produce the disk. A cluster can have several classes (fast SSD, cheap bulk, etc.); ours has just one, marked the default.
- Analogy: a StorageClass is a menu item at a print shop — "A3, glossy, double-sided." Nobody keeps a stack of those pre-made; when you order one, the shop knows the recipe and makes it on the spot. The StorageClass is the recipe, not the paper.

**How it works**
- We define a StorageClass that names the driver which makes disks (the EBS CSI driver — AWS's disk-maker, running as helper pods in the cluster) and the disk type (`gp3`).
- A pod asks for storage by referencing this class by name (`gp3`) — or, since ours is the default, by not naming any class at all.
- The class is set to **wait until a pod actually needs the disk** before making it, so the disk is created in the same data-centre building as the pod (otherwise it couldn't attach).
- When that moment comes, Kubernetes tells the named driver to create a real AWS disk of that type and the requested size.
- The class also fixes two policies up front: the disk **can be grown later** if needed, and it is **deleted when the request that owns it is deleted**.

**In our project** — We run exactly one StorageClass, **`gp3`**, marked the cluster's default. It makes real **AWS gp3 disks** (EBS) through the EBS CSI driver. The one consumer is the in-cluster **Postgres database**, whose storage request uses `gp3`, so it gets a real disk that survives the pod restarting. The "wait until a pod needs it" setting puts the disk in the same building as the Postgres pod so it can attach. `reclaimPolicy: Delete` fits our daily-rebuild model — when the cluster is torn down each night the disk goes with it, and Postgres is rebuilt empty each morning (seed data is reloaded by the migrate Job, not kept on disk). We chose **gp3** over the older gp2 because gp3 is cheaper and faster by default. The class is gitops-managed and comes up early, so storage is ready before the database needs it. (For comparison, the monitoring and logging stacks deliberately use throwaway in-memory storage and don't touch this class at all.)

**Where & when it's implemented**
- The class: `portfolio/gitops/storage/gp3-storageclass.yaml` — `StorageClass gp3`, marked default (`storageclass.kubernetes.io/is-default-class: "true"`), provisioner `ebs.csi.aws.com`, `type: gp3`, "wait until a pod needs it" (`volumeBindingMode: WaitForFirstConsumer`), `allowVolumeExpansion: true`, `reclaimPolicy: Delete`. Applied by ArgoCD (the `storage` app).
- The driver it names: `portfolio/infra/main.tf` — `aws_eks_addon.ebs_csi` (`aws-ebs-csi-driver`), allowed to create AWS disks via the borrowed permission set `module.irsa.ebs_csi_role_arn`; installed at cluster bring-up.
- Who uses it: `portfolio/gitops/prod/i-do/charts/postgresql/templates/statefulset.yaml` — the Postgres storage request names this class.
- When: created at bring-up (ArgoCD `storage` app), before the database; a real disk is only made the moment a pod that uses the class is scheduled.

