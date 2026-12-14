# Changelog

All notable changes to the SDK surface consumed by external hosts (the
`nautilus-backtest`, `nautilus-common`, `nautilus-model` and `nautilus-core`
crates, in particular `nautilus_backtest::sdk`) are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the SDK tags follow [Semantic Versioning](https://semver.org/) as described
in [RELEASING.md](RELEASING.md). SDK tags are named `sdk-vX.Y.Z` and are
independent of the workspace crate version (`Cargo.toml`) and of the upstream
release notes in [RELEASES.md](RELEASES.md).

## [Unreleased]

## [sdk-v0.1.0]

First tagged SDK release. It snapshots the state consumed by `trading_bot` at
rev `f915b050cc6a4284b5a6f6e327a46cd926714df4` plus later repository-only
changes (licensing audit, this changelog, release process and SDK CI).

### Added
- Embeddable bar-simulation SDK in `nautilus_backtest::sdk` for external host
  applications.
- `CHANGELOG.md`, `RELEASING.md` and the `sdk-ci` GitHub Actions workflow.
- `LICENSING.md` licensing audit and desktop distribution notes.

### Notes
- This repository is a fork of [NautilusTrader](https://github.com/nautechsystems/nautilus_trader)
  by Nautech Systems and is licensed under the LGPL-3.0-or-later. See
  [LICENSING.md](LICENSING.md) for provenance, dependency licenses and
  distribution caveats.
- The SDK surface is pre-1.0: minor versions (`0.Y.0`) may contain breaking
  changes, which are always called out under a "Changed" or "Removed" heading.

[Unreleased]: https://github.com/MHughesDev/market_simulator/compare/sdk-v0.1.0...HEAD
[sdk-v0.1.0]: https://github.com/MHughesDev/market_simulator/releases/tag/sdk-v0.1.0
