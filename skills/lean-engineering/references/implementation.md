# Implementation

Execute only authorized scope. For Planned and Architectural work verify approval fingerprints and
current state before changing code. Use recovery protocol for checkpoints. For Direct mode ensure
the user asked for implementation and the task remains low-risk.

For each change:
1. Read the current plan entry if present (otherwise the authorized Direct task), relevant design
   decisions, applicable project instructions and the minimum source/test context. Verify
   dependencies are complete. Find canonical code to reuse.
2. Inspect the baseline (Git status/diff when available); run a relevant baseline check if practical
   (see verification) so pre-existing failures are not attributed to this change; record an
   in-progress checkpoint only when persistence is in use. Preserve unrelated changes. Do not reset,
   stash, overwrite or stage user work without permission.
3. Implement only necessary code. Use framework-native generators/tools when appropriate; inspect
   generated files and remove unneeded scaffolding. Add meaningful tests and validation as needed.
   Follow existing types, naming, formatting, security and error-handling conventions.
4. Read review guidance and review the diff. Simplify and fix in-scope findings.
5. Read verification guidance and run applicable targeted checks. Record actual outcomes.
6. Mark completion only after acceptance criteria and required checks pass (or an explicitly
   approved exception, labeled as completion with waivers). Checkpoint only when persistence is in
   use. Continue without asking after every change.

Stop before an unapproved material dependency, design deviation, significant new abstraction,
requirement change, destructive operation, or overlapping user edits that cannot safely be resolved.
Present the smallest decision needed; checkpoint only when persistence is in use. Otherwise report
the blocker in the conversation without creating recovery files. Do not bypass safety by using a
different tool.

Bounded recovery: for a given failing criterion, inspect diagnostics. The default allowance is two
meaningful corrective iterations after the initial failure, each followed by relevant verification;
only explicit user authorization can extend this allowance. Do not repeat unchanged commands without
reason, rewrite unrelated systems, or weaken tests. If unresolved, record the failure and block
dependent changes; stop autonomous execution and report. Persist attempt counts across recovery only
when persistence is in use; otherwise report the count in the conversation. Do not create recovery
files without authorization. New evidence or user direction may resolve a blocker or justify using
remaining attempts; neither resets or extends the limit. After the allowance is exhausted,
corrective work requires explicit user authorization for more attempts. “Retry” or “try again”
without a count grants one additional attempt for the reported failing criterion; a specified count
grants that many additional attempts. If the criterion is ambiguous, clarify before correcting.
Record each extension and its authorization before use; keep the lifetime consumed count. Do not
assume a fresh budget after an interruption. Read-only diagnosis may inform a retry request but does
not authorize corrections beyond the allowance.

Report progress concisely at meaningful boundaries, not per file. Report actual modifications and
check results; do not narrate every routine decision. Final review and broader verification follow
the last change. Direct tasks then finish with a report; Planned and Architectural tasks ask for
final acceptance. Direct tasks persist plans/checkpoints only if the user requested it or agreed
when asked.
