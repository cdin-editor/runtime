# Changelog

## [1.1.0] - 2026-12-06

### Added

- Add the Runtime-owned `view.split` command to create a new view of the
  active document in the semantic PaneTree. The command returns the stable
  split ID and resulting layout revision.
- Return the stable split-node ID as the second result from
  `Runtime:create_view(document_id, { split_with = ... })`.

### Fixed

- Validate initial split ratios against the accepted inclusive
  `0.1..0.8999` range, reject non-finite values and avoid treating invalid
  false-valued options as defaults.
- Keep failed split creation atomic across the Runtime view registry,
  PaneTree and semantic model revision.

## [1.0.0] - 2026-11-13

### Added

- Runtime-owned declarative extension presentation contributions for panels
  and prompts, including owner-scoped registration, updates, removal and
  lifecycle cleanup after failed initialization, unload and shutdown.
- Bounded validation for portable presentation data: stable widget identities,
  supported widget shapes, typed command actions, UTF-8 text, style values,
  and aggregate size, nesting and item-count limits.
- Regression coverage for incomplete document notification history, including
  truncated edit notifications and version-chain gaps that require an
  authoritative metadata resynchronization.

### Changed

- Restricted extension UI publication to the Runtime-owned semantic model.
  The legacy `core.ui.publish` passthrough is hidden from extensions by
  default; trusted embedders may explicitly enable it for migration with
  `allow_legacy_extension_ui_publish = true`.
- Defined the Runtime 1.0.0 package identity independently from the Runtime
  Host API, Frontend Protocol and Extension Contract version identities.
- Tightened the documented Extension Contract scope around the supported
  directory and single-file entry layouts, owner-scoped contributions and
  trusted embedding boundary.

### Packaging

- Finalized the platform-neutral Lua module package for PUC Lua 5.4.x
  consumers, with TAR.GZ as the canonical Registry artifact and ZIP as a
  companion download.
- Generate deterministic package manifests and SHA-256 checksums, verify
  extracted modules outside a Runtime checkout, and bind release metadata to
  the exact source commit.
- Prepare canonical ADR-0028 `runtime-1.0.0.json` publication metadata for
  the exact `v1.0.0` tag, including the Runtime Extension Contract 1.0.0 and
  Runtime Host API compatibility requirement.

## [1.0.0-rc.2] - 2026-11-10

### Artifact-first Runtime package

- Add a deterministic, platform-neutral Lua module archive alongside the
  contributor source archive. The module package contains only tracked Runtime
  Lua modules, package metadata and redistribution notices; it excludes Git,
  tests, CI and development files.
- Publish TAR.GZ as the single canonical universal Registry artifact and ZIP
  as a checksummed direct-download companion, avoiding duplicate Registry
  matches for the same target.
- Generate schema 1.1.0 Component Release Metadata from the exact source
  revision and real archive bytes, including the Runtime Extension Contract,
  Host API requirement, sizes, SHA-256 values, immutable asset URLs and
  build provenance.
- Verify checksums, archive paths, package manifests and extracted Lua 5.4
  loading outside the Runtime source checkout in the normal CI/release gate.
- The tag-backed `v1.0.0-rc.2` GitHub prerelease was published on
  2026-11-10 with the module TAR.GZ/ZIP packages and checksum inventory. Its
  historical metadata Release Asset uses the `runtime-1.0.0-rc.2.release.json`
  basename; that immutable asset is not the canonical ADR-0028
  `runtime-1.0.0-rc.2.json` identity. Do not rewrite or replace the RC2
  release. The forward-only publisher emits canonical metadata for a new tag.

### Runtime RC2 Registry integration candidate

- Add a separate immutable Release Metadata candidate
  `runtime-1.0.0-rc.2.json` that provides
  `org.cdin.runtime-extension-contract` version `1.0.0`, as defined by the
  merged Spec decision in PR #27.
- Update the tracked Registry/archive fallback module to report
  `1.0.0-rc.2`. Preserve the original RC1 metadata document, digest and source pin. The RC2
  metadata is now included in Registry Catalog commit
  `2a611eca830c0f235dacab04a1d006a8fd46e586`; CDIN pins that Catalog and its
  exact version check is running.
