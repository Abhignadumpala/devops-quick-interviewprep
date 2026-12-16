# 14 · DevSecOps

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### SAST vs SCA vs secret scanning?
| Scan | Checks | Tools |
|---|---|---|
| **SAST** | **Our own code** for unsafe patterns | CodeQL, SonarQube, Semgrep |
| **SCA** | **Third-party libraries** for known problems (CVEs) | Dependabot, Snyk, Trivy |
| **Secret scanning** | Passwords and keys pushed to Git | GitHub secret scanning, gitleaks |

### What is a multi-stage Docker build and why use it?
**Definition:** A Dockerfile with more than one `FROM`.

- One stage builds the app with all the tools.
- The last stage copies only the result into a small image.
- The image is smaller, faster to download and has fewer security problems.

### What is a distroless image?
**Definition:** An image with **only** the app and what it needs to run. No shell, no package manager.

- The smallest and safest option.
- An attacker can't easily run commands.
- Fewer packages means fewer CVEs.

### What is software supply chain security?
**Definition:** Making sure only trusted, checked and safe images run in the cluster.

1. **Build** trusted images.
2. **Inspect** them: make an SBOM and scan with Trivy.
3. **Sign** them with Cosign.
4. **Enforce** with policies: Kyverno blocks unsigned or untrusted images.

### How do you make sure only signed images run in your cluster?
1. In CI, scan the image with Trivy.
2. If it passes, **sign** it with **Cosign**.
3. Install **Kyverno** with a `verifyImages` policy that has our public key.
4. Kyverno checks every new pod: signed by us = allowed; not signed = **blocked**.

### What are the 4C's of cloud native security?
**Definition:** 4 layers to protect: **Cloud, Cluster, Container, Code**. Each layer wraps the next.

| Layer | How we protect it |
|---|---|
| **Cloud** | VPC, WAF, IAM, KMS, Secrets Manager, CloudTrail |
| **Cluster** | RBAC, NetworkPolicy, Pod Identity, Kyverno, encrypted Secrets |
| **Container** | Trivy scans, non-root, security context |
| **Code** | SAST (CodeQL), SCA, secret scanning, image signing |

### What is Falco?
**Definition:** Falco is a security tool that watches containers and nodes **while they run**.

- It watches system calls (what programs do in Linux).
- It sends an alert for suspicious actions, like a shell opened inside a container.

### How does Falco work?
- It runs as a **DaemonSet** (one pod on every node).
- It reads system calls with **eBPF**.
- It compares them with rules and sends an alert when a rule matches (logs, Slack, email).

### Trivy vs Falco?
| Trivy | Falco |
|---|---|
| Scans images **before** they run | Watches containers **while** they run |
| In CI / build time | At runtime |
| Finds known vulnerabilities | Finds suspicious behavior; alerts only, doesn't block |

## Other Questions

### What is DevSecOps?
**Definition:** DevSecOps adds security to every step of DevOps, not just at the end.

- Security checks run automatically in the pipeline.
- Code, build, deploy and run time are all checked.

### What is SAST, DAST and SCA?
| Scan | Meaning |
|---|---|
| **SAST** | Scans the source code **without running** it |
| **DAST** | Attacks the **running app** from outside (OWASP ZAP) |
| **SCA** | Scans third-party libraries for known problems |

### What is image scanning?
**Definition:** Checking an image's packages and libraries for known security problems before we push or deploy it.

- Tools: Trivy, ECR scanning.
- The build fails if there are critical problems.

### What is a CVE?
**Definition:** A public ID for a known security problem.

- Example: CVE-2021-44228 (Log4Shell).

### How do you manage secrets safely?
- **Never** in code or Git.
- Use a secrets manager: **AWS Secrets Manager** or **Vault**.
- Give access with **IAM roles**.
- Change (rotate) secrets regularly.

### A secret was pushed to Git. What do you do?
1. **Change (rotate) it at once**; deleting the commit is not enough.
2. Remove it from Git history.
3. Add secret scanning to the pipeline.

### What is least privilege?
**Definition:** Give each user or service **only** the permissions it needs, nothing more.

- Example: a policy that can only read one S3 bucket.

### What is OIDC in CI/CD?
**Definition:** A way for the pipeline to get **short-term** AWS access without storing keys.

- The pipeline proves who it is with a token.
- It assumes an IAM role.
- No long-term keys are saved in GitHub.

### How do you secure Docker images?
- Small or distroless base images.
- Non-root user.
- Multi-stage builds.
- Fixed versions (no `latest`).
- Scan with Trivy and sign with Cosign.

### What is an SBOM?
**Definition:** SBOM (Software Bill of Materials) is a list of every package inside an image or app.

- When a new CVE comes out, we quickly see if we're affected.

---

## Say it with my project

- "My GitHub Actions pipeline runs CodeQL SAST on every push and pull request, and Dependabot opens update pull requests every week for npm packages and actions."
- "For RoboShop passwords I moved from plain text → Ansible Vault → AWS Secrets Manager with an IAM role, so no secrets are in Git."
