# 04 · Kubernetes: external traffic & Ingress

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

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
