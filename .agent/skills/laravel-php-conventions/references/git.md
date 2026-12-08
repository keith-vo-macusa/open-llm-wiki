# Agent Reporting, Commits & PRs

## Response format for agents

When delivering code:

- Show the complete file when the change is structural; show a focused diff when it is local.
- State up front what changed and, explicitly, what did **not**.
- Flag every assumption made about code you could not see.
- Do not add features, logging, comments, or "improvements" that were not asked for.
- **Always end a completed code-change turn with a ready-to-copy commit message** (Conventional Commits). Put it in a fenced code block. Do not commit unless asked.

Example closing block:

````markdown
```
feat(task): filter assignee options by type and active status

Optional type=user|group query; only active users/groups in the picker.
```
````

## Conventional Commits

Format:

```text
<type>(<scope>): <subject>

<body — why, not what. Wrap at 72 chars.>

<footer — refs, breaking changes, co-authors.>
```

- Title line: **max 72 chars**, imperative mood, lowercase after the colon, **no trailing period**.
- Body and footer are optional for trivial commits, **mandatory** for `fix`, `refactor`, `perf`, and anything with a `BREAKING CHANGE`.
- English only, even when the ticket/discussion is in Vietnamese.

### Types

| Type | Use for | Test required |
|---|---|---|
| `feat` | New user-visible behaviour: endpoint, service method, job, command | Yes |
| `fix` | Bug fix — behaviour was wrong, now is right | Yes — regression test |
| `refactor` | Restructuring with **zero** behaviour change | No new test; suite passes unchanged |
| `perf` | Faster/lighter with identical observable behaviour | Only if a guard is added |
| `test` | Adding or fixing tests only | n/a |
| `docs` | README, this file, docblocks, comments | No |
| `style` | Pint output, whitespace, import order — no logic | No |
| `chore` | Config, scripts, tooling, `.gitignore` | No |
| `build` | `composer.json`, `package.json`, lockfiles | No |
| `ci` | Pipeline files | No |
| `revert` | Reverting a previous commit; footer must name its SHA | n/a |

Rules:

- A `refactor` that changes an exception class, log string, response payload, or side-effect order is mislabelled — it is `fix` or `feat`, and needs tests.
- A `fix` contains its regression test in the same commit.
- Never mix `style` with anything else. Run Pint, commit formatting separately, then commit logic.

### Scope

Scope is the module slug that owns the change — the `Modules/<Module>` folder name, lowercased:

```text
feat(project): ...
fix(package): ...
refactor(onedrive): ...
```

- Cross-module change → the module that **owns the domain**, not the one edited most.
- Repo-wide/infrastructure changes use `deps`, `ci`, `config`, or omit the scope.
- Never invent a scope for a folder that does not exist.

### Subject and body

- Imperative: `add`, `fix`, `extract`, `scope`, `move`. Not `added`, `adds`, `adding`.
- Say the effect, not the file: `fix(project): scope info query by tenant`, not `fix(project): update ProjectInfoService.php`.
- No ticket ID in the subject — it goes in the footer.
- Body explains **why** and anything a reviewer cannot see from the diff: trigger, constraint, what was deliberately not changed, risks left alone.

### Footer

```text
Refs #482
Closes #482
Reverts 9f1c2ab
BREAKING CHANGE: ProjectInfoService::approve() now throws
ProjectInfoAlreadyApprovedException instead of returning null.
```

- `BREAKING CHANGE:` is required for any change to a public service signature, API response shape, config key, or queue payload. `!` after the scope (`feat(project)!:`) is allowed as shorthand, but the footer is still required.

### Granularity

- One logical change per commit. If the body needs "and", split the commit.
- A migration ships **with** the code that uses it, in the same commit.
- Never commit `.env`, secrets, `dd()`/`dump()` leftovers, commented-out code, or a `vendor/` diff.
- Rebase and fix your own WIP commits before opening the PR; `wip`, `fix typo`, `update` are not commit messages.
- **No Cursor/AI trailers** (`Co-authored-by: Cursor`, `Made-with: Cursor`, etc.). If a hook injects them, strip before the commit is final.

