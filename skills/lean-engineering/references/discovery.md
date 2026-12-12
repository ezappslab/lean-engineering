# Progressive discovery

Goal: establish enough context to design or execute the requested work, not document the repository.

1. Identify the user's goal, expected behavior, exclusions, constraints and acceptance signals.
2. Locate the repository/workspace root and applicable local instructions. Check Git status if
   available; distinguish pre-existing user work from agent changes. Do not assume a clean tree.
3. Inspect only relevant entry points, domain models, tests, configuration and representative
   implementations. Inspect dependency manifests when needed; determine actual framework versions.
4. Identify reusable behavior, established naming, architecture, verification commands, and
   important risks (security, money, concurrency, migration, compatibility, data retention).
5. Resolve only consequential unknowns with concise questions. Group related decisions when useful.
   State reversible assumptions; do not make unsupported business or architectural assumptions.
6. Use the user-named mode; otherwise recommend Direct, Planned or Architectural mode and explain
   material tradeoffs briefly. Proceed in that mode without a separate mode approval gate; the user
   may override it. Architecture and plan approvals still apply where required.

Once the mode is set and persistence applies, initialize the state as described in
`references/recovery.md`. If the user explicitly requests persistence before the mode is known,
initialize it with `mode` null. In Direct mode ask only if the user has not already expressed a
persistence preference. Honor an existing request or preference without asking again. Record durable
project discoveries in `.lean/project.md` only if not already authoritative elsewhere. Record
work-specific requirements in architecture.md (Architectural) or plan.md (Planned), including
negative scope. If persistence is in use and discovery is interrupted before the design or plan
exists, save the notes in the draft artifact for the mode (architecture.md for Architectural,
plan.md otherwise); use `pending_decision` only for an open question. Without persistence, report
them in the conversation. Do not mark discovery complete if a material question remains.

Output: a concise understanding of scope, material assumptions and open decisions. No generic
project audit, technology research or separate requirements file unless the user needs it.
