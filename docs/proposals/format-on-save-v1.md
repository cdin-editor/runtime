# Format-on-Save Extension Lifecycle v1

**Status:** PROPOSED — design only. No asynchronous Host API or stable Runtime extension API is added by this document.

## 1. Goal

Allow an optional formatter extension to format a document as part of the save lifecycle without:


- blocking the Runtime owner thread on process execution or long-running formatter code;
- overwriting newer user edits with output based on an older document version;
- bypassing Backend filesystem policy or Kernel transactions;
- creating extra undo units for one save operation;
- applying results after the document is closed or the formatter extension has unloaded.

Formatting is a user-configured policy. CDIN core does not embed Prettier or any other formatter.

## 2. Current baseline and gap

Runtime currently saves synchronously through `Saver:save`:


1. Acquire a version-pinned Kernel snapshot.
2. Stream its bytes in bounded chunks to Backend's atomic writer.
3. Commit the atomic replacement.
4. Call `mark_clean_if_version(saved_version)`.
5. Close the snapshot lease and emit the save log record.

This protects the destination from partial writes and prevents a concurrent edit from being marked clean. The stable Runtime Host API 1.0.0 exposes synchronous atomic filesystem operations and Kernel transactions, but it does not expose a general asynchronous job/cancellation service. Runtime's extension sandbox is Lua on the owner thread; extensions do not have ambient `io`, `os`, `package` or process execution.

The old cdin-x `trimwhitespace.lua` feature demonstrates a synchronous private `Doc._before_save` hook. That hook is tied to the old document and extension API and is **not** a supported Runtime integration contract. It must not be copied into Runtime or treated as evidence that async format-on-save already exists.

## 3. Ownership

- **Runtime:** opt-in policy, formatter selection, captured document/view/version context, extension lifecycle, stale-result decisions, edit transaction and save orchestration.
- **Backend:** owner-thread Host API provider, process/job execution, filesystem confinement, resource limits, cancellation and completion delivery.
- **Kernel:** canonical document bytes, expected-version transactions, atomic edit commit, undo/redo history and snapshots.
- **Frontend:** presents progress/failure/cancel state; forwards user commands. It does not execute formatters or mutate documents.
- **Extension:** declares a formatter identity and validated options; it does not open files, call the Kernel, launch a process or mutate document bytes directly.
- **CDIN:** composes the published Runtime/Backend capabilities and verifies installed product behavior.

## 4. Proposed save lifecycle

Formatting is **before persistence**, not an after-save mutation. The file that becomes clean must be the formatted version, and a failed formatter must never leave the destination containing old bytes while the in-memory document has a partially formatted state.

Proposed state machine:

```text
Idle
  -> Capture(document_id, view_id, version, selection, bytes)
  -> ResolveFormatter(language, path, user policy)
  -> Running(job_id, captured_version)
  -> Completed(output_bytes)
  -> Revalidate(document open, extension active, document_version unchanged)
  -> ApplyOneKernelTransaction(expected_version = captured_version)
  -> SaveFormattedVersion(snapshot, atomic Backend writer)
  -> Completed(clean if saved_version is still current)

Running -> Cancelled (user cancel, document close, version change, extension unload, timeout)
Running -> Failed (exit error, invalid output, resource limit, Host failure)
Completed -> Stale (version/focus/extension context no longer valid)
Failed/Cancelled/Stale -> preserve canonical bytes and existing destination
```

The save command must not block the Runtime owner thread while the formatter runs. A save request returns a tracked operation/job identity and the UI receives lifecycle notifications. A second save for the same document while a formatter is active follows an explicit policy (initial proposal: cancel/reject the older operation before accepting the newer one; never race two formatters writing the same destination).

## 5. Capture and stale-result rules

At save start Runtime captures:


- document ID and current Kernel version;
- immutable Kernel snapshot/lease or a bounded byte payload derived from that exact snapshot;
- path identity and detected language/formatter selection;
- focused view ID and selection blob if the formatter policy is view-sensitive;
- extension name, extension generation/instance identity and formatter configuration revision;
- a unique save-operation ID.

The formatter receives a read-only input for that captured version. It cannot ask Runtime to read a later version midway through the run.

Before applying output Runtime must revalidate:


1. The document still exists and is not closing.
2. The current Kernel document version exactly equals the captured version.
3. The formatter extension is still active and its generation is unchanged.
4. If the formatter was view-sensitive, the captured View still exists and its focused/selection state equals the captured state. A changed selection or focus makes the result stale even when the document version is unchanged.
5. The operation has not been cancelled or superseded by a newer save.
6. The output is within configured byte, time and memory limits and is a valid result for the selected formatter contract.

