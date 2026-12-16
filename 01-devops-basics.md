# 01 · DevOps Basics

[← All topics](README.md)

### What is DevOps?
> "DevOps is a culture and set of practices that brings development and operations together to deliver software faster and more reliably. It uses automation, CI/CD, infrastructure as code and monitoring so changes go from commit to production in small, safe steps."

### Why do companies need DevOps?
> "Without DevOps, the developer team and the operations team work separately and don't talk much. Releases are slow and done by hand, and when something breaks it's hard to find the cause. DevOps makes releases faster, reduces failures and helps fix problems quickly."

**Silos** = teams that work separately, each in its own box, with little talking or sharing. Developers write code and "throw it over the wall" to operations, and when it breaks each team blames the other.

### What is SDLC?
> "The Software Development Life Cycle is the set of phases to build software: plan, design, develop, test, deploy and maintain. DevOps automates and connects these phases so they repeat quickly."

### Waterfall vs Agile?
> "Waterfall runs each phase once, in order, so feedback comes only at the end. Agile delivers in short sprints of 1–2 weeks, getting feedback after every sprint and adjusting."

### What is CI?
> "Continuous Integration means every developer merges code often, and each push automatically builds and tests it. Bugs are caught within minutes instead of at release time."

### Continuous Delivery vs Continuous Deployment?
> "In Continuous Delivery every change is built, tested and ready to release, but production needs a manual approval. In Continuous Deployment every change that passes the tests goes to production automatically."

### What is Infrastructure as Code (IaC)?
> "IaC means defining servers, networks and other infrastructure in code files, like Terraform, instead of clicking in a console. It's version-controlled, repeatable and reviewable like application code."

### What is shift-left?
> "Shift-left means doing testing and security checks earlier in the pipeline, at commit and build time, not just before release. Bugs found early are cheaper and faster to fix."

### What are the DORA metrics?
> "Four metrics to measure DevOps performance: deployment frequency, lead time for changes, change failure rate and time to restore service."

### Mutable vs immutable infrastructure?
> "Mutable means changing servers in place, by patching and updating. Immutable means never changing a running server: you build a new image and replace the old one, which avoids configuration drift."

### What is configuration drift?
> "Drift is when a server's real state slowly moves away from its defined state because of manual changes. Tools like Ansible and Terraform detect and fix it."

---

## Say it with my project

- **CI/CD:** "I built a DevSecOps pipeline in GitHub Actions for a Node.js app: lint → test → build → deploy, with CodeQL scanning and Dependabot."
- **IaC + config management:** "I deployed the RoboShop microservices app first with shell scripts, then moved it to Ansible roles, so the same setup can be repeated on any server."