- The published `v1.0.0-rc.2` tag and Release are historical immutable
  identities. The static Catalog candidate and legacy `.release.json` asset
  are not retroactively converted to ADR-0028 publication metadata. A new
  exact-tag release is required for canonical Release discovery and CDIN
  artifact-first selection.

### IME composition context

- Add owner-thread `begin_ime_composition`, `validate_ime_composition` and `commit_ime_composition` operations. They bind final text to the captured visible/focused view, exact document version and Runtime-owned selection; transient preedit is not stored or published by Runtime.
- Validate that selection/focus/view/document changes reject a commit without mutating document bytes; successful non-empty commit follows the normal document replacement/undo path exactly once.

### Integration boundary

- These Runtime model primitives do not implement pointer geometry or drag preview. Backend still owns the per-client IME ID/state, queue-full retry, forced cancellation and exactly-once wire admission; Frontend owns native preedit rendering and conversion. Product advertisement remains gated on full component and CDIN conformance.

### Release metadata and verification

- Confirm the Registry source snapshot for package `1.0.0-rc.1` is 41 commits
  beyond the original release tag but retains the embedded RC1 package version.
  The exact CDIN manifest/runtime version check and tagged source-archive
  verification passed (see [docs/status.md](docs/status.md)).
- Resolve the RT-012 Extension Contract identity in Spec: the provider ID is
  `org.cdin.runtime-extension-contract`, and API label `1.0` maps to Registry
  SemVer `1.0.0`. The published RC1 metadata remains immutable and does not
  yet declare that provider; the declaration belongs in a new candidate
  metadata identity, not an in-place RC1 edit.

### Added

- Add semantic `PaneTree:set_split_ratio` and `Model:set_split_ratio` operations with bounded ratios, stable split IDs and nested-split coverage.
- Publish successful split-ratio updates as one UI model revision while preserving sibling identity, order and focus; reject invalid targets and ratios without changing the model revision.
- Resolver-backed extension loading through the trusted Runtime embedding API:
  `load_extension`, `unload_extension` and `list_extensions`.
- Entry modules are resolved as `init` within the extension namespace; nested
  `require` accepts bounded dotted module identifiers only.
- Resolver-backed lifecycle tests cover module loading, owner scoping, unload
  cleanup, unavailable resolver failure and path-traversal rejection.

### Security

- Align the README and Registry integration guide with package candidate `1.0.0-rc.1` and the frozen Host API `1.0.0`; explicitly track the missing RT-012 Extension Contract provider declaration without inventing a Registry contract identity.

- Extension lifecycle methods are not exposed as Frontend Protocol commands.
  Loading remains disabled when no approved Backend resolver is supplied.
- Runtime rejects path-like extension and nested module names before they reach
  the Backend resolver. Backend must still enforce canonical path confinement,
  symlink/reparse-point protection and source-size limits.

## [1.0.0-rc.1] - 2026-11-04

### Added

- Frozen Runtime Host API `1.0.0` contract with stable same-major /
  additive-minor compatibility policy.
- Host API compatibility tests: 1.1 is accepted by a 1.0 consumer; 0.x and
  2.x are rejected.

### Changed

- Runtime and FakeHost now require/advertise Host API `1.0.0`.
- Runtime no longer treats Host API as a provisional 0.x exact-match contract.

### Verification

- Lua unit and simulated-Host verification results are recorded in the
  release gate report.
- Backend build and test results are recorded separately.

### Release status

- This is a release candidate, not a stable Runtime release.
- Stable Runtime `1.0.0` remains gated on live Backend, Lua 5.4 and Kernel
  lifecycle/error-mapping integration, together with the outstanding
  extension and migration conformance requirements.

## [0.4.1] — 2026-11-04

### Fixed

- Release/test helper scripts invoke the Lua detector through `bash`, so source
  archives remain usable when executable mode bits are not preserved.
- Frontend Protocol negotiation now follows the accepted Protocol 1.x
  compatibility rule: the same major version and a provided minor version at
  least as new as the Runtime requirement. Protocol 0.x and 2.x remain rejected.
  This corrects the stale exact-match guard left behind during the 1.0.0 wire
  alignment; the provisional Runtime Host API 0.3.0 still requires an exact
  major/minor match.

### Verification

- Lua 5.4 unit tests: 137 assertions passed.
- Lua 5.4 simulated-Host integration tests: 131 assertions passed.
- `scripts/ci-check.sh`: passed.
- Source TAR and ZIP package tests: passed; archive checksums verified.

