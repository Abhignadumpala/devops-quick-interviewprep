# 06 · Kubernetes: pod stuck in Pending (reasons, troubleshooting, RCA)

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

### A pod is stuck in Pending. What are the reasons, how do you troubleshoot, and how do you stop it happening again?
**Answer:** Pending means the scheduler **can't find a node** for the pod, so no container has started. The reason is always written in the pod's **Events**.

**Reasons**

| Event message (in `kubectl describe pod`) | Reason | Fix |
|---|---|---|
| `Insufficient cpu` / `Insufficient memory` | Pod **requests** more than any node has free | Lower the requests, or add nodes |
| `no nodes available` / nodes `NotReady` | No healthy nodes, or the autoscaler hit its **max size** | Fix the nodes, raise the node group max |
| `had untolerated taint` | Node has a taint the pod doesn't tolerate | Add a toleration, or use another node |
| `didn't match Pod's node affinity/selector` | `nodeSelector` / affinity label not on any node | Fix the label or the selector |
| `didn't match pod anti-affinity` / topology spread | Rules can't be met with the current nodes | Add nodes or relax the rules |
| `persistentvolumeclaim "x" not found` / `unbound immediate PersistentVolumeClaims` | PVC missing, in the wrong namespace, or not Bound | Fix the PVC (see below) |
| `volume node affinity conflict` | EBS disk is in another AZ than the free nodes | Node in that AZ, or `WaitForFirstConsumer` |
| `Too many pods` | Node reached its max pods (on EKS, the IP limit of the VPC CNI) | Bigger nodes, more nodes, or prefix delegation |
| `didn't have free ports` | `hostPort` already used on the node | Remove `hostPort` or use another node |

**Troubleshoot step by step**

1. `kubectl get pod <pod> -o wide`: if **NODE is `<none>`**, the pod was never scheduled.
2. `kubectl describe pod <pod> -n <ns>`: read the **FailedScheduling** event. It tells you the reason, e.g. `0/3 nodes are available: 3 Insufficient memory`.
3. Then check that area:
   - **Resources:** `kubectl describe nodes` (look at *Allocated resources*) and `kubectl top nodes`.
   - **Nodes:** `kubectl get nodes`, plus Cluster Autoscaler or Karpenter logs.
   - **Taints / labels:** `kubectl describe node <node> | grep -i taint`, `kubectl get nodes --show-labels`.
   - **Storage:** `kubectl get pvc -n <ns>` (must be **Bound**), `kubectl get pv`.
4. Fix it, then check the pod becomes **Running**.

**Could it be the PVC?** Yes, that's a common one. Check that the PVC is in the **same namespace** as the pod, `claimName` is spelled right, the status is **Bound**, and the access mode, size and storageClassName match the PV.

**Not Pending:** if the pod shows `ContainerCreating` or `ImagePullBackOff`, it **was** scheduled. The problem is the volume mount or the image, not the scheduler.

**RCA: how I make sure it doesn't happen again**

1. **Write the RCA:** what happened, impact (which app, how long), **root cause** (ask "why?" until the real reason, e.g. "requests were copied from another app and set too high"), the fix, and prevention steps.
2. **Prevent it:**
   - **Right-size requests** using real usage from Prometheus/`kubectl top` (or VPA recommendations).
   - **Autoscaling:** Cluster Autoscaler or Karpenter, with a node group **max size** that leaves room.
   - **Alert early:** an alert when a pod is Pending for more than 5 minutes (`kube_pod_status_phase{phase="Pending"} > 0`).
   - **Check manifests in CI:** policies (Kyverno/OPA) that require requests/limits, and a **LimitRange** for default values.
   - **Storage:** `volumeBindingMode: WaitForFirstConsumer` for EBS, and nodes in **multiple AZs**.
   - **Runbook:** write the steps above so anyone on call can fix it fast.

**Interview one-liner:**
> "Pending means the scheduler can't place the pod. I run `kubectl describe pod` and read the FailedScheduling event. It's usually not enough CPU or memory, a taint or node selector mismatch, or a PVC that isn't bound. I fix that cause, then write an RCA and prevent it with right-sized requests, an autoscaler with enough room, an alert on Pending pods, and policy checks in CI."
