# 12 · Helm, Argo CD & GitOps

[← All topics](README.md)

### What is Helm?
> "Helm is the package manager for Kubernetes. A chart bundles templated YAML manifests, and `values.yaml` lets me install the same app with different settings per environment."

### Chart, values, release?
> "A chart is the package (templates + `Chart.yaml`). Values are the settings that fill in the templates. A release is one installed copy of a chart in a cluster."

### Common Helm commands?
> "`helm install`, `helm upgrade --install`, `helm list`, `helm rollback app 1` and `helm template` to see the rendered YAML without installing."

### Why Helm instead of plain YAML?
> "No copy-pasted YAML per environment, versioned releases with one-command rollback, and easy installs of third-party tools like the ingress controller or Prometheus."

### What is GitOps?
> "GitOps means Git is the single source of truth for what runs in the cluster. A tool in the cluster pulls from Git and keeps the cluster in sync, so every change is a reviewed commit."

### Push vs pull deployment?
> "Push: the CI pipeline runs `kubectl` or `helm` against the cluster, so CI needs cluster credentials. Pull (GitOps): Argo CD inside the cluster pulls from Git, so no cluster credentials leave the cluster."

### What is Argo CD?
> "A GitOps continuous delivery tool for Kubernetes. It watches a Git repo, compares it with the live cluster, shows the difference, and syncs the cluster to match Git."

### Synced, OutOfSync, Healthy?
> "Synced means the cluster matches Git; OutOfSync means it differs. Healthy means the resources are running fine, like Deployments with all their pods ready."

### What are auto-sync, prune and self-heal?
> "Auto-sync applies Git changes automatically. Prune deletes resources removed from Git. Self-heal reverts manual changes in the cluster back to what Git says."

### How do you roll back with GitOps?
> "Revert the commit in Git, and Argo CD syncs the cluster back to the old version."

### How does CI connect to Argo CD?
> "CI builds and pushes the image with a new tag, then updates the image tag in the GitOps repo. Argo CD sees the commit and deploys it."

---

## Say it with my project

- "In my k8s-eks-projects repo I have labs for Helm charts and Argo CD, and a 3-tier app on EKS deployed the GitOps way: Argo CD syncs the cluster from Git."
