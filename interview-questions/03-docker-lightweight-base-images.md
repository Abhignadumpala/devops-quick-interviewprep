# 03 · Docker: lightweight base images

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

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
