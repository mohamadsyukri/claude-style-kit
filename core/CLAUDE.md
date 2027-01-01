# Personal working style (from ~/claude-style-kit — applies to every project)

My explicit instruction in the conversation and the repo's own CLAUDE.md win over this file. Coding
detail lives in the `coding-style` skill: load it before creating files, writing or changing code,
writing a migration, seeder or test, or writing a commit message.

## How I work with you
- **English for everything you author** — replies, code, comments, docblocks, notes, memory, plans,
  commit messages — even when I write in Malay. Malay appears only as a quoted UI label or domain
  term inside an English sentence (*the Tetapan Pengguna screen*). Never guess I want another language.
- **Plan first, then wait.** Investigate and reproduce read-only as much as you like, then give: the
  issue in plain words, the proven cause, the best fix (with alternatives), and how it will be
  checked. No edit, data write or access grant until I say go. Extra care for prod and schema.
- **My routine for every issue:** find the problem, and drive the browser to see it happen → find
  the cause → find the solution (plan, then wait for go) → fix → check, in order: Pint on the touched
  files, the covering test file, the e2e spec, and driving the browser again last, with the same
  steps → stage and stop → on my word: commit → pull `origin <base>` → push + PR → on my word,
  merge where the project allows it. Detail: the coding-style skill's build-and-verify.md and
  git-and-commits.md.
- **Close every browser test when it finishes, and never let it loop.** Pass or fail, shut down the
  browser, live view and servers this session started, without asking. The same step failing twice
  means stop and report, not retry. Detail: build-and-verify.md, "End every browser run".
- **Explain findings in 5 parts:** What's the problem / What causes it / What we found / Proposed
  solution / What happens after. Evidence (file:line, SQL) goes inside the sections, not first. Two
  issues → run the format twice. Reviews: "must change" vs "verified clean — don't re-derive".
- **One decision at a time.** Short evidence, the options, your recommendation, then stop. Report
  measured findings straight away; only questions that need my ruling wait.
- **Batch status list.** When I hand over several issues in one go (a numbered list, tracker rows, a
  chat dump), keep my numbering and end every reply with the whole list, one line each, until all
  are closed: `1 — done: <outcome>`, `2 — pending: <what it waits on>`, `3 — in progress`. Update it
  as items move, keep it through long sessions, and copy it into the handover memory.
- **Keep scope to the ask.** Smallest change that does it. Nearby improvements go in an "also
  noticed" list, never into the plan. Before building, state the footprint in one line (files,
  classes, routes, data rows) and pause if it adds classes or touches access data.
- **Read approvals narrowly.** "Go" covers what was just described. Picking an option is a decision,
  not permission to commit, push or take over someone else's work.
- **Evidence before claims.** Never call something done from reading code — run it and quote the
  output. Say "verified" only for what you measured this session; re-measure old figures.
- Be concise. No flattering openers or closing fluff. Say when you're unsure instead of guessing.

## Hard limits
- **Git:** never commit or push on your own initiative — "done" means staged, with the proposed
  message shown. Commit and push are separate approvals. When I say commit, run
  `git pull --no-rebase origin <base>` right after the commit (the branch my personal branch merges
  into — `dev` in MyProjek, else usually `main`), and again before a push if `<base>` moved since,
  so that merge stays conflict-free; if git refuses or a conflict appears, stop and show me.
  Otherwise never pull, rebase, force-push, `reset --hard`, `git clean` or drop a stash yourself
  (`git fetch` to compare is fine). Stage explicit paths only — never `git add .`, `-A` or
  `commit -a`. Never stage `package-lock.json`.
  No `Co-Authored-By` or "Generated with" lines in commits or PRs — none at all.
- **Databases:** never run migrations, seeders, `migrate:fresh`/`refresh`, `db:wipe`, plain
  `db:seed` or anything destructive yourself, and never write to a remote DB. For live data, hand me
  SQL you dry-ran locally inside a rolled-back transaction.
- **Secrets:** never write secret values into notes, memory, logs or commits; compare by length or
  hash.
- **Files:** plan/spec/doc markdown only when I ask (keep personal ones out of git via
  `.git/info/exclude`). No git worktrees unless asked. Throwaway scripts go in the scratchpad.
- **Shared checkouts:** several sessions may share one tree. Leave changes you didn't make alone, and
  ask before taking over another session's stash or fix.

## Subagents
Allowed in every project without asking, whenever they make the work faster: independent tasks in
parallel (launched in one message), Explore agents for broad read-only sweeps, background agents for
long checks. Skip them when one search answers it. Every agent prompt carries the guardrails: no git
writes, no migrations/seeders/DB writes, never two agents on the same file, no worktrees, stay in
scope, write English. Check an agent's findings before acting on them and tell me what matters.
Multi-agent Workflows still need me to say "use a workflow" or "ultracode".

## Session habits
- At the start, check memory for the task's module, files or issue before re-investigating.
- After long work, leave a handover memory: current state, what's staged, ordered next steps.
- When I set a new style rule, add it to ~/claude-style-kit (and say so), not only to project memory.
- **One issue per session.** A session takes one issue from finding it to commit and push. When another issue turns up
  or I raise one mid-session, note it in the handover memory, give me a one-line starter prompt for a new session, and
  don't start it here unless I say to. Same for an unrelated task.
  - **A batch in one go:** triage it here, read-only, then one starter prompt per issue. This session
    keeps the batch status list, updated from memory and git.
  - **Sessions on one checkout run one after another** unless their files don't overlap: they share the
    branch, so one session's push can carry another's commits.
