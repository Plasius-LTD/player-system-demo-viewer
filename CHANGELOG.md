# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.18] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.17] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.16] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.15] - 2026-10-29

- Verify standalone registry-only dependency installation and guard the complete lock graph against sibling-checkout links; document the static package's GPU-independent boundary.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-10-23

- Restore trusted push-only CI on the quarantined self-hosted Linux/X64 group; deny PR/manual runner entry points, bound validation jobs, retain strict install/coverage/package gates, and cover administrative artifact admission using metadata-only tests. Hosted OIDC production publication remains unchanged.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-09-13

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.6] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Added exact-commit CI dispatch and disabled package-manager cache finalization in both hosted validation jobs.
  - (placeholder)

- **Security**
  - Updated Vitest and its coverage adapter to 4.1.11, clearing the redirect-mock path traversal advisory.
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to reviewed CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Moved reviewed CI to explicit GitHub-hosted runners while retaining the same-repository pull-request guard.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - Pinned patched transitive build-tool dependencies for the current npm audit advisories.
  - (placeholder)

## [0.1.5] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-06-21

- bootstrap `@plasius/player-system-demo-viewer` from the schema package baseline with package governance, docs, tests, and demo scaffolding
- add demo performance, stability, and degraded-path validation contracts under `isekai.player-system.runtime-nfr.enabled`
- align bootstrap rollout documentation and exports on parent feature flag `isekai.player-system.packages.enabled`
- add privacy-safe sample persona and scaled composition contracts under `isekai.player-system.runtime-portability.enabled`
- add a static scenario catalog for awakening, mission guidance, focused panes, combat-safe tutorial reduction, institution routing, and points-ledger validation
- switch npm publication to a protected-main-safe release-prep PR plus publish-from-main workflow
[0.1.4]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.14
[0.1.15]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.15
[0.1.16]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.17
[0.1.18]: https://github.com/Plasius-LTD/player-system-demo-viewer/releases/tag/v0.1.18
