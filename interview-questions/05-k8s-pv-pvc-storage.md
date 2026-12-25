# 05 · Kubernetes: PV, PVC & StorageClass

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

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
- All other Pending reasons, troubleshooting and RCA: [06 · Pod stuck in Pending](06-k8s-pod-pending-rca.md).

### What is static vs dynamic provisioning (StorageClass)?
**Answer:** Static means Ops creates the disk and PV by hand. Dynamic means we only create the PVC, and the **StorageClass** creates the PV automatically.

| Storage | What the StorageClass creates |
|---|---|
| **EBS** | A whole new disk + the PV |
| **EFS** | A new folder (access point) in an **existing** EFS + the PV |
| **NFS** | A new folder on an **existing** NFS server + the PV (needs a provisioner like csi-driver-nfs) |

- The developer still writes the PVC. Only the PV and the storage are automatic.
- For EBS, use `volumeBindingMode: WaitForFirstConsumer` so the disk is made in the same AZ as the pod.
