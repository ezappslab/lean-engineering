# Persistence, approvals and recovery

Use when persistence applies: Architectural mode, Planned mode (checkpoint every change), an
explicit user request, or Direct mode when the user agrees after being asked. The workspace root
owns `.lean/`; skill installation files are read-only. One active task per workspace. If another
active task exists, resume it or ask before replacing it. Separate worktrees need separate state.
Before initializing another task, check for retained completed records in `.lean/current/`. Never
overwrite them. Preserve them in a user-requested location or, if none was specified, an unused
`.lean/retained/<task-id>/` directory within the workspace. Copy only known task-owned records,
verify identical bytes at the destination, then remove those originals from `.lean/current/`. Report
the retained location. If ownership is unclear or preservation fails, leave the records intact and
report the blocker. This relocation applies only to requested retention or an explicit preservation
request; it does not introduce default archiving. If completed records remain because cleanup
failed or was interrupted, report them and ask whether to finish cleanup or retain them; do not
initialize the new task until this is resolved.

## Authoritative files

- `.lean/project.md`: durable project decisions, patterns and pointers to existing instructions.
  Create progressively; never duplicate authoritative AGENTS.md/CLAUDE.md or source code.
- `.lean/current/architecture.md`: requirements and design for Architectural mode only.
- `.lean/current/plan.md`: ordered stable change IDs and acceptance criteria; requirements for
  Planned mode. Persisted Direct tasks require a minimal plan entry with a stable change ID
  recording the authorized scope and checks. This does not require separate plan approval.
- `.lean/current/state.json`: factual current progress, approvals, checks and blockers; no
  transcript.

Use the assets under the installed skill (`assets/project.md`, `assets/architecture.md`,
`assets/plan.md`, `assets/state.json`) as initial templates, not additional project files. Populate
only applicable fields; do not leave placeholder requirements. Never store secrets or raw sensitive
logs. Keep project context concise; reference file locations rather than copy large code.

## State and approvals

Use the state template with schema_version 1. Stage values: discovery, architecture, planning,
execution, final_review, acceptance, completed. Status values: in_progress, awaiting_approval,
blocked, awaiting_acceptance, accepted, completed. Use completed status for finished Direct tasks;
accepted status requires explicit final acceptance for Planned/Architectural tasks. A change phase
is inspect, implement, review or verify; null between changes. `verified_changes` contains only
completed stable IDs and their concise check results. Use result values pass, fail, not_run, waived;
never describe waived as passed. `mode` may be null only while stage is discovery.

Initialize task, mode, stage and status once persistence applies. Whether it applies depends on the
mode, so write nothing to `.lean/` until the mode is set (named in the prompt or recommended at the
end of discovery), unless the user explicitly requests persistence earlier; then initialize with
`mode` null and record it once known. Proceed in the recommended mode without a separate mode
approval gate. The user may override it; architecture and plan approval gates remain required where
applicable. Persist drafts before presenting approval requests. For explicit architecture/plan
approval, fingerprint exact file bytes with a local SHA-256 tool (or `git hash-object
--no-filters`); store `sha256:<hex>` or `git:<object-id>` with the approval in state. Recompute
using the same algorithm before execution, on recovery and before final acceptance. Do not invent
fingerprints. If no suitable tool exists, report that and block autonomous Planned/Architectural
execution until the user can reapprove via a verifiable method. Plan approval must bind the
architecture fingerprint when applicable. Direct mode uses explicit user authorization, not a
fabricated architecture/plan approval; persisted direct plans record scope.

An ambiguous reply, a revision request without explicit approval, or approval of a prior version is
not approval of a changed artifact. Explicit conditional approval with precise document edits
approves the artifact resulting from exactly those edits: apply only them, summarize them, and
fingerprint the resulting approved version. A revised approved plan authorizes all its listed
implementation changes; architecture approval alone never authorizes implementation. Additional
material changes or ambiguous instructions require reapproval. Keep the architecture and plan
approval gates separate. Invalidate affected approvals before material edits; if external edits
change a fingerprint, stop and request approval again. Architecture changes invalidate its dependent
plan approval. Reconcile already verified changes with the revised scope; preserve unaffected
evidence, reopen affected changes and do not silently revert user work. New material decisions
during execution must go through the relevant design/plan revision and approval. Do not start
dependent changes until their prerequisites are verified (or explicitly waived and recorded).

## Checkpoints

Write state before implementation, at phase transitions, after verification, and on blockers or
acceptance. Keep writes small; use a temporary sibling file and atomic replacement where supported;
parse the result to ensure valid JSON. Preserve prior evidence until the new write succeeds. If the
state cannot be written safely, stop persisted execution and report. Do not rely on a shutdown hook.
Record current change ID, phase, relevant changed paths, baseline Git HEAD/status summary (if
available), current check outcomes, and bounded failure attempts. Clear current-change fields only
when recording verified completion in the same write, or when an explicitly authorized cancellation
or approved scope revision removes the current change. For removal, record the change ID, reason,
authorization and disposition of partial work in the revised plan before clearing the fields,
following the plan revision and approval rules for Planned/Architectural tasks. For persisted Direct
tasks, record the user-authorized cancellation and revised scope without a separate plan approval
gate. Keep stable IDs, retain relevant check evidence there, and do not add canceled work to
`verified_changes`. Reconcile partial work within authorized scope, preserve user edits, and block
if its disposition is unresolved. Never include full diffs or tool logs in state.

