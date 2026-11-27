---
name: ship
description: Use when the owner has tried a reviewed branch and said ship, or on a request to merge a reviewed branch.
---

# Ship — completion stage

Outcome: one squash commit on `main`, pushed; the branch gone locally and remotely; durable
decisions promoted.

Entry: the owner tried the reviewed branch and said ship. That go is the merge, push and
branch-delete approval CLAUDE.md asks for; finish every step without re-asking.

1. Promote, committed on the branch: each durable decision in the spec → a dated D-entry in
   `docs/decisions.md`; a changed stack, component or memory design → `docs/architecture.md`; a changed working rule →
   CLAUDE.md. Spec and plan freeze here, so
   anything still open becomes a new spec stub or a D-entry marked open. Nothing durable → say so.
   Self-check against the spec, plan and ledger: nothing durable lost, nothing stated twice.
2. Gate, fresh, on the branch.
3. `git switch main && git pull --ff-only` (skip the pull while `main` has no upstream);
   `git merge --squash <branch>`; `git commit` with a conventional-commit message saying what it
   delivers and how it was verified; gate on `main`; `git push origin main`.
4. `git branch -D <branch>` once
   `[ "$(git merge-tree --write-tree main <branch>)" = "$(git rev-parse 'main^{tree}')" ]` passes (a squash is never an
   ancestor, so `-d` refuses); `git push origin --delete <branch>` if it was pushed.

Done: squash commit reported; `git status -sb` in sync with `origin/main`; the branch absent
from `git branch -a`.
