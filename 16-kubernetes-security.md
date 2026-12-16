# 16 · Kubernetes Security

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### What is RBAC in Kubernetes?
**Definition:** RBAC (Role-Based Access Control) decides **who can do what** in the cluster.

- A **Role** or **ClusterRole** lists the allowed actions, like `get pods`.
- A **RoleBinding** or **ClusterRoleBinding** gives that role to a user, group or ServiceAccount.
- Anything not allowed is **denied**.

### Role vs ClusterRole?
| Role | ClusterRole |
|---|---|
| Works in **one namespace** | Works in the **whole cluster** |
| Example: read pods in `dev` | Example: read nodes, or pods in all namespaces |

### RoleBinding vs ClusterRoleBinding?
| RoleBinding | ClusterRoleBinding |
|---|---|
| Gives a role inside **one namespace** | Gives a ClusterRole in the **whole cluster** |

### Why and when do we use RBAC?
**Answer:** For **least privilege**: everyone gets only what they need.

- Developers get access only to their namespace.
- CI tools can deploy only where they should.
- A hacked pod can't read every Secret.
- We use it for every person, team and app that talks to the cluster.

### What is a ServiceAccount?
**Definition:** A ServiceAccount is the **identity of an app** running in a pod.

- The pod uses it to talk to the Kubernetes API or to AWS.
- Permissions are given to it with RBAC (for Kubernetes) or an IAM role (for AWS).

### What is the `default` ServiceAccount?
**Definition:** Every namespace gets a ServiceAccount called `default` automatically.

- Pods without `serviceAccountName` use it.
- It has almost no permissions.
- But **all pods** in the namespace share it.

### Why use your own ServiceAccount instead of `default`?
**Answer:** For better security.

- Any permission given to `default` goes to **every** pod in the namespace.
- One ServiceAccount per app gives each app only what it needs.
- Logs clearly show which app did what.

### How do you give a ServiceAccount only the permissions it needs?
1. Create a **Role** with only the needed actions and resources.
2. Bind it to the ServiceAccount with a **RoleBinding** in its namespace.
3. Use a ClusterRoleBinding only if it really needs every namespace.

### Where are ServiceAccounts used in real projects?
- Pods accessing **AWS** (S3, Secrets Manager) with EKS Pod Identity.
- **CI/CD tools** like Argo CD or Jenkins agents deploying apps.
- Apps calling the **Kubernetes API** or tools like Vault.
- **Service mesh** identity between microservices.

### How do you limit what a container can do?
**Answer:** With a **Security Context**.

- Run as a non-root user: `runAsNonRoot: true`.
- Block getting more power: `allowPrivilegeEscalation: false`.
- Remove all Linux special powers: `capabilities.drop: [ALL]`.
- Make the root filesystem read-only.

### ServiceAccount vs Security Context?
| ServiceAccount | Security Context |
|---|---|
| **Who** the pod is, for the Kubernetes API | **What** the container process can do in Linux |
| Permissions come from RBAC | Controls user, privileges, filesystem |

### How do you give a pod access to AWS (S3, Secrets Manager) without keys?
**Answer:** With **workload identity**: EKS Pod Identity or IRSA.

1. Create a ServiceAccount for the app.
2. Create an IAM role with only the needed permissions.
3. Link them with **EKS Pod Identity** (or IRSA).
4. The pod gets **short-term** credentials that renew automatically. No keys are stored.

### Why is workload identity better than storing keys?
| Stored keys | Workload identity |
|---|---|
| Never expire | Expire and renew automatically |
| Leak easily (images, env vars, Git) | Nothing stored |
| Hard to know who used them | CloudTrail shows the role |

### Authentication vs authorization for pods?
| Authentication | Authorization |
|---|---|
| **Who** is the pod? | **What** can it do? |
| Its ServiceAccount token | IAM policy (for AWS) or RBAC (for Kubernetes) |

### EKS Pod Identity vs IRSA?
| EKS Pod Identity | IRSA |
|---|---|
| Newer, simpler | Older |
| Link is stored in EKS (no annotation) | Annotation on the ServiceAccount + OIDC setup |
| One IAM role can be reused across clusters | Trust policy per cluster |
| | Needed for Fargate and non-EKS clusters |

### Where does Kyverno fit with Pod Identity?
**Answer:** They are two different layers. Use both.

- **Pod Identity:** controls what an allowed app can do in AWS.
- **Kyverno:** controls what is **allowed into** the cluster. For example, it rejects pods with AWS keys in env variables, or pods using the `default` ServiceAccount.

### How do you make sure only trusted images run in EKS?
- A **Kyverno** policy that allows images only from our company **ECR** and blocks the `:latest` tag.
- A policy that allows only images **signed** by our pipeline (Cosign).
- Images from Docker Hub or unsigned images are rejected, so the pod is never created.

