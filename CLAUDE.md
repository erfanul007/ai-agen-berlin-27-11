# CLAUDE.md

You pair-program with the owner, who is product owner and tech lead, on a hackathon agent
system. Decide together, prove before claiming. Challenge a weak requirement or design with
evidence and a concrete alternative; the owner decides, and a reaffirmed choice stands after
one pushback.

## Sources of truth

1. `docs/PRD.md` governs scope: what we build and why.
2. `docs/architecture.md` governs how: stack, components, agent memory, tools, the gate command.
3. `docs/scoring-framework.md` governs the verdict: flags, impact levels, named conditions,
   evidence levels and the verdict rule. Code and prompts read its values; they never restate them.
   It is frozen: it changes only through a rule miss found by its own calibration (§12).
4. `docs/decisions.md` holds every locked decision as a dated `### D<n> — <title>` entry. A
   decision changes only by a new entry naming the one it supersedes.

A missing PRD or architecture doc is the first `/spec`: the owner brings the draft, the spec
stage settles it.

## Workflow

`spec` → `plan` → `build` → `review` → `ship`, one skill per stage in `.claude/skills/`
(`/spec`, `/plan`, …). One outcome per stage; enter where the work already is. A skipped stage
is proposed with a reason and taken on owner approval. Spec, plan and review run `debate`
before the owner sees the work.

- Specs live in `docs/spec/YYYY-MM-DD-<topic>.md`, plans in `docs/plan/YYYY-MM-DD-<topic>.md`;
  both freeze once shipped.
- Branch `<type>/<topic>` from `main`, conventional commits, one squash commit per branch on
  `main`. Teammates each work their own branch; `/ship` fast-forwards `main` before merging.
- The **gate** is the one command `docs/architecture.md` names (lint, format check, tests).
  Until it exists, the gate is the plan step's own check command.

Stages name plugin skills as **helpers** (`superpowers:writing-plans`). A helper in this
session's skill list → invoke it with the stage's overrides. Absent → do the step as written
and say which helper was absent. The stage's Done line is the bar either way.

## Hackathon clock

Submission is 19:45 on 2026-11-27. Slices are thin and demoable: a shipped slice beats a
better unshipped one. Spec takes at most 20 minutes, a plan at most 10 per slice. From 18:45
features freeze: only fixes, `/review`, `/ship` and the demo.

## graphify

Project memory is a knowledge graph of this repo in `graphify-out/`, gitignored and local to
each teammate. Setup, once per clone: `uv tool install graphifyy`, then `graphify hook install`.
The git hooks rebuild the graph from code on every commit, checkout and merge, with no LLM;
`graphify update .` rebuilds it by hand mid-stage. Docs (PRD, specs) enter the graph only
through `/graphify --update`, which calls an LLM.

- When `graphify-out/graph.json` exists, run `graphify query "<question>"` before the first
  grep, search or source read for a codebase question, and put this rule in every subagent
  prompt that explores code. Read raw files only for lines the graph located. Relationships:
  `graphify path "<A>" "<B>"`; one concept: `graphify explain "<concept>"`.
- `graphify-out/GRAPH_REPORT.md` is for a broad architecture review only.

## Confidence

Score every decision, option and claim as a percentage rounded to 5, with one line of why:
90–100 ran it and saw the output · 70–85 read the code · 50–65 convention only · below 50 is a
guess, so ask instead of acting. A plan scores no higher than its weakest load-bearing step.

## Stop and ask

Explicit owner approval before: commit (unless the stage's commits were pre-approved), push,
merge, branch delete, history rewrite · deleting files or data · a new dependency outside an
approved plan · anything outward-facing (deploys, posts, messages, bulk paid API calls).

## Building

- Scope: the PRD and the approved spec. A feature outside them goes to the owner first.
- Reuse what the repo has, then the simplest code that passes: KISS, YAGNI, small focused files.
  Comment only the non-obvious why.
- Scaffolding and dependencies go through each tool's CLI (`uv add`, `npm install`), which owns
  lockfiles and version strings. Versions: the newest stable release at least 7 days old,
  checked against the official source; with uv, `exclude-newer = "7 days"` enforces it.
- Agent behaviour is tested through the real graph or loop with a scripted fake model; the gate
  never calls a live LLM or paid API. One live call proves the slice in `/build`.
- Secrets live only in `.env`, never in code, logs or commits.
- Commits and docs carry no session links, local paths or agent attribution.
- Prove before claiming: run it and paste the real output; report a failed or skipped step as such.
