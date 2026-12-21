# Changelog

## [1.0.1](https://github.com/jcouball/scripts/compare/v1.0.0...v1.0.1) (2026-12-21)


### Other Changes

* Lint the Markdown files on pull requests ([bd9ba77](https://github.com/jcouball/scripts/commit/bd9ba775b8b75b9cbeac1a3ad242698566634a14))

## [1.0.0](https://github.com/jcouball/scripts/compare/v0.3.13...v1.0.0) (2026-12-21)


### ⚠ BREAKING CHANGES

* asdf-update-tools, ruby-wrapper and ruby-wrapper-list are no longer installed. Use the mise commands above.

### Features

* Remove asdf-update-tools, ruby-wrapper and ruby-wrapper-list ([d4b3b5a](https://github.com/jcouball/scripts/commit/d4b3b5a057c895e7aa147176f3116f5272d67a6e))


### Bug Fixes

* **brew-bundle-dump:** Remove the asdf workaround and the Homebrew version check ([4da9315](https://github.com/jcouball/scripts/commit/4da93159494560a33cab78625f3f8918437c9674))

## [0.3.13](https://github.com/jcouball/scripts/compare/v0.3.12...v0.3.13) (2026-07-29)


### Features

* Add git-pr-cleanup script ([b855da0](https://github.com/jcouball/scripts/commit/b855da0078b2f072efcdc51df4b58420b8fdc300))

## [0.3.12](https://github.com/jcouball/scripts/compare/v0.3.11...v0.3.12) (2026-06-24)


### Bug Fixes

* **brew-bundle-dump:** Update for Homebrew v6 ([b63ac04](https://github.com/jcouball/scripts/commit/b63ac04c84c7a8007e6be847ac07e3742d16ec4a))

## [0.3.11](https://github.com/jcouball/scripts/compare/v0.3.10...v0.3.11) (2026-06-01)


### Bug Fixes

* Support Homebrew-based asdf install in asdf-update-tools ([4585e66](https://github.com/jcouball/scripts/commit/4585e66ed5798641952a8b8b0a43f5ef4ebe084a))

## [0.3.10](https://github.com/jcouball/scripts/compare/v0.3.9...v0.3.10) (2026-06-01)


### Bug Fixes

* Remove unsupported --all flag from brew bundle dump ([26c1ecd](https://github.com/jcouball/scripts/commit/26c1ecd484e8fc5d8cee8bc07675a32a540acf63))

## [0.3.9](https://github.com/jcouball/scripts/compare/v0.3.8...v0.3.9) (2026-04-24)


### Features

* Add code-shell-startup-files script ([be7ac8a](https://github.com/jcouball/scripts/commit/be7ac8a9a010dda9407ff052fad0a6b0af257be1))

## [0.3.8](https://github.com/jcouball/scripts/compare/v0.3.7...v0.3.8) (2026-04-24)


### Other Changes

* **dependencies:** Update dependencies for all GitHub Actions workflows ([5998e40](https://github.com/jcouball/scripts/commit/5998e4048c4e5e8542809754b893392d1c3c4d77))

## [0.3.7](https://github.com/jcouball/scripts/compare/v0.3.6...v0.3.7) (2026-04-24)


### Other Changes

* Allow manual re-run of homebrew-tap update step ([0716b32](https://github.com/jcouball/scripts/commit/0716b3222afe94cc8bb21ed034d54eb4f8d8e0ca))

## [0.3.6](https://github.com/jcouball/scripts/compare/v0.3.5...v0.3.6) (2026-04-24)


### Other Changes

* Update ci build dependencies ([b6418b0](https://github.com/jcouball/scripts/commit/b6418b02a7dc1810ac601e27d3e91a4db21bdf1c))

## [0.3.5](https://github.com/jcouball/scripts/compare/v0.3.4...v0.3.5) (2026-04-24)


### Features

* Add github-list-repos-with-secret and github-set-repo-secret scripts ([59d899e](https://github.com/jcouball/scripts/commit/59d899edf1ff8cf2a7c2db78116f35565cae2f96))

## [0.3.4](https://github.com/jcouball/scripts/compare/v0.3.3...v0.3.4) (2026-03-15)


### Other Changes

* Update dependencies for the build ([a8a7bf3](https://github.com/jcouball/scripts/commit/a8a7bf3c28128f5f2d477a0228c2ee03decc2d20))

## [0.3.3](https://github.com/jcouball/scripts/compare/v0.3.2...v0.3.3) (2026-03-15)


### Features

* **git-amend:** Add script to safely amend commits on the current branch ([081f297](https://github.com/jcouball/scripts/commit/081f297e01b84c0c8360511ce6009d9e57200ea1))

## [0.3.2](https://github.com/jcouball/scripts/compare/v0.3.1...v0.3.2) (2025-10-11)


### Bug Fixes

* Bypass brew environment sanitization for asdf ([42a463f](https://github.com/jcouball/scripts/commit/42a463fd1b7dea0dd8db4196521d28a2c156b10a))

## [0.3.1](https://github.com/jcouball/scripts/compare/v0.3.0...v0.3.1) (2025-10-11)


### Features

* Update brew if any tap is outdated ([af70237](https://github.com/jcouball/scripts/commit/af702375d774474a90ab9c591af818d2a827374f))

## [0.3.0](https://github.com/jcouball/scripts/compare/v0.2.3...v0.3.0) (2025-10-11)


### ⚠ BREAKING CHANGES

* rename asdf-updates to asdf-update-tools

### Features

* Rename asdf-updates to asdf-update-tools ([dcbdf1f](https://github.com/jcouball/scripts/commit/dcbdf1fd09370e6cca5a41278c6fb0dcf9d53481))


### Other Changes

* Give a reminder in a comment why the brew_needs_update function is used ([3a9f044](https://github.com/jcouball/scripts/commit/3a9f0442986ccf3ccb877f32d107b50497080950))

## [0.2.3](https://github.com/jcouball/scripts/compare/v0.2.2...v0.2.3) (2025-09-10)


### Other Changes

* Move all functionality of brew-upgrade-all into functions ([400143f](https://github.com/jcouball/scripts/commit/400143fe98069b9d476f323478e3673280bedb93))

## [0.2.2](https://github.com/jcouball/scripts/compare/v0.2.1...v0.2.2) (2025-09-04)


### Features

* Add bundle-gem script to create a gem using bundle gem with sensable defaults ([1bfc0b3](https://github.com/jcouball/scripts/commit/1bfc0b30518da9f44ac0edc3976a8c87cd1350c1))

## [0.2.1](https://github.com/jcouball/scripts/compare/v0.2.0...v0.2.1) (2025-08-22)


### Features

* Add the asdf-updates command ([fd78db8](https://github.com/jcouball/scripts/commit/fd78db817b0b094ef9eec69c5a5b98f135ac744e))


### Bug Fixes

* Fix typo in the help output of the ai-prompt command ([9e11db9](https://github.com/jcouball/scripts/commit/9e11db9105ad2b4534b0946cc58087d0c43a5433))

## [0.2.0](https://github.com/jcouball/scripts/compare/v0.1.11...v0.2.0) (2025-07-24)


### ⚠ BREAKING CHANGES

* use brew-upgrade-all to upgrade brew packages and Mac App store packages

### Bug Fixes

* Make `brew upgrade` be greedy so it updates all out-of-date packages ([7eb4e2c](https://github.com/jcouball/scripts/commit/7eb4e2c2fbe32e231abc223fd054a5c867e5956d))

## [0.1.11](https://github.com/jcouball/scripts/compare/v0.1.10...v0.1.11) (2025-07-23)


### Bug Fixes

* Fix display of Mac App Store app name ([1181e8c](https://github.com/jcouball/scripts/commit/1181e8c0cec3cf3e5ea707091dae6270e2f20a12))

## [0.1.10](https://github.com/jcouball/scripts/compare/v0.1.9...v0.1.10) (2025-07-23)


### Bug Fixes

* Call mas upgrade for every installed mas application ([e199ec9](https://github.com/jcouball/scripts/commit/e199ec9aa00d1933a64bc1dcf4ad412262ddceb2))

## [0.1.9](https://github.com/jcouball/scripts/compare/v0.1.8...v0.1.9) (2025-07-13)


### Features

* Add upgrade-all script to update Homebrew and Mac App Store apps ([de83aa3](https://github.com/jcouball/scripts/commit/de83aa3820baa3dffa6fad62c4fbaf5826da1576))
* Update ai-prompt script to create prompt from an ERB template ([3776e23](https://github.com/jcouball/scripts/commit/3776e23b512a62e8567eb90a23d1089aedce8c16))


### Other Changes

* Describe the scripts included in this homebrew formula ([1ff6220](https://github.com/jcouball/scripts/commit/1ff6220cf681615fc203dfd0c0ed9336a4c06b15))

## [0.1.8](https://github.com/jcouball/scripts/compare/v0.1.7...v0.1.8) (2025-05-15)


### Features

* **git-branch-prune:** Add --quiet mode ([7c004d8](https://github.com/jcouball/scripts/commit/7c004d84656bf593288319f81d80618762b79b8b))

## [0.1.7](https://github.com/jcouball/scripts/compare/v0.1.6...v0.1.7) (2025-05-15)


### Features

* Allow git-branch-prune to skip user confirmation ([03e7e92](https://github.com/jcouball/scripts/commit/03e7e9209d4d1c4ecca0b037535a72d797fee021))

## [0.1.6](https://github.com/jcouball/scripts/compare/v0.1.5...v0.1.6) (2025-05-15)


### Bug Fixes

* Fix an error where grep failing in a pipeline (which is expected) would fail the script ([1e403ab](https://github.com/jcouball/scripts/commit/1e403aba2f2ed2f05d6b3e1e046ac8c27f9f47c6))

## [0.1.5](https://github.com/jcouball/scripts/compare/v0.1.4...v0.1.5) (2025-05-15)


### Features

* Add the git-branch-prune command ([e007e35](https://github.com/jcouball/scripts/commit/e007e354e1544f0fea59048ba894e608104765bd))

## [0.1.4](https://github.com/jcouball/scripts/compare/v0.1.3...v0.1.4) (2025-05-14)


### Other Changes

* **git-clone:** Enhance error handling, URL/path parsing, and cleanup logic ([cca6d5f](https://github.com/jcouball/scripts/commit/cca6d5f26e7e64893bbd3101bee3f1980e60d66a))

## [0.1.3](https://github.com/jcouball/scripts/compare/v0.1.2...v0.1.3) (2025-05-14)


### Other Changes

* Use a PAT token with more permissions instead of the default token ([e504d55](https://github.com/jcouball/scripts/commit/e504d559e381f03ba517eb1f8bbe9d1b7b78b19c))

## [0.1.2](https://github.com/jcouball/scripts/compare/v0.1.1...v0.1.2) (2025-05-14)


### Other Changes

* **git-clone:** Make improvements to the git-clone script ([c5b5092](https://github.com/jcouball/scripts/commit/c5b50923a4d7b7e97edbc7d0f9724af9f4dc2e49))

## [0.1.1](https://github.com/jcouball/scripts/compare/v0.1.0...v0.1.1) (2025-05-14)


### Other Changes

* Create an automated release workflow based on conventional commits ([4d10b81](https://github.com/jcouball/scripts/commit/4d10b812c72baf75af7a0a9e6ef7c6724ef22cc1))
* Fix markdownlint offense in the README ([b97ceaa](https://github.com/jcouball/scripts/commit/b97ceaa1f68b4c3e94446bec64657bf9b758c714))
* Include a MIT license in the project ([468d206](https://github.com/jcouball/scripts/commit/468d206df7f115b5b7d05fe130273fd4f71994ca))
* Include all inputs when triggering the homebrew tap release workflow ([f47ac90](https://github.com/jcouball/scripts/commit/f47ac90d8d53dc0725171c67347aa46312d8ebc1))
* Update release instructions ([4277c9d](https://github.com/jcouball/scripts/commit/4277c9d2a0eb513fc6504424fc2548643c37d0e2))
* Use a GitHub personal access token to create the release PR ([678ff20](https://github.com/jcouball/scripts/commit/678ff20a1e4f1141216baf6a7c1b4439114cabe0))

## Changelog
