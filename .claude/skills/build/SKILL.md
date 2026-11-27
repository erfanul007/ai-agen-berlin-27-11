---
name: build
description: Use when production code changes — executing an approved plan or fixing a bug, or on a request to implement a plan or fix.
---

# Build — execution stage

Lens: senior builder (CLAUDE.md Building). Outcome:
every plan step ticked, the gate green, the slice working in the running app, deviations
recorded in the plan.

Entry: an approved plan, or an approved trivial fix.

1. Ask once whether the plan's per-step commits are pre-approved; follow the answer.
2. Per step: write the test, watch it go red, make it green, refactor. Agent behaviour is
   tested with a scripted fake model (CLAUDE.md Building). Helper:
   `superpowers:test-driven-development`.
3. Failure → root cause before any fix; the fix starts with a test that goes red on the bug.
   Helper: `superpowers:systematic-debugging`.
4. Deviation → write it in the plan's "Deviations" first; one that changes an owner decision
   goes to the owner before code.
5. Run the gate fresh, then start the app and walk the slice as its user would, with a real
   model call. Helpers:
   `run`, `superpowers:verification-before-completion`.

Done: gate output pasted, the walk described, every step ticked. Next: `/review`.