### Examples

Correct:

```text
fix(project): scope info listing by tenant

Listing endpoint returned ProjectInfo rows for every tenant because the
repository query started from ProjectInfo::query() with no project scope —
tenant A could read tenant B's submissions.

Adds the missing scope plus a regression test that fails without it.

Refs #482
```

```text
refactor(package): extract import guards into private methods

No behaviour change: same exceptions, same log context keys, same order of
side effects. Splitting ImportPackageHistoryCommand::handle() (140 lines)
into guard/parse/persist stages.

Not changed: the CSV column mapping, which is wrong for legacy rows — see
the PR description.
```

```text
feat(onedrive): queue image uploads via Microsoft Graph

Graph calls moved out of the request cycle into UploadDriveImageJob
($tries = 3, exponential backoff). Job is idempotent — it no-ops when the
target item already exists.

Closes #517
```

Incorrect:

```text
update ProjectInfoService.php               // no type, no scope, says nothing
fix: fixed bug                              // which bug? no body, no test
feat(project): add approve endpoint and run pint and fix N+1   // three commits
refactor(project): clean up + fix null check                   // behaviour change in a refactor
Fix(Project): Approves the project info.    // wrong case, wrong mood, trailing period
```

## Pull requests

### Title

The PR title **is** a Conventional Commit title — the repo squash-merges, so the title becomes the commit on `main`. Same rules:

```text
feat(project): approve project info and sync location
fix(package): stop double-charging on renewal retry
refactor(onedrive): split OneDriveUploadService into client + uploader
```

- No `[WIP]`, no ticket prefix, no Vietnamese, no emoji.
- Work in progress uses GitHub **Draft** status, not the title.

### Description skeleton

```markdown
## Summary
One paragraph: what problem this solves and for whom. Link the ticket.

## What changed
- Bullet per meaningful change, grouped by layer (Controller / Service /
  Repository / Job / Migration).
- Name new public methods, endpoints, config keys and env vars.

## What did NOT change
- Public signatures kept stable, behaviour preserved, deliberately untouched
  code. Required for every `refactor` PR.

## Assumptions & risks
- Assumptions made about code you could not read or verify.
- Bugs or smells noticed and deliberately not fixed, with a reason.
- Data-loss, tenancy or migration risk, and the rollback plan.

## How to test
1. Exact steps or commands a reviewer runs.
2. Seed/factory state needed.
3. `php artisan test --filter=ProjectInfoServiceTest`

## Screenshots / payloads
Request + response JSON for API changes, before/after for UI.
```

### Checklist

```markdown
- [ ] `./vendor/bin/pint` run, formatting committed separately
- [ ] Full suite green locally
- [ ] Tests added per test rules (feature test for service/endpoint/job; regression test for a fix)
- [ ] Multi-tenant queries scoped, tenancy test added where relevant
- [ ] No behaviour change in commits typed `refactor`
- [ ] Validation in a FormRequest, authorization in a Policy
- [ ] Side effects outside the transaction; jobs dispatched `afterCommit`
- [ ] No `dd()` / `dump()` / commented-out code / secrets / PII in logs
- [ ] No new dependency unless requested
- [ ] Migrations reversible; no edits to migrations already run in production
- [ ] Breaking changes documented in the description and in a commit footer
- [ ] V2 folder tree mirrored across Controller/Request/Service/Exception/Resource
- [ ] Policy + field permissions wired; nested keys reuse V1 seeder keys
- [ ] No redundant parent ids on flat mutate routes; `Response::HTTP_*` used
- [ ] No Cursor/AI commit trailers
```

### Size and scope

- Target **under ~400 changed lines** excluding lockfiles, fixtures, and generated code. Bigger than that, split: refactor PR first, then the feature.
- One PR = one type. Do not smuggle a refactor into a feature PR.
- A PR touching more than two modules needs a paragraph explaining why it cannot be split.

### For AI agents

The "What did NOT change" and "Assumptions & risks" sections are not optional filler — they are the reporting contract in PR form. An agent-authored PR that omits them is incomplete, even if the code is correct.
