# Licensing audit and distribution notes

Status: engineering fact-finding, not legal advice. Items for counsel are flagged **[COUNSEL]**.
Audit date: 2026-12-14, against `main` at commit `708dba6`. Backlog ID: V0.24.

## 1. The repository's own license and provenance

Facts verified from the tree:

- `LICENSE` is the unmodified GNU LGPL v3 text. `Cargo.toml` (`[workspace.package]`) declares `license = "LGPL-3.0-or-later"`; `pyproject.toml` declares `LGPL-3.0-or-later` and the "LGPLv3+" classifier. All 44 workspace crates inherit `LGPL-3.0-or-later`.
- Provenance: this repo is a derivative of **NautilusTrader** (`nautechsystems/nautilus_trader`), published by Nautech Systems Pty Ltd. Evidence:
  - `Cargo.toml` still has `authors = ["Nautech Systems <info@nautechsystems.io>"]`, `repository = "https://github.com/nautechsystems/nautilus_trader"`, `homepage = "https://nautilustrader.io"`.
  - 2,316 `.rs` and 1,240 `.py` files carry the header "Copyright (C) 2015-2026 Nautech Systems Pty Ltd ... Licensed under the GNU Lesser General Public License Version 3.0". Crates are still named `nautilus-*`, and the Python package directory is `nautilus_trader/`.
  - `CLA.md` is Nautech Systems' contributor agreement (assigns broad rights to Nautech, governed by NSW law) with the repo URL rewritten to `market-simulator-team/market_simulator`.
  - `README.md` and `TRADEMARK.md` appear to be a find-and-replace rebrand of upstream text ("Market Simulator" for "NautilusTrader"). `TRADEMARK.md` still asserts that Nautech Systems Pty Ltd owns the marks.
- Consequence: copyright in the bulk of the code belongs to Nautech Systems (and its contributors under its CLA). The LGPL grants us a license; it does not make this repo's maintainers the copyright owners of upstream code. Any commercial-license or relicensing right sits with Nautech Systems, not with this repo.
- Rebrand issues: (a) LGPL-3.0 section 4/5 and GPL-3.0 section 5 require preserving copyright and license notices (headers are preserved, which is good); modified versions should carry prominent change notices **[COUNSEL]**. (b) The name "Nautilus"/"NautilusTrader" and the upstream trademark policy are not licensed by the LGPL; the current `TRADEMARK.md` text is copied from upstream and misstates ownership of the "Market Simulator" name. Also `CLA.md` binds contributors to Nautech Systems, which is probably not intended for this fork **[COUNSEL]**.
- Not verified from the tree: whether any fork-specific code exists that is not Nautech-derived, and whether upstream offers a commercial license. Upstream's public position should be checked directly with Nautech Systems.

## 2. Dependency license inventory

Method: `cargo metadata --locked` on the workspace (862 packages: 44 workspace crates plus 818 third-party). `cargo-deny`/`cargo-license` were not installed; the repo's own `deny.toml` `[licenses].allow` list is consistent with the results below. Python dependencies (`uv.lock`) were **not** audited here.

Third-party summary (SPDX as declared by each crate; "OR" expressions can be satisfied by the permissive option):

