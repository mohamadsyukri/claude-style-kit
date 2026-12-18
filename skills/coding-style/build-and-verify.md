# Build & verify

## Order of work
My routine for every issue. Step 4 ends in a wait for go; step 9 happens only on my word.
1. Check memory and notes for the module, files or issue.
2. **Find the problem:** investigate read-only and reproduce it — in the browser when it shows on a
   screen (see "Browser before and after").
3. **Find the cause:** prove it — file:line, command output, the query that shows it.
4. **Find the solution:** plan the issue / cause / fix (+ alternatives) / how it will be checked,
   plus the footprint. Wait for go.
5. Before changing a symbol, find all its callers (the repo's code-graph tool if it has one, else
   grep). Treat an empty caller list as "unknown", not "unused".
6. **Fix:** read the file first; edit rather than rewrite; match the file's existing style.
7. **Check** with the ladder below, in its order, and quote the output.
8. Stage explicit paths, show the diff summary and the proposed commit message, then stop.
9. **On my word:** commit → pull `origin <base>` → push → merge if the repo's flow does it
   (git-and-commits.md, "Sync before commit and push").

## Verification ladder — in this order; skip only steps that don't apply; quote the output
1. **Lint and format** the files you touched: `php -l` on every PHP file, then Pint (or the repo's
   formatter) on those paths only. Formatting is hygiene, not proof.
2. **The covering test file** — write or extend one, and run just that file or filter.
3. **The e2e spec** for the screen (Playwright or the repo's runner), when the change is UI-facing
   and the repo has e2e tests — that spec only, not the whole suite.
4. **A query** for data-shaped changes (counts before and after).
5. **Drive the browser last**, for controller, route, view or JS changes: repeat the "before" run
   below, then log in as a non-admin persona, navigate, submit, reload, read the values back;
   screenshot visual changes. Rendering catches missing lang keys and deleted route names that unit
   tests miss.

Then add a regression test for whatever the browser found, asserting the rendered markup rather than
component state. Ask before running the full suite.

Green isn't proof: check skip and assertion counts (zero-assertion passes and live-data skips both
look green). Compare failures with a baseline by error signature, not by totals. Re-run any suite
that ran across an infrastructure outage. Verify a deploy separately from verifying behaviour.

## Browser before and after
Any issue that shows on a screen gets two browser runs. The first proves the bug is the reported one;
the second proves it is gone.
- **Before the fix:** on local, follow the reporter's steps and record the URL, the account, the data
  used and the exact wrong result (message, value or screenshot). Put it in the plan.
- **After the fix:** the same steps, account and data, then the non-admin run from the ladder. Report
  the two results side by side.
- If showing the bug means saving or uploading something, wait for go, then do the "before" run on
  local just before the first edit. Note the highest ids first and delete only the rows it made.
- If the browser doesn't show the bug, say so and stop: it may be prod data, a role or a stale deploy.
- Nothing on a screen (a command, a job, a migration): say the runs don't apply and show the same
  command's output before and after instead.

## End every browser run: close it, never loop
- **Close it when the run finishes**, pass or fail, without asking: the page and browser, the live
  view tab, and any viewer, server, proxy or tunnel started for it. Close in a `finally`, then check
  that no process or port is left. Stop only what this session started, by process id; report
  another session's leftovers instead of killing them.
- **One script per run.** Put all the steps in one script with a timeout on each step and on the
  whole run, and print a short pass/fail line per step. No page dumps or full logs in the output;
  screenshot only a failure or the final visual result.
- **Never loop.** No open-ended retries or repeated polling. If the same step fails twice, close the
  browser, stop and report what was seen. Run again only after something changed (a fix, the data or
  the script), and don't repeat a run that already passed.

## Tests
- Pest or PHPUnit — whatever the repo uses. New projects: Pest, feature tests first.
- Name tests as behaviour in domain words: `it('moves the application from Draf to Lulus')`.
- Per-screen coverage order: access gate → cross-tenant 404 → happy save → each validation rejection
  → each state transition → child-record sync → delete rules → link rendering.
- A test creates its own preconditions — never asks live data for them — and pins a named fixture,
  never `Model::first()`. Tests that create data clean up after themselves (above a `MAX(id)`
  high-water mark, never by name).
- Test DB: new projects get a dedicated one (sqlite `:memory:` + `RefreshDatabase`). On a repo whose
  tests hit a real or shared DB, never `RefreshDatabase`: use `DatabaseTransactions` (listing every
  connection in `$connectionsToTransact`) or a throwaway sqlite schema per test, and say which in the
  test's docblock.
- A browser regression spec has a docblock naming the bug in the reporter's words, and a fixture
  that never changes data (make the save fail on purpose).
- Never delete tests without approval. Use factories and their states; cover happy, failure and odd
  paths.
- HTTP fakes: `Http::fakeSequence()` (a second `Http::fake()` merges and never matches);
  `Http::assertNothingSent()` on dry-run paths. Never name a test helper `run()` or `seed()`.
- Check access as a non-privileged account — admin bypasses hide missing grants.

## Formatting
- Run Pint (or the repo's formatter) only on files you created or changed, by explicit path on a
  legacy tree — never a bare run or `--dirty` there. Formatting is never verification.
- Match the style already in the file you edit, even where it disagrees with the formatter config.
- New projects get an `.editorconfig`: UTF-8, LF, 4 spaces (2 for YAML), final newline, trim
  trailing whitespace except in `.md`.

## Before saying "done"
- Put the evidence in the message: commands run, counts, pages driven — and what you did NOT verify.
- Report in the 5-part format; for reviews, "must change" vs "verified clean".
