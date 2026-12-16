# 14 · DevSecOps

[← All topics](README.md)

### What is DevSecOps?
> "DevSecOps builds security into every stage of DevOps (code, build, deploy and run) instead of checking it only at the end. Security becomes automated pipeline checks."

### SAST vs DAST vs SCA?
> "SAST scans source code for bugs without running it (CodeQL, SonarQube). DAST attacks the running app from outside (OWASP ZAP). SCA scans third-party dependencies for known CVEs (Dependabot, Snyk, Trivy)."

### What is container image scanning?
> "Checking an image's OS packages and libraries for known vulnerabilities before pushing or deploying, with tools like Trivy or ECR scanning, and failing the build on critical CVEs."

### What is a CVE?
> "Common Vulnerabilities and Exposures: a public ID for a known security flaw, like CVE-2021-44228 (Log4Shell)."

### How do you manage secrets securely?
> "Never in code or Git. Use a secrets manager (AWS Secrets Manager, Vault), give access through IAM roles, and rotate secrets regularly. In Kubernetes, use External Secrets or the CSI driver, plus KMS encryption."

### How do you scan for leaked secrets in Git?
> "Tools like Gitleaks or GitHub secret scanning in the pipeline and as a pre-commit hook. If a secret leaks, rotate it at once; deleting the commit isn't enough."

### What is least privilege?
> "Give each user, role or service only the permissions it needs and nothing more, like an IAM policy that can only read one S3 bucket."

### What is OIDC in CI/CD?
> "The pipeline proves its identity to AWS with a short-lived token and assumes an IAM role, so no long-lived access keys are stored in GitHub."

### How do you secure Docker images?
> "Small or distroless base images, non-root user, multi-stage builds, pinned versions, image scanning, and signing images (Cosign)."

### How do you secure a Kubernetes cluster?
> "RBAC with least privilege, Network Policies, Pod Security Standards (no root, no privileged pods), Secrets encryption, private API endpoint, image scanning, and runtime detection with Falco."

### What is Falco?
> "A runtime security tool that watches system calls and alerts on suspicious behavior, like a shell opened inside a container."

### What is an SBOM?
> "A Software Bill of Materials: a list of every package inside an image or app, so we can quickly see if we're affected by a new CVE."

---

## Say it with my project

- "My GitHub Actions pipeline runs CodeQL SAST on every push and pull request, and Dependabot raises weekly update PRs for npm packages and actions."
- "For RoboShop secrets I moved from hardcoded passwords → Ansible Vault → AWS Secrets Manager with an IAM role, so no secrets are in Git."
