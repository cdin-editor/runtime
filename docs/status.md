# Runtime status — 2026-12-06

**Runtime 1.0.0 is published and consumed. Runtime 1.1.0 source is merged, but its immutable package release is not published yet.** The CDIN editor as a whole is still in development.

## Stable package v1.0.0

The immutable [Runtime v1.0.0 Release](https://github.com/cdin-editor/runtime/releases/tag/v1.0.0) contains:

- Platform-neutral Lua 5.4 module TAR.GZ (56,988 bytes) and ZIP companion (72,764 bytes).
- SHA-256 checksums and canonical ADR-0028 metadata asset `runtime-1.0.0.json` (2,330 bytes).

Runtime is pure Lua; the module archive is the consumer artifact. It is not a native executable.

The downstream artifact-first consumer is verified:

- CDIN PR [#149](https://github.com/cdin-editor/cdin/pull/149) merged to CDIN main at `62efb87caeeba4da09c2e821107915b78909c505`.
- CDIN Installed Product Acceptance [run 47574944471](https://github.com/cdin-editor/cdin/actions/runs/47574944471) passed 10/10 target/profile jobs.
- CDIN Native CI [run 47574944523](https://github.com/cdin-editor/cdin/actions/runs/47574944523) passed 11/11 jobs, including ASan/UBSan/leak detection.
- The Registry Manifest records the exact Runtime 1.0.0 artifact; installed checks verify the package identity and load it outside a Runtime source checkout.

Runtime issue [#16](https://github.com/cdin-editor/runtime/issues/16) is closed for this published package/consumer scope. This does not imply the complete editor is Stable.

## Additive Runtime v1.1.0 work

Runtime PR [#34](https://github.com/cdin-editor/runtime/pull/34) is merged at `89b2157e6fb7e1285c8c16ff3d2423fd734d7113`. It adds:

- The public Runtime-owned `view.split` command.
- Stable `split_id`, new `view_id` and `layout_revision` results.
- Stable split ID as the second return from trusted `Runtime:create_view(..., { split_with = ... })`.
- Initial split-ratio validation matching ADR-0024's inclusive `0.1..0.8999` range, including NaN rejection.
- Atomic registration/rollback and tests for nested splits, focus/child order, revision/publication count and invalid requests.

Runtime PR [#36](https://github.com/cdin-editor/runtime/pull/36) is merged at `4e90649806e02be0984ca84ed049636d179c1724`; it promotes this work into the v1.1.0 changelog. Exact PR CI [run 47617766968](https://github.com/cdin-editor/runtime/actions/runs/47617766968) and release/package dry-run [run 47617753635](https://github.com/cdin-editor/runtime/actions/runs/47617753635) both passed.

**Not yet published:** GitHub reports no `v1.1.0` Release. The immutable tag `v1.1.0` must resolve to the merged Runtime main commit `4e90649806e02be0984ca84ed049636d179c1724`; after the existing release workflow publishes TAR.GZ/ZIP, checksums and canonical metadata, the exact assets must be verified before CDIN updates its static Catalog/lock.

Runtime issue [#31](https://github.com/cdin-editor/runtime/issues/31) remains open for publication and downstream use of this new API. CDIN [#118](https://github.com/cdin-editor/cdin/issues/118) remains open until CDIN consumes the immutable Runtime package and proves a successful Driver resize of a real split with the matching atomic result/layout/`ui.flush`.

## Live cross-component capabilities

CDIN PR [#153](https://github.com/cdin-editor/cdin/pull/153) merged at `4ec52be9826e027effec02ab974037677625a749`. Exact CI [run 47617454200](https://github.com/cdin-editor/cdin/actions/runs/47617454200) passed all 11 jobs, including sanitizers and Linux/macOS/Windows × TUI/GUI-SDL. It covers:

- Ephemeral IME preedit; cancel without document mutation.
- Exact UTF-8 commit once and duplicate-commit Backend rejection with byte-for-byte unchanged document.
- PaneTree stale-layout revision, unknown split and Observer authorization rejection.

Codex re-review of PR #153's exact head completed without findings. The live test PR deliberately did not enable the optional production capabilities. Keep IME and PaneTree advertisements disabled until the positive real-split resize path and complete product matrix pass against published immutable artifacts.

## Remaining Runtime issues

### [#32 — VEX-compatible modal keymap engine](https://github.com/cdin-editor/runtime/issues/32)

Current implementation has flat command bindings, multiple strokes, prefix
disambiguation and timeout/fallback. It does not yet provide modes,
operator/motion grammar, counts, recursion limits, mapping conflict policy
or VEX import. The issue's acceptance requires an explicit Runtime/Spec
contract, deterministic tests and a compatibility fixture for the existing
VEX configuration. A representative VEX config file has not yet been
identified in the current repository or linked issue material; do not
invent its format or claim import compatibility without that fixture.

### [#33 — Format-on-save extension lifecycle](https://github.com/cdin-editor/runtime/issues/33)

Runtime save is currently a synchronous, version-pinned snapshot operation
through Backend's atomic writer, followed by `mark_clean_if_version`. The
stable Runtime Host API 1.0.0 exposes no asynchronous job/cancellation
facility for extensions. Format-on-save must first define an opt-in hook,
captured document version/bytes, cancellation on close/version
change/unload, stale-result rejection, atomic application, undo grouping,
time/resource limits and failure behavior. Do not introduce a synchronous
callback or bypass Backend/Kernel transactions and call it async/cancellable.

## Ownership and release boundary

- **Runtime:** commands, key bindings, document/view policy, semantic PaneTree, settings and extension lifecycle.
- **Backend:** Host API provider, Kernel adapter, filesystem/process services, Frontend Protocol transport, authorization and owner-thread dispatch.
- **Frontend:** raw input, native UI presentation, pixel geometry and rendering.
- **Kernel:** canonical document bytes, edits, versions, snapshots and undo/redo.
- **CDIN:** Product Definitions, composition, product-level tests, packaging and launch.

Runtime package SemVer, Host API, Frontend Protocol, Extension Contract, Kernel ABI and CDIN product versions are separate version axes. Keep Runtime's source-level v1.1.0 work distinct from a published immutable release; never update CDIN's Catalog to an unpublished branch or source commit.
