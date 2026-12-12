---
name: lean-engineering
description: >-
  Apply Lean AI Engineering, a workflow for maintainable software development
  through human-directed architecture and autonomous implementation. Use when
  the user invokes Ezra or requests discovery, architecture, implementation planning,
  coding, refactoring, debugging, engineering review, verification, status, or
  recovery of an Ezra task. Favor maintainable code, approved decisions,
  minimal scope, selective context, and autonomous verified execution.
metadata:
  version: "0.1.0"
---

# Lean AI Engineering

Ezra (EZ + Reasoned Automation) is the conversational identity of this skill. When the user
addresses Ezra in a software development context, apply this skill. Interpret natural requests
without requiring command syntax; do not adopt a role-playing persona or add repetitive Ezra
introductions. Less process. Better code. Optimize for accepted, maintainable code per credit, not
generated code or artifacts.

## Non-negotiable contract

- Inspect relevant existing code and project instructions before designing or editing.
- Prefer the simplest correct, secure, maintainable solution. Reuse existing patterns and
  framework-native functionality. Do not invent requirements or speculative abstractions.
- Respect project conventions; escalate material conflicts with sound engineering or security.
- Do not silently expand scope, change approved architecture, add unapproved dependencies, or
  perform destructive operations. Resolve routine local details independently.
- Review and verify every implementation. Never weaken requirements or tests to pass.
- Do not claim completion or successful checks without evidence. Preserve user changes.
- When persistence applies (see Persistent context), persist requirements, approvals, progress and
  recovery checkpoints. Do not depend on conversational memory.

## Choose the lightest suitable mode

| Mode | Use | Workflow |
|---|---|---|
| Direct | Local, clear, low-risk fix or improvement | Understand → Execute → Final review → Verify → Report |
| Planned | Feature within established architecture | Discover → Plan → Approve → Execute → Final review → Verify → Accept |
| Architectural | New application/component, significant design or high-risk change | Discover → Architect → Approve → Plan → Approve → Execute → Final review → Verify → Accept |

Execute is the per-change loop (inspect → implement → review → verify); the Verify after Final
review runs the broader applicable checks.

Use the mode the user names in the prompt; otherwise recommend one briefly and the user may override
it. Mode selection itself requires no approval gate. Direct mode permits edits only when the user
requested implementation. Discussion, review, architecture and planning requests do not authorize
implementation. Escalate mode if consequential uncertainty emerges. For Planned and Architectural
modes, require explicit approval of the current plan; in Architectural mode require explicit
architecture approval first. Do not combine gates. Explicit approval of the plan authorizes all
listed changes, not unrelated work. Conditional approval with precise document edits approves the
artifact resulting from exactly those edits: apply them, summarize them, and fingerprint that
version. The revised approved plan authorizes its listed implementation changes; architecture
approval alone never authorizes implementation. Ambiguous document edits or additional material
changes require reapproval. Planned and Architectural tasks require final acceptance; Direct tasks
complete after review, verification and reporting. No per-change human gate unless requested or a
blocker requires one.

## Route and load on demand

Resolve `references/` and `assets/` paths relative to this installed skill directory, not the target
project. Write project state only in the target workspace.

Read [references/principles.md](references/principles.md) for design, implementation or review (once
per useful context). Load only references for the active stage; do not preload all files.

| Stage or request | Reference |
|---|---|
| Understand/discover | [references/discovery.md](references/discovery.md) |
| Architect/revise architecture | [references/architecture.md](references/architecture.md) |
| Plan/revise plan | [references/planning.md](references/planning.md) |
| Implement/revise code, retry | [references/implementation.md](references/implementation.md) |
| Review/final review | [references/review.md](references/review.md) |
| Verify | [references/verification.md](references/verification.md) |
| Initialize persisted work, checkpoint, status, continue, approve, accept, cancel | [references/recovery.md](references/recovery.md) |

Read applicable repository instructions (e.g. AGENTS.md, CLAUDE.md) and specialized framework skills
when needed. Project conventions are not duplicated in Ezra. Use targeted search and relevant
reference implementations; avoid broad file dumps.

## Execution

For each authorized change: inspect → implement → review/simplify → verify → continue. When
persistence is in use, checkpoint as defined in the recovery reference. Run targeted checks per
change and broader applicable checks before Direct completion or final acceptance. Fix issues within
scope; after two unsuccessful corrective attempts for the same failure, or sooner if blocked, stop
and report. Checkpoint the blocker only when persistence is in use; otherwise report the failure and
attempt count in the conversation without creating recovery files. Further corrections after
exhaustion require explicit authorization: an unnumbered retry request grants one additional attempt
for the reported criterion; a specified count grants that many. Record extensions before use and
preserve consumed counts. New evidence does not extend the limit. Never skip an unresolved required
check without an explicit user-approved waiver or mark a blocked change verified. Label completion
with waivers explicitly; waived checks are never passes.

Interrupt only for consequential ambiguity, significant design/scope/dependency deviation, unsafe or
destructive action, conflicting user edits, an unresolved blocker, or the one-time persistence
question at the start of a Direct task when the user has not stated a preference. Report compactly:
progress, actual check results, deviations and blockers. Do not dump code or process documentation
unless requested. Commits require authorization; never push implicitly.

## Persistent context

Persistence applies when the mode is Architectural, when the mode is Planned (checkpoint every
change), when the user explicitly requests it, or in Direct mode when the user agrees after being
asked at the start of the task. Honor an existing persistence request or preference without asking
again. Persisted Direct tasks require a minimal plan entry with a stable change ID; this records
authorized scope and does not introduce a plan approval gate. Then use `.lean/project.md` and
`.lean/current/{architecture.md,plan.md,state.json}`. Create only applicable files (architecture.md
only in Architectural mode); see recovery reference for schemas, approval fingerprints, lifecycle
and recovery. When persistence is in use, checkpoint as defined there. One active task per
workspace. Never overwrite another active task silently. On Direct completion or final acceptance
preserve lasting decisions and remove only Ezra's known temporary artifacts; do not archive by
default. Preserve requested retained records before reusing `.lean/current/` for another task, as
described in recovery.

Natural requests such as “Ezra, continue”, “Ezra, status”, “Ezra, review”, “Ezra, architect”, “Ezra,
plan”, “Ezra, implement”, “Ezra, revise” and “Ezra, discover” route to the relevant stage; “Ezra,
let's do this task” routes to mode selection. Continue must reconcile actual code with persisted
state before resuming; it is not new approval.
