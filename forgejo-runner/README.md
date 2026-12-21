# forgejo-runner

[Forgejo Actions](https://forgejo.org/docs/latest/admin/actions/) runner on Debian slim. It carries the official runner binary plus the tools a job expects, so jobs can run directly in the container (the runner's `host` executor), without Docker.

```bash
docker pull ghcr.io/cedricfarinazzo/forgejo-runner:latest
```

## Why not the official image

[`code.forgejo.org/forgejo/runner`](https://code.forgejo.org/forgejo/-/packages/container/runner/versions) is Alpine with `git`, `bash` and the runner. With the `host` executor, jobs then miss Node.js (needed by every JavaScript action), GNU tools and glibc (needed by many prebuilt binaries).

## What's included

| Tool | Details |
|------|---------|
| Forgejo runner | Static binary from the official image, version in `versions.json` |
| Node.js | `26` (LTS) + `npm` / `npx`, from the official `node` image |
| Python | `python3` from Debian, no `pip` |
| Git | `git`, `git-lfs`, `openssh-client` |
| Network and crypto | `curl`, `wget`, `ca-certificates`, `openssl`, `gnupg`, `iproute2`, `certutil` (`libnss3-tools`) |
| Archives | `tar`, `gzip`, `xz`, `zstd`, `zip`, `unzip`, `cpio` |
| Base tools | `bash`, GNU `coreutils`, `findutils`, `grep`, `sed`, `gawk`, `diffutils`, `util-linux`, `procps`, `file`, `jq`, `debconf`, GNU `time` |

Left out on purpose: Docker CLI, compilers (`build-essential` adds about 280 MB), `sudo`.

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Latest release, multi-arch |
| `<semver>` | Immutable release (e.g. `1.0.0`) |
| `<major>.<minor>` | Rolling minor (e.g. `1.0`) |
| `<major>` | Rolling major (e.g. `1`) |
| `nightly` | Daily rebuild from the pinned images, with current Debian packages |
| `nightly-YYYYMMDD` | Dated nightly snapshot |

The semver is the image's own, not the runner's. The runner version is in the `io.cedricfarinazzo.runner-version` label.

## Usage

Same contract as the official image: uid/gid `1000`, `HOME` and workdir `/data`, `dumb-init` entrypoint, `forgejo-runner` in `/bin`. The user is named `runner` and has a passwd entry. Arguments and configuration carry over unchanged.

Run one job, then exit:

```bash
docker run --rm \
  --cap-drop ALL --security-opt no-new-privileges \
  -v "$PWD/token:/run/secrets/token:ro" \
  ghcr.io/cedricfarinazzo/forgejo-runner:latest \
  forgejo-runner one-job --wait \
    --url https://forgejo.example.com \
    --uuid "$RUNNER_UUID" \
    --token-url file:///run/secrets/token \
    --label debian:host
```

A workflow then selects it with `runs-on: debian`.

Any volume mounted on `/data` must be writable by uid or gid `1000`.

With the `host` executor a job has the same access as the runner process, its token included. Run one job per container and only for repositories you trust.

### As a base image

```dockerfile
FROM ghcr.io/cedricfarinazzo/forgejo-runner:latest
USER root
RUN apt-get update && apt-get install -y --no-install-recommends <extra> && rm -rf /var/lib/apt/lists/*
USER runner
```

## Pinned versions

`versions.json` pins the three source images by tag and digest; release and nightly builds pass every key as a build arg of the same name in upper case. The Dockerfile `ARG` defaults repeat the values for PR builds. Renovate bumps both files in one PR.

| Build arg | Source image |
|-----------|--------------|
| `RUNNER_VERSION`, `RUNNER_DIGEST` | `code.forgejo.org/forgejo/runner` |
| `NODE_VERSION`, `NODE_DIGEST` | `node` |
| `DEBIAN_VERSION`, `DEBIAN_DIGEST` | `debian` |

## Multi-arch

Every tag ships `linux/amd64` and `linux/arm64` in the same manifest.

## License

MIT for this repository. The Forgejo runner binary is [GPL-3.0-or-later](https://code.forgejo.org/forgejo/runner).
