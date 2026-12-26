# 10 · Kubernetes: autoscaling on EKS (HPA, Karpenter vs Cluster Autoscaler)

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

### Does AWS autoscale the EKS cluster for you?
**Answer:** Only the **control plane**. AWS scales the API server, etcd and scheduler automatically. The **pods** and the **worker nodes** are **not** scaled automatically: you add **HPA** for pods and **Karpenter** (or Cluster Autoscaler) for nodes.

| Part | Who scales it? |
|---|---|
| **Control plane** (API server, etcd, scheduler) | ✅ AWS, automatically |
| **Pods** | ❌ You add **HPA** (Horizontal Pod Autoscaler) |
| **Worker nodes** (EC2) | ❌ You add **Karpenter** or **Cluster Autoscaler** |

- A managed node group with `min = 2, max = 4` does **not** grow by itself. Min/max are only **limits**.
- Something must watch the cluster and decide *"we need another node"*. That's Karpenter's job.

> **One-liner:** "AWS scales the EKS control plane, not the worker nodes. HPA scales pods, Karpenter scales nodes."

### How do HPA and Karpenter work together?
**Answer:** HPA adds **pods** when CPU is high. When the new pods don't fit, they go **Pending**. Karpenter sees the Pending pods and adds a **node**. When load drops, it all goes back down.

```
Traffic goes up
   ▼
HPA: "CPU is high" → 2 backend pods become 6            (scales PODS)
   ▼
New pods are Pending: "Insufficient cpu", no room on the nodes
   ▼
Karpenter sees Pending pods → launches a new EC2 (~1 min)  (scales NODES)
   ▼
Pods get scheduled on the new node ✅

Traffic goes down → HPA removes pods → node is empty → Karpenter deletes it 💰
```

| Tool | Scales | Trigger |
|---|---|---|
| **HPA** | Pods (replicas) | CPU / memory / custom metrics above target |
| **Karpenter** | Nodes (EC2) | Pods **Pending** because they don't fit |

> **Analogy:** HPA = calling more waiters when the restaurant is busy. Karpenter = opening more tables when the waiters have no room to serve.

### What is Karpenter?
**Definition:** **Karpenter** is an open-source **node autoscaler** for Kubernetes (made by AWS). It watches for Pending pods and launches the **right-sized EC2** for them.

1. **Watches Pending pods** that don't fit on any node.
2. **Picks the best EC2 size** for them (small, large, Spot or On-Demand) and launches it directly.
3. **Consolidation:** removes empty nodes and moves pods to fewer or cheaper nodes, to save money.

### Why do we need Karpenter if we have Cluster Autoscaler?
**Answer:** We **don't use both**. They do the same job (add and remove nodes), so you pick **one**. On EKS we pick Karpenter because Cluster Autoscaler can only grow the **node groups you created**, with their **fixed machine type**.

**The problem with Cluster Autoscaler:**

```
Node group "app": m7i-flex.large (2 CPU), min 2, max 4
Pod needs 6 CPU → doesn't fit on a 2-CPU machine
Cluster Autoscaler: "I can only add more m7i-flex.large..." → pod stays Pending ❌
Fix: YOU create another node group with bigger machines 😩
```

**Karpenter fixes it:**

```
Pod needs 6 CPU → Karpenter: "I'll launch an EC2 that fits" → e.g. an 8-CPU machine ✅
```

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| **Machine type** | Only the type set in the node group | **Picks the best size** for the pending pods |
| **Setup** | Many node groups (small, big, GPU, Spot...) | One **NodePool** with a list of allowed types |
| **Speed** | Slower: changes the Auto Scaling Group → ASG launches EC2 | **Faster:** calls EC2 directly |
| **Saving money** | Removes empty nodes only | **Consolidation:** also moves pods to fewer/cheaper nodes |
| **Spot** | Needs separate Spot node groups | Built in: mixes Spot + On-Demand, handles Spot interruptions |
| **Works on** | Any cloud | AWS mainly (Azure support is newer) |

**When Cluster Autoscaler is still fine:**
- Small, steady apps that always use the same machine size
- Multi-cloud, where you want one tool everywhere
- A company that already runs it without problems

> **One-liner:** "Cluster Autoscaler can only scale the node groups you defined, with fixed instance types. Karpenter looks at the pending pods and launches the right-sized EC2 directly, so it's faster. It also mixes Spot and On-Demand and consolidates underused nodes to save cost. So on EKS we use Karpenter **instead of** Cluster Autoscaler, not together."

## Other Questions

### In your project, why is there still a fixed node group if Karpenter adds nodes?
**Answer:** Karpenter is itself a pod. It can't run on nodes it creates itself, because it has to be running **before** it can add any. So a small **fixed system node group** (managed node group) runs Karpenter and the other cluster tools, and Karpenter adds the extra **app** capacity.

```
System node group (managed, fixed 2 nodes) → cluster tools, incl. Karpenter itself
App capacity → Karpenter adds right-sized nodes (incl. Spot) when app pods are Pending
```

### What is EKS Auto Mode?
**Answer:** A newer EKS option where **AWS runs the node autoscaling for you** (Karpenter-style), plus core add-ons. You don't install Karpenter yourself. In a learning project we install Karpenter by hand so we understand how it works.

### Karpenter launched no node and the pod is still Pending. What do you check?
**Answer:**
1. `kubectl describe pod <pod>`: read the **FailedScheduling** event (see [06 · Pod Pending](06-k8s-pod-pending-rca.md)).
2. `kubectl logs -n kube-system deploy/karpenter`: Karpenter's own reason (no allowed instance type fits, IAM error, NodePool **limit** reached).
3. Check the **NodePool**: do its requirements (instance types, zones, Spot/On-Demand) allow a node that fits the pod? Does the pod's toleration match the NodePool taints?

## 🧠 Quick revision

| Question | Short answer |
|---|---|
| Does AWS autoscale EKS? | Only the control plane, not the nodes |
| HPA scales? | Pods |
| Karpenter scales? | Nodes (EC2) |
| Karpenter's trigger? | Pending pods that don't fit |
| Karpenter vs Cluster Autoscaler? | Use one. Karpenter picks the EC2 size, is faster, has Spot + consolidation |
| Why keep a fixed node group? | Karpenter needs nodes to run on before it can add nodes |
