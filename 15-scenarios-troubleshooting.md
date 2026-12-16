# 15 · Scenario & Troubleshooting Questions

[← All topics](README.md)

> Answer pattern: **check → find the cause → fix → prevent it next time.**

### A pod is in CrashLoopBackOff. What do you do?
> "`kubectl logs pod --previous` to see why the last run crashed, and `kubectl describe pod` for events and the exit code. Common causes are app errors, a missing ConfigMap or Secret, a wrong command, or OOMKilled (exit 137), in which case I raise the memory limit or fix the leak."

### A pod is stuck in Pending.
> "`kubectl describe pod` → Events. Usually there isn't enough CPU or memory for its requests, a nodeSelector or taint doesn't match, or a PVC isn't bound. Fix the requests, add nodes, or fix the storage."

### ImagePullBackOff?
> "Wrong image name or tag, a private registry without `imagePullSecrets`, or the node has no permission to pull from ECR. I check the exact error in `describe`."

### The Service isn't reaching the pods.
> "`kubectl get endpoints svc`: if it's empty, the selector doesn't match the pod labels, or the pods aren't Ready. Then I check that `targetPort` matches the container port."

### The website shows 502/503 from the load balancer.
> "The load balancer can't reach healthy targets. I check the target group health checks, that the app is listening on the right port, and that the security group allows the LB to reach the targets."

### A server's disk is 100% full.
> "`df -h` to find the full mount, `du -sh /* | sort -h` to find the big folders. Usually it's logs or Docker images. I clean up with log rotation or `docker system prune`, then set alerts and logrotate so it doesn't happen again."

### The app is slow in production.
> "Check the golden signals: latency, errors, traffic, saturation. Look at CPU and memory with `top` or `kubectl top`, DB slow queries, and recent deployments. If a deploy caused it, roll back first, then investigate."

### A deployment broke production. What do you do?
> "Roll back immediately (`kubectl rollout undo`, `helm rollback` or a Git revert with Argo CD) to restore service, then find the root cause, write a blameless postmortem, and add a test or check to the pipeline."

### Terraform says the state is locked.
> "Someone else is running apply, or a previous run crashed. I confirm no one is running it, then use `terraform force-unlock <LOCK_ID>`."

### Someone changed infrastructure manually in the console.
> "`terraform plan` shows the drift. Either apply to bring it back to the code, or update the code if the change was needed. Then restrict console write access."

### The pipeline suddenly takes much longer.
> "Check which step got slower in the logs. Common causes: cache misses, a bigger dependency tree, or no Docker layer caching. Fix the cache key, run jobs in parallel and add path filters."

### Ansible playbook fails on a few hosts only.
> "Read the failed task's error with `-vvv`. Check SSH or Python on those hosts and differences in OS or facts. Rerun only the failed hosts with `--limit @site.retry` or `--limit host`."

### Can't SSH into an EC2 instance.
> "Check the security group allows port 22 from my IP, the instance has a public IP or I go through a bastion, the key and user are correct, and the route table has an IGW. As a fallback, use SSM Session Manager."

### Secrets were pushed to GitHub by mistake.
> "Rotate the secret immediately, because it's compromised. Then remove it from history (git filter-repo), add secret scanning, and move the secret to a secrets manager."

---

## Say it with my project

- **Runner queue:** "After I deleted my self-hosted runner, workflows with `runs-on: self-hosted` piled up 15+ queued runs, even on notes-only pushes. I switched CI to `ubuntu-latest`, made the self-hosted workflow manual-only (`workflow_dispatch`) and added `paths-ignore` for notes."
- **Hop-by-hop debugging:** "In RoboShop I trace failures hop by hop: frontend → Nginx proxy → backend service → database, checking DNS, the security group port and the service status at each step."
