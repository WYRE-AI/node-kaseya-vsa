## [1.0.2](https://github.com/WYRE-AI/node-kaseya-vsa/compare/v1.0.1...v1.0.2) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#47](https://github.com/WYRE-AI/node-kaseya-vsa/issues/47)) ([f0314b7](https://github.com/WYRE-AI/node-kaseya-vsa/commit/f0314b7057ae9eb0b6a11fcb2e8cc665c3bf32c5))

## [1.0.1](https://github.com/wyre-technology/node-kaseya-vsa/compare/v1.0.0...v1.0.1) (2026-05-20)


### Bug Fixes

* critical packaging exports resolution + lint/CI hardening ([#2](https://github.com/wyre-technology/node-kaseya-vsa/issues/2)) ([63fb3ce](https://github.com/wyre-technology/node-kaseya-vsa/commit/63fb3ce7247736606efe63d2e1450d033a01baa7))

# 1.0.0 (2026-04-30)


### Features

* initial SDK scaffold for Kaseya VSA REST API ([79506ad](https://github.com/wyre-technology/node-kaseya-vsa/commit/79506ad04f83b45be735e7411498419b0dac5597))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added

- `CODE_OF_CONDUCT.md` (Contributor Covenant).
- `.github/workflows/ci.yml` running lint, typecheck, build, and tests on
  pull requests and pushes to `main` (Node 22).

### Changed

- **Release workflow no longer persists a write-scoped git credential across `npm ci`.** The release job declares `contents: write`, which overrides this repo's read-only default workflow permission, so `actions/checkout`'s default persisted credential was write-scoped and lived in `.git/config` through dependency install, build and test — readable by any compromised dependency lifecycle script. `persist-credentials: false` is semantic-release's own documented GitHub Actions recipe; it authenticates its pushes from `GITHUB_TOKEN` directly and never needed the persisted credential. (CWE-250)

- Standardized on Node 22: `tsup` build target `node22` and
  `@types/node` `^22.0.0` (previously inconsistent: `@types/node ^20`,
  `engines.node >=22`, tsup target `node18`).

### Fixed

- Add `"type": "module"` to `package.json` so tsup emits `dist/index.cjs` (CJS)
  and `dist/index.js` (ESM), matching the `main`/`exports` map. Previously
  `require()` of the published package failed because tsup emitted
  `dist/index.js` as CJS and `dist/index.mjs` as ESM.
- Resolve ESLint errors blocking CI: removed an unnecessary type assertion in
  `src/auth.ts` and fixed unsafe-typed access in `tests/unit/auth.test.ts`.
- Resolve all `strict-boolean-expressions` lint warnings in `src/auth.ts`,
  `src/http.ts`, and `src/rate-limiter.ts` by handling nullish/empty cases
  explicitly. `npm run lint` is now clean.
