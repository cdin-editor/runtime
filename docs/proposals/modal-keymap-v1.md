# Modal Keymap and VEX Compatibility v1

**Status:** PROPOSED — design review only. This document does not add a stable Runtime API and is not an accepted Spec contract.

## 1. Goal

Provide a Runtime-owned modal input engine that supports deterministic modes, multi-stroke bindings, operator/motion grammar, counts, per-view state and a constrained import path for an existing VEX configuration.

The Frontend remains a raw input adapter. It must not interpret modes, map keys to commands, calculate motions or execute operators. Backend continues to dispatch normalized raw input to the Runtime owner thread.

## 2. Current baseline

Runtime's current `Keymap` supports:


- flat sequence-to-command bindings;
- one or more strokes per binding;
- prefix disambiguation with a timeout/fallback;
- owner-scoped registration and removal.

It does not currently define:


- per-view modal state;
- operator-pending state;
- motion endpoint/range semantics;
- text objects;
- count parsing and operator-count × motion-count behavior;
- a versioned VEX import format.

A separate legacy behavior reference exists in

 [cdin-x's Vim package](https://github.com/cdin-editor/cdin-x/tree/main/packages/editing/vim). It includes per-view Normal/Insert/Visual/Visual-line modes, count handling, operators, motions, text objects and extension-key integration ([Vim guide](https://github.com/cdin-editor/cdin-x/blob/main/docs/plugins/vim.md)). That package is tied to the old `core`/document/view APIs and is **not** a VEX configuration file or an implementation dependency for Runtime. It should be treated as a behavioral reference only.

The original request [CDIN #8](https://github.com/cdin-editor/cdin/issues/8) mentions an existing VEX configuration but does not attach or link the source file. No representative VEX config fixture has been identified in the current CDIN, Runtime or cdin-x repository trees. The importer shape therefore remains a blocking design input; do not invent a VEX grammar or claim import compatibility without the real fixture.

## 3. Ownership and execution model

- **Frontend:** sends raw key/text/paste/mouse events and displays Runtime's semantic mode state. It never resolves mappings or computes motion ranges.
- **Backend:** validates protocol/session authority and forwards raw events to the Runtime owner thread.
- **Runtime:** owns mode state, mapping resolution, counts, operator/motion grammar, extension keymap contributions and command dispatch.
- **Kernel:** owns document bytes and edit transactions. A motion may query document metadata/bytes through the Runtime Host API, but the keymap engine cannot keep a second document buffer.
- **CDIN:** consumes the published Runtime package and runs product-level input/session acceptance.

Mode and pending-grammar state must be stored per View, not in module-level globals. Switching focus between two views must never transfer or mutate the other view's mode, pending count or operator.

## 4. Proposed semantic modes

Initial proposed built-in modes:

| Mode ID | Purpose | Input policy |
| --- | --- | --- |
| `normal` | Commands, motions and operators | Resolve Runtime keymaps and modal grammar |
| `insert` | Text entry | Forward committed text to normal Runtime text insertion; only explicitly reserved control strokes are interpreted |
| `visual` | Character-wise selection | Motions extend the active View selection; operators consume the selected span |
| `visual_line` | Line-wise selection | Motions and operators normalize spans to complete lines |

A command-line/prompt mode is a separate presentation/input context, not necessarily a fifth editing mode. Its lifecycle should be coordinated with the existing Runtime prompt and Frontend focus contracts instead of being coupled to the editing-mode enum.

The initial transition table should cover:


- entering Insert from Normal through explicit commands;
- entering Visual/Visual-line from Normal;
- Escape restoring Normal and clearing every pending operator/count/prefix for only the focused View;
- successful change operators returning to Insert where specified;
- command dispatch and extension failure leaving a valid, deterministic mode state.

The final list and exact transition behavior require review against the actual VEX configuration before becoming normative.

## 5. Proposed key grammar

Keep three layers separate:

1. **Stroke and sequence recognition** — normalize a physical key into a Runtime Stroke and resolve ordinary one/multi-stroke mappings.
2. **Modal grammar** — when in a modal mode, parse counts, pending operators, motions, text objects and mode transitions.
3. **Semantic execution** — produce a typed action (command, motion result, operator over a range, or mode transition) and execute it through Runtime/Kernel-owned APIs.

A motion must return a semantic destination/range result, not only a command name. This is necessary because an operator needs to know the exact endpoint, inclusivity and line-wise behavior of the motion.

Proposed grammar forms to validate:


- `count + motion` (for example `3w`);
- `operator + motion` (for example `dw`);
- `operator + operator` for line-wise operations (for example `dd`);
- `operator + text-object-prefix + object` (for example `diw`);
- `operator-count + operator + motion-count + motion`, with the two counts combined deterministically (for example `2d3w`).

A pending operator is a grammar state, not a regular keymap prefix. The default proposal is that a mapping-prefix timeout may resolve an ambiguous ordinary sequence, while a pending operator/motion is cancelled by Escape or an explicit invalid continuation rather than silently expiring into a different command. This policy must be validated against the real VEX sample.

## 6. Mapping registration and precedence

Preserve the current owner-scoped registration/removal model. An extension must not replace another owner's mapping or take over a built-in modal operator without an explicit user-level override.

Proposed mapping descriptor fields:


- `mode`: required mode ID or an explicit all-modes scope;
- `sequence`: normalized sequence of Runtime Strokes;
- `action`: registered Runtime command ID or a typed modal semantic action;
- `owner`: Runtime/extension owner identity, supplied by the existing capability facade;
- `scope`: proposed `global`, `buffer` or `view`; scope is not accepted until the Runtime workspace/buffer identity contract is reviewed;
- `priority`: avoid implicit numeric priority in v1. Prefer explicit override authorization and deterministic conflict diagnostics.

No mapping file is executed as Lua. User configuration must be data-only, validated, bounded and versioned. Extensions continue to register through the Runtime extension capability facade; they do not mutate a private Keymap table.

## 7. VEX import boundary

The importer should be a separate, deterministic migration utility, not code execution inside Runtime:


1. Parse the exact supported legacy VEX source format into a bounded syntax/data tree.
2. Normalize only explicitly supported modes, sequences, actions, counts and operator/motion references.
3. Emit a versioned declarative mapping document (proposed ID: `cdin.runtime.modal-keymap.v1`).
4. Report every unsupported construct with its source location and reason; never silently drop or reinterpret a mapping.
5. Produce byte-stable output for the same input and Runtime contract version.

No VEX parser, data schema or compatibility claims should be implemented until the real configuration fixture is supplied and reviewed. If the legacy config is executable Lua, do not evaluate it to import; define a static parse/allowlist or ask for an exported data representation.

## 8. Required conformance tests

Before acceptance, add unit/property/integration coverage for:


- per-view mode isolation and focus switching;
- all accepted mode transitions and Escape reset;
- sequence-prefix ambiguity, timeout and fallback;
- count parsing including leading zero and overflow bounds;
- operator/motion composition, repeated operators and multiplied counts;
- inclusive/exclusive and line-wise range semantics;
- text-object lookup success and no-match behavior;
- unknown/invalid mappings, recursion/expansion limits and deterministic conflicts;
- owner-scoped register/unregister rollback on extension init failure and unload;
- deterministic import of a representative VEX config fixture, with explicit unsupported-feature diagnostics;
- Frontend raw-input forwarding without keymap resolution, on TUI and GUI-SDL.

## 9. Open decisions before implementation

1. What exact VEX config file/version is the compatibility source of truth? The original CDIN #8 issue does not include it.
2. Which VEX features are mandatory and which may be reported unsupported?
3. Is the desired initial mode set exactly Normal/Insert/Visual, or must Visual-line and command mode also be first-class?
4. Which mapping scopes are required: global, per-workspace, per-buffer or per-view?
5. What are the exact timeout/cancellation rules for ambiguous sequences versus operator-pending states?
6. Which extension overrides may shadow core defaults, and what is the user-facing conflict mechanism?

**Do not implement an importer or claim VEX compatibility until decisions 1–2 are answered.** The current Runtime Keymap remains backward-compatible while this proposal is reviewed.
