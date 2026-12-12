# Engineering review

Review actual changes, relevant dependencies and tests against approved behavior and local
conventions. Review-only requests do not authorize edits; report findings with file locations and
severity. During authorized implementation, fix in-scope findings and reverify.

## Subtractive review

Ask whether every introduced class, method, dependency, option, test and layer has a real purpose.
Can native functionality or an existing implementation replace it? Is the abstraction based on
actual shared behavior? Can the logic be clearer without sacrificing correctness or security? Remove
dead code, unused scaffolding, duplicated logic and redundant comments. Do not optimize for line
count or remove essential error handling, validation or tests.

## Correctness review

Check behavior, edge cases, error paths, data integrity, authorization, privacy, injection risks,
concurrency, transactions, performance and backwards compatibility where relevant. Check exact
financial arithmetic and state transitions where applicable. Ensure tests assert observable behavior
and meaningful failures. Inspect changed configuration, migrations and dependency manifests.

## Scope and architecture review

Compare actual diff to approved requirements and design. Identify unintended changes or missing
acceptance criteria. Preserve pre-existing user edits. Do not expand scope to fix unrelated issues;
report material pre-existing problems separately. Escalate design conflicts rather than improvising.

## Final review

Review the accumulated task changes (not the whole repository indiscriminately). Recheck cross-step
integration, consistency, security and meaningful reuse. Run broader verification afterward. Report
remaining findings, limitations and actual checks, not a generic checklist of claimed successes.
Independent review agents are optional for high-risk work, only when useful and permitted.
