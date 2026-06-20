# Kubernetes — Rule of Thumb

Memory-friendly cheat-sheet. Full answers in `exam_answers/kubernetes.md`.

---------------

## What is Kubernetes / why orchestration?
A platform that schedules, scales, heals, and connects containers across many machines. You declare a desired state ("3 replicas"); controllers constantly make reality match, restarting anything that dies.

**How:** write a Deployment manifest with `replicas: N` and `kubectl apply` it.

**Example:** a Deployment with 3 replicas — if a pod or node dies, Kubernetes starts a replacement.

**Rule of thumb:** You say what you want; Kubernetes keeps making it true.

## Cluster architecture
**Control plane (brain):** API server (front door), etcd (stores all state), scheduler (picks nodes), controller-manager (reconciles desired vs actual). **Worker nodes (muscle):** kubelet (runs/watches pods), kube-proxy (Service networking), container runtime.

**How:** run control-plane components, plus a kubelet/kube-proxy/runtime on every worker node.

**Example:** `kubectl apply` → API server → etcd → scheduler picks a node → that node's kubelet starts the pod.

**Rule of thumb:** Control plane decides, worker nodes run. API server is the only front door; etcd is the memory.

## Namespaces
A virtual partition inside the cluster to group resources and scope access/quotas/names. `db` can exist in both `dev` and `prod`. It's an org/access boundary, not a network one.

**How:** `kubectl create namespace`, set `metadata.namespace` on resources, attach RBAC + a ResourceQuota.

**Example:** dev, staging, prod as three namespaces on one cluster, each with its own RBAC + quota.

**Rule of thumb:** Namespaces = folders for access + quotas, not a network wall.

## The main resource types
Deployment = N identical stateless pods with rolling updates. DaemonSet = one pod per node. StatefulSet = stateful pods with stable names + storage. Service = a stable address for pods. Ingress = HTTP routing rules.

**How:** pick the right `kind` in YAML — Deployment / DaemonSet / StatefulSet / Service / Ingress.

**Example:** web app as a Deployment, log agent as a DaemonSet, Postgres as a StatefulSet, one Ingress for `/api` and `/`.

**Rule of thumb:** Deployment = stateless many, DaemonSet = one per node, StatefulSet = stable identity, Service = address, Ingress = HTTP routing.

## Jobs vs CronJobs
A Job runs a pod until the task completes (retries up to a limit, then stops) — unlike a Deployment that runs forever. A CronJob is a Job on a schedule.

**How:** `kind: Job` for a one-off; `kind: CronJob` with a `schedule:` for recurring.

**Example:** a DB-migration Job at deploy; a nightly database-backup CronJob at 02:00.

**Rule of thumb:** Job = run once till done. CronJob = Job on a timer.

## What is a CNI?
The plugin that gives each pod an IP and makes pod-to-pod networking work across nodes. Kubernetes doesn't do pod networking itself — the CNI does.

**How:** install a CNI plugin (a DaemonSet) at cluster setup; the kubelet calls it whenever a pod starts.

**Example:** AWS VPC CNI giving pods real VPC IPs — what your EKS uses.

**Rule of thumb:** CNI = the thing that gives pods IPs and connects them.

## What is an ingress controller?
The running software (e.g. an nginx pod) that reads Ingress rules and routes each host/path to the right Service, behind one shared load balancer — instead of one LB per service.

**How:** install the controller (Helm) behind one LB, then write `Ingress` resources with host/path rules.

**Example:** an nginx ingress controller behind one NLB routing `/api` → backend, `/` → frontend.

**Rule of thumb:** Ingress = the rules; the controller = the worker that enforces them. One LB for many services.

## What is a headless service?
A Service with `clusterIP: None` — no single virtual IP, no load-balancing. DNS hands back each pod's own IP so you can reach a *specific* pod. StatefulSets use it for stable per-pod names like `db-0`.

**How:** set `clusterIP: None` on the Service (a StatefulSet references it as its `serviceName`).

**Example:** a Postgres StatefulSet reaching `db-0.postgres`, `db-1.postgres` for replication.

**Rule of thumb:** Normal Service = any pod. Headless = that exact pod (db-0, db-1).

## Sidecar and init containers
A sidecar = a helper container in the *same pod* as your app (shares localhost + volumes), adding behaviour without changing app code (logging, proxy). An init container runs to completion *before* the app starts.

**How:** add extra containers to the pod's `spec.containers` (sidecar) or `spec.initContainers` (init).

**Example:** a Fluent Bit sidecar tailing the app's logs; an init container waiting for the DB before the app boots.

**Rule of thumb:** Sidecar = helper running alongside; init container = setup that runs first, then exits.

## Labels vs annotations
Labels = for finding/selecting (a Service finds pods via `app=backend`); short, searchable. Annotations = free-form info/config for tools or humans; not selectable.

**How:** put `labels:` (for selectors) and `annotations:` (for tool config) under a resource's `metadata:`.

**Example:** label `app: backend` lets a Service target it; annotation `nginx.ingress.kubernetes.io/ssl-redirect` configures nginx.

