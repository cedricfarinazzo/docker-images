# [actions-runner-v2.0.1](https://github.com/cedricfarinazzo/docker-images/compare/actions-runner-v2.0.0...actions-runner-v2.0.1) (2026-12-28)


### Bug Fixes

* **actions-runner:** update actions-runner to v2.339.1 ([#42](https://github.com/cedricfarinazzo/docker-images/issues/42)) ([4ab9360](https://github.com/cedricfarinazzo/docker-images/commit/4ab93609e5ec40f7b193fed30f803ce9746bad26))

# [actions-runner-v2.0.0](https://github.com/cedricfarinazzo/docker-images/compare/actions-runner-v1.2.0...actions-runner-v2.0.0) (2026-12-19)


* feat(actions-runner)!: update runner to 2.339.0 and Node.js to 24 ([891343d](https://github.com/cedricfarinazzo/docker-images/commit/891343d29ca10d20137814899b3f68ba01048601))


### BREAKING CHANGES

* `node` is version 24 instead of 22, the same major as
on GitHub's ubuntu-latest. A workflow that needs Node.js 22 must install
it with actions/setup-node.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

# [actions-runner-v1.2.0](https://github.com/cedricfarinazzo/docker-images/compare/actions-runner-v1.1.0...actions-runner-v1.2.0) (2026-11-05)


### Features

* **actions-runner:** Update runner version to 2.338.2 ([#30](https://github.com/cedricfarinazzo/docker-images/issues/30)) ([5998137](https://github.com/cedricfarinazzo/docker-images/commit/59981373a1a230a219a6ed9468b54dc8f27a5968))

# [actions-runner-v1.1.0](https://github.com/cedricfarinazzo/docker-images/compare/actions-runner-v1.0.1...actions-runner-v1.1.0) (2026-08-10)


### Features

* **actions-runner:** pin base runner image version via versions.json ([c442e82](https://github.com/cedricfarinazzo/docker-images/commit/c442e82abbccf3e16fafefc341dfcf7c4c6d52d3))

# [actions-runner-v1.0.1](https://github.com/cedricfarinazzo/docker-images/compare/actions-runner-v1.0.0...actions-runner-v1.0.1) (2026-06-03)


### Performance Improvements

* **actions-runner:** drop duplicate buildx plugin ([9e160fe](https://github.com/cedricfarinazzo/docker-images/commit/9e160fe4a556a127a8d20b637c0b68b6cb8a81da))

# actions-runner-v1.0.0 (2026-05-30)


### Features

* **actions-runner:** add GitHub Actions self-hosted runner image ([f04be43](https://github.com/cedricfarinazzo/docker-images/commit/f04be4347e32367bff51f508f0b8156282bbb92e))
