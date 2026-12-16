# 11 · CI/CD: Jenkins & GitHub Actions

[← All topics](README.md)

## Questions

### What is a CI/CD pipeline?
**Definition:** A pipeline is a list of automatic steps that every code change goes through.

- Steps: get the code → build → test → scan → package → deploy.
- It gives fast feedback to developers.
- Every release is done the same way, with no manual steps.

### What steps do you put in a pipeline?
1. Get the code (checkout).
2. Install dependencies.
3. Check code style (lint) and run tests.
4. Security scans (SAST, dependencies).
5. Build the Docker image and scan it.
6. Push the image to the registry.
7. Deploy to dev → approval → deploy to prod.

### What is Jenkins?
**Definition:** Jenkins is a free tool for CI/CD.

- We write the pipeline as code in a `Jenkinsfile`.
- It has thousands of plugins.

### Jenkins controller and agents?
| Controller (master) | Agents |
|---|---|
| Plans the jobs and shows the web page | Other machines that do the real build work |
| Should stay light | Many builds can run at once |

### Declarative vs scripted pipeline?
| Declarative | Scripted |
|---|---|
| Fixed, simple structure: `pipeline { stages { ... } }` | Full Groovy code |
| Easy to read; most teams use it | More flexible, harder to read |

### What is GitHub Actions?
**Definition:** GitHub's own CI/CD tool.

- Workflows are YAML files in `.github/workflows/`.
- They start on events like a push or a pull request.
- They run on machines called **runners**.

### Workflow, job, step, action?
| Word | Meaning |
|---|---|
| **Workflow** | The whole YAML file |
| **Job** | A group of steps that runs on one runner |
| **Step** | One command or one action |
| **Action** | A ready-made, reusable step, like `actions/checkout` |

### GitHub-hosted vs self-hosted runner?
| GitHub-hosted | Self-hosted |
|---|---|
| Fresh machine from GitHub for every job | Our own machine, like an EC2 server |
| Nothing to manage | We install the tools and keep it safe |
| | Useful for private networks or special tools |

### What is a matrix build?
**Definition:** Running the same job with different settings **at the same time**.

- Example: 3 Node versions × 2 operating systems = 6 jobs in parallel.

### How do you make a pipeline faster?
- Cache dependencies.
- Run jobs at the same time (in parallel).
- Skip the pipeline when only unrelated files change (path filters).
- Use Docker layer cache.
- Build once and use the same build everywhere.

### Composite action vs reusable workflow?
| Composite action | Reusable workflow |
|---|---|
| Groups several **steps** | Groups whole **jobs** |
| Used as one step inside a job | Called as a job (`workflow_call`) |

### How do you keep secrets safe in a pipeline?
- Keep them in **GitHub Secrets** or **Jenkins Credentials**, never in the code.
- Even better, use **OIDC**: the pipeline gets short-term AWS access without storing any keys.

### How do you deploy only from the main branch?
- Add a condition: `if: github.ref == 'refs/heads/main'`.
- For production, use an **environment** that needs a reviewer to approve.

### What is an artifact?
**Definition:** The result of a build, like a jar file, a zip or a Docker image.

- We save it so later steps deploy exactly the same thing.

### What do you do when a deployment fails?
1. **Roll back** to the old version (automatically if possible).
2. Run **health checks** after every deploy.
3. Send **alerts**.
4. In Kubernetes: `kubectl rollout undo`, or with GitOps, revert the Git commit.

---

## Say it with my project

- **Pipeline:** "I built a DevSecOps pipeline in GitHub Actions for a Node.js app: lint, test, build and deploy in order, CodeQL security scanning, Dependabot, npm caching, and the pipeline as a required check on pull requests."
- **Real speed gain:** "I ran tests as a matrix of 2 operating systems × 3 Node versions at the same time. It took 32 seconds instead of 120 seconds one after another."
- **Problem I fixed:** "My self-hosted EC2 runner failed with `npm: command not found` because Node wasn't installed. I added `actions/setup-node` to the workflow."
- **Reuse:** "I made both a composite action (step level) and a reusable workflow (job level) for build, test, deploy and rollback."
