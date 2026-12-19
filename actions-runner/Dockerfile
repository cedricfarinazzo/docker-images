ARG RUNNER_VERSION=2.339.0
FROM ghcr.io/actions/actions-runner:${RUNNER_VERSION}

USER root

ENV DEBIAN_FRONTEND=noninteractive

# ── Core apt packages ────────────────────────────────────────────────────────
RUN apt-get update -y && \
    apt-get install -y --no-install-recommends \
      binutils \
      build-essential \
      cmake \
      curl \
      dnsutils \
      dpkg-dev \
      fakeroot \
      file \
      findutils \
      g++ \
      gcc \
      gnupg2 \
      iproute2 \
      iputils-ping \
      jq \
      libsqlite3-dev \
      libssl-dev \
      libyaml-dev \
      locales \
      make \
      net-tools \
      netcat-openbsd \
      openssh-client \
      p7zip-full \
      parallel \
      pkg-config \
      python-is-python3 \
      python3 \
      python3-pip \
      python3-venv \
      rsync \
      shellcheck \
      sqlite3 \
      ssh \
      sshpass \
      sudo \
      tar \
      time \
      tree \
      tzdata \
      unzip \
      wget \
      xz-utils \
      zip && \
    rm -rf /var/lib/apt/lists/*

# ── Docker CLI + Compose v2 ─────────────────────────────────────────────────
# --no-install-recommends drops docker-buildx-plugin (~72 MB), which docker-ce-cli
# only *Recommends*: the actions-runner base image already ships buildx at
# /usr/local/lib/docker/cli-plugins/docker-buildx, so pulling the apt copy would
# just duplicate that binary.
RUN install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
      -o /etc/apt/keyrings/docker.asc && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
      https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
      > /etc/apt/sources.list.d/docker.list && \
    apt-get update -y && \
    apt-get install -y --no-install-recommends docker-ce-cli docker-compose-plugin && \
    ln -sf /usr/libexec/docker/cli-plugins/docker-compose /usr/local/bin/docker-compose && \
    rm -rf /var/lib/apt/lists/*

# ── Node.js ──────────────────────────────────────────────────────────────────
# Same major as GitHub's ubuntu-latest, so workflows behave the same here.
# renovate: datasource=node-version depName=node packageName=node versioning=node extractVersion=^v?(?<version>.+)$
ARG NODE_VERSION=24.24.0
RUN curl -fsSL "https://deb.nodesource.com/setup_${NODE_VERSION%%.*}.x" | bash - && \
    apt-get install -y "nodejs=${NODE_VERSION}-1nodesource1" && \
    npm install -g yarn && \
    rm -rf /var/lib/apt/lists/*

# ── yq ───────────────────────────────────────────────────────────────────────
ARG TARGETARCH
# renovate: datasource=github-releases depName=yq packageName=mikefarah/yq versioning=semver-coerced extractVersion=^v(?<version>.+)$
ARG YQ_VERSION=4.54.3
# renovate: datasource=github-release-attachments depName=yq packageName=mikefarah/yq versioning=semver-coerced digestVersion=v4.54.3
ARG YQ_AMD64_SHA256=129534601871538efe0ba4c5e62a34fb1d5f469bcb975c4fddeb467d82974973
# renovate: datasource=github-release-attachments depName=yq packageName=mikefarah/yq versioning=semver-coerced digestVersion=v4.54.3
ARG YQ_ARM64_SHA256=89f69310b61b68d1245065a1241d1fc843f7a36cd6103ffd77ad987613bd1b67
RUN case "${TARGETARCH}" in \
      amd64) YQ_SHA256="${YQ_AMD64_SHA256}" ;; \
      arm64) YQ_SHA256="${YQ_ARM64_SHA256}" ;; \
      *) echo "unsupported arch: ${TARGETARCH}" >&2; exit 1 ;; \
    esac && \
    curl -fsSL "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/yq_linux_${TARGETARCH}" \
      -o /usr/local/bin/yq && \
    echo "${YQ_SHA256}  /usr/local/bin/yq" | sha256sum -c - && \
    chmod +x /usr/local/bin/yq

ARG RUNNER_VERSION
LABEL org.opencontainers.image.source="https://github.com/cedricfarinazzo/docker-images" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.title="actions-runner" \
      io.cedricfarinazzo.runner-version="${RUNNER_VERSION}"

USER runner
