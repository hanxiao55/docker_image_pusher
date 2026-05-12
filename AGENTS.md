# AGENTS.md

## Project Overview

Docker Images Pusher — a GitHub Actions CI/CD pipeline that mirrors Docker images from foreign registries (DockerHub, gcr.io, k8s.io, ghcr.io, etc.) to Alibaba Cloud Container Registry for fast domestic access in China.

There is **no application code, no build system, and no runtime service**. The entire product is:
- `images.txt` — list of Docker images to mirror
- `.github/workflows/docker.yaml` — GitHub Actions workflow that pulls, re-tags, and pushes images

## Cursor Cloud specific instructions

### Development Environment

This is a pure CI/CD pipeline project. There are no package managers, no build steps, and no local services to run. The development workflow centers on editing `images.txt` and `.github/workflows/docker.yaml`.

### Linting

- **ShellCheck**: Lint the bash script embedded in the workflow. Extract the `run:` blocks from `.github/workflows/docker.yaml` and run `shellcheck -s bash <script>`. The main script is in the "Build and push image Aliyun" step.
- **yamllint**: Run `yamllint -d relaxed .github/workflows/docker.yaml` to check YAML syntax.

### Testing Locally

- **Parsing logic**: Extract the bash script from the workflow and test it against `images.txt` to verify image name parsing, duplicate detection, platform prefix handling, and namespace prefix logic.
- **Docker operations**: Use `docker pull` / `docker tag` / `docker rmi` to test the pull-tag-push cycle locally. The push step requires Aliyun registry credentials (see below).
- Docker must be installed and running. In the Cloud Agent environment, Docker requires `fuse-overlayfs` storage driver and `iptables-legacy` due to the nested container setup. Start the daemon with `sudo dockerd &` if not already running.

### Required Secrets (for full end-to-end push testing)

Full push testing requires four GitHub Secrets configured in the repository:
- `ALIYUN_REGISTRY` — Aliyun registry address (e.g. `registry.cn-hangzhou.aliyuncs.com`)
- `ALIYUN_NAME_SPACE` — Aliyun namespace
- `ALIYUN_REGISTRY_USER` — Aliyun registry username
- `ALIYUN_REGISTRY_PASSWORD` — Aliyun registry password

Without these, you can still test the parsing logic and Docker pull/tag operations locally.
