# Runtime 1.0.0 publication and downstream adoption

**Status: STABLE PACKAGE PUBLISHED — CDIN CLEAN-CONSUMER ACCEPTANCE STILL OPEN.**

The immutable Runtime `v1.0.0` tag and GitHub Release are published. The Release contains the platform-neutral Lua module TAR.GZ (56,988 bytes), ZIP companion (72,764 bytes), checksums and canonical ADR-0028 metadata asset `runtime-1.0.0.json` (2,330 bytes). The extracted Lua module archive is the consumer artifact; Runtime is pure Lua and must not be represented as a platform-native executable.

The Runtime package version is separate from the Runtime Host API, Frontend Protocol and Extension Contract version axes. Publishing the Runtime package does not make the complete CDIN editor Stable.

## Downstream consumer gate

Runtime issue [#16](https://github.com/cdin-editor/runtime/issues/16) remains open for verified consumption of the immutable package by CDIN. The consumer must load the extracted archive with PUC Lua 5.4 outside a Runtime source checkout, stage the exact artifact under CDIN's private install prefix, preserve Manifest identity/digest, and avoid Runtime source fallback.

The active consumer candidate is CDIN [PR #149](https://github.com/cdin-editor/cdin/pull/149),
current head `50c84c35271da493c86fff0aa1da61d4a9a64924`.
Its fresh native CI run [47574938529](https://github.com/cdin-editor/cdin/actions/runs/47574938529)
has passed ASan/UBSan and Linux TUI on x86_64 and ARM64; the other targets remain queued.
Product Acceptance and SDL3 checks have not yet been confirmed for this exact head.
Results from preceding commits are not substituted for current-head evidence.
Keep Runtime #16 open until exact-head native CI, all ten installed-product jobs,
SDL3 target checks and clean-consumer replay finish successfully.

## Cross-component integration

- Runtime PR [#34](https://github.com/cdin-editor/runtime/pull/34) adds the owner-thread
  `view.split` command, stable split IDs and a public
  `Runtime:create_view(..., { split_with = ... })` result.
  Current PR head: `8be2cf79a5f9dc51eabf4611a8e082368c7d3cde`.
  Native CI [47575249612](https://github.com/cdin-editor/runtime/actions/runs/47575249612)
  and source/module package verification
  [47575242315](https://github.com/cdin-editor/runtime/actions/runs/47575242315)
  both passed on this exact head.
  This work is **not** included in the immutable Runtime v1.0.0 package;
  CDIN must consume a later Runtime release before claiming successful
  resize of a real split in CDIN #118.
- CDIN PR [#153](https://github.com/cdin-editor/cdin/pull/153) adds in-process IME and PaneTree protocol coverage. Current head: `5a07a2734fe8efe76650b413f1f8be6dac6303bb`; fresh CI [47575313721](https://github.com/cdin-editor/cdin/actions/runs/47575313721) is queued. A preceding head passed ASan/UBSan and Linux TUI jobs, but those results are not carried forward to this new head. The real-split positive resize case still depends on Runtime PR #34 and a subsequent immutable Runtime package.
- Production GUI-SDL shaping, grapheme mapping, font fallback, bidi and Persian/Arabic rendering remain Frontend [#15](https://github.com/cdin-editor/frontend/issues/15) and CDIN [#111](https://github.com/cdin-editor/cdin/issues/111) gates.

## Version boundaries

| Identity | Version | Meaning |
|---|---|---|
| Runtime package | `1.0.0` | Published immutable Lua module package |
| Runtime Host API | `1.0.0` | Backend-to-Runtime service contract |
| Frontend Protocol | `1.0.0` | Frontend-to-Backend wire contract |
| Runtime Extension Contract | `1.0.0` | Documented extension API |
| Kernel ABI | `1.1.0` | Native document/host boundary provided by Backend |

A stable Runtime package does not imply that CDIN's TUI, GUI-SDL, Registry bootstrap or complete editor application is Stable. Keep CDIN product status DEVELOPMENT until its own installed-product, interactive UX, lifecycle/recovery, security, performance and distribution gates pass.
