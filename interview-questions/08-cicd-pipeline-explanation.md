# 08 · Explain your CI/CD pipeline (end to end)

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

### Explain your CI/CD pipeline.
**How to answer:** walk through 6 steps, from the developer's laptop to production, then rollback.

```
 1. PR checks ─► 2. Post-merge CI ─► 3. Docker build + tag ─► 4. GitOps (Helm + Argo CD)
                                                                     │
          6. Rollback & monitoring ◄─ 5. Production canary (Argo Rollouts) ◄─┘
```

**In short (say this first, about 30 seconds):**
> "Developers work on feature branches. Every pull request runs unit tests, a SonarQube quality gate and secret scanning, and needs approval before merge. On merge, GitHub Actions authenticates to AWS using OIDC, builds a multi-stage Docker image, scans it with Trivy and pushes it to ECR, tagged with the commit SHA. A bot opens a PR that updates our Helm values in the GitOps repo, and Argo CD deploys that exact image to staging automatically. After a lead approves the promotion PR, it goes to production on EKS as a canary with Argo Rollouts. If the error rate or latency crosses our limits, it rolls back automatically."

Then explain each step if they want more.

---

### Step 1: Pull request checks (before merge)
**Goal:** catch problems **before** code reaches `main`.

- **Pre-commit hooks** with tools like **gitleaks** catch secrets on the developer's laptop. But hooks **can be skipped**, so we never rely on them alone.
- The developer opens a **pull request** to `main`. This triggers **PR validation**. This is the most important step, because we check everything **before** merging.
- On the PR we run:
  - **Linting** and **unit tests**
  - **Secret scanning** with gitleaks
  - **SAST** (code security scan) with **SonarQube**
  - **Dependency scanning** for known vulnerabilities in libraries
- Unit tests create a **coverage report**, and SonarQube applies a **quality gate**: if coverage on new code drops **below 80%**, or it finds **new critical vulnerabilities**, the PR is **blocked**.
- Only when **all checks pass** and a **team member approves** can the code be merged.

### Step 2: Post-merge CI and authentication
**Goal:** once the PR merges to `main`, the real packaging starts.

- **GitHub Actions uses OIDC** to **assume an IAM role** in AWS.
- The credentials are **temporary**. There are **no long-lived access keys** that could leak.
- We use **dependency caching** (npm, pip) and **Docker layer caching**, so builds finish fast.

### Step 3: Docker packaging and tagging
**Goal:** build a small, secure image and give it a tag we can trace.

- **Multi-stage Dockerfile:** build the code in the first stage, then copy **only the compiled output and runtime dependencies** into a **lightweight base image** like **distroless, Chainguard or Alpine**.
- **Trivy** scans the image on the CI runner. Only if there are **no critical vulnerabilities** do we push it to **Amazon ECR**.
- **ECR enhanced scanning** (Amazon Inspector) **keeps rescanning** our images for **new CVEs** after the push.
- **Image tagging:**
  - We **never use the `latest` tag**.
  - **Tag immutability** is on in ECR, so a tag can't be overwritten.
  - We tag each image with the **Git commit SHA**, so we can trace any running image back to the **exact source code**.

### Step 4: GitOps with Helm, staging and the golden rule
**Question: how does the image actually reach the cluster?**
**Answer:** our CI pipeline **does not run `kubectl`** against the cluster. Everything goes through a **separate GitOps repository**, and **Argo CD syncs** from it into EKS.

- **Git is the single source of truth** for what runs in the cluster.
- Inside that repo, we package the app as a **Helm chart**. The chart has templates for the **Rollout, Service and Ingress**.
- Each environment has its **own values file**:
  - `values-staging.yaml`
  - `values-prod.yaml`

  They hold what's different per environment: **replica count, resource limits, canary steps**.
- Everything lives on **one `main` branch**. We **don't keep a staging branch and a prod branch**, because environment branches **drift apart** and cause **merge conflicts**.
- **Argo CD doesn't run `helm install`.** It renders the chart with **`helm template`** and applies the manifests itself. So there is **no Helm release**, and to **roll back** we **revert the commit in Git**.
- **Golden rule: build once, deploy many.** We **never rebuild** the image for production. The **exact same image digest** tested in staging goes to production.

**Staging is fully automatic:**
1. At the end of CI, a **bot opens a pull request** that updates the image tag in `values-staging.yaml`.
2. It needs **no human approval**, so it **auto-merges** as soon as checks pass.
3. **Argo CD auto-syncs** it to the **staging cluster**, which runs in a **separate AWS account**.

**Production is different:**
1. We run **integration and API tests** on staging.
2. Once staging is **green**, we open a **promotion pull request** that copies the **same tag** into `values-prod.yaml`.
3. That PR needs a **tech lead's approval**.

