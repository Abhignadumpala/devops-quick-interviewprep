# 10 · Kubernetes

[← All topics](README.md)

> Security questions (RBAC, ServiceAccounts, Pod Identity, certificates) are in [16 · Kubernetes Security](16-kubernetes-security.md). Troubleshooting is in [15 · Scenarios](15-scenarios-troubleshooting.md).

## ⭐ Very Important (asked in class)

### In a sidecar, the app writes logs in container 1. How does container 2 get them? Do containers in one pod share files automatically?
**Answer:** No. The network is shared automatically, but files are not.

- **Network:** shared by default. Same IP, so they talk on `localhost`.
- **Files:** not shared. Each container has its own files from its own image.
- **To share logs:** add a volume (usually `emptyDir`) to the pod and mount it in **both** containers. The app writes the log there, and the sidecar reads the same file and sends it out.

| What | Shared automatically? |
|---|---|
| Network (IP, localhost) | ✅ Yes |
| Files | ❌ No, only with a shared volume |

### How do you see the logs of two containers in one pod?
**Answer:** Add the container name with `-c`.

- App: `kubectl logs mypod -c nginx`.
- Sidecar: `kubectl logs mypod -c fluentd`.
- All containers: `--all-containers`. Logs of a crashed container: `--previous`.

### What is a liveness probe?
**Definition:** A liveness probe checks again and again if the app is still alive.

- If the app stops answering, Kubernetes **restarts** the container.
- It's self-healing for the app.

### What happens when a liveness probe fails?
- After it fails a few times in a row (`failureThreshold`), the kubelet restarts the container.
- The RESTARTS count goes up.
- If it keeps failing, Kubernetes waits longer between restarts and the pod shows **CrashLoopBackOff**.

### What are the 3 ways a probe can check the app?
| Type | Checks | Healthy when |
|---|---|---|
| **HTTP** | A web path, like `/health` | Answer is 200–399 |
| **TCP** | A port | The port accepts connections |
| **EXEC** | A command inside the container | Exit code is 0 |

### What is a readiness probe?
**Definition:** A readiness probe checks if the pod is ready to receive users' traffic.

- If it fails, the pod is **removed from the Service**, so no traffic goes to it.
- The pod is **not restarted**.
- When the check passes again, traffic comes back.

### What is a startup probe?
**Definition:** The first probe. It waits until a slow app has finished starting.

- Until it passes, liveness and readiness don't run.
- So Kubernetes doesn't restart a slow app while it's still booting.
- Used for big Java or Spring Boot apps.

### Startup vs liveness vs readiness?
| Probe | Question | When it fails |
|---|---|---|
| **Startup** | Has the app finished starting? | Restart |
| **Liveness** | Is the app still alive? | Restart |
| **Readiness** | Is it ready for traffic? | No traffic, **no restart** |

### How do you know which probe is failing from `kubectl get pods`?
| You see | Failing probe |
|---|---|
| `0/1`, RESTARTS going up, or CrashLoopBackOff | Liveness or startup |
| `0/1 Running`, no new restarts | Readiness |

Confirm with `kubectl describe pod`: the events say which probe failed.

### Karpenter vs Cluster Autoscaler?
| Cluster Autoscaler | Karpenter |
|---|---|
| Adds nodes slowly | Adds nodes in about 30–60 seconds |
| Only the one fixed server type of a node group | Looks at the waiting pods and launches the **right size** of server |
| Doesn't optimize cost much | Removes or replaces nodes that aren't used much, uses Spot |

### What is a service mesh?
**Definition:** A service mesh is a layer that secures and manages the traffic between microservices.

- It adds a **sidecar proxy** to every pod.
- The proxy does encryption (mTLS), routing, retries and metrics.
- No change to the app code.

### Why use a service mesh?
**Answer:** With many microservices, every call between services needs the same things.

- Encryption, access control, retries, timeouts and metrics.
- Writing that into every app is hard and not consistent.
- The mesh does it the same way for all services.

### What is a sidecar proxy?
**Definition:** A proxy container, like **Envoy** in Istio, that runs next to the app in the same pod.