| Category | Count (approx.) | Notes |
|---|---|---|
| MIT / Apache-2.0 (incl. dual) | ~700 | Permissive |
| BSD-2/3, ISC, Zlib, BSL-1.0, 0BSD, Unlicense, CC0, Unicode-3.0, bzip2-1.0.6, CDLA-Permissive-2.0 | ~110 | Permissive; CDLA applies to webpki root data |
| **GPL / AGPL** | **0** | None found |
| **LGPL** (third-party) | **0 effective** | `r-efi` 5.3.0/6.0.0 is `MIT OR Apache-2.0 OR LGPL-2.1-or-later`, so choose MIT/Apache. The only LGPL code in the build is this repo itself. |
| **MPL-2.0** | 3 | `cbindgen` 0.29.3 (build-time tool only, not linked); `fastrlp` 0.3.1 and 0.4.0 (linked, via `ruint`). File-level copyleft: modifications to those files must be shared; unmodified use in a larger work is fine. |
| **Unknown / custom** | 3 | `implied-vol` 2.0.0 (no SPDX field; has a `LICENSE` file; `deny.toml` clarifies as MIT; linked by `nautilus-model`). `dydx-proto` 0.4.0 (`LicenseRef-dYdX-Custom`; `deny.toml` treats as MIT-like; linked by `nautilus-dydx`). `ecgfp5` 0.1.0 (git dependency, no license metadata or file in the package; dev-dependency of `nautilus-lighter`, so not shipped in release builds). Verify each against its upstream **[COUNSEL]**. |
| Mixed AND-expressions | few | `ring` (Apache-2.0 AND ISC), `aws-lc-sys` (multiple permissive incl. OpenSSL-derived terms in its bundle), `brotli`, `matchit`, `arrow-array`: all permissive, with attribution obligations. |

Practical takeaway: the only strong-copyleft-adjacent license in the shipped graph is the LGPL-3.0 of this repo itself. Permissive dependencies require reproducing notices in a distributed binary; a `THIRD_PARTY_NOTICES` file should be generated at release time (e.g. `cargo about` or `cargo-deny`) for the desktop app.

## 3. What LGPL-3.0 implies

Caveats: LGPL was drafted around C-style linking. How it maps to Rust crates, `rlib` static linking, PyO3 extension modules and Python imports is not settled law **[COUNSEL]**.

### (a) Server-side SaaS only

- The LGPL (like GPL-3.0, unlike AGPL) is triggered by *conveying* copies, not by users interacting with software over a network. Running the engine on our own servers and exposing results via API does not convey it, so there is no source-offer obligation for SaaS use, including closed-source code in the same service.
- Obligations arise only if we deliver the library (or a binary containing it) to others, including customers' machines, on-prem installs, containers handed to customers, or downloadable CLIs.
- Internal modifications used only server-side need not be published. Publishing them is still advisable if we ever want upstream to merge them.

### (b) Static linking into a closed-source desktop binary

- Distributing a binary that statically links the library (Rust `rlib` into a Tauri executable is static by default) is "conveying a Combined Work" (LGPL section 4). Our own app code would be an "Application".
- Required: license notices and a copy of the LGPL/GPL texts; and **either** (4d0) ship the library in a form that lets the user relink or replace it (i.e. provide Application object code/sources in linkable form, or use a suitable shared-library mechanism), **or** (4d1) use a shared-library mechanism that loads a compatible, user-replaceable copy. Also: provide the "Minimal Corresponding Source" for the library and our modifications to it; do not use terms that forbid modification for the purpose of debugging/reverse engineering linked-in changes (section 4); and installation information if the device is a "User Product" (consumer devices; section 6 of GPL-3.0), which is unlikely for a desktop PC app but check **[COUNSEL]**.
- Our proprietary EULA cannot prohibit reverse engineering to the extent needed to debug modifications of the LGPL library.
- Static linking with an all-rights-reserved Application and no relink path is the non-compliant case. It is the one to avoid.

### (c) Options

