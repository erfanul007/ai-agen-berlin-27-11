---
name: debate
description: Use when a spec, plan or review ledger is drafted and must be challenged before it reaches the owner.
---

# Debate

Dispatch one fresh subagent as the **challenger**, given only the artifact, its contract (the
owner's request, the PRD, `docs/architecture.md`, the approved spec or plan, CLAUDE.md) and this role — never this session's
reasoning. No subagent tool → challenge it yourself from a re-read of only those, and label the
record "self-debate".

Challenger: what is wrong, missing, readable two ways by a builder, more than the contract asks
for, or rebuilt where the repo already has it.

Every finding: claim · evidence (path:line, quote or command output) · confidence (CLAUDE.md
scale) · concrete fix. A finding without evidence is dropped.

Adjudicate: verify each finding yourself; evidence decides, never who raised it. Helper:
`superpowers:receiving-code-review`. Apply what survives.

Done: a debate record at the end of the artifact (in chat for a review ledger) — settled
(change + evidence), rejected (why), open (options, recommendation, confidence). Only open items
go to the owner.
