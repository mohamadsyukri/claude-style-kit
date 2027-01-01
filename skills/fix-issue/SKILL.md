---
name: fix-issue
description: Run one issue through an 8-stage subagent pipeline — understand, find the cause, design the fix, fix, then impact analysis, blind review and tests in parallel, then prepare the commit — and a ship stage in the main session that commits, pulls, pushes, opens the PR and merges only on the user's word for each, pausing for the user's go before any edit.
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
| 6 | `reviewer` | report 1, footprint paths, baseline — blind: not the plan, report 2 or 4 | no |
| 7 | `tester` | approved plan, footprint, report 4, full-suite approval (default no) | no |
| 8 | `release-gate` | footprint, baseline, all final reports | no |
| ⏸ | **Gate B** — the user says commit, then push, then merge | | |
| 9 | you — **Ship**, main session only | the project's Pipeline block, report 7 | git only |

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

Keep the reviewer blind: it gets the issue (report 1, with its acceptance criteria), the footprint
paths and the baseline, and reads the diff itself. Leave out the approved plan's reasoning, the
root-cause report, the fixer's report and your own view — a reviewer shown the fixer's argument
tends to agree with it. On a later round it gets its own previous "Must change" list to re-check,
not the fixer's answers to it.

Every finding must carry evidence: file:line plus the quoted code or command output that shows the
defect. Put that rule in each of the three prompts — the reviewer's file already has it. Before
sending findings back, open each one's evidence. One without evidence doesn't go to the fixer —
drop it and say why; one whose evidence doesn't hold up, reject with the reason. A BLOCK, CHANGES
REQUIRED or FAIL whose findings were all dropped or rejected counts as PASS; give stage 8 the
verdicts after this check, with the dropped items listed. Zero findings is a valid result; don't go
looking for more.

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
Stop there. Commit only when the user says commit, push only when they say push, and merge only when
they say merge — separate approvals, each covering only its own step.

## Stage 9 — Ship (you, not an agent)
Only the main session touches git, so this stage never goes to a subagent. The routine is
"Sync before commit and push" in the coding-style skill's git-and-commits.md; this is how the
pipeline runs it.

First read the project's CLAUDE.md `## Pipeline` block (template: project-claude-template.md):
work and base branch, Tests and E2E commands, Push, PR, Merge, Scope. No block: say so, and use
the push, PR and merge flow the project's CLAUDE.md states, warning first if its push script
merges; if it states none, ask for the base branch before any pull and treat merge as not allowed.

- **On "commit":** the branch guard (the current branch is the Work branch, never `<base>`), and
  `git diff --cached --name-only` still lists exactly stage 8's paths; if not, stop. Write stage
  8's message to a scratch file and `git commit -F` it, print `git rev-parse HEAD` and keep the
  literal hash — shell variables don't survive between tool calls. Then `git fetch origin <base>`
  and `git pull --no-rebase origin <base>`. If `git rev-list --count <hash>..HEAD` is above 0 (the
  count includes the merge commit), list the incoming ones with `git log --oneline --no-merges`
  and re-run the test files stage 7 ran (the block's Tests command), plus the e2e spec if stage 7
  ran one; quote the counts. Above 0 and red, or git refuses, or a conflict: stop and report — a
  fix needs a new go. 0: say "already up to date, no re-run".
- **On "push":** the routine's steps 2–3 — branch guard, fetch and re-pull if `<base>` moved, list
  what rides along and check it against Scope, push the block's way, then open the PR (or reuse the
  open one) and report its URL. If the block's push script also merges, say so before running it.
- **On "merge":** only if the block allows it — the routine's step 4. If it doesn't, say so and give
  the PR URL.

## Final report
Five parts, with evidence: the stages run, how many findings rounds, the findings dropped for lack
of evidence, the test output, the browser result before and after, what was not verified, and —
once shipped — the commit hash, the pull result and re-run, and the PR URL.
