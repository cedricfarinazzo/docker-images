# [git-server-v2.1.0](https://github.com/cedricfarinazzo/docker-images/compare/git-server-v2.0.2...git-server-v2.1.0) (2026-12-19)


### Bug Fixes

* **git-server:** repair git over HTTP ([0bc4216](https://github.com/cedricfarinazzo/docker-images/commit/0bc421613aaf4d9ada14cae6142a6743c5de42e7))


### Features

* **git-server:** update Alpine to 3.25 and s6-overlay to 3.2.3.2 ([ecdeb2b](https://github.com/cedricfarinazzo/docker-images/commit/ecdeb2b4db702292f17d3609b45661686d795d5d))

# [git-server-v2.0.2](https://github.com/cedricfarinazzo/docker-images/compare/git-server-v2.0.1...git-server-v2.0.2) (2026-06-03)


### Bug Fixes

* **git-server:** repair gitolite first-boot bootstrap ([b6abbbe](https://github.com/cedricfarinazzo/docker-images/commit/b6abbbe09cd25c0476dfe1143beb2a18873cbb40))


### Performance Improvements

* **git-server:** fold shadow install/use/remove into one layer ([1d096c9](https://github.com/cedricfarinazzo/docker-images/commit/1d096c9c681db820725575d8d899525c57019253))

# [git-server-v2.0.1](https://github.com/cedricfarinazzo/docker-images/compare/git-server-v2.0.0...git-server-v2.0.1) (2026-05-23)


### Bug Fixes

* **git-server:** apk upgrade in s6-builder + runtime stages ([5b011e9](https://github.com/cedricfarinazzo/docker-images/commit/5b011e911d21a0af661f550ae356e811196f5f9b))

# [git-server-v2.0.0](https://github.com/cedricfarinazzo/docker-images/compare/git-server-v1.0.1...git-server-v2.0.0) (2026-05-23)


* fix(security)!: pin tarball sha256s, multistage to drop build toolchain, defensive bootstrap quoting ([fe712b0](https://github.com/cedricfarinazzo/docker-images/commit/fe712b0d288a96e9ee77122f4821d58a636d6c5d))


### BREAKING CHANGES

* py-ta-lib no longer ships a build toolchain. Existing
`Dockerfile`s that `pip install ta-lib` on top of this image will fail
with missing gcc/g++. Add `RUN apt-get install -y build-essential`
(debian variant) or `RUN apk add build-base` (alpine variant) before
the pip install. See py-ta-lib/README.md downstream-usage section.

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>

# [git-server-v1.0.1](https://github.com/cedricfarinazzo/docker-images/compare/git-server-v1.0.0...git-server-v1.0.1) (2026-05-23)


### Bug Fixes

* **git-server:** unbreak first-build (idempotent git user + ARG after FROM) ([f0a79b2](https://github.com/cedricfarinazzo/docker-images/commit/f0a79b2b3039d2eb71094e7f21be4fb6bef5525f))

# git-server-v1.0.0 (2026-05-23)


### Features

* **git-server:** scaffold gitolite SSH + nginx smart-HTTP image ([1bb93e3](https://github.com/cedricfarinazzo/docker-images/commit/1bb93e3a174a3d15e9d56a89ef2b7cd5182e61e6))
