# Exam Coach — Kubernetes

Ideal answers for the Kubernetes topic, built by `/exam-coach`. Source bank: `Interview Question Bank 2026.pdf`.

---------------

## Kubernetes — What is Kubernetes and why do we need container orchestration?

**What it is:** Kubernetes is an open-source platform that automatically schedules, scales, heals, and connects containers across a fleet of machines.
**How it works:** You declare a desired state (e.g. "3 replicas of this image") and its controllers continuously reconcile reality to match, while the scheduler places pods on suitable nodes. Self-healing restarts or reschedules any pod/node that dies, and it adds service discovery, load-balancing, and rolling updates on top.
**Example:** A Deployment with 3 replicas — if a pod crashes or a node fails, Kubernetes starts a replacement on a healthy node so you always have 3.

---------------

## Kubernetes — Describe the Kubernetes cluster architecture and draw it out. (Control-plane components and their roles, worker-node components, what runs where, and trace a `kubectl` request through it.)

**What it is:** A cluster has a control plane (the brain that decides) and worker nodes (the muscle that runs your pods).
**How it works:** The control plane is the API server (front door for all requests), etcd (key-value store of all cluster state), the scheduler (picks each pod's node), and the controller-manager (reconciles desired vs actual, e.g. recreating dead pods). Each worker node runs a kubelet (starts/monitors pods, reports back), kube-proxy (Service networking), and a container runtime like containerd.
**Example:** `kubectl apply` → API server authn/authz + write to etcd → scheduler assigns a node → that node's kubelet pulls the image and starts the pod → status flows back to the API server.

---------------

## Kubernetes — What are namespaces and what are they used for?

**What it is:** A namespace is a virtual partition inside a cluster that groups related resources and lets you scope access, quotas, and names to that group.
**How it works:** Resources live in a namespace and names only need to be unique within it (so `db` in `dev` and `db` in `prod` can coexist), and you attach RBAC roles and ResourceQuotas per namespace to control who can act and how much they consume. It's an organizational/access boundary, not a network one — cross-namespace traffic is still allowed unless NetworkPolicies restrict it.
**Example:** running dev, staging, and prod of the same app as three namespaces on one cluster, each with its own RBAC and quota.

---------------

## Kubernetes — List the different types of resources in Kubernetes. (Cover Deployments, DaemonSets, StatefulSets, Ingress, and Services — what each is for, with examples.)

**What it is:** Kubernetes resources are the object types you declare to run and expose workloads — the key ones are Deployment, DaemonSet, StatefulSet, Service, and Ingress.
**How it works:** A Deployment runs N identical stateless pods (via a ReplicaSet) with rolling updates, a DaemonSet runs exactly one pod per node, and a StatefulSet runs stateful pods with stable names and stable storage in order. A Service gives a stable network identity to a group of pods (ClusterIP = internal, NodePort = a port on every node, LoadBalancer = a cloud LB), and an Ingress is HTTP routing rules an ingress controller enforces to send hosts/paths to the right Service.
**Example:** a web app as a Deployment, a log agent as a DaemonSet, Postgres as a StatefulSet, each fronted by a Service, with one Ingress routing `/api` and `/`.

---------------

## Kubernetes — What are Jobs in Kubernetes? (Cover the difference between CronJobs and Jobs and when to use each, with common use cases.)

**What it is:** A Job runs one or more pods until a task completes successfully, and a CronJob creates Jobs on a recurring schedule.
**How it works:** A Job starts a pod and, if it fails, retries up to `backoffLimit` until it succeeds, then stops — unlike a Deployment, which keeps pods running forever. A CronJob wraps a Job with a cron schedule (e.g. `0 2 * * *`) so it fires automatically at set times.
**Example:** a one-off DB-migration Job at deploy; a nightly database-backup CronJob at 02:00.

---------------

## Kubernetes — What is a CNI? (Cover why a CNI is necessary in Kubernetes, and examples of different CNI implementations.)

**What it is:** A CNI (Container Network Interface) is the plugin that gives every pod its own IP and makes pod-to-pod networking work across the cluster.
**How it works:** Kubernetes doesn't implement pod networking itself — when the kubelet starts a pod it calls the CNI plugin, which assigns the pod an IP and wires up routes so any pod can reach any other pod across nodes (the flat-network model). Different CNIs do this differently (overlay, BGP, or cloud VPC routing), and some also enforce NetworkPolicies.
**Example:** AWS VPC CNI (gives pods real VPC IPs — what our EKS uses), Calico (adds NetworkPolicy), Cilium (eBPF-based), Flannel (simple overlay).

---------------

## Kubernetes — What is an ingress controller? (Be able to diagram a basic deployment with ingress, and explain the advantages of using an ingress controller.)

**What it is:** An ingress controller is the running software (a pod, e.g. nginx) that watches Ingress resources and implements their HTTP routing rules, sending each hostname/path to the right Service.
**How it works:** You expose the controller once through a single cloud load balancer, and it terminates TLS and routes by host/path to backend Services (so `/api` → one service, `/` → another). That's the advantage — one shared L7 entry point instead of a separate LoadBalancer/NLB per service, saving money and centralizing TLS and routing.
**Example:** an nginx ingress controller behind one NLB routing `/api` → backend and `/` → frontend, terminating the `ido.ddns.net` cert.

---------------

## Kubernetes — What is a headless service and what is it used for?

**What it is:** A headless Service is a Service with no cluster IP (`clusterIP: None`) — instead of load-balancing through one virtual IP, DNS returns the individual pod IPs directly.
**How it works:** A normal Service gives one stable ClusterIP that round-robins to its pods and hides them; a headless Service sets `clusterIP: None`, so a DNS lookup returns an A record per backing pod, letting the client address a specific pod. It's the mechanism StatefulSets use to give each pod a stable, individually-addressable DNS name.
**Example:** a Postgres or Kafka StatefulSet where each replica needs a fixed address like `db-0.postgres`, `db-1.postgres` for replication — served by a headless Service.

---------------

## Kubernetes — What is a sidecar and what is it used for? (Also know what init containers are and their purpose.)

**What it is:** A sidecar is a helper container that runs in the **same pod** (the smallest deployable unit — one or more containers that share a network and storage) as your main app container, not a separate pod.
**How it works:** Because they share the pod, the sidecar talks to the app over `localhost` and can share its volumes, so it adds behaviour without changing the app's code (logging, metrics, proxying). An init container is different — it's a container in the same pod that runs to completion *before* the app container starts (e.g. to prepare config or wait for a dependency).
**Example:** a Fluent Bit (log-shipping agent) sidecar tailing the app's logs, or an Envoy (service-mesh proxy — handles the app's network traffic) sidecar; an init container that waits for the database to be reachable before the app boots.

