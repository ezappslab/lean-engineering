# Engineering principles

Apply pragmatically; do not use principles as a checklist of design patterns to introduce.

- Correctness and safety first. Preserve explicit requirements, invariants, authorization,
  validation, data integrity, error handling and privacy. Simplicity never excuses missing
  safeguards.
- KISS / YAGNI: prefer the smallest correct design for actual requirements. No hypothetical
  extensibility, placeholder features, extra configuration, layers or dependencies.
- DRY: reuse existing behavior when responsibilities genuinely match; avoid coupling unrelated
  concepts merely because they look alike. Extract shared behavior when reuse is demonstrated.
- SOLID and cohesion: give each component a clear responsibility; respect boundaries and
  substitutability where applicable. Do not introduce interfaces solely to satisfy a principle.
- Prefer framework-native APIs and local canonical implementations to custom infrastructure.
- Make behavior explicit, names meaningful, types appropriate and failure paths understandable.
  Comments should explain non-obvious intent rather than restate code.
- Respect project conventions even when another style is possible. If a convention conflicts
  materially with security, correctness or maintainability, explain the conflict and seek a
  decision.
- Preserve backwards compatibility and existing behavior unless a change is approved.
- Test observable behavior and meaningful failure cases; do not test framework internals or
  manufacture low-value tests solely for coverage. Use deterministic tools for mechanical checks.
- Every significant new component must serve an approved requirement or necessary engineering
  responsibility. Prefer deleting unnecessary complexity over explaining it.

When tradeoffs conflict: protect safety and correctness, honor approved requirements and design,
follow sound project conventions, then optimize simplicity and efficiency. If these cannot be
reconciled, escalate rather than silently choose. Engineering review is judgment, not a guarantee.
