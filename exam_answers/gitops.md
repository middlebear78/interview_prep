# Exam Coach — GitOps

Ideal answers for the GitOps topic, built by `/exam-coach`. Source bank: `Interview Question Bank 2026.pdf`.

---------------

## GitOps — What is GitOps? What are its advantages? (Cover git-as-source-of-truth for infra and apps, the key advantages, and what makes a workflow "GitOps" vs just "using git".)

**What it is:** GitOps is an operating model where a git repo is the single source of truth for your declarative infra/app state, and an in-cluster agent continuously makes the cluster match it.
**How it works:** You commit the desired state (k8s manifests/Helm) to git, and a pull-based agent like ArgoCD polls the repo (~3 min), diffs it against the live cluster, and applies any difference through the API server — self-healing drift back to git. The advantages all flow from git being the source of truth: a full audit trail (every change is a commit), trivial rollback (git revert), PR review/approval before changes land, and reproducibility/disaster recovery.
**Example:** bump an image tag in the gitops repo → ArgoCD rolls it out; delete a pod by hand → self-heal recreates it to match git. (That continuous enforcement is what makes it "GitOps" vs just storing YAML in git and running `kubectl apply` by hand.)

---------------

## GitOps — What does pull-based vs push-based deployment mean, and why is GitOps pull-based? (Cover the difference, the security/operational reasons GitOps is pull-based, firewall/network implications, and trade-offs at scale.)

**What it is:** In **push-based** deployment an external CI tool pushes changes into the cluster; in **pull-based** an agent inside the cluster pulls the desired state from git and applies it itself.
**How it works:** Push (e.g. Jenkins running `kubectl apply`) means handing cluster credentials to an outside system and exposing the cluster's API to it, widening the attack surface. Pull (e.g. ArgoCD inside the cluster) reaches *out* to git and applies changes from within, so no external system holds cluster creds and the API server needn't be exposed — that's why GitOps is pull-based, plus it gives continuous self-heal.
**Example:** Jenkins (push) would need a kubeconfig + open API; ArgoCD (pull) sits in-cluster and only needs outbound access to git — your setup. (Trade-off at scale: every cluster runs its own polling agent to manage.)

---------------

## GitOps — How does drift get detected and reconciled in GitOps? (Cover the reconciliation loop, what causes drift, auto-sync/self-heal/prune/sync-windows, and why some teams keep self-heal off.)

**What it is:** Drift is any divergence between git (desired) and the cluster (actual), and **reconciliation** is the GitOps loop that detects it and converges the cluster back to git.
**How it works:** ArgoCD continuously compares desired (git) vs live (cluster) — drift comes from manual `kubectl` edits, partial sync failures, or controllers mutating resources — and **auto-sync** re-applies git, **self-heal** reverts manual changes back to git, and **prune** deletes resources removed from git. Some teams keep self-heal *off* so they can make emergency manual hotfixes during an incident without ArgoCD instantly reverting them, or to require human approval first (sync-windows can also limit *when* syncs run).
**Example:** someone `kubectl edit`s a Deployment's replicas → ArgoCD flags it `OutOfSync` and, with self-heal on, sets it back to git's value.

---------------

## GitOps — How would you implement GitOps in Kubernetes? (Cover practical implementation steps and the appropriate tools.)

**What it is:** A practical recipe — put declarative manifests in a git repo and install a reconciling agent that syncs them into the cluster.
**How it works:** Install a GitOps controller (ArgoCD or Flux) in the cluster, point it at a git repo of manifests/Helm/Kustomize, and define **Applications** mapping a repo path → a cluster namespace with auto-sync/self-heal on. Structure it with the **app-of-apps** pattern (one root Application managing the rest), keep secrets out of git (ESO/Sealed Secrets), and let CI only build images + bump the tag in git — never deploy directly.
**Example:** ArgoCD watching your gitops repo, a root app-of-apps spawning children (ingress, cert-manager, the i-do umbrella); Jenkins bumps the image tag and ArgoCD deploys it.

---------------

## GitOps — Compare GitOps vs traditional CI/CD deployment methods. (Cover GitOps benefits, traditional push-based deployment, when GitOps might not fit, and security implications.)

**What it is:** The difference is *who applies the change and where truth lives* — a pull agent reconciling from git, vs a CI pipeline pushing deploys imperatively.
**How it works:** Traditional CI/CD has the pipeline (Jenkins/GitHub Actions) run the deploy itself — `kubectl apply`/`helm upgrade` — pushing into the cluster with stored credentials, and nothing enforces state after the run. GitOps instead commits desired state to git and an in-cluster agent pulls and reconciles it continuously (auto-sync/self-heal), giving an audit trail, easy git-revert rollback, and no external system holding cluster creds.
**Example:** traditional = Jenkins runs `kubectl apply` at the end of the pipeline; GitOps = Jenkins only bumps the image tag in git and ArgoCD deploys (your model). GitOps fits less well for non-Kubernetes/non-declarative targets or imperative one-offs (ad-hoc jobs, some migrations).

---------------

## GitOps — Compare ArgoCD vs Flux for GitOps. (Cover ArgoCD's strengths, Flux's advantages, and the factors that drive the choice — team size, complexity, existing tools.)

**What it is:** The two leading GitOps controllers — **ArgoCD** is a feature-rich platform with a UI, **Flux** is a lightweight, modular toolkit.
**How it works:** ArgoCD ships a web UI/dashboard, multi-cluster management, RBAC/SSO, and the app-of-apps pattern out of the box — good for teams who want visibility and a managed feel. Flux is a set of small composable controllers (no built-in UI), CLI- and GitOps-toolkit-driven and very Kubernetes-native, lighter to run and easy to embed in automation.
**Example:** you run ArgoCD for its UI and app-of-apps; a lean platform team automating everything via CLI might pick Flux. (Driver: UI + multi-cluster + bigger teams → ArgoCD; minimal footprint + composability → Flux.)

---------------

## GitOps — What is the app-of-apps pattern in ArgoCD, and what problem does it solve? (Cover the pattern — a parent Application managing other Applications — the problem it solves, the typical structure, and ApplicationSets as an alternative.)

**What it is:** A pattern where a single **root Application** doesn't deploy workloads itself but points at a set of *other* Application manifests — so one app manages many.
**How it works:** The root Application syncs a git folder full of child Application definitions, and ArgoCD then creates and manages each child (ingress, cert-manager, monitoring, your app) from it. It solves bootstrapping and scale — you install one root app and the whole platform comes up in order (sync-waves), all declarative in git, instead of hand-creating dozens of apps. **ApplicationSets** are a newer alternative that *generate* Applications from a template + a generator (e.g. one per cluster or per git directory), better when the apps are many/repetitive.
**Example:** your IaC creates one root app-of-apps that spawns children for ingress-nginx, cert-manager, ESO, kube-prometheus-stack, EFK, and the i-do umbrella.
