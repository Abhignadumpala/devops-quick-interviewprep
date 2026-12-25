# 15 · Scenario & Troubleshooting Questions

[← All topics](README.md)

> How to answer: **check → find the cause → fix → stop it happening again.**

## ⭐ Very Important (asked in class)

### What is CrashLoopBackOff, and when do we get it?
**Definition:** The container starts, crashes, starts again, crashes again. Kubernetes waits longer before each restart: 10s, 20s, 40s… up to 5 minutes.

- It's a **symptom**, not the cause.
- It happens only when the container **starts and then stops**.

| Common cause | Sign |
|---|---|
| App error | Exit code 1 |
| Missing env variable or wrong config | Error in the logs |
| Database not reachable (app stops) | Connection error in the logs |
| Wrong command | Exit code 127 or 126 |
| Process ends at once | Exit code 0 |
| Out of memory | **OOMKilled**, exit code 137 |
| Liveness probe failing | `Liveness probe failed` in events |

**Not** CrashLoopBackOff: image pull errors, a missing ConfigMap or Secret (CreateContainerConfigError), Pending pods, and failing readiness probes.

### How do you troubleshoot CrashLoopBackOff?
1. `kubectl describe pod <pod>`: read the reason, exit code and events.
2. `kubectl logs <pod> --previous`: logs of the container that crashed.
3. `kubectl get events --sort-by=.lastTimestamp`.
4. Fix the cause: config, command, memory limit, probe or code.

### Other than probes, what causes CrashLoopBackOff?
- Missing env variable or wrong config.
- Database not reachable.
- App code error.
- OOMKilled (exit 137) or wrong command (exit 127).
- No long-running process (exit 0).
- Permission denied, missing file or volume, port already used, wrong CPU type (architecture).

### CrashLoopBackOff vs ImagePullBackOff vs CreateContainerConfigError?
| Error | Meaning |
|---|---|
| **CrashLoopBackOff** | The container starts and keeps crashing |
| **ImagePullBackOff** | The image can't be downloaded; the container never starts |
| **CreateContainerConfigError** | A ConfigMap or Secret is missing; the container never starts |

### What is ImagePullBackOff and how do you fix it?
**Definition:** Kubernetes can't download the image and keeps trying again.

- **Causes:** wrong image name or tag, private registry without `imagePullSecrets`, node has no permission for ECR, Docker Hub limit (429), no internet/NAT, wrong CPU type.
- **Check:** `kubectl describe pod` shows the exact `Failed to pull image` error.
- **Fix:** correct the name or tag, add credentials or permissions, or fix the network.

### You get 502 or 503 at the Ingress. What's the difference?
| 503 Service Unavailable | 502 Bad Gateway |
|---|---|
| No healthy pod behind the Service | Reached the pod, but got a bad answer |
| Wrong Service selector (0 endpoints), readiness failing, 0 replicas | Wrong `targetPort`, or HTTP vs HTTPS mismatch |

**Check:** `kubectl get endpoints`, `kubectl get pods --show-labels`, the Service ports, and `curl` the Service from a pod inside the cluster.

### What happens if you give a wrong selector?
| In a Deployment | In a Service |
|---|---|
| The API server **rejects** it | Accepted, but finds **no pods** |
| | 0 endpoints → calls fail → Ingress gives 503 |

**Fix:** make the selector the same as the pod labels; check with `kubectl get endpoints`.

### The API server is down and kubectl doesn't work. How do you fix it?
**Answer:** kubectl talks only to the API server, but the pods keep running. So I work directly on the control plane node.

1. SSH to the control plane node.
2. `systemctl status kubelet` and `journalctl -u kubelet`.
3. `crictl ps -a` to find the kube-apiserver and etcd containers; `crictl logs` to see why they fail.
4. Common causes: broken file in `/etc/kubernetes/manifests`, etcd down, expired certificates (`kubeadm certs check-expiration`), full disk.
5. After the fix, check port 6443 and `kubectl get nodes`.

### What is crictl and when do you use it?
**Definition:** `crictl` is a command that talks **directly to the container runtime** (containerd), not to the API server.

- We use it on a node when the API server is down.
- Commands: `crictl pods`, `crictl ps -a`, `crictl logs`, `crictl exec`.
- With containerd, `docker ps` shows nothing, so we use `crictl`.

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

## Other Questions

### The Service doesn't reach the pods.
1. `kubectl get endpoints <svc>`: if it's empty, the selector doesn't match the pod labels, or the pods aren't Ready.
2. Check that `targetPort` is the container's port.

### The website shows 502/503 from the AWS load balancer.
**Answer:** The load balancer can't reach a healthy server.

- Check the target group **health checks**.
- Check the app listens on the right **port**.
- Check the **security group** allows the load balancer to reach the servers.

### A server's disk is 100% full.
1. `df -h` to find the full disk.
2. `du -sh /* | sort -h` to find the big folders. Usually logs or Docker images.
3. Clean up: rotate logs, `docker system prune`.
4. Prevent it: set up `logrotate` and a disk alert.

### The app is slow in production.
1. Check the golden signals: latency, errors, traffic, saturation.
2. Check CPU and memory: `top` or `kubectl top pods`.
3. Check slow database queries and recent deployments.
4. If a new deploy caused it, **roll back first**, then investigate.

### A deployment broke production.
1. **Roll back** at once: `kubectl rollout undo`, `helm rollback`, or revert the Git commit with Argo CD.
2. Find the root cause.
3. Write a **blameless postmortem** (what happened and how to stop it, without blaming people).
4. Add a test or check to the pipeline.

### Terraform says the state is locked.
- Someone else is running `apply`, or an earlier run crashed.
- Make sure nobody is running it.
- Then `terraform force-unlock <LOCK_ID>`.

### Someone changed infrastructure by hand in the console.
- `terraform plan` shows the difference (drift).
- Apply to go back to the code, or update the code if the change was needed.
- Limit who can change things in the console.

### The pipeline suddenly takes much longer.
- Find which step got slower in the logs.
- Common causes: cache not working, more dependencies, no Docker layer cache.
- Fix the cache key, run jobs in parallel, add path filters.

### An Ansible playbook fails on only a few servers.
- Run with `-vvv` to see the full error.
- Check SSH and Python on those servers, and OS differences.
- Run again only on the failed servers: `--limit <host>`.

### You can't SSH into an EC2 server.
- Security group allows port 22 from my IP?
- Server has a public IP, or am I going through the bastion?
- Right key and right user (`ec2-user`)?
- Route table has an Internet Gateway?
- Backup option: **SSM Session Manager**.

### Secrets were pushed to GitHub by mistake.
1. **Change (rotate) the secret at once**; it's no longer secret.
2. Remove it from Git history.
3. Add secret scanning and move the secret to a secrets manager.

---

## Say it with my project

- **Runner queue:** "After I deleted my self-hosted runner, workflows with `runs-on: self-hosted` piled up 15+ queued runs, even on notes-only pushes. I switched CI to `ubuntu-latest`, made the self-hosted workflow manual-only (`workflow_dispatch`) and added `paths-ignore` for notes."
- **Step-by-step debugging:** "In RoboShop I find failures step by step: frontend → Nginx proxy → backend service → database. At each step I check DNS, the security group port and whether the service is running."