Any failed check discards the formatter output. Runtime must not retry automatically against a different version, merge formatter output with intervening user edits, or overwrite a newer document snapshot.

## 6. Applying formatted bytes

The formatted result is applied as one Kernel transaction:


- Begin transaction with `expected_version = captured_version`.
- Replace the complete document content with the formatter output.
- Commit exactly once.
- Use one undo history unit for the formatted save operation. The original captured bytes remain recoverable by Undo.
- Update View selections/scroll anchors using the Runtime's normal edit transformation path; if a formatter changes the whole file, a conservative valid selection fallback must be defined.
- If any step fails or is cancelled before commit, abort the transaction and leave document bytes/version unchanged.

After a successful format transaction, Runtime obtains a new Kernel snapshot and uses the existing version-pinned atomic save path. If disk write/commit fails, the formatted content remains in memory as one undoable edit and the previous destination remains unchanged. The save operation reports that formatting succeeded but persistence failed; it must not mark the document clean.

## 7. Backend job/cancellation capability required

The stable Host API 1.0.0 has no job service. A future additive Host API minor must define a bounded asynchronous service before this feature can be implemented.

Minimum proposed job contract:


- Start a structured formatter job; do not accept a shell command string or arbitrary shell evaluation.
- Use an explicit executable identity resolved by Backend under user-approved formatter configuration.
- Pass bounded input bytes or an opaque, Backend-owned input lease; do not expose Kernel pointers or handles.
- Define working-directory policy, environment allowlist, stdin/stdout/stderr limits, timeout and memory/process limits.
- Return an opaque operation/job ID and a stable state/result descriptor.
- Cancel by job ID with idempotent semantics; cancellation must reach process termination and reap resources.
- Deliver completion/cancel/failure notifications to Runtime only on the Lua owner thread.
- Bound concurrent formatter jobs and queue depth.
- Tie job ownership to extension name + generation so unload cancels outstanding jobs.
- Never let an untrusted extension choose arbitrary filesystem paths, environment variables, executable paths or unrestricted child processes.

Runtime extension callbacks remain on the owner thread. The actual formatter process executes through the Backend's controlled job service, not by resuming arbitrary Lua on a worker thread.

## 8. User policy and failure behavior

Proposed settings:


- Format-on-save disabled by default.
- Explicit user opt-in globally and/or per workspace.
- Formatter selection by file type/language with deterministic precedence.
- Per-formatter validated configuration, never executable Lua configuration.
- Maximum input/output bytes, timeout and resource limits.

Proposed failure policy:


- Default: abort this save attempt and leave the in-memory document and destination unchanged when formatting fails, is cancelled or returns stale output.
- Optional explicit user policy may permit saving the original unformatted bytes after a formatter failure, but it must be reported clearly and must not silently count as a successful format-on-save.
- Manual Format command may be separate from Save, but it uses the same captured-version and atomic-transaction rules.

## 9. Required conformance tests

Before acceptance, add:


- No formatter configured / feature disabled: save follows existing synchronous path unchanged.
- Successful formatter: exact output is applied once, saved, marked clean at the committed version and undone as one unit.
- Formatter failure/timeout/cancel: document bytes/version, undo history and destination remain unchanged.
- User edit during formatting: stale result is rejected; no overwrite or auto-retry against the new version.
- View-sensitive formatter: selection/focus change without a document-version change still invalidates the captured context and rejects the result.
- Document close, extension unload/reload and workspace switch: outstanding job is cancelled and late completion is ignored.
- Two saves in quick succession: deterministic supersession and no concurrent writes.
- Backend crash/job-start failure/process-exit failure: structured failure and no leaked writer/snapshot/job resources.
- Byte fidelity: NUL, invalid UTF-8, BOM and all EOL bytes preserved unless the formatter deliberately changes them.
- Resource limits, symlink/path confinement, executable allowlist and environment allowlist.
- Full CDIN installed-consumer tests across Linux/macOS/Windows and TUI/GUI-SDL.

## 10. Open decisions before implementation

1. Does format-on-save run before the save by default (proposal above), and is "save original bytes on formatter failure" an opt-in fallback?
2. Which formatter packaging model is supported: Backend-installed executables, extension-declared executable IDs, or a separately reviewed formatter-provider package?
3. Is a complete document byte payload acceptable within a strict maximum, or must large files use an opaque snapshot stream/lease?
4. Which selection/cursor restoration policy is required after a full-document formatting transaction?
5. Does one formatter failure abort the save, or may an explicit per-workspace setting save unformatted bytes?
6. Which job events and cancellation guarantees are required from Backend Host API 1.1?

**Do not implement format-on-save against the existing synchronous Host API.** Runtime #33 remains open until the job contract is accepted and the Backend implementation is available.