---------------

## Kubernetes — What are labels and annotations, and how do they differ? (Cover what each is used for, the practical rule for choosing between them, and their format-constraint differences.)

**What it is:** Both are key-value metadata you attach to Kubernetes objects, but **labels** are for *identifying and selecting* objects, while **annotations** are for attaching arbitrary *non-identifying* info.
**How it works:** Labels are indexed and used by selectors (the query that picks objects by their labels) — a Service or Deployment finds its pods via a selector like `app=backend`, so labels must be short and follow strict format rules. Annotations aren't selectable and hold larger, free-form data (tool config, build info, change-cause) read by humans or controllers, with much looser size/format limits.
**Example:** the label `app: backend` lets a Service target the backend pods; the annotation `nginx.ingress.kubernetes.io/ssl-redirect: "true"` configures the ingress controller's behaviour. (Rule of thumb: if something needs to *select/group* objects → label; if it's just info for tools/humans → annotation.)

---------------

## Kubernetes — What is Helm? (Cover the benefits of using Helm, familiarity with at least 3 common Helm charts, and how to create custom charts.)

**What it is:** Helm is the package manager for Kubernetes — it bundles a set of Kubernetes manifests (the YAML objects you apply) into a versioned, reusable, parameterized package called a **chart**.
**How it works:** A chart is a folder of templated YAML plus a `values.yaml` (its default settings), and `helm install` renders those templates with your values and applies the result to the cluster. Because each install is a versioned **release**, you can `helm upgrade`/`helm rollback` between versions and override values per environment without copying YAML.
**Example:** 3 common charts — ingress-nginx, kube-prometheus-stack (Prometheus + Grafana monitoring), and bitnami/postgresql; you scaffold a custom one with `helm create <name>` and edit its templates + `values.yaml`.