**Question: both files are in the same branch. How does GitHub know one PR needs approval and the other doesn't?**
- On `main`, the branch rule needs **zero approvals by default**, but **"require review from Code Owners"** is turned on.
- Our **CODEOWNERS** file lists **only `values-prod.yaml`**, owned by the **platform leads**.
- So **staging PRs merge on their own**, and **any PR that touches the prod config is blocked until a lead approves it**.

**So for every change there's one feature branch and code PR in the app repo, plus 2 small PRs in the GitOps repo:**

```
 ┌──────────┐     ┌──────────────┐     ┌────────────────┐
 │ Code PR  │ ──► │ Staging PR   │ ──► │ Promotion PR   │
 │ app repo │     │ auto-merged  │     │ lead approval  │
 └──────────┘     └──────────────┘     └────────────────┘
```

📌 **Note:** no long-lived environment branches. **Promoting** between environments means a **Git change**, not running the `argo rollouts promote` command (that command only moves a canary to its next step).

### Step 5: Production deployment and database
**Problem with the default:** Kubernetes Deployments do **rolling updates**. With proper readiness probes, that gives **zero downtime**. But a rolling update pushes the new version to **every user**. If there's a bug, **everyone gets it**.

**So we use Argo Rollouts for canary deployments**, which limits the **blast radius**:
- We send a **small amount of traffic**, say **10%**, to the new version and watch what happens.

**How the traffic split works (neither Argo CD nor Argo Rollouts talks to AWS):**
1. **Argo CD** only **syncs** our Rollout, Services and Ingress from Git.
2. **Argo Rollouts** creates the **canary pods** and writes the **90/10 weights** into an **annotation on the Ingress**.
3. The **AWS Load Balancer Controller** runs inside the cluster with **its own IAM role**. It watches that Ingress and **calls the AWS API** to set **weighted target groups** on the ALB: **90% to stable pods, 10% to canary pods**.
4. The split happens **at the ALB, per request**, so it's an **exact percentage**, not a guess based on how many pods there are.

```
 Git ─► Argo CD ─► Rollout + Ingress ─► Argo Rollouts (90/10 annotation)
                                              │
                    AWS LB Controller (IAM role) ─► ALB: 90% stable / 10% canary
```

### Question: how does Argo CD talk to AWS?
**Answer:** it **doesn't**.

- The **AWS Load Balancer Controller** (with its own IAM role) is what calls the AWS API.
- **Secrets are never baked into images.** They're **injected at runtime** by the **External Secrets Operator**, which pulls them **directly from AWS Secrets Manager**.

### Question: when the old and new versions run at the same time, how does the database handle it?
**Answer:** we follow the **expand and contract** pattern.

- **All database migrations must be backward compatible**, so the **old version keeps working** with the new schema.
- **Expand:** add new columns or tables first. Don't remove or rename anything yet.
- **Contract:** remove old columns only **later**, after the old version is fully gone.
- That way, an **immediate rollback** of the app **doesn't break** anything.

### Step 6: Rollback and monitoring
**A pipeline without a rollback strategy is incomplete.**

- **Prometheus only collects metrics.** It **does not roll back** by itself.
- In our setup, **Argo Rollouts queries Prometheus every few minutes** (an AnalysisTemplate). It watches key metrics like **5xx error rate** and **p99 latency**.
- If the **error rate goes above 2%**, Argo Rollouts **automatically aborts** the deployment and sends **all traffic back to the stable pods**.
- It just **sets the Ingress weights back to 100% stable**, and the **AWS Load Balancer Controller updates the ALB within seconds**.
- The **failed canary pods are kept running for a few minutes** before they're scaled down, so the team can inspect them.
- **Fluentd** ships all container logs to **Elasticsearch**, so we can still **search them in Kibana** and debug, even after the pods are gone.
- Finally, an **alert goes to Slack** with the **commit details and status**.

---

### Quick revision: the whole pipeline in 6 lines
1. **Feature branch → PR:** unit tests, SonarQube quality gate (80% coverage), secret + dependency scanning, approval.
2. **Merge:** GitHub Actions authenticates to AWS with **OIDC** (temporary credentials).
3. **Build:** multi-stage Docker image → **Trivy** scan → push to **ECR**, tagged with the **commit SHA** (immutable tags).
4. **Staging:** a bot PR updates `values-staging.yaml` → auto-merge → **Argo CD** syncs to staging.
5. **Production:** promotion PR to `values-prod.yaml` → **lead approval** (CODEOWNERS) → **Argo Rollouts canary** on EKS.
6. **Safety:** Prometheus metrics checked by Argo Rollouts → **auto rollback** if error rate or latency crosses the limits → Slack alert.
