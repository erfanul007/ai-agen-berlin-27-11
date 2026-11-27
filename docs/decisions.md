# Decisions

Dated, append-only. A change is a new entry naming the one it supersedes.

### D1 — Five-stage harness adapted from career-ops (2026-11-27)

`spec → plan → build → review → ship` with a `debate` challenger, as skills in `.claude/skills/`.
Plugin skills are optional helpers; each stage's Done line holds without them. The PRD governs
scope, `docs/architecture.md` governs how, this file holds decisions.

Rejected: the career-ops knowledge base (eight docs) — PRD, architecture and this file cover a
hackathon; the `.agents/` canonical tree with `skills-sync` — this repo uses only Claude Code;
the dev/main worktree split and Release — one `main` branch; a challenger debate at ship — a
self-check covers a promotion this small.

### D2 — graphify as project memory, local only (2026-11-27)

`graphify-out/` is gitignored; graphify's git hooks rebuild it per clone on commit, checkout
and merge (code only, no LLM), and its Claude Code hook points agents at the graph before a
search. Rejected: committing the graph with graphify's merge driver — every build rewrites
`graph.json` whole, so each squash commit would carry graph churn, and the driver is per-clone
git config that teammates must set up anyway.