### Specification references

- [ADR-0018 — Frontend Protocol wire format](https://github.com/cdin-editor/spec/blob/main/docs/adr/ADR-0018-frontend-protocol-wire.md)
- [Protocol version evolution](https://github.com/cdin-editor/spec/blob/main/docs/architecture/protocol-wire.md#version-evolution)

This file records user-visible changes to CDIN Runtime. Runtime versions are
read from Git tags: a release tag such as `v0.2.0` corresponds to the `0.2.0`
entry below. Release archives receive generated version metadata and do not need
a separate `VERSION` file.

## [0.4.0] — 2026-11-04

### Added

- Backend Host API `0.3.0` integration: bounded, version-pinned document line
  windows through `documents.read_lines` and owner-thread Frontend event handling.
- UI snapshots now carry bounded view/panel state, document version/length,
  active theme and style data required by Backend Protocol projection.
- FakeHost and integration coverage for line endings, raw bytes, stale versions,
  paste/key/command events, resize/focus/mouse input and scroll-anchor clamping.

### Changed

- Frontend Protocol descriptor is now `1.0.0`, matching the stable shared wire
  contract implemented by Backend and Frontend. Runtime rejects provisional
  Protocol `0.2.x`; no silent downgrade or fallback is performed.
- Runtime Host API is `0.3.0`. It remains a provisional internal Backend boundary;
  this does not declare the entire Runtime product production-ready.
- Startup compatibility diagnostics distinguish the provisional Host API from
  the stable Frontend Protocol contract.

### Verification

- Lua 5.4 unit tests: 137 assertions passed.
- Lua 5.4 simulated-Host integration tests: 128 assertions passed.
- Static boundary checks passed.
- Live Backend + installed Kernel integration remains pending until the pinned
  `cdin-kernel` package and Lua development dependencies are available.

## [0.3.0] — 2026-11-02

### Added

- Kernel-backed logging. Runtime now sends every record through
  `host:log(level, message, fields)` and the Backend forwards it to the one
  logger the Kernel owns (`cdin_kernel_log`, Kernel ABI 1.1.0). Runtime does not
  bind `m-mdy-m/log.c`, load native code, or write to stdout/stderr.
- `cdin.runtime.core.log`: a bounded, never-raising logger facade with the six
  Kernel levels (`error`, `warn`, `info`, `debug`, `trace`, `fatal`),
  sub-components (`cdin-runtime.documents`, `cdin-runtime.extension.<name>`),
  UTF-8-safe message truncation, scalar-only fields, and drop/failure counters
  (`runtime:log_stats()`).
- Lifecycle records for startup, shutdown, documents, saves and extensions.
  Records carry ids, versions and sizes; document content and file paths are
  never logged.
- Host API `info.logging` descriptor (`provider`, `levels`, `max_message_bytes`).
- Pipeline, PSX and gix tooling: `pipeline.toml` (tasks `deps`, `unit`,
  `integration`, `boundary`, `check`, `package`), `psx.yml`, `.gix/config.default`
  with `scripts/init-git-flow.sh`, and `scripts/check-boundaries.sh`, a static
  guard against console output, native code and a second logger.
- Release archives are verified after build (`scripts/test-package.sh`).

### Changed

- **Breaking (provisional contract):** Host API is now 0.2.0 and requires Kernel
  ABI 1.1.0 or newer. A Host that reports ABI 1.0.x, omits `info.logging`, or
  names a logger provider other than `cdin-kernel` is rejected with
  `HOST_API_MISMATCH`.
- Extension `core:log` and `core:error` now log under the extension's own
  component. The `component` field is owned by the logger and cannot be set by
  callers; unknown levels are recorded as warnings.
- `.github/workflows/ci.yml` and `release.yml` now call the shared
  `m-mdy-m/pipeline` workflows.

### Removed

- `lua/cdin/runtime/core/release_metadata.lua` was committed by mistake with a
  stale version. It is generated during release packaging and is now ignored.

## [0.2.0] — 2026-10-26

### Added

- Versioned selection snapshots that preserve each view's logical scroll
  anchor while continuing to decode the earlier `CDINSEL1` format.
- Owner-scoped cleanup for extension-defined style roles, themes, and syntax
  definitions when an extension is unloaded or fails to initialize.
- Extension-facing presentation capabilities for registering styles, themes,
  and syntax definitions through the Runtime's restricted capability facade.
- Integration tests that verify extension presentation resources are removed
  after unload, and unit tests for selection snapshot compatibility and scroll
  restoration.

### Changed

- View edits now transform the logical scroll anchor together with the
  selection, keeping the view attached to the intended document position.
- Documentation clarifies that opaque selection snapshots contain view metadata
  only; canonical document content and undo/redo history remain Kernel-owned.
- Release version discovery remains Git-tag based in source checkouts, while the
  tagged release workflow embeds the exact version into source archives.

### Verification

- Unit tests passed: 79 assertions.
- Simulated-Host integration tests passed: 72 assertions.
- The tests do not prove integration with the production Backend, live Kernel,
  or Frontend Protocol transport.

### Known limitations

- The production Backend-owned Host adapter and live Kernel integration are not
  included.
- Frontend Protocol transport and end-to-end UI integration are not included.
- Compatibility with all legacy CDIN commands, UI behavior, and extensions has
  not yet been demonstrated.

## [0.1.0] — 2026-10-26

### Added

- Introduced the Lua Runtime as a distinct CDIN component, with
  `require("cdin.runtime")` as its public entry point.
- Added application startup and shutdown lifecycle handling, a Host contract,
  shared error helpers, an event bus, and strict-global checks.
- Added command registration and default commands.
- Added document clients and management for opening and coordinating documents,
  with transaction, snapshot, and save helpers that delegate document ownership
  to the Kernel.
- Added input strokes and keymap registration, including cleanup of registrations
  owned by an extension.
- Added a semantic UI model, views, selections, and a logical pane tree.
- Added configuration defaults and a settings store with validation and safe
  loading/saving behavior.
- Added workspace project state.
- Added registries for themes, styles, and syntax definitions, plus a syntax
  highlighter and plain-text fallback.
- Added extension registration, lifecycle management, and a restricted extension
  sandbox.
- Added unit tests and integration tests that exercise the Runtime through a
  simulated Host.
- Added user-facing and developer documentation: a first-time User Guide, a
  simple architecture overview, build/test instructions, Runtime Host API,
  Extension API, shared types, and lifecycle/error contracts.
- Added GitHub Actions workflows for CI and tagged releases, including test
  execution, source archives, and SHA-256 checksums.
- Added YAML forms for bug reports and feature requests, a pull request template,
  `CODEOWNERS`, contribution guidance, security reporting guidance, and a Code
  of Conduct.

### Changed

- Reorganized the Runtime around clear responsibilities instead of carrying
  forward the old `data/core/` layout.
- Kept document text, document versions, snapshots, and undo/redo history as
  Kernel responsibilities; Runtime coordinates operations through the Host API
  rather than maintaining a competing source of truth.
- Made the pane tree represent logical relationships between views instead of
  pixel-level layout, which belongs to the Frontend.
- Improved module boundaries, validation, error paths, cleanup, and readability
  across document handling, settings, keymaps, commands, views, and extensions.
- Prevented invalid save chunk sizes from causing a non-progressing save loop.
- Kept settings loading from replacing active configuration with invalid data.
- Simplified the README and documentation navigation so newcomers can first learn
  what Runtime does before reading API details.
- Made `version.lua` derive the Runtime version from Git tags in source checkouts.
  Release packaging generates metadata for archives that do not contain `.git`.

### Removed

- Removed the standalone `VERSION` file so the version is not maintained in two
  places.
- Removed the copied legacy `data/core/` tree and obsolete scripts/reports from
  the Runtime package.
- Removed unnecessary internal planning documents and complex architecture
  diagrams in favor of concise, task-focused documentation.

### Verification

- Unit tests pass: 74 assertions.
- Simulated-Host integration tests pass: 66 assertions.
- Lua syntax checks and the User Guide example were verified during development.

### Known limitations

- The production Backend adapter, live Kernel connection, and Frontend Protocol
  transport are not included yet, so this is not a complete runnable editor.
- The Runtime Host API and semantic UI model remain provisional and may change
  as the cross-project CDIN specification is implemented.
- The test suite uses a simulated Host; passing it does not yet prove integration
  with the real Kernel or Frontend.

[0.1.0]: https://github.com/cdin-editor/cdin/releases/tag/v0.1.0
