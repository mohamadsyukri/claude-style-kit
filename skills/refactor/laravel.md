# Refactoring in PHP / Laravel / Livewire / Blade

The traps specific to this stack. The steps are in [SKILL.md](SKILL.md).

## Where callers hide — grep these as strings, not only as symbols
| You move or rename… | Also grep |
|---|---|
| a controller method | `routes/*.php` (`[Foo::class, 'bar']`, `'Foo@bar'`), then diff `php artisan route:list --json` before and after |
| a route name | `route('…')` in PHP and Blade, `to_route`, `redirect()->route`, Ziggy `route('…')` in JS, `request()->routeIs('…')`, menu or ability rows in the database |
| a view or partial | `view('…')`, `@include`, `@extends`, `@component`, `View::make`, mailables and notifications, Livewire `render()` |
| a Blade component class | `<x-folder.name>` tags — the tag is derived from the class path |
| a Livewire component | `<livewire:folder.name>`, `@livewire('…')`, `Livewire::test(...)` — the name is derived from the class path unless registered by hand |
| a Livewire method or property | `wire:click="…"`, `wire:model="…"`, `$wire.…` in Alpine, `#[On('…')]` and `$dispatch('…')` event strings |
| a service or class | container bindings in `app/Providers/*`, `app(Foo::class)`, config arrays that list class names, `DatabaseSeeder::call([...])`, scheduled commands in the console kernel |
| a config or lang key | `config('…')`, `__('…')`, `trans('…')`, `@lang`, JS files that read config |
| a model | the relations on other models, policies (found by naming convention), observers, factories, `morphMap` |

Dynamic calls no tool sees: `$this->{$method}()`, `call_user_func`, `app($className)`, class names
built from strings or read from database rows. Grep the string parts.

## Things that break when a class moves or is renamed
- **Queued jobs, events and notifications** are stored with their full class name. Renaming or
  moving one breaks every job already in the queue and every row in `notifications.type`. Keep the
  old class as an alias or drain the queue first, and say which you chose in the plan.
- **Polymorphic columns** (`*_type`) store the full model class unless a `morphMap` is set. Moving a
  model's namespace orphans those rows — that is a data change, not a refactor.
- **Model table names** come from the class basename. Renaming a model silently changes its table
  unless `$table` is set — set it before renaming.
- **Policies** are found by naming convention: a renamed model or policy loses its authorization
  without an error. Check the registrations in `AuthServiceProvider`, or the `Gate::policy` calls.
- **PSR-4:** the file path must match the namespace. Run `composer dump-autoload` after moves, and
  `php artisan optimize:clear` if config, routes or views are cached.
- **Migrations that have already run are history.** Don't refactor them. Seeders may be tidied, but
  they must stay idempotent.

## Moves this codebase usually wants
Reach for these only when the ask names them. They follow the coding-style skill's php-laravel.md.
- Controller logic → one service method; inline validation → a Form Request.
- The same query on several screens → one service or listing class (or a model scope for a single
  condition).
- A `switch` on a category → a strategy registry keyed by code, with the category list in one enum.
- A service past ~500 lines → a sub-namespace split by concern.

## Pinning behaviour in this stack
- Characterization tests are Pest feature tests that hit the real route or call the service as its
  callers do. Assert the response data and the rendered markup, not component internals.
- For query moves, compare the before and after of `->toRawSql()` and the row counts for a few real
  inputs. For N+1 risk, compare the query count with `DB::enableQueryLog()` / `DB::getQueryLog()`.
- For route refactors, the `route:list --json` diff must show nothing but the intended change.
- Check: `php -l`, then Pint on the touched paths only (`vendor/bin/pint <paths>`), then the test
  file.
