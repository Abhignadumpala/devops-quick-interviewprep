# DevOps Quick Interview Prep

Short answers in simple English for **quick revision before an interview**. Each question has a **Definition** (or short answer) and 2–3 bullets, or a small table for "X vs Y" questions.

- **⭐ Very Important (asked in class):** questions from my classes. Read these first.
- **Other Questions:** more common interview questions.

> **Tip:** interviewers almost always follow up with **"why?"** or **"where did you use it?"**. Every file ends with **Say it with my project**: real examples from my labs to back up the answer.

| # | Topic | Covers |
|---|---|---|
| 01 | [DevOps basics](01-devops-basics.md) | DevOps, SDLC, Agile, CI/CD, IaC, shift-left |
| 02 | [Linux](02-linux.md) | Kernel, permissions, processes, services, disks, logs |
| 03 | [Networking](03-networking.md) | OSI, TCP/UDP, DNS, HTTP(S), ports, CIDR, load balancers |
| 04 | [Git](04-git.md) | Commit, branch, merge vs rebase, conflicts, reset vs revert |
| 05 | [Shell scripting](05-shell-scripting.md) | Shebang, variables, exit codes, functions, `set -e`, idempotency |
| 06 | [AWS](06-aws.md) | EC2, VPC, subnets, SG vs NACL, IAM, S3, ALB vs NLB vs API Gateway, EBS vs EFS vs NFS, Auto Scaling, Route 53 |
| 07 | [Terraform](07-terraform.md) | IaC, state, providers, modules, workspaces, drift |
| 08 | [Ansible](08-ansible.md) | Agentless, inventory, playbooks, roles, idempotency, Vault |
| 09 | [Docker](09-docker.md) | Image, container, Dockerfile, layers, multi-stage, lightweight base images, networks, volumes, Compose |
| 10 | [Kubernetes](10-kubernetes.md) | Architecture, pod, sidecar, probes, external traffic to pods, Ingress rules, PV/PVC binding, StorageClass, Karpenter, service mesh |
| 11 | [CI/CD: Jenkins & GitHub Actions](11-cicd-jenkins-github-actions.md) | Pipelines, agents/runners, triggers, matrix, caching, secrets |
| 12 | [Helm, Argo CD & GitOps](12-helm-argocd-gitops.md) | Charts, values, releases, GitOps, sync, drift |
| 13 | [Monitoring & observability](13-monitoring-logging.md) | OpenTelemetry, Prometheus, Grafana, ELK, CloudWatch, SLI/SLO |
| 14 | [DevSecOps](14-devsecops.md) | SAST/SCA, supply chain, image signing, 4C's, Falco, secrets |
| 15 | [Scenario & troubleshooting](15-scenarios-troubleshooting.md) | CrashLoopBackOff, ImagePullBackOff, Pending pods (reasons + RCA), 502/503, API server down, disk full |
| 16 | [Kubernetes security](16-kubernetes-security.md) | RBAC, ServiceAccounts, Pod Identity, Security Context, certificates, pod priority, production EKS |
| 17 | [Disaster recovery & migration](17-disaster-recovery-migration.md) | 4 DR strategies, RTO/RPO, 6 R's of migration |

**Full notes** (step-by-step labs): [devops-notes](https://github.com/Abhignadumpala/devops-notes)
