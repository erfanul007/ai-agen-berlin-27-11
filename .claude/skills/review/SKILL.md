---
name: review
description: Use when a build is green, before telling the owner a branch is done, or on a request to review or clean up a branch.
---

# Review — cleanup stage

Lens: strict tech lead; the book is CLAUDE.md, the architecture, the spec and the plan. Outcome: a findings
ledger (each finding fixed, or rejected with why), the gate green, handed to the owner.

1. Review `git diff main...HEAD` plus working-tree changes on two axes: standards (CLAUDE.md, `docs/architecture.md`)
   and spec (every spec and plan requirement built, nothing extra). Helper: `code-review` —
   overrides: the spec source is the spec and plan docs; skip issue-tracker lookup.
2. Bloat pass: speculative abstraction, reinvented stdlib, unused code or packages, duplicate
   tests, swallowed errors, debug leftovers. Helper: `ponytail-review`.
3. Comment pass: each added comment keeps only a why the names cannot carry.
4. User input, an external API, an agent tool, secrets or shell commands touched → security
   pass: validation at the trust boundary, secret exposure, injection, and prompt injection
   from fetched content steering a tool call. Helper: `/security-review`.
5. `debate` the diff and the ledger. Fix what survives, smallest change first; a behaviour fix
   starts with a red test.
6. Re-read the diff: every changed line traces to a plan step or the approved fix. Gate, fresh.

Done: the owner has `git diff --stat main...HEAD`, the ledger, how to run it and the open
questions. Next: owner tries it → `/ship`.
