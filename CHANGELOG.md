# Changelog

## [0.5.0](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.4.1...v0.5.0) (2026-12-05)


### Features

* **extension:** upgrade UI extension to React 19 for ArgoCD 3.5+ ([#243](https://github.com/alexandrevilain/argo-cd-assistant/issues/243)) ([099d409](https://github.com/alexandrevilain/argo-cd-assistant/commit/099d409506536ed8e7d3c99f439970913423e9a8))

## [0.4.1](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.4.0...v0.4.1) (2026-09-28)


### Bug Fixes

* **argocd:** stop leaking the API token in error logs ([#227](https://github.com/alexandrevilain/argo-cd-assistant/issues/227)) ([0685f93](https://github.com/alexandrevilain/argo-cd-assistant/commit/0685f93d982f000e82aeaebb5a1b5057c44101ba))

## [0.4.0](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.3.0...v0.4.0) (2026-09-27)


### Features

* **backend:** add ARGOCD_SERVER_URL to override the Argo CD API URL  ([#217](https://github.com/alexandrevilain/argo-cd-assistant/issues/217)) ([cde2f96](https://github.com/alexandrevilain/argo-cd-assistant/commit/cde2f963d34b27e5ccd751b0d5b77d193920b64e))

## [0.3.0](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.2.0...v0.3.0) (2026-08-01)


### Features

* **backend:** add structured logging and agent observability ([#160](https://github.com/alexandrevilain/argo-cd-assistant/issues/160)) ([33100ea](https://github.com/alexandrevilain/argo-cd-assistant/commit/33100eacd36f34675880d6342276a66383c27da3))


### Performance Improvements

* **components:** prevent unnecessary re-renders ([#96](https://github.com/alexandrevilain/argo-cd-assistant/issues/96)) ([2bf1125](https://github.com/alexandrevilain/argo-cd-assistant/commit/2bf1125c296999cf48d2d1e074b96d8a2168d964))


### Documentation

* add CLAUDE.md for Claude Code guidance ([#168](https://github.com/alexandrevilain/argo-cd-assistant/issues/168)) ([a831e20](https://github.com/alexandrevilain/argo-cd-assistant/commit/a831e20efe8d228325d41a5980b3a026cdfeea72))


### Code Refactoring

* use static tool() instead of dynamicTool() ([#167](https://github.com/alexandrevilain/argo-cd-assistant/issues/167)) ([5b3cf86](https://github.com/alexandrevilain/argo-cd-assistant/commit/5b3cf8694c8355b6b202527282cfe784c0ca1937))


### Continuous Integration

* configure release-please tags and PR titles ([#185](https://github.com/alexandrevilain/argo-cd-assistant/issues/185)) ([55cb7b2](https://github.com/alexandrevilain/argo-cd-assistant/commit/55cb7b2e74d204c3a299f8d698c2c6d9e759b7b9))
* show all changelog sections except chore in release-please ([#169](https://github.com/alexandrevilain/argo-cd-assistant/issues/169)) ([1ab1a87](https://github.com/alexandrevilain/argo-cd-assistant/commit/1ab1a8796ab8cc42c81e1482824841d18060ff95))

## [0.2.0](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.1.0...v0.2.0) (2025-11-11)


### Features

* **agent:** clarify application scope in system prompt ([#35](https://github.com/alexandrevilain/argo-cd-assistant/issues/35)) ([a66dc79](https://github.com/alexandrevilain/argo-cd-assistant/commit/a66dc79cb846bbbaab7e30f2864851696a9c2555))
* **messages:** add syntax highlighting and GFM support to markdown rendering and enable vertical scrolling for expanded reasoning content ([fa41253](https://github.com/alexandrevilain/argo-cd-assistant/commit/fa41253f62807398bcd367194149cd96e900ca92))

## [0.1.0](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.0.2...v0.1.0) (2025-11-08)


### Features

* **backend:** add support for custom system prompts via file configuration ([#17](https://github.com/alexandrevilain/argo-cd-assistant/issues/17)) ([216d8db](https://github.com/alexandrevilain/argo-cd-assistant/commit/216d8dbfa227b5ea4b7c81c2768d5a7bad147eaa))
* **ui:** add Reasoning support ([#32](https://github.com/alexandrevilain/argo-cd-assistant/issues/32)) ([5e09471](https://github.com/alexandrevilain/argo-cd-assistant/commit/5e09471dabd81e9d6ed94f66dd0fe3101d0e6a40))

## [0.0.2](https://github.com/alexandrevilain/argo-cd-assistant/compare/v0.0.1...v0.0.2) (2025-10-25)


### Bug Fixes

* **build:** fix TypeScript path aliases and Docker build configuration ([bce8f59](https://github.com/alexandrevilain/argo-cd-assistant/commit/bce8f59e160a954321411193d3aee7008765f3c8))

## 0.0.1 (2025-10-25)


### Features

* **project:** initial commit ([d7d5c9a](https://github.com/alexandrevilain/argo-cd-assistant/commit/d7d5c9aad3c304d0466efbd6b2af24473ca4e935))
