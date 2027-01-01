# Project layer template

Copy the block below into a new project's `CLAUDE.md` and fill it in. Keep it to what only this
project knows — personal style already comes from `~/claude-style-kit`.

```markdown
# <Project name>

## Stack
- Laravel <version>, PHP <version>, <Pest | PHPUnit>, <Livewire | plain Blade>, <MySQL | MariaDB>

## Running things
- PHP container: `docker exec -e XDEBUG_MODE=off -w /var/www/projects/<path> <php-container> php artisan …`
- Local URL: http://<name>.test — test login: <persona>
- Test DB: <sqlite :memory: | db name> — the test commands are in Pipeline

## Pipeline
Read by the ship stage of `/fix-issue` and by the commit/push routine in git-and-commits.md.
- Work branch: <my personal branch>
- Base branch: <dev | main> — the branch the work branch merges into
- Tests: `<command that runs one test file>` — re-run after a pull brings in commits
- E2E: `<command that runs one spec>` | none
- Push: `git push origin <work branch>` | `<push script>`
- PR: gh (`gh pr create --base <base> --head <work branch> --title … --body-file …`) | the push
  script opens it | none — say a PR is needed
- Merge: not allowed | allowed on my word: `gh pr merge <n> --merge` | the push script merges it
- Scope: never touch <modules owned by others, generated files, vendored code>
- Commit Area names: <the module names to use in commit subjects>
```

A push script that merges (MyProjek's `scripts/push-dev.sh`) makes "push" a merge as well: say
so in the Merge line, so the ship stage warns before running it.
