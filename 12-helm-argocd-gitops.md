# 12 · Helm, Argo CD & GitOps

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### How do you see which Helm releases are installed and their version?
**Answer:** `helm list -n <namespace>`, or `helm list -A` for all namespaces.

- It shows the release name, revision, status, chart version and app version.
- It doesn't show pods; for that, use `kubectl get pods`.

### How do you roll back a Helm release?
1. `helm history <release>` to see the old revisions.
2. `helm rollback <release> <revision>`, like `helm rollback argocd 1`.
3. The rollback is saved as a **new** revision.

### Chart version vs app version?
| Chart version | App version |
|---|---|
| Version of the **Helm package** | Version of the **app inside it** |
| `version` in `Chart.yaml` | `appVersion`, like Argo CD v3 |

### How do you install a tool like Jenkins or Prometheus in Kubernetes?
1. Search for the tool on **Artifact Hub**.
2. Choose the official chart.
3. Run `helm repo add`, `helm repo update` and `helm install`.

### What is Artifact Hub?
**Definition:** A public website that lists Helm charts.

- It shows the install commands, values and badges like "Official".
- The chart itself is downloaded from the publisher's repo.

### What is `kubectl patch`?
**Definition:** It changes one setting of an existing object without deleting it.

- Example: `kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"LoadBalancer"}}'` changes the Service type.

### Why is the Argo CD server Service a LoadBalancer in EKS?
**Answer:** So we can open the Argo CD dashboard from the internet.

- AWS creates a load balancer with a public address.
- The default ClusterIP works only inside the cluster.

## Other Questions

### What is Helm?
**Definition:** Helm is the package manager for Kubernetes, like `apt` or `dnf` for Linux.

- A **chart** is a package of YAML templates.
- A `values.yaml` file gives different settings for dev and prod.

### Chart, values, release?
| Word | Meaning |
|---|---|
| **Chart** | The package (templates) |
| **Values** | The settings that fill the templates |
| **Release** | One installed copy of a chart in the cluster |

### Why Helm instead of plain YAML?
- No copying YAML files for each environment.
- Every install has a version; roll back with one command.
- Easy to install tools like Prometheus.

### What is GitOps?
**Definition:** GitOps means **Git is the only source of truth** for what runs in the cluster.

- A tool inside the cluster reads Git.
- It makes the cluster the same as Git.
- Every change is a reviewed commit.

### Push vs pull deployment?
| Push | Pull (GitOps) |
|---|---|
| The CI pipeline runs `kubectl` or `helm` against the cluster | Argo CD inside the cluster pulls from Git |
| The pipeline needs cluster access | No cluster passwords leave the cluster |

### What is Argo CD?
**Definition:** A GitOps tool for Kubernetes.

- It watches a Git repo and compares it with the cluster.
- It shows the differences.
- It syncs the cluster to match Git.

### Synced, OutOfSync, Healthy?
| Status | Meaning |
|---|---|
| **Synced** | The cluster matches Git |
| **OutOfSync** | The cluster is different from Git |
| **Healthy** | The apps are running fine |

### Auto-sync, prune and self-heal?
| Setting | What it does |
|---|---|
| **Auto-sync** | Applies changes from Git automatically |
| **Prune** | Deletes things that were removed from Git |
| **Self-heal** | Undoes changes made by hand in the cluster |

### How do you roll back with GitOps?
**Answer:** Revert the commit in Git. Argo CD sees it and puts the old version back.

### How does CI connect to Argo CD?
1. CI builds the image with a new tag and pushes it.
2. CI updates the image tag in the GitOps repo.
3. Argo CD sees the new commit and deploys it.

---

## Say it with my project

- "In my k8s-eks-projects repo I have labs for Helm charts and Argo CD, and a 3-tier app on EKS deployed the GitOps way: Argo CD syncs the cluster from Git."