**Rule of thumb:** Need to find/group by it → label. Just attaching info → annotation.

## What is Helm?
The package manager for Kubernetes. A **chart** bundles templated YAML + a `values.yaml` into a versioned, reusable package; `helm install` renders and applies it, and you can upgrade/rollback releases.

**How:** `helm install <release> <chart>` with a `values.yaml`; `helm create` to scaffold your own chart.

**Example:** 3 common charts — ingress-nginx, kube-prometheus-stack, bitnami/postgresql.

**Rule of thumb:** Helm = apt/brew for Kubernetes. Chart = the package, values = your settings.

## Can you define a custom resource?
Yes. A **CRD** (CustomResourceDefinition) teaches the API a new `kind`; a **CR** is an instance of it. Usually an Operator watches the CR and does the real work.

**How:** `kubectl apply` a CRD to define the type, then create instances (CRs) like any native resource.

**Example:** ArgoCD's `Application`, cert-manager's `Certificate`, the Prometheus Operator's `ServiceMonitor`.

**Rule of thumb:** CRD = teach a new type. CR = an object of that type.

## How does RBAC work?
Grants permissions instead of full access. A **Role** (one namespace) or **ClusterRole** (cluster-wide) lists allowed verbs on resources; a **RoleBinding**/**ClusterRoleBinding** attaches it to a subject (user/ServiceAccount). Default-deny.

**How:** write a Role/ClusterRole + a RoleBinding/ClusterRoleBinding YAML and `kubectl apply`.

**Example:** a Role allowing `get/list pods` in `dev`, bound to the `nexara` ServiceAccount.

**Rule of thumb:** Role = the permissions, Binding = who gets them, default = denied.

## What are Secrets good for?
Store sensitive data and hand it to pods as env vars/files. Catch: a Secret is only **base64-encoded, not encrypted** — so use RBAC, etcd encryption-at-rest, never commit to git, and add ESO/Sealed Secrets.

**How:** create a `Secret` (or let ESO sync one), mount it as env vars/files, and lock it with RBAC + etcd encryption.

**Example:** ESO reading the DB password from AWS Secrets Manager into the `ido-backend-secrets` Secret.

**Rule of thumb:** A Secret is base64, not encryption. Lock it with RBAC + ESO; never in git.

## Taints and tolerations
A **taint** on a node repels pods; a **toleration** on a pod lets it stay on a tainted node. "Keep out unless invited."

**How:** `kubectl taint nodes ...` to mark a node; add a matching `tolerations:` block to the pod spec.

**Example:** control-plane nodes tainted `NoSchedule`; GPU nodes tainted so only ML pods land there.

**Rule of thumb:** Taint = node says keep out. Toleration = the pod's invite.

## Affinity and anti-affinity
Scheduling rules that *attract* or *repel*. Node affinity → run on certain nodes (SSD/GPU). Pod anti-affinity → keep replicas off the same node. Each rule is `required` (hard) or `preferred` (soft).

**How:** set rules under the pod's `spec.affinity` (`nodeAffinity` / `podAntiAffinity`), each `required` or `preferred`.

**Example:** pod anti-affinity spreading 3 web replicas across 3 different nodes for HA.

**Rule of thumb:** Affinity pulls together, anti-affinity pushes apart. (Spread replicas for HA.)

## Why use requests and limits?
A **request** = the amount the scheduler guarantees/reserves. A **limit** = the hard ceiling (over memory = OOM-killed; over CPU = throttled). Without them, one greedy pod can starve neighbours or take down a node.

**How:** set `resources.requests` and `resources.limits` per container in the pod spec.

**Example:** a backend with `requests: 100m/128Mi`, `limits: 500m/512Mi` — OOM-killed if it leaks past 512Mi.

**Rule of thumb:** Request = what you're guaranteed, limit = the cap. No limits = one pod can sink the node.

## Why are control-plane nodes tainted?
A default `NoSchedule` taint keeps app pods off them, protecting the API server/etcd/scheduler from a misbehaving app. Remove it only on tiny/dev clusters; in prod it risks the whole cluster.

**How:** it's applied by default (`node-role.kubernetes.io/control-plane:NoSchedule`); remove with `kubectl taint ... -`.

**Example:** a single-node minikube removes the taint so the app runs on its one node; prod keeps it.

**Rule of thumb:** Keep apps off the brain. Untaint only on dev single-node clusters.

## Pod lifecycle: apply → ready (and who recreates it)
API server writes to etcd → scheduler picks a node → kubelet pulls the image + starts the container → readiness probe passes → Ready. Recovery: the **kubelet** restarts a crashed *container*; the owning **controller** (a Deployment's ReplicaSet) makes a new *pod* if the pod or node is lost.

**How:** it's automatic — the chain API server → scheduler → kubelet → readiness probe → Ready.

**Example:** kill a node → the ReplicaSet spins up a replacement pod elsewhere.

**Rule of thumb:** Crashed container → kubelet restarts it. Lost pod/node → ReplicaSet makes a new one.

## How (and why) do you evict a node?
`kubectl cordon` (no new pods) → `kubectl drain` (evict pods; controllers reschedule them, PodDisruptionBudgets protect availability) → `uncordon` after. Done for OS patches, instance replacement, upgrades.

**How:** `kubectl cordon` → `kubectl drain` → do the maintenance → `kubectl uncordon`.

**Example:** draining a node before an OS patch so it reboots with zero app downtime.

**Rule of thumb:** Cordon, drain, uncordon — move pods off safely before maintenance.

## Troubleshoot a pod that won't start
`kubectl get pod` (status) → `describe` (read the **Events**) → `logs --previous` (the app error). Map the symptom: Pending = no resources, ImagePullBackOff = bad image/auth, CrashLoopBackOff = app crashing, CreateContainerConfigError = missing ConfigMap/Secret.

**How:** `kubectl get pod` → `kubectl describe pod` (read Events) → `kubectl logs <pod> --previous`.

**Example:** a `CrashLoopBackOff` pod → `logs --previous` shows it can't reach the DB → fix the host/secret.

**Rule of thumb:** get → describe → logs. The status name tells you where to look.

## Persistent storage (PV / PVC / StorageClass)
**PV** = a real piece of storage. **PVC** = a pod's request for storage. **StorageClass** = a named type + the driver that auto-creates the disk. The PVC asks, the CSI driver provisions a real disk + PV and binds it; data survives pod restarts.

**How:** define a StorageClass, write a PVC asking for size + class; the CSI driver provisions the PV and binds it.

**Example:** a Postgres PVC for `10Gi` of the `gp3` class → EBS CSI provisions a 10 GiB volume and binds it.

**Rule of thumb:** PVC asks, StorageClass provisions, PV is the disk. Data outlives the pod.

## EKS persistent storage — where from?
Real AWS storage via CSI drivers. **EBS** = block, one AZ, one node at a time (RWO) — great for a database. **EFS** = networked file, multi-AZ, many pods at once (RWX) — great for shared files.

**How:** install the EBS/EFS CSI driver and pick it via a StorageClass per backend.

**Example:** a `gp3` StorageClass on EBS CSI for Postgres; an EFS StorageClass for shared uploads.

**Rule of thumb:** EBS = one fast disk for one pod (DB). EFS = shared file storage for many pods.

## K8s on cloud vs on-prem vs bare metal
| | You manage |
|---|---|
| **Cloud (EKS/GKE)** | only worker nodes; the provider runs the control plane |
| **On-prem** | everything — control plane, CNI, storage, upgrades |
| **Bare metal** | all that, plus the physical hardware (max performance, no VM layer) |

**How:** choose by how much of the cluster you want to operate yourself.

**Example:** a startup picks EKS; a bank runs on-prem on VMware; an HPC shop runs bare metal.

**Rule of thumb:** Cloud = they run the brain; on-prem = you run it all; bare metal = no VM layer either.

## Downsides of Kubernetes
Steep learning curve and heavy ops — you must run, secure, upgrade, and monitor it. Overkill for small/simple apps; a VM, ECS, or a PaaS is cheaper and faster.

**How:** weigh the ops cost before adopting; put simple apps on a VM/ECS/PaaS instead.

**Example:** a low-traffic internal tool belongs on a cheap VM, not a multi-node EKS cluster.

**Rule of thumb:** Powerful but heavy. Don't put a tiny app on K8s — use a VM/PaaS.

## Kubernetes vs Docker Compose
Compose = a multi-container app on **one host** (mostly local dev), no scaling/self-healing. Kubernetes = orchestrates across **many nodes** with scaling, self-healing, rollouts — far more complex.

**How:** `docker compose up` on one host vs `kubectl apply` across a cluster of nodes.

**Example:** Compose for local dev or a tiny single-server app; Kubernetes when you need scale + HA across nodes.

**Rule of thumb:** Compose = one machine, dev. Kubernetes = many machines, production.

## EKS vs GKE?
| | |
|---|---|
| **EKS** | best when you're already on AWS (IAM, VPC, ALB, IRSA "just work") |
| **GKE** | most polished/automated (Autopilot), strong data/ML |

**How:** pick the managed Kubernetes of the cloud you already use.

**Example:** an AWS shop picks EKS so IRSA + ALB "just work"; a team wanting Autopilot picks GKE.

**Rule of thumb:** Pick the one matching the cloud you're already in. AWS → EKS, Google → GKE.

## Vault vs Sealed Secrets vs ESO?
| | How it works |
|---|---|
| **Sealed Secrets** | encrypt-and-commit; only the in-cluster controller can decrypt |
| **ESO** | git holds only a pointer; ESO syncs the real value from AWS Secrets Manager/Vault at runtime |
| **Vault** | the central secrets store itself — dynamic, short-lived, audited |

**How:** install the controller/operator and reference secrets via its CRD (SealedSecret/ExternalSecret), or fetch from Vault.

**Example:** ESO + AWS Secrets Manager — your setup.

**Rule of thumb:** Small GitOps → Sealed Secrets. Already on AWS → ESO + Secrets Manager. Big enterprise → Vault.
