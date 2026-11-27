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

### D3 — Verdict from the worst finding, not a weighted score (2026-11-27)

Each finding gets a flag (how serious) and an impact (`advisory`, `conditional`, `blocking`);
code sets the verdict: any blocking finding → Red; any conditional finding, red flag or unknown
decision-critical dimension → Yellow; otherwise Green if a green flag shows the product is real
and alive. Blocking and conditional findings name a condition from
`docs/scoring-framework.md`. The labelled set supports it: no Green carries a red flag, four
Yellows do, and every product carries green and yellow flags.

Rejected: a weighted six-dimension score with gates (v1.0) — the set's non-Green calls came
from gates, not the average, so the score added tuning surface without changing verdicts; a
numeric readiness score (20/50/65/80/90) — it only relabels the verdict branch; five impact
levels (P0–P4) — P0/P1 and P2/P3 never lead to different verdicts, and fewer levels keep the
judge reproducible; worst-flag-wins — a red flag alone is Yellow in four labelled cases.

v2.2 (same day) after an external review: Green now needs E2+ assurance in both `substance`
and `continuity`, so vendor claims alone never earn it; the verdict reads only findings that
passed the source and claim checks, and reasoning is written after the verdict; the 5-year
regulator rule, the 12-month end-of-life cutoff and the one-tracker sanctions exception are
removed as fitted to single cases; unconfirmed or historical exposure is `conditional`
(`unconfirmed_exposure`), which may turn one labelled Red to Yellow unless a current source
confirms it; an unanswerable decision-critical question is a `material_gap` finding.
Rejected from that review: per-dimension ordinal assessments with derived numbers, since the
verdict never reads them and every extra judge field adds run-to-run variance; a five-entity
data model, since one assessment document carries the same fields.
Frozen at v2.2 after owner approval, with consistency fixes: combined blockers feed the
verdict, conditional findings get the claim check, flags follow current significance, a
recorded research gap can drive Yellow, and vitality need not mean releases.
