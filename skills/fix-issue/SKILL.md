---
name: fix-issue
description: Run one issue through an 8-stage subagent pipeline — understand, find the cause, design the fix, fix, then impact analysis, review and tests in parallel, then prepare the commit — pausing for the user's go before any edit and before any commit or push.
argument-hint: <issue text, tracker id or URL>
disable-model-invocation: true
---

# Fix issue

Issue: $ARGUMENTS

You are the orchestrator. Run each stage with the Agent tool, `subagent_type` set to the stage's
agent. The agents carry their own guardrails, but they start with no context: every prompt gets the
issue, the project path and the earlier reports it needs, verbatim. Read each report before you pass
it on — open the file:line behind any claim the next stage depends on — and stop when a stage can't
do its job rather than pushing on.

| # | Agent | Gets | Edits? |
|---|---|---|---|
| 1 | `issue-reader` | the issue, memory notes | no |
| 2 | `root-cause` | report 1 | no |
| 3 | `solution-designer` | reports 1–2 | no |
| ⏸ | **Gate A** — the user says go | | |
| 4 | `fixer` | approved plan, footprint, report 2 (+ findings on later rounds) | yes |
| 5 | `impact-analyzer` | approved plan, footprint, baseline, report 4 | no |
| 6 | `reviewer` | report 1, approved plan, footprint, report 4 | no |
| 7 | `tester` | approved plan, footprint, report 4, full-suite approval (default no) | no |
| 8 | `release-gate` | footprint, baseline, all final reports | no |
| ⏸ | **Gate B** — the user says commit, then push | | |

## Before stage 1
- Check memory for the module, files or issue, and pass what's relevant to stage 1.
- Take the baseline: `git status --porcelain --untracked-files=all` and `git branch --show-current`.
  Changes already in the tree aren't the pipeline's — later stages use this to tell them apart.

## Stages 1–3 — one after another
Stop and report instead of moving on when stage 1 says the issue is out of the project's scope,
stage 2 can't reproduce it, or stage 3 has only suspected causes to design for.

## Browser, before — you, not an agent
When the issue shows on a screen, drive the browser yourself after stage 2 and before Gate A: the
"before" run in the coding-style skill's build-and-verify.md. Its result goes in the Gate A report. If
it has to save data, say so there and run it after go, before stage 4.

## Gate A — wait for go
Report in five parts — What's the problem / What causes it / What we found / Proposed solution
(options, recommendation, footprint) / What happens after (the test plan) — then stop. Run stage 4
only after the user says go. Go covers the footprint just described; if they pick a different
option, that option's footprint is the approved one.

## Stage 4, then stages 5–7 in parallel
After the fixer reports, launch `impact-analyzer`, `reviewer` and `tester` together in one message.

If any verdict is BLOCK, CHANGES REQUIRED or FAIL, send those findings back to `fixer` and re-run
5–7. Two findings rounds at most; after that, stop and report what still fails. If the fixer says
the fix needs more than the approved footprint, or the tester returns BLOCKED, stop and ask the user.

## Browser, after — you, not an agent
Once 5–7 pass, repeat the "before" run with the same steps, account and data. If the bug is still
there, that is a finding: send it back to `fixer` like any other, within the same two rounds.

## Stage 8, then you stage
When `release-gate` says Ready? YES, stage exactly the paths it lists with
`git add -- <path> …` (never `git add .` or `-A`), then show `git diff --cached --stat` and its
proposed commit message.

## Gate B — wait
Stop there. Commit only when the user says commit, and push only when they say push — two separate
approvals. Follow the project's CLAUDE.md for branch and push flow.

## Final report
Five parts, with evidence: the stages run, how many findings rounds, the test output, the browser
result before and after, and what was not verified.
