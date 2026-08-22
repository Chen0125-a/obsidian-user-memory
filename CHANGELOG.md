# Changelog

All notable changes to the standalone repository are documented here. The project follows [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-08-22

### Fixed

- Narrow credential-bearing filename detection so design-system files such as `token-architecture.md` and `html-token-validator.py` are not false positives.
- Continue to block likely credential artifacts such as `github-token.txt`, `credentials.json`, `auth.json`, private keys, and high-confidence secret content.

### Verification

- 30 Python tests pass on Windows with Python 3.8.
- A live two-root audit covering the user Codex and managed Agent Skill directories completes with no missing assets or security findings.

## [1.0.0] - 2026-08-22

### Added

- First standalone release of `obsidian-user-memory`.
- Four-layer continuity model: Obsidian canonical ledger, optional verified agent-local mirror, portable behavior rules, and Skill capability inventory.
- Fingerprinted lifecycle index, selective runtime context, review dates, evidence gates, and context budgets.
- Dry-run-first Agent onboarding, export, verification, restore, and conflict protection.
- Credential-pattern blocking, source integrity checks, and fresh-context acceptance contracts.
- Release-quality README, architecture diagram, MIT license, and upgrade guidance.

### Verification

- 29 Python tests pass on Windows with Python 3.8.
- Eleven controlled source files match the previously distributed Skill branch after LF normalization.