1. **Dynamic linking / separately loaded library.** Build the engine as a `cdylib`/shared library (`nautilus-pyo3` already builds `cdylib`; the `capi`/FFI surface via `cbindgen` is another option) and have the Tauri app load it. Satisfies LGPL 4d1 if users can swap in a modified build with a compatible ABI. Rust has no stable ABI, so the boundary should be a C ABI or Python module interface; this limits API richness. A Python-embedded design (shipping the `nautilus_trader` wheel and our code as separate Python modules) is a similar pattern but the "Application"/"Combined Work" boundary is less clear **[COUNSEL]**.
2. **Separate process with IPC (sidecar).** Ship the engine as its own executable (Tauri "sidecar") that the closed-source UI talks to over a local socket/stdio/HTTP. Generally considered aggregation of separate programs rather than a combined work, and the cleanest isolation. Still obligations for the engine executable itself: notices, license text, corresponding source for the engine (and our modifications), and a way to replace it (it is a standalone binary, so trivial if the UI does not pin its hash). Verify that the IPC protocol is not so intimate (shared data structures, in-memory types) that it blurs the boundary **[COUNSEL]**.
3. **Relinkable object files.** Keep static linking but ship the closed-source application as object files/`rlib`s plus a build script so users can relink against a modified engine (LGPL 4d0). Legally workable, commercially unattractive (exposes app internals in linkable form), and awkward with Tauri/Rust toolchains.
4. **Publish modifications.** Regardless of option, any modifications to the LGPL engine that ship in a distributed binary must be released under LGPL. Keeping the fork's engine changes in a public repo, clearly separated from proprietary code, is the simplest compliance posture. Proprietary strategy/UI code should live in separate crates/packages that only use the public API.
5. **Commercial license from upstream.** Nautech Systems (the copyright holder) can grant different terms. Whether they offer this must be asked directly; their CLA grants them sublicensing rights, which suggests dual-licensing is feasible for them. This repo's maintainers cannot grant it themselves for upstream-owned code **[COUNSEL]**.
6. **No local engine.** Desktop client remains a thin UI to the server-side engine (SaaS). No distribution of the library, so no LGPL obligations. Loses the offline/local-backtest benefit.

## 4. Recommendation for the desktop app

Primary: **Option 2, ship the engine as a separate sidecar process** (own executable built from this fork), with the closed-source Tauri UI and any proprietary logic communicating over local IPC using a documented, narrow protocol. Combine with option 4: keep every modification to engine code in this public LGPL repo, and publish the corresponding source for each released sidecar binary (tag + source tarball linked from the app's About/Licenses screen).

Why: it keeps the proprietary app out of the Combined Work analysis, avoids relying on unsettled Rust-static-linking interpretations, and the sidecar remains user-replaceable. Cost: IPC overhead and a packaging step; the engine's large Python/PyO3 surface may favour the sidecar being the Python+Rust engine process.

Fallback if in-process embedding is needed for performance: option 1 (shared library behind a C ABI) after counsel review, never plain static linking. In parallel, ask Nautech Systems about commercial terms (option 5) before committing to launch, since it would remove the constraints.

Do not ship: a statically linked closed-source Tauri binary containing `nautilus-*` crates.

Also required for any distributed build: bundled `LICENSE`, a generated third-party notices file (section 2), the corresponding-source offer/link, and a change notice on modified files.

## 5. Questions for counsel

1. Does the sidecar-with-IPC design avoid creating a "Combined Work" under LGPL-3.0 for our UI and proprietary code, given our protocol design? What boundary features would undermine that?
2. Is Rust static linking (including via `rlib`) of an LGPL library into a closed binary compliant if we provide relinkable objects, or is it effectively unworkable? Same question for a PyO3 extension module and embedded Python.
3. Which of our modifications and which new code (e.g. adapters, wrappers living in the same crates) count as "based on the Library" and must be LGPL-licensed?
4. What are the obligations in respect of this repo's rebrand: notices, change statements, removing or correcting `TRADEMARK.md` and `CLA.md` claims, use of "Nautilus" naming in crates/package names, and whether the rename is permitted under upstream's trademark policy?
5. Should we approach Nautech Systems for a commercial license or written confirmation of our interpretation, and what is the risk in not doing so?
6. Do the EULA/SaaS terms need carve-outs (reverse engineering for debugging linked modifications; third-party notices)?
7. Verify the unclear dependency licenses: `implied-vol`, `dydx-proto` (`LicenseRef-dYdX-Custom`), `ecgfp5` (no license metadata), plus MPL-2.0 handling for `fastrlp`.
8. Python dependencies (`uv.lock`) and any bundled data/market-data licensing are out of scope of this audit; should they be audited before distribution?
9. Does Tauri's own licensing (MIT/Apache) and platform code-signing/notarization or store distribution (macOS App Store, Microsoft Store) conflict with LGPL-3.0 anti-lock-down terms (GPL-3.0 section 6 for "User Products")?
