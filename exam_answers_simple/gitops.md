# GitOps — Rule of Thumb

Memory-friendly cheat-sheet. Full answers in `exam_answers/gitops.md`.

---------------

## What is GitOps + its advantages?
Git is the single source of truth for your infra/apps, and an agent inside the cluster constantly makes the cluster match git. The advantages all flow from "git = truth": audit trail (every change is a commit), easy rollback (`git revert`), PR review before anything lands.

**How:** commit manifests to git and run ArgoCD in-cluster pointed at that repo with auto-sync on.

**Example:** bump an image tag in the gitops repo → ArgoCD rolls it out.

**Rule of thumb:** Git says what should run; ArgoCD makes it so. Change = a commit, rollback = git revert.

## Pull vs push deployment — why is GitOps pull?
Push = an outside tool (Jenkins) shoves changes in, holding cluster creds. Pull = an agent inside the cluster reaches out to git and applies changes itself, so no outsider holds creds and the API needn't be exposed.

**How:** run the agent (ArgoCD) inside the cluster with only outbound access to git — no kubeconfig handed to Jenkins.

**Example:** Jenkins (push) would need a kubeconfig + open API; ArgoCD (pull) just needs to reach git.

**Rule of thumb:** Push hands creds out; pull keeps them in. GitOps pulls — safer.

## How does drift get detected and fixed?
Drift = the cluster no longer matches git. ArgoCD compares "what git says" vs "what's running"; if they differ it flags `OutOfSync`, **self-heal** drags it back to git, and **prune** deletes what's been removed from git. Teams turn self-heal *off* for emergency manual fixes.

**How:** turn on `automated` sync with `selfHeal: true` (and `prune: true`) in the Application's `syncPolicy`.

**Example:** someone `kubectl edit`s a Deployment → ArgoCD flags `OutOfSync` and self-heals it back to git.

**Rule of thumb:** Drift = cluster ≠ git. ArgoCD watches; self-heal drags it back.

## How would you implement GitOps in Kubernetes?
Install ArgoCD (or Flux), point it at a git repo of manifests, define **Applications** (repo path → namespace) with auto-sync/self-heal on, structure it as app-of-apps, keep secrets out of git (ESO), and let CI only build images + bump the tag.

**How:** install ArgoCD, create an Application mapping a repo path → a namespace, auto-sync on; CI only bumps the image tag.

**Example:** a root app-of-apps spawning children for ingress, cert-manager, and the i-do umbrella.

**Rule of thumb:** Agent in-cluster + manifests in git + CI only bumps the tag. Never `kubectl apply` by hand.

## GitOps vs traditional CI/CD?
Traditional: the pipeline runs the deploy itself (`kubectl apply`) and nothing enforces state afterward. GitOps: commit the desired state, and an in-cluster agent pulls and continuously reconciles it.

**How:** replace the pipeline's deploy step with a git commit that the in-cluster agent reconciles.

**Example:** traditional = Jenkins runs `kubectl apply`; GitOps = Jenkins bumps the tag in git, ArgoCD deploys.

**Rule of thumb:** Traditional = pipeline pushes once; GitOps = agent keeps reconciling.

## ArgoCD vs Flux?
| | |
|---|---|
| **ArgoCD** | feature-rich, has a UI, multi-cluster, app-of-apps built in |
| **Flux** | lightweight, no UI, composable, CLI-driven |

**How:** pick one and install it as the cluster's GitOps controller.

**Example:** you run ArgoCD for its UI + app-of-apps.

**Rule of thumb:** Want a UI + multi-cluster → ArgoCD. Want lightweight + composable → Flux.

## What is the app-of-apps pattern?
One root Application doesn't deploy workloads — it points at a folder of *other* Application files, and ArgoCD creates each child (ingress, cert-manager, monitoring, your app). Install one root and the whole platform comes up in order.

**How:** create one root Application whose source is a git folder full of child Application manifests.

**Example:** one root app spawns children for ingress-nginx, cert-manager, ESO, monitoring, and the app.

**Rule of thumb:** One parent app spawns many child apps. Bootstrap the whole platform from one.