- All the pod's traffic goes through it.
- It encrypts, routes, retries and measures every call.
- The app just calls `http://service` as normal.

### What is Istio and its main parts?
**Definition:** Istio is the most popular service mesh.

- **Data plane:** the Envoy sidecars in the pods. They carry the traffic.
- **Control plane:** `istiod`. It sends the rules to the proxies and gives out certificates for encryption.

### How does a service mesh secure traffic between services?
- `istiod` gives each pod a short-lived certificate, based on its ServiceAccount, and renews it automatically.
- Both sides check each other's certificate (**mutual TLS**), so traffic is encrypted and both are verified.
- Policies control which service can call which.

### When should you NOT use a service mesh?
**Answer:** When there are only a few services.

- NetworkPolicy and Ingress are enough.
- A mesh adds delay and uses more CPU and memory in every pod.
- It adds new things that can break and takes time to learn.

### How does external traffic reach pods inside your cluster?
**Answer:** Only a load balancer in the public subnet is open to the internet. It forwards traffic to the pods in private subnets.

1. **LoadBalancer Service:** AWS creates a load balancer in the public subnet. It sends traffic to the **NodePort** on the worker nodes, and **kube-proxy** sends it to a healthy pod.
2. **Ingress + AWS Load Balancer Controller** (used in production): **one ALB** routes by path or host (`/cart` → cart, `/user` → user). In **IP mode**, it sends traffic **straight to the pod IPs**.
3. **Security:** the node security group allows traffic only from the load balancer. The NAT Gateway is for **outbound** traffic only (image pulls, updates).

```
 User ─► Route 53 ─► ALB (public subnet) ─► Ingress rules ─► Service ─► Pod (private subnet)
```

- **ClusterIP is not a stop on this path.** It's only for traffic inside the cluster (like cart → catalogue).
- **Instance mode:** ALB → NodePort → pod. **IP mode:** ALB → pod IP directly (fewer hops).

### What are Ingress rules?
**Definition:** The "if the URL looks like this, send it to that Service" lines inside an Ingress.

| Type | Example |
|---|---|
| **Path-based** | `roboshop.com/cart` → cart, `roboshop.com/user` → user |
| **Host-based** | `api.roboshop.com` → api, `shop.roboshop.com` → frontend |

- The AWS Load Balancer Controller reads the Ingress and creates **one ALB** with these rules.
- With `target-type: ip`, the ALB uses the Service only to **find the pod IPs**, then sends traffic directly to the pods.

### LoadBalancer Service vs Ingress?
| LoadBalancer Service | Ingress |
|---|---|
| 1 load balancer **per service** (costly) | **1 ALB** for many services |
| No URL routing | Path and host routing |
| HTTPS on every LB | HTTPS in one place (ACM on the ALB) |

### What is `externalTrafficPolicy`?
**Answer:** It decides what a node does when it has no matching pod.

| Setting | What happens | Client IP |
|---|---|---|
| `Cluster` (default) | Node can forward to a pod on another node (extra hop) | Hidden ❌ |
| `Local` | Node sends only to its own pods | Kept ✅ |

### Why do we keep storage outside the cluster? Why PV and PVC?
**Answer:** Pods and nodes are ephemeral. If data lives inside a pod or node, it's lost when they die. So we create storage outside the cluster (EBS, NFS/EFS) and bring it in with PV and PVC.

- **PV (PersistentVolume):** the external storage inside Kubernetes. It defines capacity, access mode, backend (NFS server IP + path, or EBS volume ID) and reclaim policy. Cluster-wide, usually made by Ops.
- **PVC (PersistentVolumeClaim):** the app's request for storage ("I need 5Gi with RWX"). It lives in a namespace, made by the developer.
- Kubernetes can't use NFS/EBS directly. PV and PVC are the bridge.

```
 Pod ─► PVC ─► PV ─► NFS / EFS (outside the cluster)
```

- **One line:** EFS is storage created outside the cluster. PV brings it into the cluster. PVC gives it to the pod.