Git is optional; inspect status/diff when available. Create commits only with explicit user
authorization (per commit or standing task policy). Commit only task-owned changes; never push,
force, reset, stash or include unrelated user changes without separate permission. Record actual
commit IDs if created. If a commit or checkpoint is interrupted, reconcile from actual Git state.
Recovery records are not a substitute for source backups; unpersisted files can still be lost.

## Status (read-only)

Inspect available state, artifacts, approval fingerprints and relevant code without writing state,
reconciling files, running verification or resuming execution. Report mode, stage, verified/total,
current change, check limitations and blocker/next decision in a few lines. If no state or active
architecture/plan artifacts exist, report “no active task records.” This can follow normal cleanup
or work without persistence; do not infer verified completion or corruption from absence alone. If
artifacts remain but state is missing/corrupt, flag incomplete recovery records or discrepancies
without inventing progress. Reconciliation or continuation requires a separate user request.

## Resume

1. Locate state and active architecture/plan artifacts. If all are absent, report “no active task
   records” and stop; do not infer verified completion or corruption, reconstruct approvals, or
   restart execution. If artifacts remain but state is missing/corrupt, inspect them and relevant
   code without inventing approvals or completion; request confirmation when authoritative state
   cannot be recovered. Otherwise parse the state and continue.
2. Load relevant project instructions and available design/plan artifacts. Verify any recorded
   approval fingerprints; missing approvals for unfinished drafts are not approvals or hash
   failures. Read only applicable plan entries after identifying the current change and
   dependencies.
3. Inspect current Git HEAD, status, diff and relevant files (or filesystem if no Git). Identify
   actual work versus recorded work and avoid overwriting user edits. Treat external code changes
   that may affect completed checks as requiring revalidation. If ownership/conflict is unclear,
   stop.
4. Before corrective edits, verification or resuming any phase, check status and authorization. If
   completed or accepted, report recorded completion without restarting execution; disclose any
   discrepancies found during inspection. If awaiting approval, present the current version and
   wait. If awaiting acceptance, disclose any stale verification evidence and obtain required
   revalidation before acceptance; do not silently resume work. If blocked, report the blocker;
   proceed only when new evidence or user direction resolves it, within the remaining retry
   allowance, or when explicit authorization grants additional attempts. Missing approvals, unclear
   ownership or inconsistent stage/status block execution until reconciled.
5. Once authorized to proceed, resume the recorded stage. Discovery, architecture and planning
   continue their unfinished work within the original request, without entering implementation.
   Execution requires valid required plan/architecture approvals, or explicit Direct implementation
   authorization. For an interrupted change, reconcile partial files and tests, resume the earliest
   incomplete phase, and rerun checks if evidence is missing or code has changed. Never redo a
   verified change blindly or skip an unverified one; respect persisted retry allowances. Final
   review resumes review and broader verification; acceptance presents valid results and waits.

## Completion and cleanup

After final review and broader verification, summarize actual work, checks, waivers and unresolved
issues. Label completion with waivers explicitly; never present waived checks as passed.
Planned/Architectural tasks persist awaiting_acceptance; explicit final acceptance records status
accepted and stage completed. Direct tasks finish after reporting without a final acceptance gate;
if persisted, record status completed and stage completed. Cleanup follows Direct completion or
explicit final acceptance, respectively. Promote lasting decisions to the existing authoritative
project instructions when authorized; otherwise add concise pointers/decisions to project.md. Do not
duplicate source or approval history. If preservation fails or ownership of temporary files is
unclear, retain them and report. After preserving decisions, remove only known Ezra-created active
architecture.md, plan.md, state.json and any known temporary state-write file. Never delete
unrelated files or a whole directory recursively. No default archive. If retention is requested,
keep the artifacts instead.

## Compact record examples

`approvals.architecture` and `approvals.plan` are fingerprint strings or null;
`approvals.plan_architecture` equals the approved architecture fingerprint (null outside
Architectural mode). `current_change` is a plan ID or null. `verified_changes` entries are objects
such as `{"id":"C01","checks":[{"command":"test command","result":"pass","detail":"exit 0"}]}`.
`checks` and `final_checks` use the same check object shape. `failure_attempts` maps a stable
criterion key (e.g. `C01:integration`) to the number of corrective attempts already consumed.
Persist the increment before attempting a correction. `retry_extensions` maps each criterion key to
a list of explicitly authorized extensions, for example
`{"additional_attempts":1,"authorization":"User requested one more retry for C01:integration"}`.
Each additional_attempts value is a positive integer; the total allowance is two plus the sum of
these entries. Missing retry_extensions in an older schema_version 1 record means an empty map.
Append an extension before use, retain its authorization and all prior entries, and never reset
failure_attempts. New evidence alone grants no extra attempts. An explicit retry request without a
count grants one additional attempt for an unambiguous reported criterion. Without persistence,
report consumed attempts and authorized extensions in the conversation instead.
`task_id` is set at initialization to the start date plus a short slug of `task` (e.g.
`2026-12-13-add-login`) and names the `.lean/retained/<task-id>/` directory.
`approvals.direct_authorized` is true once the user authorized implementation of a Direct task.
`git.baseline_head` is the HEAD at task start (null without Git); `git.last_checkpoint_commit` is
the latest commit created for the task, or null. `blocker` and `pending_decision` are concise
strings or null. `changed_paths` contains task-owned paths known for the active change.
`git.baseline_status` is a short summary; commit authorization defaults to false. `mode` is direct,
planned, architectural, or null until known.
