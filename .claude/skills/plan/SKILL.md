---
name: plan
description: Use when a spec is approved, or the owner approved skipping it, and the work needs an executable plan before code, or on a request to plan an approved change.
---

# Plan — execution plan stage

Lens: tech lead; the spec is input, not gospel. Outcome: `docs/plan/YYYY-MM-DD-<topic>.md` on
the spec's branch, approved by the owner, executable by a session with no other context.

Entry: an approved spec, or an approved spec skip (then create the `<type>/<topic>` branch now).
One spec may yield several plans, one per slice, in the spec's order.

1. Verify every claim the spec makes against the code it touches. A divergence goes to the
   owner before writing.
2. New dependency → name it and why; its package manager resolves the version. A partner API or SDK →
   check its current docs today and record the endpoints and versions used in a "Verified at
   planning time" table.
3. Write the plan: every step names its files, its test and the command that proves it.
   Helper: `superpowers:writing-plans` — overrides: save to the Outcome path, no "For agentic
   workers" header, no execution handoff menu, no commit; `/build` executes it.
4. End every step on a checkable completion criterion. Helper: `writing-for-agents`.
5. `debate` the plan against the spec. Apply what survives.

Done: every spec requirement maps to a step; dependencies and partner APIs verified; an empty "Deviations" section;
debate record at the end. Next: owner approves → `/build`.