### How do a PV and a PVC bind?
**Answer:** The PVC asks, Kubernetes finds a matching PV, and both become **Bound**.

- ✅ **Access modes** match (e.g. both RWX).
- ✅ The PV has **at least** the storage the PVC asks for (a 5Gi PVC can bind to a 10Gi PV, not a 2Gi one).
- ✅ **storageClassName** matches. One PV binds to one PVC.

Then the pod uses the PVC:

- ✅ `claimName` in the pod/MongoDB YAML = the PVC's `metadata.name`.
- ✅ The pod is in the **same namespace** as the PVC.

| Access mode | Meaning | Used by |
|---|---|---|
| RWO | One node reads and writes | EBS |
| ROX | Many nodes, read-only | |
| RWX | Many nodes read and write | NFS / EFS |
| RWOP | Only one pod | |

### A pod is stuck in Pending with no container running. Could it be the PVC?
**Answer:** Yes. A missing or unbound PVC is a common reason.

1. `kubectl describe pod <pod> -n <ns>`: look for `persistentvolumeclaim "x" not found` or `pod has unbound immediate PersistentVolumeClaims`.
2. `kubectl get pvc -n <ns>`: the status must be **Bound**.
3. Check: the PVC is in the **same namespace** as the pod, `claimName` is spelled right, and the access mode, size and storageClassName match the PV.

