# 09 · Docker

[← All topics](README.md)

### What is Docker?
> "Docker is a platform for building, shipping and running applications in containers. It packages an app with its dependencies so it runs the same way in development, testing and production."

### What is a container?
> "A container is a lightweight, isolated process that bundles an application with its libraries and settings. It shares the host OS kernel, so it starts faster and uses fewer resources than a virtual machine."

### Container vs virtual machine?
> "A VM virtualizes hardware and runs a full guest OS, so it's heavy and boots in minutes. A container shares the host kernel and isolates only the process, so it's small and starts in seconds."

### Image vs container?
> "An image is a read-only template, like a class. A container is a running instance of that image, like an object. Many containers can run from one image."

### What is a Dockerfile?
> "A text file with instructions (`FROM`, `RUN`, `COPY`, `CMD` and so on) that Docker follows to build an image."

### `CMD` vs `ENTRYPOINT`?
> "`ENTRYPOINT` is the fixed command the container always runs. `CMD` gives default arguments that can be overridden at `docker run`. Together: `ENTRYPOINT` runs the program and `CMD` supplies its default flags."

### `COPY` vs `ADD`?
> "`COPY` just copies local files. `ADD` can also download URLs and extract tar files. I prefer `COPY` because it's predictable."

### What are image layers and caching?
> "Every instruction creates a layer, and Docker reuses unchanged layers from cache. So I copy `package.json` and install dependencies before copying the source code; then a code change doesn't reinstall everything."

### What is a multi-stage build?
> "Using several `FROM` stages in one Dockerfile: build in a big image with compilers, then copy only the final artifact into a small runtime image. The final image is much smaller and has fewer vulnerabilities."

### How do you reduce image size?
> "Use small base images (alpine, slim, distroless), multi-stage builds, combine `RUN` commands and clean caches, and add a `.dockerignore`."

### Why run containers as a non-root user?
> "If the app is hacked, the attacker doesn't get root inside the container, which limits the damage. I add `USER appuser` in the Dockerfile."

### What are Docker volumes?
> "Storage that lives outside the container's life, so data survives when the container is deleted. I use them for databases."

### Docker network types?
> "`bridge` is the default, with private networking on one host; `host` uses the host's network directly; `none` has no network. On a user-defined bridge, containers reach each other by name."

### What is Docker Compose?
> "Docker Compose is a tool for defining and running multi-container applications on a single host, using a YAML file. It's typically used for local development and testing, while Kubernetes is used for production at scale."

### Docker architecture?
> "The Docker CLI (client) talks to the Docker daemon (`dockerd`) over an API. The daemon builds images, runs containers through containerd and runc, and pulls or pushes images from a registry like Docker Hub or ECR."

### Limits of Docker alone?
> "It runs on one host: no self-healing across servers, no autoscaling, no load balancing, no secrets management and weak cross-host networking. That's why we use Kubernetes."

---

## Say it with my project

- "I containerized the RoboShop microservices with Dockerfiles and ran the whole app with Docker Compose on a custom network, so services talk by container name."
- **Best practices:** "In my Dockerfiles I use multi-stage builds, a non-root user, `.dockerignore` and dependency-first layer ordering for caching."