### How do you stop AWS keys from being used in pods?
1. Remove the need for keys: use **Pod Identity** or IRSA.
2. Add a **Kyverno** policy that rejects pods with `AWS_ACCESS_KEY_ID` in env variables.
3. Use secret scanning (gitleaks, Trivy) in CI to catch keys in code and images.

### What is the Kubernetes API server?
**Definition:** The **front door** of the cluster.

- Every request from users, apps and components goes through it.
- It checks **who** you are and **what** you may do.
- It saves the result in **etcd**. Nothing else talks to etcd directly.

### What are the common Kubernetes API actions?
| Action | Meaning |
|---|---|
| `get` / `list` | Read one / many objects |
| `watch` | See changes live |
| `create` | Make a new object |
| `update` / `patch` | Replace the whole object / change some fields |
| `delete` | Remove it |

These are the same words (verbs) used in RBAC Roles.

### In how many ways can you protect a Kubernetes cluster?
**Answer:** In layers.

- Safe images: multi-stage, distroless, scanned and signed.
- A private cluster.
- RBAC and one ServiceAccount per app.
- Security Context: non-root, no extra powers.
- Admission policies: Kyverno, Pod Security.
- Network Policies.
- Secrets in a secrets manager.
- Audit logs and runtime security (Falco).

### Why does Kubernetes need certificates?
**Answer:** Kubernetes parts talk to each other over the network.

- The scheduler, controller manager, kubelets and kube-proxy talk to the API server. The API server talks to etcd and the kubelets.
- Every connection uses **TLS certificates** signed by the cluster's own CA.
- So the traffic is **encrypted**, and nobody can pretend to be a Kubernetes part.

### Which parts use server certificates and which use client certificates?
| Server certificates | Client certificates |
|---|---|
| API server, etcd, kubelet | Scheduler, controller manager, kube-proxy, kubelet, admin users |

The API server is also a **client** when it talks to etcd and the kubelets.

### What is pod priority and a PriorityClass?
**Definition:** Pod priority is a number that says how important a pod is.

- A **PriorityClass** gives a name to that number.
- Pods use it with `priorityClassName`.
- Higher-priority pods are scheduled first. The default is 0.

### What is preemption?
**Definition:** When the cluster is full and an important pod can't start, Kubernetes **removes less important pods** to make room for it.

### Why use pod priority if we have an autoscaler?
**Answer:** The autoscaler can't always add nodes in time.

- It may be at its maximum size or cost limit.
- A new node takes a few minutes.
- Priority makes important pods run **now**, and less important ones wait.

### How do you make sure important pods are never removed?
1. Create a PriorityClass with a high value.
2. Add `priorityClassName` to the Deployment.
3. Set requests equal to limits (**Guaranteed** QoS).
4. Add a **PodDisruptionBudget** and run 2 or more replicas.

### What is a static pod?
**Definition:** A pod started directly by the **kubelet** on one node, from a YAML file in `/etc/kubernetes/manifests`.

- It doesn't need the API server or the scheduler.
- The API server only shows a read-only copy of it.

### Which Kubernetes parts run as static pods, and why?
**Answer:** On a kubeadm cluster: **etcd, kube-apiserver, kube-controller-manager and kube-scheduler**.

- The API server can't create its own pod, so the kubelet starts it from a file.
- The kubelet itself is a normal Linux service (systemd).
- On EKS, AWS runs the control plane for us.

### How would you design a production-grade EKS cluster?
- **Network:** 3 AZs, private worker nodes, load balancer in front, a NAT gateway per AZ.
- **Nodes:** a system node group for add-ons, and Karpenter for apps.
- **Reliability:** many replicas, spread over AZs, PodDisruptionBudgets, probes, HPA.
- **Security:** least-privilege IAM, Pod Identity, RBAC, NetworkPolicies, Secrets Manager, KMS, image scanning, Kyverno.
- **Monitoring:** Prometheus and Grafana (or CloudWatch), central logs, tracing, alerts.
- **Delivery:** Terraform, CI/CD, GitOps with Helm, tested backups and upgrades.

### Why separate system and application node groups?
**Answer:** So important cluster add-ons (CoreDNS, controllers, monitoring) always have room.

- App load can't push them out.
- The system group has a **taint**, so only system pods run there.

### What is a PodDisruptionBudget?
**Definition:** A rule that keeps a minimum number of pods running during **planned** work.

- Planned work: draining a node, upgrades, Karpenter removing nodes.
- It does **not** protect against crashes or node failures.

### What is a KEP?
**Definition:** A KEP (Kubernetes Enhancement Proposal) is the design document for every big change in Kubernetes.

- It explains why, the design, the risks and the test plan.
- A feature moves from **alpha** → **beta** → **stable (GA)**.

---

## Say it with my project

- "In my production-style EKS project (k8s-eks-projects) I build the cluster step by step. Infrastructure with Terraform and secure images are done; next are deploying the app, RBAC and pod hardening."
