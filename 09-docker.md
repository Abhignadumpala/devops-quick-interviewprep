# 09 · Docker

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### Explain Docker architecture.
**Answer:** Docker works as **client and server**.

- **Client:** the `docker` command. It sends my commands to the daemon.
- **Daemon (`dockerd`):** a program running in the background. It builds images, runs containers, and manages networks and volumes.
- **Registry:** Docker Hub or ECR. The daemon downloads (pulls) and uploads (pushes) images there.

```
 docker CLI ──► dockerd ──► containers
                   │
                   └──► registry (Docker Hub / ECR)
```

### What happens when you run `docker run nginx`?
1. The client sends the request to the daemon.
2. The daemon checks if the nginx image is already on the server.
3. If not, it **pulls** it from the registry.
4. It creates and starts the container and returns the container ID.

### How does traffic go in and out of a container?
- **In:** user → server IP and port → `-p` port mapping → container port.
- **Out:** container → `docker0` bridge → server's network → internet.
- Containers on the same custom network talk to each other **by name**.

### What Docker best practices have you used?
- **Small base image with a fixed version:** `node:24.11.1-alpine`, not `latest`.
- **Multi-stage builds:** a small final image.
- **Non-root user:** `USER app` in the Dockerfile.
- **Layer order:** copy `package.json` and install first, copy the code last.
- **`.dockerignore`:** keeps `.git`, `node_modules` and `.env` out.
- **No passwords in the image:** give them at run time.
- **Limits:** `--memory` and `--cpus`.
- **Scanning:** Trivy before pushing.

### What is a multi-stage build and why use it?
**Definition:** A Dockerfile with more than one `FROM`.

- The **first stage** has all the build tools and builds the app.
- The **last stage** copies only the finished app into a small image (`COPY --from=build`).
- The final image is much **smaller** and **safer**.

### Why shouldn't a container run as root?
**Answer:** If someone hacks the app, they get root inside the container and have a better chance to break into the server.

- Create a user with `adduser`.
- Switch to it with `USER` in the Dockerfile.

### How does layer caching work?
**Definition:** Every line in a Dockerfile makes a **layer**. Docker reuses layers that didn't change.

- When one layer changes, **every layer after it** is built again.
- So put things that rarely change at the **top** (installing packages).
- Put my code, which changes often, at the **bottom**.

```dockerfile
COPY package.json .
RUN npm install      # cached until package.json changes
COPY . .             # code changes only rebuild from here
```

### What are lightweight Docker base images?
**Definition:** Small base images with only the basics, so the final image is smaller, faster to pull and has fewer security problems (CVEs).

| Image | Approx. size | Note |
|---|---|---|
| `scratch` | 0 MB | Empty. For static Go/Rust binaries |
| `distroless/static` | ~2 MB | No shell, no package manager |
| `busybox` | ~4 MB | Tiny Linux tools |
| `alpine` | ~8 MB | Small Linux with shell + `apk` |
| Chainguard (Wolfi) | ~5–20 MB | Minimal, patched often |
| `debian:bookworm-slim` | ~75 MB | Debian without extras, has glibc |

- Language versions: `node:20-alpine`, `python:3.12-slim`, `eclipse-temurin:21-jre-alpine`, `nginx:alpine`.
- **Alpine uses `musl`, not `glibc`**, so some Python/Node native packages break. Then use `-slim`.
- **Distroless and scratch have no shell,** so `docker exec ... sh` won't work. Safer, but harder to debug.
- Best result: a **multi-stage build** (build in a full image, run in a small one).

| Lab | Production |
|---|---|
| `alpine`, `-slim` (easy to debug) | `distroless`, Chainguard, `scratch` |

## Other Questions

### What is Docker?
**Definition:** Docker is a tool to build and run apps in **containers**.

- It packs the app with everything it needs.
- So it runs the same way on my laptop, in testing and in production.

### What is a container?
**Definition:** A container is a small, separate box where an app runs with its libraries and settings.

- It uses the server's kernel.
- It starts in seconds and uses little memory.

### Container vs virtual machine?
| Virtual machine | Container |
|---|---|
| Has its own full operating system | Shares the server's kernel |
| Big (GBs), starts in minutes | Small (MBs), starts in seconds |

### Image vs container?
| Image | Container |
|---|---|
| Read-only template, like a recipe | A running copy of the image, like the cooked dish |
| Built once | Many containers can run from one image |

### What is a Dockerfile?
**Definition:** A text file with steps (`FROM`, `RUN`, `COPY`, `CMD`) that Docker follows to build an image.

### `CMD` vs `ENTRYPOINT`?
| `ENTRYPOINT` | `CMD` |
|---|---|
| The main command; it always runs | Default values; we can change them at `docker run` |

Used together: `ENTRYPOINT` is the program, `CMD` gives its default options.

### `COPY` vs `ADD`?
| `COPY` | `ADD` |
|---|---|
| Just copies files | Also downloads URLs and unpacks tar files |
| Preferred: simple and clear | Use only when needed |

### How do you make an image smaller?
- Small base image: alpine, slim or distroless.
- Multi-stage builds.
- Join `RUN` lines and clean caches.
- `.dockerignore` file.

### What are Docker volumes?
**Definition:** A volume stores data **outside** the container.

- If the container is deleted, the data stays.
- Used for databases.

### What network types does Docker have?
| Type | Meaning |
|---|---|
| `bridge` | Default: private network on one server |
| `host` | Uses the server's network directly |
| `none` | No network |

On a **custom bridge** network, containers find each other by name.

### What is Docker Compose?
**Definition:** A tool to run many containers together on **one server** from one YAML file.

- Used for development and testing.
- For production at large scale we use Kubernetes.

### What are Docker's limits?
- Works on **one server**: if it dies, the app is down.
- No autoscaling, no load balancing, no secrets store.
- Weak networking between servers.

That's why we use **Kubernetes**.

---

## Say it with my project

- "I put the RoboShop microservices in containers with Dockerfiles and ran the whole app with Docker Compose on a custom network, so the services talk to each other by name."
- **Best practices:** "In my Dockerfiles I use multi-stage builds, a non-root user, `.dockerignore`, and install dependencies before copying code for faster builds."
