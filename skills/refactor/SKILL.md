---
name: refactor
description: Syukri's refactoring routine — pin today's behaviour with a test, map every caller, move code in small behaviour-preserving steps, verify nothing changed, and commit the refactor apart from any fix. Use when asked to refactor, restructure, move, extract, rename, split or merge code, or to delete dead code, in any project. Not for bug fixes or features — those follow the coding-style routine, and a refactor they seem to need goes in "also noticed".
---

# Refactor

A refactor changes how the code is built, never what it does. If a user, a test or a query could
see a difference, it is not a refactor — it is a change, and it follows the normal issue routine.

The always-on rules (plan first, no auto-commit, scope to the ask) are in `~/.claude/CLAUDE.md`. The
verification ladder is in the coding-style skill's build-and-verify.md and the commit format in its
git-and-commits.md. This skill adds only what is different about a refactor.

Stack traps — callers hidden in strings, things that break when a class moves:

| Stack | Read |
|---|---|
| PHP / Laravel / Livewire / Blade | [laravel.md](laravel.md) |

A stack with no file here: use the same steps with that stack's formatter and test runner, and add a
file the first time a trap bites.

## Rules
1. **Behaviour stays the same.** Same output, same queries' results, same routes, same messages,
   same permissions. A test you had to change to make it pass means behaviour changed — stop.
2. **Only the named target.** Refactor what was asked, nothing beside it. No design patterns, layers,
   renames or "while I'm here" cleanups nobody asked for; list them under "also noticed".
3. **Match the repo, not a textbook.** Move code toward the shapes the repo already uses (its
   services, its registries, its folder layout). Don't add a layer the repo doesn't have.
4. **Never mix a refactor with a fix or a feature.** Not in one step, not in one commit. A bug found
   mid-refactor is noted and left as it is — the refactor preserves it, faithfully.
5. **Move first, change second.** A mechanical move (cut, paste, fix the imports) is one step; any
   change to the logic that moved is a separate step with its own test run.
6. **An empty caller list means "unknown", not "unused".** Dynamic calls hide from every tool.

## Steps

### 1. Say why, in one line
Name the target and what is hard about it today ("`FooController::store` is 240 lines and three
screens copy its query"). No concrete pain → don't refactor; say so.

### 2. Map the callers
- Use the repo's code-graph tool if it has one (GitNexus `impact` upstream, `graphify query`), then
  grep anyway — graphs miss string references.
- Grep the **name as a string**, not only as a symbol: route names, view names, config arrays,
  container bindings, JS `fetch` URLs, event names, serialized class names. The stack file lists
  where to look.
- Record the list with file:line. Any caller in a module outside the project's scope is reported,
  not edited — if the refactor can't keep that caller working untouched, stop and ask.

### 3. Pin the current behaviour — before touching anything
- Find the test that covers the target. If none, write a **characterization test**: call the code
  as its callers do and assert what it returns today, odd values included. Run it green on the
  *unchanged* code and quote the output.
- For query code, also record row counts (or the result set) for a few real inputs.
- For screens, do the browser "before" run and note the values shown.
- Can't pin it at all → say so in the plan; the user decides whether to go on without a net.

### 4. Plan, then wait for go
Give: the one-line reason, the footprint (files; symbols moved, renamed or deleted; callers that
change), the step order, what stays untouched, and the pinning test. Then stop. Go covers exactly
that footprint.

### 5. Refactor in small steps
- One step = one move, rename or extract. After each: lint, run the pinning test. Red → undo that
  step, don't patch forward.
- Renames: use the code-graph tool's rename if it has one, never a blind find-and-replace.
- Many callers, or callers out of scope: **expand, then contract** — add the new home, leave the old
  method as a one-line delegate, move callers over, and delete the delegate only when none remain
  (often in a later commit).
- Keep names, signatures and return shapes unless changing them was the point.

### 6. Verify nothing changed
- The coding-style ladder, in order — lint and format the touched files only → the pinning test,
  unchanged → the covering test file → the e2e spec → the same queries and browser run as step 3,
  with the same results.
- Read the whole diff once more for slipped-in behaviour: a changed default, a dropped `where`, a
  reordered condition, a swallowed exception, a new eager load.
- Check the blast radius: the code-graph tool's change detection (GitNexus `detect_changes`) or
  `git diff --stat` — nothing outside the footprint, no reformatting of lines you didn't move.
- After code changes, refresh the code graph if the repo keeps one (`graphify update .`).

### 7. Stage and hand over
- One refactor per commit, with its pinning test. Deleting dead code is its own commit.
- Subject says what moved, in the repo's prefix style:
  `Orders (Checkout): move the delivery-fee rules into DeliveryFeeService`.
- Body: why (step 1) → what moved where → "No behaviour change." → how that was verified (the
  pinning test, the counts, the browser run) → what was left for later.
- Stage explicit paths, show the diff summary and the message, stop — as in git-and-commits.md.

## Stop and report when
- The pinning test needs an edit to pass.
- The diff grows past the approved footprint.
- A caller turns up that can't be updated inside scope.
- The same step fails twice.
