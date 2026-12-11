# Changelog

## [2.3.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.8...v2.3.0) (2026-12-11)


### Features

* **security-scans:** add a Semgrep code scan (OS-72) ([#57](https://github.com/Iron-Sheepdog/devops-workflows/issues/57)) ([7bd1666](https://github.com/Iron-Sheepdog/devops-workflows/commit/7bd16664d0bdf8319dc3d19374e3642e8c3d225a))

## [2.2.8](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.7...v2.2.8) (2026-12-04)


### Continuous Integration

* **gemini-review:** review once, re-review on a label, hide earlier summaries ([#53](https://github.com/Iron-Sheepdog/devops-workflows/issues/53)) ([28d3f2d](https://github.com/Iron-Sheepdog/devops-workflows/commit/28d3f2dcf1d077de6ffabc792424d141ad5ed32e))

## [2.2.7](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.6...v2.2.7) (2026-12-02)


### Continuous Integration

* **gemini-review:** default the review model to gemini-4-neon ([#51](https://github.com/Iron-Sheepdog/devops-workflows/issues/51)) ([0c2d3c6](https://github.com/Iron-Sheepdog/devops-workflows/commit/0c2d3c6c891b95aae471107e2b0759c6093dc701))

## [2.2.6](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.5...v2.2.6) (2026-11-23)


### Continuous Integration

* **gemini-review:** pin gemini cli to 0.69.0 ([#49](https://github.com/Iron-Sheepdog/devops-workflows/issues/49)) ([7b9006e](https://github.com/Iron-Sheepdog/devops-workflows/commit/7b9006e7fe0bda147f92a6f44fe0cb77e9fd57c9))

## [2.2.5](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.4...v2.2.5) (2026-11-18)


### Continuous Integration

* **release-please:** use ISD CI App token ([#47](https://github.com/Iron-Sheepdog/devops-workflows/issues/47)) ([e8e3ad3](https://github.com/Iron-Sheepdog/devops-workflows/commit/e8e3ad3c4d59b63d74f487914c7d8f67f222fea5))

## [2.2.4](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.3...v2.2.4) (2026-11-09)


### Continuous Integration

* **gemini-review:** default gemini_model to gemini-4-argon ([#45](https://github.com/Iron-Sheepdog/devops-workflows/issues/45)) ([a131067](https://github.com/Iron-Sheepdog/devops-workflows/commit/a13106775fb67381cf0d7de1d04df0b3ca440ab5))
* **gemini-review:** replace deprecated tools.exclude with a policy engine deny rule ([#43](https://github.com/Iron-Sheepdog/devops-workflows/issues/43)) ([9ed5114](https://github.com/Iron-Sheepdog/devops-workflows/commit/9ed511489ce56fc8fdcfc01d6ad217c570934976))

## [2.2.3](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.2...v2.2.3) (2026-10-16)


### Continuous Integration

* **gemini-review:** finish reviews of large PRs within the turn limit ([#42](https://github.com/Iron-Sheepdog/devops-workflows/issues/42)) ([6412150](https://github.com/Iron-Sheepdog/devops-workflows/commit/6412150f1563e2cbf760379bd987acf285bb6ce2))

## [2.2.2](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.1...v2.2.2) (2026-08-07)


### Continuous Integration

* **gemini-review:** raise default timeout_minutes to 10 ([#40](https://github.com/Iron-Sheepdog/devops-workflows/issues/40)) ([942e7bc](https://github.com/Iron-Sheepdog/devops-workflows/commit/942e7bcd2e2a93cf2b5597d1da1e94c45ca207fc))

## [2.2.1](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.2.0...v2.2.1) (2026-08-05)


### Bug Fixes

* **release-please:** make ci-type commits releasable ([#38](https://github.com/Iron-Sheepdog/devops-workflows/issues/38)) ([607f6f9](https://github.com/Iron-Sheepdog/devops-workflows/commit/607f6f9187475a114014d8e919537011aa423253))


### Continuous Integration

* **security-scans:** scan only the PR's commits with Gitleaks ([#37](https://github.com/Iron-Sheepdog/devops-workflows/issues/37)) ([c086279](https://github.com/Iron-Sheepdog/devops-workflows/commit/c0862799ff328dea3cf689225bb238e14bcf35fd))

## [2.2.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.1.0...v2.2.0) (2026-07-28)


### Features

* **gemini-review:** expose timeout_minutes as a configurable input ([#35](https://github.com/Iron-Sheepdog/devops-workflows/issues/35)) ([95b2add](https://github.com/Iron-Sheepdog/devops-workflows/commit/95b2adde930d84b5eeb8637244fdadc91de62fe1))

## [2.1.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.0.1...v2.1.0) (2026-07-23)


### Features

* **ci:** add reusable PR title lint workflow ([#33](https://github.com/Iron-Sheepdog/devops-workflows/issues/33)) ([269e15c](https://github.com/Iron-Sheepdog/devops-workflows/commit/269e15c7b5e19839509cae401e096734ecdf1c36))

## [2.0.1](https://github.com/Iron-Sheepdog/devops-workflows/compare/v2.0.0...v2.0.1) (2026-07-21)


### Bug Fixes

* **gemini-review:** bake in a shared WIF default so Free-tier private repos work ([#31](https://github.com/Iron-Sheepdog/devops-workflows/issues/31)) ([d51dc19](https://github.com/Iron-Sheepdog/devops-workflows/commit/d51dc19b193c8cdad17b4044de97e2d46496a6fb))

## [2.0.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v1.3.0...v2.0.0) (2026-07-20)


### ⚠ BREAKING CHANGES

* **gemini:** the workflow_call GEMINI_API_KEY secret no longer exists. Callers still passing `secrets: GEMINI_API_KEY: ...` will fail with "secret ... is not defined in the referenced workflow" and must remove that block (no replacement secret needed - auth is automatic via WIF once infrastructure publishes the org-level GCP variables).

### Continuous Integration

* **gemini:** switch reusable review workflow to Vertex AI via WIF ([#27](https://github.com/Iron-Sheepdog/devops-workflows/issues/27)) ([d4914aa](https://github.com/Iron-Sheepdog/devops-workflows/commit/d4914aa5bd908d4098d35809022b7779526d07a0))

## [1.3.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v1.2.0...v1.3.0) (2026-06-18)


### Features

* **gemini-review:** increase max_session_turns default from 25 to 50 ([#16](https://github.com/Iron-Sheepdog/devops-workflows/issues/16)) ([6a85ab2](https://github.com/Iron-Sheepdog/devops-workflows/commit/6a85ab2a62aa5a5f367b6728b473280bc83fce7e))

## [1.2.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v1.1.0...v1.2.0) (2026-06-12)


### Features

* **ci:** add deterministic security scans (Gitleaks + Trivy) ([#11](https://github.com/Iron-Sheepdog/devops-workflows/issues/11)) ([3d120c3](https://github.com/Iron-Sheepdog/devops-workflows/commit/3d120c38689702c00526bf2b037e2a8da1e2cd31)), closes [#8](https://github.com/Iron-Sheepdog/devops-workflows/issues/8)

## [1.1.0](https://github.com/Iron-Sheepdog/devops-workflows/compare/v1.0.0...v1.1.0) (2026-06-10)


### Features

* **gemini-review:** sign off clean PRs with "LGTM :+1:" ([#12](https://github.com/Iron-Sheepdog/devops-workflows/issues/12)) ([0737771](https://github.com/Iron-Sheepdog/devops-workflows/commit/073777199273b8e5a3667ae0500d6180b3c4ac7d))

## 1.0.0 (2026-06-08)

Initial release of the reusable Gemini code review workflow.

### Features

* Reusable `gemini-review.yml` workflow built on the official `google-github-actions/run-gemini-cli` action and the `code-review` extension.
* Optional inputs: `additional_context`, `gemini_model`, `upload_artifacts`, `gemini_debug`, `max_session_turns`.
* Loads `AGENTS.md` as review context.
