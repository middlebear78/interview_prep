# Defend My Pipeline

Plain-language notes for defending the i-do CI/CD choices. Each one: **what I did**, **why**,
and **the pushback + my answer**.

The shape: two Jenkins pipelines (backend, frontend), multibranch. Every branch builds the
image once, scans it, and runs tests. `main` additionally publishes the image to ECR and bumps
the image tag in the gitops repo — ArgoCD then deploys. Jenkins never touches the cluster.

---

## 1. Tests run on a real PostgreSQL — not SQLite

**What:** The test suite runs against a real Postgres (a throwaway `postgres:16` in CI, a local
one for dev), the same database engine as production.

**Why:** We were using SQLite for speed, but SQLite is not Postgres — different SQL, no real
`JSONB`, different constraints. A test could pass on SQLite and the app still break on Postgres.
We even had a hack that rewrote `JSONB` columns to plain `JSON` just so SQLite could run — proof
the tests weren't exercising the real types.

**Pushback — "SQLite in tests is normal and faster, why bother?"**
Because the app has many `JSONB` columns and Postgres-specific behavior. "Passed CI, broke on
deploy" from a SQLite/Postgres difference is one of the most common test gaps. Testing on the real
engine removes a whole class of false greens. The speed cost is a few seconds.

---

## 2. The deterministic tests run on every branch — including `main`

**What:** Unit, mock-LLM, and integration tests run on feature branches *and* on `main`.

**Why:** `main` is the branch that publishes the image and triggers the deploy. Running the full
suite on `main`, right before publish, is the last line of defense.

**Pushback — "If every PR already ran them, re-running on `main` is redundant."**
True in the normal case — but redundant isn't worthless. It backstops the cases the PR gate can
miss: a merge that combines two branches that each passed alone, an admin-override merge, or
branch protection being misconfigured. On a branch that ships to production, that cheap insurance
is worth a couple of minutes. (The alternative — "trust the PR gate, run nothing on `main`" — is
also valid, but only if "require branches up to date before merge" is enforced. I chose the
safety net.) I keep it **consistent**: I don't run unit+integration on `main` but skip mock —
either all the deterministic tests re-run on `main` or none do.

---

## 3. The Real-LLM test blocks `main`, but only on a *real* failure

**What:** A stage on `main` calls the real Anthropic API to catch drift (a dead model id, a
changed SDK, tool schemas the API rejects, a prompt that no longer works). It **blocks the
release** — but it **retries and then skips** if the API is just temporarily unreachable
(timeout, rate-limit, 5xx), and only **fails** on a genuine integration defect.

**Why:** The app's core feature *is* the model, and there's no fallback (see #4). So a change that
breaks the integration must never ship — that's worth blocking on. But a temporary Anthropic
outage is different: the app already running in production uses the same API, so blocking my deploy
doesn't keep it working — it only stops me shipping. So I block on "we broke it," not on "they had
a blip."

**Pushback — "A third party can block your deploy / a live test is flaky."**
Only a *real* defect blocks it. A transient outage is retried and skipped, so a blip never reddens
`main`. That separates "our code broke" from "Anthropic had a bad day": only the first can stop a
deploy. The deterministic suite (#2) is the real gate; the live test is a focused drift check on top.

---

## 4. No LLM fallback in the app — a conscious scope cut

**What:** If the model is unavailable, the AI feature is down — there's no cached/degraded mode or
second provider.

**Why:** In production I'd add one. But this is a portfolio project and the LLM *is* the feature —
a degraded mode would be demoing a non-feature. So I scoped it out on purpose.

**Pushback — "That's a single point of failure."**
Yes, and I know it — it's a deliberate, documented limitation, not an oversight. In prod I'd add a
cached or secondary path. Because there's no fallback today, my pipeline treats the model
integration as load-bearing and gates on it (#3).

---

## 5. E2E (running the built image) only on `main`

**What:** The E2E stage boots the actual built image with Postgres via `docker compose` and smokes
it. It runs on `main`, not on every feature push.

**Why:** It's the heaviest stage. The cheaper checks already cover most risk — and now that
**integration tests run on real Postgres on every branch (#1)**, the database-parity risk is
caught pre-merge. What E2E adds beyond that is "does the packaged image actually boot," which I run
on the release branch.

**Pushback — "Shouldn't CI catch a broken image before merge?"**
Fair, and the cleanest answer is to run E2E on PRs + `main` (not just `main`) so the merge gate
also boots the image. Right now the residual gap is small (image entrypoint/env only — code and DB
behavior are already tested on every branch). Reasonable next step, not a hole that ships bad code.

---

## 6. Build the image once, then test/scan/publish the *same* one

**What:** Every branch runs `docker build` once. That exact image is Trivy-scanned, E2E-tested, and
(on `main`) pushed to ECR and pinned by commit SHA in gitops.

**Why:** You deploy the thing you tested. Rebuilding before publish could ship a different artifact
than the one that passed. Immutable, SHA-pinned images also make rollbacks trivial (point gitops
back at the old SHA).

**Pushback — "Why build on feature branches if you throw it away?"**
To Trivy-scan it and prove the Dockerfile builds, before merge. The image is the unit I gate on.

---

## 7. Jenkins is CI only; ArgoCD does the deploy

**What:** Jenkins builds, tests, pushes to ECR, and commits a new image tag to the gitops repo.
It never runs `kubectl`. ArgoCD sees the git change and rolls it out.

**Why:** Clean separation — git is the single source of truth for what's deployed, deploys are
auditable and revertable (it's just a commit), and CI never holds cluster credentials.

**Pushback — "Why not let Jenkins deploy directly?"**
Pull-based GitOps means the cluster state always matches git, self-heals drift, and a rollback is a
`git revert` — not a re-run of a push job. It also keeps cluster access out of CI.

---

## 8. Push to ECR with the box's IAM role — no stored AWS keys

**What:** The publish step logs into ECR using the Jenkins EC2 instance's IAM instance-profile
role, not stored access keys.

**Why:** No long-lived secret to leak or rotate. The machine's identity grants exactly the ECR
push permission it needs.

---

## 9. Security gates: Trivy + bandit + pip-audit

**What:** Trivy scans the built image (fail on fixable HIGH/CRITICAL); bandit does Python SAST;
pip-audit checks the locked dependency graph for known CVEs.

**Why:** Catch vulnerable dependencies and insecure code before they ship — at build time, cheaply.

**Pushback — "`--ignore-unfixed` lets you ship a critical CVE."**
Only CVEs with *no fix available yet* are advisory (still printed). Failing on those would redden
every build with nothing actionable — you can't patch what has no patch. The moment a fix is
released, the gate fails until the base image is bumped.
