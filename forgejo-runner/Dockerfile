ARG RUNNER_VERSION=13.3.0
ARG RUNNER_DIGEST=sha256:99467ac759767c1e47088d766dc452d70a64cd737b077e9a374cf97927c2f015
ARG NODE_VERSION=26.15.0-trixie-slim
ARG NODE_DIGEST=sha256:d1bc497dd8ceb2b022365a924f667bca16d1cfe64079911ede70f426a8346818
ARG DEBIAN_VERSION=trixie-slim
ARG DEBIAN_DIGEST=sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747

FROM code.forgejo.org/forgejo/runner:${RUNNER_VERSION}@${RUNNER_DIGEST} AS runner
FROM node:${NODE_VERSION}@${NODE_DIGEST} AS node

FROM debian:${DEBIAN_VERSION}@${DEBIAN_DIGEST}

# ── Job tools ────────────────────────────────────────────────────────────────
# The base already ships bash, coreutils, debconf, diffutils, findutils, grep,
# gzip, sed, tar and util-linux. libatomic1 and libstdc++6 are for Node.js.
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      cpio \
      curl \
      dumb-init \
      file \
      gawk \
      git \
      git-lfs \
      gnupg \
      iproute2 \
      jq \
      libatomic1 \
      libnss3-tools \
      libstdc++6 \
      openssh-client \
      openssl \
      procps \
      python3 \
      time \
      unzip \
      wget \
      xz-utils \
      zip \
      zstd && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/* /var/log/apt /var/log/dpkg.log

# ── Node.js + npm ────────────────────────────────────────────────────────────
# Taken from the official image: same Debian release, multi-arch, one digest.
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm && \
    ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

# ── Forgejo runner ───────────────────────────────────────────────────────────
# Static binary, so the Alpine build runs on Debian.
COPY --from=runner /bin/forgejo-runner /usr/bin/forgejo-runner

# Same uid, home, volume, workdir and entrypoint as the official image, plus a
# real passwd entry: ssh-keygen and others refuse a uid without one.
RUN groupadd --gid 1000 runner && \
    useradd --uid 1000 --gid 1000 --home-dir /data --no-create-home --shell /bin/bash runner && \
    install -d -o runner -g runner /data

ARG RUNNER_VERSION
LABEL org.opencontainers.image.source="https://github.com/cedricfarinazzo/docker-images" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.title="forgejo-runner" \
      io.cedricfarinazzo.runner-version="${RUNNER_VERSION}"

ENV HOME=/data \
    LANG=C.UTF-8

USER 1000:1000
WORKDIR /data
VOLUME ["/data"]

ENTRYPOINT ["/usr/bin/dumb-init"]
CMD ["/bin/forgejo-runner"]
