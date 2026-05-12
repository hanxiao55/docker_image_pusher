# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a **GitHub Actions CI/CD-only** project (no application server, no build system, no package manager). It mirrors Docker images from public registries to Alibaba Cloud Container Registry (ACR). The entire "application" is a single GitHub Actions workflow at `.github/workflows/docker.yaml` backed by `images.txt` as its configuration.

### Key files

| File | Purpose |
|---|---|
| `images.txt` | List of Docker images to mirror (the main config users edit) |
| `.github/workflows/docker.yaml` | GitHub Actions workflow containing all bash logic |
| `README.md` | User-facing documentation (Chinese) |

### Lint

Run `shellcheck` against the bash run-steps inside the workflow:

```bash
python3 -c "
import yaml
with open('.github/workflows/docker.yaml') as f:
    data = yaml.safe_load(f)
for s in data['jobs']['build']['steps']:
    if 'run' in s:
        with open('/tmp/step_script.sh', 'w') as sf:
            sf.write(s['run'])
        import subprocess
        r = subprocess.run(['shellcheck', '-s', 'bash', '/tmp/step_script.sh'], capture_output=True, text=True)
        print(f\"{s.get('name','unnamed')}: {'OK' if r.returncode == 0 else 'ISSUES'}\")
        if r.stdout: print(r.stdout)
"
```

### Local testing

Docker must be running. To test the core pull/tag logic locally without Aliyun credentials:

```bash
docker pull nginx:latest
docker tag nginx:latest registry.cn-hangzhou.aliyuncs.com/test-namespace/nginx
docker images | grep nginx
docker rmi nginx:latest registry.cn-hangzhou.aliyuncs.com/test-namespace/nginx
```

Full end-to-end push requires four GitHub secrets: `ALIYUN_REGISTRY`, `ALIYUN_NAME_SPACE`, `ALIYUN_REGISTRY_USER`, `ALIYUN_REGISTRY_PASSWORD`.

### Gotchas

- There are no automated tests, no package manager, and no build step. The only "test" is shellcheck linting and local docker pull/tag verification.
- The workflow runs `docker pull` with `--platform` flags inline (e.g., `--platform=linux/arm64 xiaoyaliu/alist`). Locally, Docker Buildx must be set up to pull cross-platform images.
- In Cloud Agent VMs, Docker requires `fuse-overlayfs` storage driver and `iptables-legacy` due to the nested container environment. The dockerd must be started with `sudo dockerd &` before use.
