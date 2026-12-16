# 01 · DevOps Basics

[← All topics](README.md)

## Questions

### What is DevOps?
**Definition:** DevOps is a way of working where the developer team and the operations team work together to release software fast and safely.

- Build, test and deploy are **automated** with a CI/CD pipeline.
- Servers are written as **code** (Terraform, Ansible), not set up by hand.
- Apps are **monitored**, so problems are found and fixed quickly.

### Why do companies need DevOps?
**Answer:** Without DevOps, the developer team and the operations team work separately and don't talk much.

- Releases are slow and done by hand.
- When something breaks, it's hard to find the cause.
- DevOps makes releases faster, reduces failures and helps fix problems quickly.

### What is SDLC?
**Definition:** SDLC (Software Development Life Cycle) is the list of steps to make software.

- Steps: **plan → design → build → test → deploy → maintain**.
- The steps repeat for every new feature.
- DevOps automates these steps so they repeat quickly.

### Waterfall vs Agile?
**Answer:** Waterfall does everything once, in order. Agile works in small parts with feedback after each part.

| Waterfall | Agile |
|---|---|
| Each step once, one after another | Small parts called **sprints** (1–2 weeks) |
| See the result only at the end | Feedback after every sprint |
| Hard to change plans | Easy to change plans |

### What is CI (Continuous Integration)?
**Definition:** CI means developers add their code to the main branch often, and every change is built and tested automatically.

- Every push starts the pipeline.
- The pipeline builds the code and runs the tests.
- Bugs are found in minutes, not weeks later.

### Continuous Delivery vs Continuous Deployment?
**Answer:** In both, every change is built and tested automatically. The difference is the last step.

| Continuous Delivery | Continuous Deployment |
|---|---|
| A person **approves** before production | Goes to production **automatically** |
| Common in most companies | Needs very good tests |

### What is Infrastructure as Code (IaC)?
**Definition:** IaC means we write servers, networks and databases in code files, for example with Terraform, instead of clicking in the console.

- The code is saved in **Git**, so we have history and reviews.
- Dev and prod are the **same**, because they come from the same code.
- One command creates, changes or deletes everything.

### What is shift-left?
**Definition:** Shift-left means doing tests and security checks **early**, when the code is written, not just before release.

- Scans run on every commit and pull request.
- A bug found early is cheaper and easier to fix.

### What are the DORA metrics?
**Definition:** Four numbers that show how good a DevOps team is.

- **Deployment frequency:** how often we deploy.
- **Lead time:** how long a change takes to reach production.
- **Change failure rate:** how many deployments fail.
- **Time to restore:** how fast we fix a failure.

### Mutable vs immutable infrastructure?
**Answer:** Mutable means we change running servers. Immutable means we replace them.

| Mutable | Immutable |
|---|---|
| Update and patch the running server | Build a new image and replace the server |
| Servers slowly become different | All servers stay the same |

### What is configuration drift?
**Definition:** Drift happens when someone changes a server by hand, so it's no longer the same as our code.

- Example: someone edits a config file directly on one server.
- Ansible and Terraform find these differences and fix them.

---

## Say it with my project

- **CI/CD:** "I built a DevSecOps pipeline in GitHub Actions for a Node.js app. It runs lint, test, build and deploy, with CodeQL security scanning and Dependabot."
- **Automation:** "I deployed the RoboShop microservices app first with shell scripts, then with Ansible roles. Now the same setup can be repeated on any server."
