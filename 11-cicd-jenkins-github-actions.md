# 11 · CI/CD: Jenkins & GitHub Actions

[← All topics](README.md)

### What is a CI/CD pipeline?
> "An automated series of stages that every code change goes through: checkout, build, test, scan, package and deploy. It gives fast feedback and repeatable releases."

### What stages do you put in a pipeline?
> "Checkout → install dependencies → lint → unit tests → security scans (SAST, dependencies) → build the Docker image → scan the image → push to the registry → deploy to dev → approval → deploy to prod."

### What is Jenkins?
> "Jenkins is an open-source automation server for CI/CD. Pipelines are written as code in a `Jenkinsfile` and it has thousands of plugins."

### Jenkins master and agents?
> "The controller (master) schedules jobs and serves the UI. Agents run the actual builds, so builds scale out and the controller stays light."

### Declarative vs scripted pipeline?
> "Declarative uses a fixed `pipeline { stages { ... } }` structure that's easy to read, which is what most teams use. Scripted is full Groovy, more flexible but harder to maintain."

### What is GitHub Actions?
> "GitHub's built-in CI/CD. Workflows are YAML files in `.github/workflows/`, triggered by events like push or pull request, and run jobs on runners."

### Workflow, job, step, action?
> "A workflow is the whole YAML file. A job is a group of steps on one runner. A step is one command or action. An action is a reusable unit, like `actions/checkout`."

### GitHub-hosted vs self-hosted runner?
> "GitHub-hosted runners are fresh VMs managed by GitHub. Self-hosted runners are my own machines, like EC2, which are useful for private networks, special tools or cost, but I must install and secure the tools myself."

### What is a matrix build?
> "Running the same job over combinations, like 3 Node versions × 2 operating systems, in parallel."

### How do you speed up pipelines?
> "Cache dependencies, run independent jobs in parallel, use path filters to skip unrelated changes, use Docker layer caching, and build once then promote the same artifact."

### Composite action vs reusable workflow?
> "A composite action bundles steps and is used as one step inside a job. A reusable workflow (`workflow_call`) bundles whole jobs and is called at the job level."

### How do you manage secrets in a pipeline?
> "Store them in GitHub Secrets or Jenkins Credentials, never in code. Better still, use OIDC so the pipeline gets short-lived AWS credentials without stored keys."

### How do you deploy only from main?
> "Add a condition like `if: github.ref == 'refs/heads/main' && github.event_name == 'push'`, and use environments with required reviewers for production."

### What is an artifact?
> "The output of a build, like a jar, zip or Docker image, stored so later stages or deployments use exactly the same thing."

### How do you handle a failed deployment?
> "Automatic rollback to the previous version, plus health checks after deploying, and alerts. In Kubernetes: `kubectl rollout undo` or revert the Git commit with GitOps."

---

## Say it with my project

- **Pipeline:** "I built a Secure DevSecOps pipeline in GitHub Actions for a Node.js app: lint → test → build → deploy with `needs:`, CodeQL SAST, Dependabot, npm caching, and the pipeline set as a required PR check."
- **Real speed gain:** "I ran tests as a matrix of 2 OS × 3 Node versions in parallel. It finished in 32 seconds instead of 120 seconds sequentially."
- **Problem I fixed:** "My self-hosted EC2 runner failed with `npm: command not found` because the machine had no Node. I added `actions/setup-node` to the workflow."
- **Reuse:** "I built both a composite action (step level) and a reusable workflow (job level) for build → test → deploy → rollback."