- If the pod is stuck in **ContainerCreating** instead, the PVC is bound but the **mount fails**. Check that nodes can reach NFS/EFS (security group, port 2049).
- All other Pending reasons, troubleshooting and RCA: [15 · Scenarios](15-scenarios-troubleshooting.md#a-pod-is-stuck-in-pending-what-are-the-reasons-how-do-you-troubleshoot-and-how-do-you-stop-it-happening-again).

### What is static vs dynamic provisioning (StorageClass)?
**Answer:** Static means Ops creates the disk and PV by hand. Dynamic means we only create the PVC, and the **StorageClass** creates the PV automatically.

| Storage | What the StorageClass creates |
|---|---|
| **EBS** | A whole new disk + the PV |
| **EFS** | A new folder (access point) in an **existing** EFS + the PV |
| **NFS** | A new folder on an **existing** NFS server + the PV (needs a provisioner like csi-driver-nfs) |

- The developer still writes the PVC. Only the PV and the storage are automatic.
- For EBS, use `volumeBindingMode: WaitForFirstConsumer` so the disk is made in the same AZ as the pod.

## Other Questions

### What is Kubernetes (K8s)?
**Definition:** Kubernetes is a free tool that runs and manages containers on many servers together.

- It decides where each container runs.
- It restarts containers that crash (**self-healing**).
- It adds more copies when traffic grows and updates apps without downtime.

### Explain Kubernetes architecture.
**Answer:** Two parts: the **control plane** (the brain) and the **worker nodes** (where apps run).

| Control plane | Job |
|---|---|
| API server | The front door; every request goes through it |
| etcd | The database of the cluster |
| Scheduler | Chooses a node for each pod |
| Controller manager | Keeps everything as we asked |

| Worker node | Job |
|---|---|
| kubelet | Starts the pods on the node |
| kube-proxy | Networking for Services |
| Container runtime (containerd) | Runs the containers |

### What happens when you run `kubectl apply`?
1. kubectl sends the YAML to the **API server**.
2. The API server checks it and saves it in **etcd**.
3. The **scheduler** chooses a node.
4. The **kubelet** on that node starts the container.

### What is a pod?
**Definition:** A pod is the smallest unit we can deploy in Kubernetes.

- It has one or more containers.
- The containers share the same network (one IP) and can share storage.
- They always run on the same node.

### What is a multi-container pod?
**Definition:** A multi-container pod runs two or more containers in the same pod. They share the same network (one IP, they talk on `localhost`) and can share storage (volumes). The helper container next to the main app is called a **sidecar**.

- The main container runs the app (nginx).
- The sidecar does a side job: sends logs to another place (ELK, CloudWatch), works as a proxy (Istio's Envoy), or renews certificates.
- Both start and stop together and always run on the same node.

### What is a sidecar?
**Definition:** A sidecar is a small helper container that runs in the same pod as the main app.

- It does a side job, like sending the app's logs out or handling the app's network traffic (Envoy proxy).
- It uses the same network as the app, so they talk on `localhost`.
- It can read the app's files only if we add a shared volume.

### ReplicaSet vs Deployment?
| ReplicaSet | Deployment |
|---|---|
| Keeps a fixed number of the same pods running | Manages ReplicaSets |
| No updates | Adds rolling updates and rollback |

In real projects we always create **Deployments**.

### What is a Service? What types are there?
**Definition:** A Service gives pods a fixed name and IP and shares traffic between them.

- Pods get a new IP every time they restart, so we can't use pod IPs.
- The Service finds its pods **by label**.

| Type | Who can reach it |
|---|---|
| **ClusterIP** (default) | Only inside the cluster |
| **NodePort** | Outside, through a port on every node |
| **LoadBalancer** | The internet, through a cloud load balancer |

### What is Ingress?
**Definition:** Ingress is a set of rules that send outside web traffic to the right Service, by domain name or path.

- An **Ingress controller**, like the AWS Load Balancer Controller, makes it work.
- One load balancer can serve many apps.

### Labels vs annotations?
| Labels | Annotations |
|---|---|
| Tags like `app: nginx` | Extra information, like a build URL |
| Used to **find** pods (selectors) | **Not** used to find pods |

### ConfigMap vs Secret?
| ConfigMap | Secret |
|---|---|
| Normal settings (DB host, log level) | Passwords and keys |
| Plain text | Only base64-encoded, **not encrypted** |

In production we turn on encryption or use AWS Secrets Manager.

### Requests vs limits?
| Request | Limit |
|---|---|
| **Minimum** CPU and memory saved for the container | **Maximum** it can use |
| Used by the scheduler to choose a node | Too much CPU → slowed down; too much memory → **OOMKilled** |

### What is a namespace?
**Definition:** A namespace is a separate space inside one cluster, for one team or project.

- Each namespace can have its own access rules and resource limits.

### StatefulSet vs Deployment?
| Deployment | StatefulSet |
|---|---|
| All pods are the same and can be replaced | Each pod has a fixed name: `mysql-0`, `mysql-1` |
| Shared or no disk | Each pod has its own disk |
| Web apps, APIs | Databases |

### What is a DaemonSet?
**Definition:** A DaemonSet runs one copy of a pod on **every node**.

- Used for log agents and monitoring agents.

### PV, PVC and StorageClass?
| Object | Meaning |
|---|---|
| **PersistentVolume (PV)** | The real disk, like an EBS volume |
| **PersistentVolumeClaim (PVC)** | A pod asking for a disk |
| **StorageClass** | Creates the disk automatically when a PVC asks |

### What is HPA?
**Definition:** The Horizontal Pod Autoscaler adds or removes pod copies based on CPU or memory.

- When there's no room for new pods, **Cluster Autoscaler** or **Karpenter** adds nodes.

### Taints and tolerations vs node affinity?
| Taint + toleration | Node affinity |
|---|---|
| A taint **keeps pods away** from a node | **Pulls** a pod to nodes with certain labels |
| Only pods with a matching toleration can run there | Example: run only on `t3.large` nodes |

### Rolling update vs blue-green vs canary?
| Strategy | How it works |
|---|---|
| **Rolling update** (default) | Replaces old pods a few at a time |
| **Blue-green** | Runs the new version next to the old one, then moves all traffic at once |
| **Canary** | Sends a small part of traffic, like 10%, to the new version first |

### How do you roll back a Deployment?
- `kubectl rollout undo deployment/app`.
- See old versions with `kubectl rollout history deployment/app`.

---

## Say it with my project

- "I created EKS clusters from a workstation with `eksctl` and a YAML file, using Spot nodes. Then I worked with pods, Services, ConfigMaps, Secrets and ReplicaSets on it."
- "In my production-style EKS project I'm building the cluster with Terraform in `eu-north-1`, step by step."
