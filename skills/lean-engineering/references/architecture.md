# Architecture

Goal: agree on the shape of the solution before writing a detailed implementation plan.

Read the current requirements, relevant project conventions and source. Propose the simplest
architecture that fits. Prefer extending established boundaries over creating new layers. Address
only relevant dimensions:

- Scope and behavior, including what is explicitly excluded.
- Components/entities, responsibilities, relationships and ownership; relevant fields and
  invariants.
- Data flow, state transitions, authorization, error handling and transaction boundaries.
- Reuse of existing functionality and native framework mechanisms.
- Significant decisions: dependencies, storage, interfaces, migration strategy, concurrency,
  compatibility, security, monetary precision or legal rules where applicable.
- Material tradeoffs, open decisions and assumptions. Do not present unresolved requirements as
  facts.

Use concise text, tables or a diagram if it improves understanding. Explain why significant new
components are needed. Do not list hypothetical infrastructure or generate full code here.

Persist the draft in `.lean/current/architecture.md` using the asset as a guide. Include the
requirements so they survive session loss. Propose a revision, then wait for explicit approval of
that version, or apply precise edits explicitly covered by conditional approval. Summarize those
document edits and record the resulting approved architecture fingerprint as specified in recovery.
This approves the revised design, not implementation. Ambiguous edits or additional material changes
require reapproval. A design-only request never authorizes planning or editing unless requested; an
architectural workflow proceeds to planning after approval, not implementation.

On revision, preserve unaffected decisions, invalidate the architecture approval and the plan
approval bound to it before editing, show the material diff, and request approval again unless
precise edits are already explicitly conditionally approved. A revised architecture still needs a
separately approved plan bound to its new fingerprint. If work already exists, identify impacted
verified changes and reconcile their status; do not revert user changes.
