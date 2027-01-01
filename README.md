# claude-style-kit

My personal working and coding style for Claude Code, so every new project and every new machine
starts with it. Project-specific knowledge stays in each project's own `CLAUDE.md` and memory.

| Layer | Source in this repo | Installed as | Loaded |
|---|---|---|---|
| Core rules | `core/CLAUDE.md` | an `@import` line in `~/.claude/CLAUDE.md` | every session |
| Coding style | `skills/coding-style/` | symlink `~/.claude/skills/coding-style` | when coding |
| Refactor routine | `skills/refactor/` (+ one traps file per stack) | symlink `~/.claude/skills/refactor` | when refactoring |
| House rules | `hooks/superpowers-house-rules.md` | symlink in `~/.claude/hooks/`, injected at session start | every session |
| No AI attribution | `hooks/block-ai-attribution.sh` + `attribution` setting | symlink + `~/.claude/settings.json` | every commit/PR |
| Superpowers skills | cloned from `obra/superpowers` (pinned) | symlinks in `~/.claude/skills/` | when relevant |
| Fix-issue pipeline | `skills/fix-issue/` + the 8 stage agents in `agents/` | symlinks `~/.claude/skills/fix-issue` and `~/.claude/agents/<name>.md` | when I type `/fix-issue` |

Because everything is linked or imported, not copied, editing a file here changes Claude's behaviour
on the next session — no reinstall.

## My workflow

Every issue goes through the same routine. Claude stops twice: before the fix (wait for go) and
before every git write (commit, push and merge are separate approvals).

| Step | What happens | Rule lives in |
|---|---|---|
| 1. Find the problem | Investigate read-only and reproduce it, in the browser when it shows on a screen. | `skills/coding-style/build-and-verify.md` |
| 2. Find the reason | Prove the cause with file:line, command output or a query. | `skills/coding-style/build-and-verify.md` |
| 3. Find the solution | Plan with alternatives, footprint and test plan — then **wait for go**. | `core/CLAUDE.md` |
| 4. Fix | Smallest change inside the approved footprint. | `skills/coding-style/build-and-verify.md` |
| 5. Test | Pint on the touched files → the covering test file → the e2e spec → repeat the same browser run last. | `skills/coding-style/build-and-verify.md` |
| 6. Hand over | Stage explicit paths, show the diff and the proposed commit message, stop. | `skills/coding-style/git-and-commits.md` |
| 7. Commit | **On my word.** Commit, then `git pull --no-rebase origin <base>` (`dev` or `main`); re-test if new commits came in. | `skills/coding-style/git-and-commits.md` |
| 8. Push and merge | **On my word.** Push my own branch the repo's way and open the PR. Merge is a separate word, and only where the project's `## Pipeline` block allows it (or its push script merges). | `skills/coding-style/git-and-commits.md` |

The pull comes after the commit, not before: git refuses to merge while anything is staged, and
step 6 leaves the work staged.

`/fix-issue <issue>` runs steps 1–6 through eight subagents and stops at the same two waits; its
ship stage then runs steps 7–8 in the main session, one word at a time.

## Install on a new machine

    git clone https://github.com/mohamadsyukri/claude-style-kit.git ~/claude-style-kit
    ~/claude-style-kit/install.sh --dry-run   # shows what it would change
    ~/claude-style-kit/install.sh

Needs `git` and `python3`. The installer is safe to re-run: anything it replaces is moved to
`~/.claude/backups/style-kit-<timestamp>/` first, and anything already in place is left alone. It
keeps whatever else is in `~/.claude/CLAUDE.md` and `settings.json`.

## Update

- **Change a rule:** edit the file that owns the topic (the table in `skills/coding-style/SKILL.md`),
  commit, push.
- **Other machines:** `git -C ~/claude-style-kit pull`.
- **Where a rule goes:** `core/CLAUDE.md` only if it applies to every chat (keep it short — it costs
  context in every session); everything about code goes in the skill; anything that names one
  project's tables, scripts or branches goes in that project's `CLAUDE.md`, not here.

## New project

Copy the block in `skills/coding-style/project-claude-template.md` into the project's `CLAUDE.md`
and fill it in.

## Uninstall

Remove the `@…/core/CLAUDE.md` line from `~/.claude/CLAUDE.md`, the `attribution` key and the two
hook entries from `~/.claude/settings.json`, and the symlinks the installer listed. Backups are in
`~/.claude/backups/`.
