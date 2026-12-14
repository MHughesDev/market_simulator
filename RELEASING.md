# Releasing the SDK

`trading_bot` consumes this repository as a git dependency on four crates:
`nautilus-backtest`, `nautilus-common`, `nautilus-model` and `nautilus-core`.
SDK releases are git tags named `sdk-vX.Y.Z`. They are separate from the
workspace crate version and from the upstream-style notes in `RELEASES.md`.

## Semver policy

The versioned surface is what `trading_bot` uses: the public API of the four
crates above, with `nautilus_backtest::sdk` as the primary entry point.

- **Patch (`X.Y.Z+1`)**: bug fixes and internal changes with no API or
  behavioural contract change.
- **Minor (`X.Y+1.0`)**: backwards-compatible additions. While `X = 0`, minor
  bumps may also contain breaking changes to the SDK surface; list them under
  "Changed" or "Removed" in `CHANGELOG.md`.
- **Major (`X+1.0.0`)**: breaking changes once the SDK is at `1.0.0` or later
  (removed or changed public items, changed simulation results for the same
  inputs, raised MSRV that consumers must adopt).

Changes outside that surface (Python bindings, adapters, docs) do not require a
bump on their own.

## Cutting a release

1. Move the `[Unreleased]` entries in `CHANGELOG.md` under a new
   `## [sdk-vX.Y.Z]` heading and update the compare links.
2. Merge to `main` via PR; the `sdk-ci` workflow must pass.
3. Tag the merge commit and push the tag (the tag push re-runs `sdk-ci`):

   ```bash
   git checkout main && git pull
   git tag -a sdk-vX.Y.Z -m "SDK vX.Y.Z"
   git push origin sdk-vX.Y.Z
   ```

Tags are immutable. Never move or delete a published tag; publish a new patch
version instead.

## Bumping the consumer pin (trading_bot)

In `trading_bot/Cargo.toml`, the four `nautilus-*` dependencies must all point
at the same tag so Cargo resolves a single copy of the tree:

```toml
nautilus-backtest = { git = "https://github.com/MHughesDev/market_simulator", tag = "sdk-vX.Y.Z" }
nautilus-common   = { git = "https://github.com/MHughesDev/market_simulator", tag = "sdk-vX.Y.Z" }
nautilus-model    = { git = "https://github.com/MHughesDev/market_simulator", tag = "sdk-vX.Y.Z" }
nautilus-core     = { git = "https://github.com/MHughesDev/market_simulator", tag = "sdk-vX.Y.Z" }
```

Then run `cargo update -p nautilus-backtest` (or `cargo update` for the git
sources), build and test `trading_bot`, and commit `Cargo.toml` and `Cargo.lock`
together.
