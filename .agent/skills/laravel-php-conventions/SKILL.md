---
name: laravel-php-conventions
description: Use this skill when writing, refactoring, reviewing, or committing PHP/Laravel code in a modular Laravel project — controllers, services, repositories, Eloquent queries, FormRequests, API Resources, jobs, events, tests, and Conventional Commits.
---

# Laravel PHP Conventions

Operating rules for AI agents and contributors writing PHP/Laravel code. Distilled from a production modular Laravel codebase; portable to projects with the same layering.

## Precedence

1. Explicit host-project instructions (`AGENTS.md`, ticket, existing conventions) win.
2. When this skill conflicts with a generic best practice, **this skill wins**.
3. If the host project lacks `Modules/`, `ApiUtil`, Pint, or Scramble, map each rule to the project's equivalent and state the mapping. Do not silently drop the intent.

## Non-negotiables

1. **Refactors never change behaviour.** Observable output, exception types, log messages, event order, and side effects stay identical. Report bugs you find; do not fix them silently in the same change.
2. **Never invent APIs.** If unsure whether a model, column, relation, config key, or service method exists, read the file first. Do not guess.
3. **Run `./vendor/bin/pint` before finishing.** Formatting is enforced by Pint, not opinion.
4. **Do not add dependencies** (`composer require`, `npm install`) unless asked.
5. **Never touch `.env`, secrets, or migrations already run in production.**
6. **End every completed code change with a Conventional Commit message** in a fenced block. Do not run `git commit` unless explicitly asked.
7. **Never invent fallbacks.** Use the exact field requested; no `?? $otherColumn`, `COALESCE(...)`, or guessed defaults unless the user explicitly asks.

## Workflow

1. **Read before writing.** Open the route, controller, FormRequest, service, repository, model, migration, and tests involved. Grep for existing helpers before creating new ones.
2. **State assumptions** about code you could not read.
3. **Implement in the correct layer.** Do not move logic across layers without a reason.
4. **Test** per `references/testing.md`.
5. **Run** the focused test, then the full suite.
6. **Run Pint.**
7. **Report**: what changed, what did not change, and risks noticed but deliberately not fixed.
8. **Propose** a commit message.

## Architecture in one line

`Route → Controller → FormRequest → Service (transaction) → Repository → Resource`

- Controllers are thin: no business logic, no `DB::`, no inline validation.
- Services own business logic and transactions.
- Repositories own query building and persistence.
- Models hold casts, relations, scopes, accessors only.
- Side effects (mail, events, queue, filesystem) go outside the transaction.

Details: `references/architecture.md`.

## Hard rules by area

| Area | Must |
|---|---|
| Style | 120-column soft limit, 4 spaces, single quotes, short arrays, trailing commas in multi-line lists, one import per statement |
| Naming | camelCase verb-first methods, StudlyCase classes, UPPER enum cases, snake_case DB, dot.notation routes |
| Presence | `empty()` / `filled()` for presence, `is_null()` for null-only, `data_get()` for nested paths and defaults |
| Database | `Model::query()`, eager load relations, `DB::transaction()`, no external API inside a transaction |
| Errors | Domain exceptions, never wrap-to-rethrow, scalar log context, no `dd()` / `dump()` |
| Security | FormRequest validation, Policy authorization, `validated()` only, tenant scoping, no secrets |
| API | `{success, message, data}` envelope, Resources passed directly, no `data.data`, `Response::HTTP_*` |
| Tests | Feature test for service/endpoint/job, regression test for fix, factories only, fake external boundaries |
| Git | Conventional Commits, one logical change per commit, no AI trailers, PR title = commit title |

## Before you finish

- [ ] Behaviour preserved for `refactor`; regression test fails before a `fix`.
- [ ] Validation in a FormRequest; authorization in a Policy.
- [ ] Multi-tenant queries scoped by tenant/project.
- [ ] Side effects outside transactions; jobs dispatched `afterCommit`.
- [ ] No N+1; relations eager loaded where looped or returned in Resources.
- [ ] No `dd()` / `dump()` / `ray()` / commented-out code / secrets / PII in logs.
- [ ] Pint run; focused tests and full suite green.
- [ ] Commit message prepared, not committed.

## Reference map

Load only what the task needs:

| File | Contents |
|---|---|
| `references/style.md` | Formatting, imports, class layout, control flow, presence checks, naming, constants, comments, type hints |
| `references/architecture.md` | Controllers, services, repositories, modules, API envelope, refactoring rules |
| `references/database.md` | Transactions, queries, Eloquent models |
| `references/errors-jobs.md` | Domain exceptions, logging, jobs, events, mail |
| `references/testing.md` | When tests are required, structure, data, fakes, assertions, coverage |
| `references/security-api.md` | Security, V2 REST shape, status codes, Scramble docs, compatibility |
| `references/git.md` | Agent reporting contract, Conventional Commits, PR rules |

## Output contract

When delivering code:

- Show the complete file for structural changes; a focused diff for local changes.
- State up front what changed and, explicitly, what did **not**.
- Flag every assumption about code you could not see.
- Do not add features, logging, comments, or "improvements" that were not asked for.
- List bugs or risks you noticed but deliberately did not fix.
- End with a copy-paste Conventional Commit message in a fenced block.
