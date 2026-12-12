# Lean AI Engineering

**Less process. Better code.**

`lean-engineering` is a portable agent skill for developing maintainable software through human-directed architecture, autonomous implementation, and disciplined engineering practices. It minimizes unnecessary code, documentation, human intervention, and AI credit consumption.

## Installation

Install directly from GitHub using the [Skills CLI](https://github.com/vercel-labs/skills). Node.js and npm are required for installation.

```bash
npx skills add ezappslab/lean-engineering
```

To install globally for Codex and Claude Code:

```bash
npx skills add ezappslab/lean-engineering --skill lean-engineering -a codex claude-code -g
```

Without `-g`, the skill is installed for the current project. Restart your agent session if the skill is not discovered immediately.

## Usage

Invoke `lean-engineering` explicitly in your coding agent:

- **Codex:** `$lean-engineering`
- **Claude Code:** `/lean-engineering`

Alternatively, use natural language to prompt the skill. The skill answers to **Ezra** (EZ + Reasoned Automation), its conversational identity: address Ezra by name in a software development context to apply the skill. Ezra is a name, not a role-playing persona.

| Prompt | Purpose |
| --- | --- |
| `Ezra, let's do this task.` | Select the appropriate development workflow. |
| `Ezra, let's discover.` | Explore requirements and the existing codebase. |
| `Ezra, let's architect.` | Propose an architecture for approval. |
| `Ezra, let's plan.` | Prepare an implementation plan for approval. |
| `Ezra, implement.` | Execute the approved plan autonomously. |
| `Ezra, review.` | Review code without modifying it. |
| `Ezra, revise.` | Revise the current design, plan, or implementation. |
| `Ezra, status.` | Report current progress and blockers. |
| `Ezra, continue.` | Recover and resume interrupted work. |

Natural-language activation depends on the agent's skill discovery capabilities. Use explicit invocation if necessary.

### Development workflows

`lean-engineering` adapts its workflow to the complexity and risk of the task. It uses the mode you name or recommends one and proceeds without a separate mode approval gate. You can override the mode; required architecture and plan approvals still apply.

| Mode | Suitable for | Workflow |
| --- | --- | --- |
| Direct | Local, clear, low-risk fixes and improvements | Understand → Execute → Final review → Verify → Report |
| Planned | Features within an established architecture | Discover → Plan → Approve → Execute → Final review → Verify → Accept |
| Architectural | New applications/components, significant design or high-risk changes | Discover → Architect → Approve → Plan → Approve → Execute → Final review → Verify → Accept |

Execute is the per-change loop: inspect, implement, review and verify each change. The Verify after Final review runs the broader applicable checks.

For Planned and Architectural work, review and approve the proposed architecture and implementation plan as applicable. Once approved, `lean-engineering` implements, reviews, verifies, and checkpoints each change autonomously. Planned and Architectural tasks require explicit final acceptance. Direct tasks finish after review, verification, and reporting; the skill asks at the start whether to persist plans and checkpoints only if you have not already expressed a preference. Persisted Direct tasks use a minimal plan entry for tracking authorized scope, without a separate plan approval gate. Without persistence, blockers and retry counts are reported in the conversation; they do not create recovery files. In persisted Direct tasks, cancelling a change you authorized also requires no separate plan approval. Status requests only inspect and report; they never resume execution. Further input is requested for consequential decisions, deviations, unresolved blockers, and required approvals or acceptance.

Architecture and plan approvals are separate gates. Explicit conditional approval with precise document edits approves the version resulting from exactly those edits; the skill applies them, summarizes them, and records the revised artifact fingerprint. The resulting approved plan authorizes all its listed implementation changes. Architecture approval alone does not authorize implementation. Ambiguous revision requests or additional material changes require reapproval. Required checks can be waived only with explicit user approval; results remain labeled as completion with waivers, and waived checks are never reported as passed.

For each failing criterion, autonomous correction is limited to two attempts after the initial failure. Additional attempts require explicit authorization: a retry request without a count grants one extra attempt for the reported criterion; a specified count grants that many. New evidence does not reset the allowance. Consumed attempts and authorized extensions remain recorded.

### Resuming interrupted work

`lean-engineering` saves approved decisions and recovery checkpoints in the project's `.lean/` directory in Architectural mode, for every change in Planned mode, whenever you explicitly ask, and in Direct mode if you agree when asked. To resume in a new session, prompt:

```text
Ezra, continue.
```

The skill reconciles the saved state with the actual codebase before resuming the recorded stage. Interrupted discovery, architecture, and planning resume at that stage; implementation starts only with the required authorization and approvals. Resume checks waiting states, blockers, and retry allowances before corrective edits or verification. Git commits require explicit authorization.

After final acceptance (or completion of a Direct task using persistence), the skill preserves lasting decisions in `.lean/project.md` or authorized project instructions, then removes only its own active architecture, plan, state, and temporary state-write files. Recovery artifacts are temporary and are not archived by default. Ask to retain them if you need the completed task’s records. Before starting another task, retained records are preserved in your requested location or an unused `.lean/retained/<task-id>/` directory, verified before their originals are removed from `.lean/current/`, and never silently overwritten. After cleanup, status or continue reports “no active task records”; absent records alone do not prove completion or corruption, and continue does not restart the task.
