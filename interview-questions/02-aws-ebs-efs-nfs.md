# 02 · AWS: EBS vs EFS vs NFS

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

### EBS vs EFS?
**Answer:** EBS is a disk for one server in one AZ. EFS is a shared folder for many servers across all AZs.

| | EBS | EFS |
|---|---|---|
| Type | Block storage (a disk) | File storage (shared folder, NFS) |
| AZ | **Locked to one AZ** | **Multi-AZ** |
| Who can use it | One EC2 in the **same AZ** | Many EC2s in any AZ |
| Kubernetes access mode | RWO | RWX |

- If a pod uses EBS in `eu-north-1a` and that node dies, the pod can restart only on a node in 1a. With no node there, it stays **Pending**.
- With EFS, the pod can move to any AZ and still see the same data.

### EFS vs NFS?
**Answer:** NFS is a protocol (rules for sharing a folder over the network). EFS is AWS's **managed NFS**: same protocol, but AWS runs the server.

| | NFS (self-managed) | Amazon EFS |
|---|---|---|
| Server | You build it on EC2 and edit `/etc/exports` | No server, AWS runs it |
| Size | Fixed, resize by hand | Grows and shrinks automatically |
| If it fails | Storage is down (one server) | Copied across AZs |
| Cost | Cheaper (only EC2 + disk) | Pay per GB, costs more |
| Port | 2049 | 2049 |

- Labs and on-premises: NFS. Production on AWS: EFS.