---------------

## Kubernetes — Can you define a custom resource in Kubernetes? (Have an example of a custom resource ready.)

**What it is:** A custom resource is a new object type you add to the Kubernetes API that isn't built-in, registered by a **CRD** (CustomResourceDefinition — the schema that teaches the API server the new `kind`).
**How it works:** You apply a CRD to define the new type, then create instances of it with `kubectl` exactly like a native resource. Usually a controller/Operator (software that watches that resource) reacts to those instances and does the real work.
**Example:** ArgoCD's `Application`, cert-manager's `Certificate` and `ClusterIssuer`, or the Prometheus Operator's `ServiceMonitor` — all custom resources you already use.

---------------

## Kubernetes — How does RBAC work in Kubernetes? (Cover Roles vs ClusterRoles, RoleBindings vs ClusterRoleBindings, and creating basic RBAC policies.)

**What it is:** RBAC (Role-Based Access Control) is how Kubernetes decides who can do what — it grants permissions to users and ServiceAccounts (a pod's in-cluster identity) through roles, instead of giving everyone full access.
**How it works:** A **Role** (scoped to one namespace) or **ClusterRole** (cluster-wide) lists allowed verbs (get/list/create/delete) on resources, and a **RoleBinding** (namespaced) or **ClusterRoleBinding** (cluster-wide) attaches that role to a subject (user, group, or ServiceAccount). The API server checks every request against these bindings and denies anything not explicitly allowed (default-deny).
**Example:** a Role allowing `get/list pods` in the `dev` namespace, bound via a RoleBinding to the `nexara` ServiceAccount, so that pod can read pods but touch nothing else.

---------------

## Kubernetes — What are secrets good for? (Cover how Kubernetes secrets are used and the security implications.)

**What it is:** A Kubernetes Secret is a built-in object that stores sensitive key-value data (passwords, tokens, TLS keys) and hands it to pods as environment variables or mounted files.
**How it works:** The catch is a Secret is only **base64-encoded, not encrypted** (base64 is reversible encoding — anyone with API or etcd access can read it), so the security work is RBAC to limit who reads it, encryption-at-rest on etcd, and never committing it to git. That's why teams add external tooling: Sealed Secrets (encrypt-and-commit, only the cluster can decrypt) or the External Secrets Operator (syncs from AWS Secrets Manager / Vault into a Secret at runtime).
**Example:** ESO reading the DB password from AWS Secrets Manager and creating the `ido-backend-secrets` Secret, which the backend pod consumes as env vars.

---------------

## Kubernetes — What are taints and tolerations? (Cover the benefits they provide.)

**What it is:** A **taint** is a marker you put on a node that repels pods, and a **toleration** is a marker on a pod that lets it tolerate a matching taint and still be scheduled there.
**How it works:** By default a taint means "no pod schedules on this node unless it explicitly tolerates this," so the scheduler keeps ordinary pods off tainted nodes. Only pods carrying the matching toleration are allowed on — it's a node→pod "keep out unless invited" mechanism (distinct from affinity, which *attracts* pods to nodes/each other).
**Example:** control-plane nodes are tainted `NoSchedule` so only system pods that tolerate it run there; or you taint GPU nodes so only ML pods with the matching toleration use them.

---------------

## Kubernetes — What is affinity and anti-affinity? (Know how to implement these in a cluster.)

**What it is:** Affinity and anti-affinity are scheduling rules that *attract* or *repel* pods relative to nodes or to other pods — telling the scheduler where a pod prefers (or refuses) to run.
**How it works:** **Node affinity** steers a pod toward nodes with certain labels (e.g. only SSD nodes), while **pod affinity/anti-affinity** places a pod near or away from other pods by their labels (e.g. keep two replicas off the same node). Each rule is `required` (hard — must be met) or `preferred` (soft — best effort), set under the pod's `spec.affinity`.
**Example:** pod anti-affinity spreading 3 web replicas across 3 different nodes for high availability; node affinity pinning a GPU job to GPU-labelled nodes.

---------------

## Kubernetes — Why should we use resource management (limits, requests)? (Understand it thoroughly, and what can happen without proper resource controls.)

**What it is:** Requests and limits tell Kubernetes how much CPU and memory a container needs and the most it may use, so the scheduler can place pods sensibly and the node can cap runaway containers.
**How it works:** A **request** is the guaranteed amount the scheduler reserves when choosing a node (it won't place a pod where the request can't fit), while a **limit** is the hard runtime ceiling — passing the memory limit gets the container OOM-killed (out-of-memory killed), and passing the CPU limit gets it throttled (slowed, not killed). Without them, one greedy pod can starve its neighbours, the scheduler can overpack a node, and a single leak can take the whole node down.
**Example:** a backend with `requests: 100m CPU / 128Mi` and `limits: 500m CPU / 512Mi` — guaranteed a slice, but OOM-killed if it leaks past 512Mi.

---------------

## Kubernetes — Why are control-plane nodes typically tainted, and when might you remove that taint? (Cover the default taint and what it prevents, why the isolation matters, when removing it is acceptable, and why it's a bad idea in production.)

**What it is:** Control-plane nodes carry a default taint (`node-role.kubernetes.io/control-plane:NoSchedule`) that keeps ordinary application pods off them, reserving those nodes for the cluster's brain.
**How it works:** The taint repels normal pods so only system components (and pods that explicitly tolerate it) run on control-plane nodes, protecting the API server, etcd (the cluster's key-value store), scheduler, and controller-manager from being starved or crashed by a misbehaving app. You can remove the taint (or add a toleration) to let workloads run there — fine on a tiny single-node or dev cluster to save resources, but bad in production because a runaway app could take down the control plane and the whole cluster's ability to self-heal.
**Example:** a single-node minikube/kind cluster removes the taint so your app can run on its only node; a prod cluster keeps it so app load never threatens etcd or the API server.

---------------

## Kubernetes — Describe what happens from the moment you apply a pod to the moment it is in a ready state, including who recreates a crashed pod. (Which components own each part of the flow, what determines placement, and who recreates a pod after a crash.)

**What it is:** A pod's path from `kubectl apply` to Ready is a relay across control-plane components, each owning one step.
**How it works:** The API server authenticates the request and writes the desired pod to etcd → the scheduler picks a node (by requests, taints, affinity) and records the choice → the kubelet on that node tells the container runtime to pull the image and start the container, then runs the readiness probe (the health check that gates traffic) and, on pass, marks the pod Ready. Recovery splits two ways: the **kubelet** restarts a crashed *container* in place (per `restartPolicy`, backing off as CrashLoopBackOff), while the owning **controller** (a Deployment's ReplicaSet) creates a brand-new *pod* if the whole pod or its node is lost.
**Example:** apply a Deployment → scheduler assigns a node → kubelet starts the container → readiness probe passes → Ready; kill that node and the ReplicaSet spins up a replacement elsewhere.

---------------

## Kubernetes — How do you evict a node and what are the reasons to do such a thing? (Cover the node-eviction process and common scenarios requiring eviction.)

**What it is:** Evicting (draining) a node means safely moving all its pods off so you can take the node out of service without dropping workloads.
**How it works:** You first `kubectl cordon` the node (mark it unschedulable so no new pods land), then `kubectl drain` it, which evicts the running pods — they're gracefully terminated and their controllers reschedule them onto other nodes, while PodDisruptionBudgets (a cap on how many replicas may be down at once) protect availability. After maintenance you `kubectl uncordon` to let pods schedule there again.
**Example:** draining a node before an OS patch, instance replacement, or cluster upgrade, so it can be rebooted or removed with zero app downtime.

---------------

## Kubernetes — A kubernetes pod is failing to start successfully, how do you troubleshoot? (Cover common failure causes, and using `kubectl get`, `describe`, and `logs` effectively.)

**What it is:** A methodical drill from the pod's status down to its events and logs to find why it won't reach Running/Ready.
**How it works:** Start with `kubectl get pod` for the status — the symptom (`Pending`, `ImagePullBackOff`, `CrashLoopBackOff`, `CreateContainerConfigError`) — then `kubectl describe pod` to read the **Events** at the bottom (scheduling failures, image-pull errors, failed mounts, OOMKilled, probe failures), and `kubectl logs <pod> --previous` for the app error from a crashed container. Map symptom → cause: `Pending` = no schedulable node/resources, `ImagePullBackOff` = wrong image or registry auth, `CrashLoopBackOff` = app crashing on boot, `CreateContainerConfigError` = missing ConfigMap/Secret.
**Example:** a pod in `CrashLoopBackOff` → `kubectl logs --previous` shows it can't reach the database → fix the DB host/secret and it boots.

---------------

## Kubernetes — How do you manage persistent storage in Kubernetes? (Cover PV, PVC, and StorageClass concepts, and dynamic provisioning.)

**What it is:** Kubernetes storage has three pieces — a **PV** (PersistentVolume: a piece of real storage in the cluster), a **PVC** (PersistentVolumeClaim: a pod's request for storage), and a **StorageClass** (a named "type" of storage plus the driver that creates it).
**How it works:** A pod's PVC asks for a size + StorageClass, and with dynamic provisioning the StorageClass's CSI driver (e.g. AWS EBS CSI) automatically creates a real disk and a matching PV, then binds it to the PVC — nobody pre-creates volumes. The pod mounts the PVC, and its data survives pod restarts/rescheduling because the underlying disk persists independently.
**Example:** a Postgres StatefulSet with a PVC for `10Gi` of the `gp3` StorageClass → EBS CSI provisions a 10 GiB EBS volume and binds it, so the DB keeps its data across restarts.

---------------

## Kubernetes — When working with EKS, where does persistent volume storage come from? (Cover the EBS CSI driver and EFS options, and storage-class configurations.)

**What it is:** On EKS, persistent volumes are backed by real AWS storage services — mainly **EBS** (block storage) or **EFS** (shared file storage) — wired in through their CSI drivers (the plugins that let Kubernetes provision AWS storage).
**How it works:** The EBS CSI driver dynamically provisions one EBS volume per PVC — fast block storage, but tied to a single Availability Zone and mountable by only one node at a time (ReadWriteOnce), ideal for a database. The EFS CSI driver provisions from an EFS filesystem — networked, multi-AZ, and shareable by many pods at once (ReadWriteMany), ideal for shared files; you choose between them with a StorageClass per backend (e.g. `gp3` for EBS).
**Example:** a `gp3` StorageClass on the EBS CSI driver for the Postgres PVC; an EFS StorageClass for a shared uploads directory mounted by several pods.

---------------

## Kubernetes — What is the difference between kubernetes on cloud, on prem and bare metal? (Cover what cloud-managed K8s gives you, what on-prem requires you to handle, and what bare metal adds — and why teams choose each.)

**What it is:** The three differ in how much of the cluster the provider runs for you versus how much you run yourself.
**How it works:** Cloud-managed K8s (EKS/GKE/AKS) runs and patches the control plane (API server, etcd) for you and wires in load balancers, storage, and IAM — you only bring worker nodes. On-prem means you install and operate *everything* yourself — control plane, networking (CNI), storage, upgrades — typically on your own VMs; bare metal is on-prem with no virtualization layer, so you also manage the physical hardware but gain max performance and no hypervisor (the VM layer) overhead.
**Example:** a startup picks EKS to avoid running etcd; a bank with data-residency rules runs on-prem K8s on its own VMware; a low-latency/HPC shop runs bare-metal K8s for raw performance.

---------------

## Kubernetes — What are the downsides of using kubernetes? (Be honest about cost and complexity considerations.)

**What it is:** Kubernetes' power comes with real cost and complexity that isn't justified for every workload.
**How it works:** It has a steep learning curve and heavy operational overhead — you (or a managed service you pay for) must run, secure, upgrade, and monitor the cluster, which typically needs dedicated people. For a small or simple app with no real scaling/self-healing needs, that's over-engineering, and simpler options (a VM, ECS, or a PaaS — a platform that runs your app for you) are cheaper and faster.
**Example:** one low-traffic internal tool belongs on a cheap VM or App Runner, not a multi-node EKS cluster that costs more and needs babysitting.

---------------

## Kubernetes — Compare Kubernetes vs Docker Compose. (Cover Compose's focus, Kubernetes' advantages, and how you'd recommend based on scale, complexity, and team expertise.)

**What it is:** Docker Compose runs a multi-container app on a single host (mainly local dev), while Kubernetes orchestrates containers across a cluster of many nodes for production.
**How it works:** Compose is one simple YAML that starts linked containers on one machine, with no built-in scaling, self-healing, or rollout machinery. Kubernetes adds the production capabilities — auto-scaling, self-healing, rolling updates, service discovery, ingress, and a Helm ecosystem — across many nodes, at the cost of far more complexity.
**Example:** use Compose for local dev or a tiny single-server app; reach for Kubernetes when you need scale, HA, and zero-downtime deploys across nodes and have the team to run it.

---------------

## Kubernetes — When would you choose EKS vs GKE? (Cover managed-service benefits, and how EKS and GKE compare on pricing, features, and cloud integration.)

**What it is:** EKS and GKE are the managed Kubernetes services of AWS and Google — both run the control plane for you, so the choice usually follows which cloud you're already in.
**How it works:** GKE is generally seen as the most polished/automated (fast upgrades, an Autopilot mode that manages nodes for you — Google created Kubernetes), while EKS wins when your workloads already live in AWS, with the tightest integration to IAM, VPC, and ALB and the broadest enterprise service catalog. The deciding factor is rarely Kubernetes features themselves but your existing cloud, team skills, and the surrounding services you need.
**Example:** a shop already on AWS (RDS, S3, IAM) picks EKS so IRSA and ALB "just work"; a team wanting minimal node management or strong data/ML tooling picks GKE (Autopilot, BigQuery).

---------------

## Kubernetes — Compare HashiCorp Vault vs Sealed Secrets vs External Secrets for managing Kubernetes secrets. (Cover what each is and how it stores/serves secrets, the architectural differences, and how you'd recommend one based on team size, scale, and existing infra.)

**What it is:** Three patterns for keeping real secrets out of plaintext in git while still delivering them into Kubernetes.
**How it works:** **Sealed Secrets** is *encrypt-and-commit* — you encrypt the secret into a SealedSecret safe to store in git, and an in-cluster controller is the only thing that can decrypt it. **External Secrets Operator** is *reference-and-sync* — git holds only a pointer, and ESO pulls the real value from an external store into a normal k8s Secret at runtime; **Vault** is that external store itself — a central secrets manager offering dynamic, short-lived, audited secrets that apps or ESO fetch.
**Example:** small/simple GitOps → Sealed Secrets (no extra infra); already on AWS → ESO + AWS Secrets Manager (your setup); large multi-cluster enterprise needing dynamic creds + audit → Vault.
