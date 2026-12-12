# Planning

Goal: turn requirements and approved architecture (where required) into small, ordered, verifiable
implementation changes. Do not regenerate the architecture or duplicate requirements.

For each change assign a stable ID (e.g. C01), title, dependencies, scope, expected files/components
where known, reuse candidates and observable acceptance criteria with applicable checks. Use logical
changes, not one step per generated file. Avoid overly granular steps and speculative tasks.
Identify significant runtime/dependency changes, destructive migrations and rollout risks
explicitly. Resolve consequential choices before approval. For Planned mode include scope and
relevant design constraints in the plan itself; escalate to Architectural mode if a significant
design is required.

Ensure every change is traceable to approved requirements, dependencies are satisfiable, and each
change can leave a consistent working tree. Include final integration verification where applicable.
Do not require per-change acceptance. A plan for a large project can group changes by module and use
stable headings so only relevant sections need to be read later.

Persist `.lean/current/plan.md` using the template as a guide. Request explicit approval of this
version. Do not edit code yet. On approval record its fingerprint (and architecture fingerprint if
applicable) and checkpoint before execution. Explicit conditional approval with precise edits
approves the plan resulting from exactly those document edits: apply only them, summarize the
changes, and fingerprint the resulting approved version. That version authorizes all its listed
implementation changes. Ambiguous revision requests or additional material changes require approval
of the revised version.

If implementation requires a material plan change, checkpoint, invalidate the affected approval,
revise and ask. Keep stable IDs for unchanged work; revalidate affected completed steps and retain
only verified unaffected ones. Routine local implementation choices do not require plan edits.
