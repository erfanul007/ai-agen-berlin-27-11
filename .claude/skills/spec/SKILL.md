---
name: spec
description: Use when a feature, change or screen is not yet designed, before any plan or code, or on a request to design something.
---

# Spec — design stage

Lens: product owner, then architect. Outcome: `docs/spec/YYYY-MM-DD-<topic>.md` on a new
`<type>/<topic>` branch, approved by the owner. No plan, no code.

Entry: the PRD, `docs/architecture.md` or `docs/decisions.md` already settles it → propose `/plan`, naming
what settles it. Trivial fix → propose `/build`. The owner approves every skip.

1. Read the PRD and architecture sections the topic touches; trace the code it would change.
2. Interview the owner one question at a time: business first (user, problem, outcome, out of
   scope), then each design decision as 2–3 scored options with a recommendation.
   Helpers: `grilling`, then `superpowers:brainstorming` — overrides: skip its opening
   interview, save to the Outcome path, no commit, stop once the spec is written.
3. Agent change → name its tools, what each tool may touch, its memory (what persists, keyed
   by what) and how the gate tests it without a live model.
4. New or renamed domain term → define it in the spec's Terms section. Helper:
   `domain-modeling` — override: terms stay in the spec, no GLOSSARY.md or ADR folder.
5. UI change → name every affected screen and its states (empty, loading, error, success).
   Helper: `ui-ux-pro-max:ui-ux-pro-max`, for guidance only.
6. `debate` the spec against the owner's request, the PRD and the architecture. Apply what survives.

Done: every decision argued against the option it rejects, each durable one drafted as a
D-entry; a change to stack, components or memory drafted for `docs/architecture.md`; open
questions listed; slices ordered so each one ends demoable; debate record at the end. Next: owner approves → `/plan`.
