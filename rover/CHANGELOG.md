# [rover-v2.0.0](https://github.com/cedricfarinazzo/docker-images/compare/rover-v1.0.1...rover-v2.0.0) (2026-12-19)


* feat(rover)!: update rover to 1.1.0, supergraph to 2.15.8, Debian to trixie ([691c593](https://github.com/cedricfarinazzo/docker-images/commit/691c5933f6c6d2b98fc95d098adf8507ed29eb75))


### BREAKING CHANGES

* rover 1.x drops Federation 1 and the `rover cloud`
commands, and `rover graph check` / `rover subgraph check` return JSON
version 3. The composition plugin goes from Federation 2.3.0 to 2.15.8:
pin `federation_version: =2.15.8` to use the one in the image. The base
image is Debian 13 (trixie) instead of 12 (bookworm).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

# [rover-v1.0.1](https://github.com/cedricfarinazzo/docker-images/compare/rover-v1.0.0...rover-v1.0.1) (2026-05-26)


### Bug Fixes

* **rover:** bump pinned rover version 0.40.0 -> 0.39.1 ([b876bd2](https://github.com/cedricfarinazzo/docker-images/commit/b876bd2ad4ed2e949767aec81ed1a03764a457cd))

# rover-v1.0.0 (2026-05-26)


### Features

* **rover:** add Apollo Rover CLI + Supergraph plugin image ([353907c](https://github.com/cedricfarinazzo/docker-images/commit/353907ceb494f32fde64f1a5bcbdc22922625142))
