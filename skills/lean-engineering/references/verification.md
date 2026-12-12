# Verification

Use the project's existing test and quality commands; discover them from instructions, manifests, CI
or relevant docs. Prefer deterministic tools over AI claims. Do not install new tooling without
approval or assume commands exist. Avoid destructive environments; confirm test database/targets.

- Before edits, run a relevant baseline check if practical, especially for existing failures.
- Per change, verify acceptance criteria through targeted behavioral tests, lint/format checks,
  static analysis, architecture constraints and builds as applicable. Add focused regression tests
  when needed to cover changed behavior; reuse adequate existing coverage. Documentation and
  formatting changes need relevant checks, not new behavioral tests.
- Before Direct completion or Planned/Architectural final acceptance, run broader applicable checks
  and relevant integration tests. If a full suite is unusually expensive, propose a bounded
  alternative; running it in place of a required check requires an explicit waiver.
- Keep tool output bounded: capture exit status and concise useful diagnostics; inspect detailed
  logs only on failure. Never treat truncated output, skipped commands or a timeout as a pass.
- Never change tests or configuration merely to silence a legitimate failure. Distinguish newly
  introduced failures from pre-existing failures with evidence.

Record each relevant check: command (or manual check), result (pass/fail/not_run/waived), and short
reason/evidence, including exit code when available. A waived check requires explicit user approval,
remains visible and is not equivalent to a pass. Label the overall result as completion with waivers
when any required check is waived. If a necessary check is impossible, block unless the user
explicitly waives it. Checkpoint only when persistence is in use; otherwise report the limitation in
the conversation without creating recovery files. No false completion.

When checks fail, follow bounded recovery from implementation. After a successful correction rerun
relevant checks. Final report: implemented scope, actual results, waived/unavailable checks,
blockers, and material decisions/deviations. Do not claim production readiness, compliance or full
coverage without appropriate evidence. Human acceptance is distinct from automated verification.
