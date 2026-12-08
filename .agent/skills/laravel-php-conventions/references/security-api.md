# Security & HTTP API Conventions

## Security

- Never trust request input: validate in a `FormRequest`, authorize in a `Policy`.
- Never pass `$request->all()` into `create()` / `update()`; pass `$request->validated()`.
- **Do not re-trim request values.** The app already runs Laravel's `TrimStrings` (and `ConvertEmptyStringsToNull`) globally in `bootstrap/app.php`. Controllers, FormRequests, and services consuming validated input must not wrap fields in `trim()` again. Keep `trim()` only for non-request strings (config, DB columns, engine payloads, concatenated labels).
- Authorization is explicit — every mutating endpoint has a policy check.
- **Field permissions are part of authorization** for form/API screens that use them (`HasFieldPermissions` / nested location maps). New mutating endpoints must apply the same screen keys and field keys as V1 (e.g. `projects.info.edit`, `locations.*.business_name`). Do not invent parallel seeder keys that drift from the UI.
- Prefer silent stripping of non-editable fields (parity with V1 merge) unless the product owner asks for 403/422.
- Multi-tenant queries **must** be scoped by tenant/project. A missing scope is a data-leak bug, not a style issue.
- No secrets in code, tests, fixtures, logs, or comments. Use `config()`, never `env()` outside config files.

## REST shape (V2+)

- **Nested create, flat mutate.** Create a child under the parent (`POST /projects/{projectId}/locations`). Update/delete by the child's own id (`PATCH|DELETE /locations/{location}`) — do not require a redundant parent id in the path or body.
- Prefer many small resource endpoints over one "save whole screen" mega-payload when UI domains mutate independently.
- Attach/detach link tables (e.g. location↔social) must not delete the linked entity unless the product explicitly says so. Idempotent re-attach → **200**; first attach → **201**.

## Status codes and Scramble docs

- Use `Symfony\Component\HttpFoundation\Response::HTTP_*` (or framework equivalents) — **no magic status integers**.
- Short PHPDoc summary on public actions (what it does + important query notes). `@param` / `@return` only when they add information.
- **Document response shapes with Scramble attributes**, not Scribe-style multiline `@response array{...}` PHPDoc blocks — those break Scramble's parser (`unexpected '*'` from docblock stars).

Correct:

```php
#[ScrambleResponse(Response::HTTP_OK, type: 'array{success: bool, message: string, data: array{total: array{m_value: int, s_value: int, delta: int}}}')]
public function overviewKpi(OverviewKpiRequest $request): JsonResponse
```

- Do not introduce a nowdoc/class-constant wrapper for Scramble shapes. Keep the attribute on one line (or wrap only if unreadable).
- When asked for samples, provide request + response JSON per endpoint (and a `docs/*.md` summary if requested). Keep samples aligned with Resources/service shapes — do not invent fields.

Incorrect:

```php
/**
 * @response array{
 *   success: bool,
 *   data: array{...}
 * }
 * @authenticated
 */

private const RESPONSE_MATRIX = <<<'PHP'
array{ success: bool, ... }
PHP;

#[ScrambleResponse(Response::HTTP_OK, type: self::RESPONSE_MATRIX)]
```

## Compatibility

- **Do not touch unrelated core paths** when adding V2 endpoints. Extend the module; leave V1 controllers/services unchanged unless the ticket is a deliberate migration.
- Field-permission and policy wiring for V2 must stay compatible with existing screens/seeders. Conflict with old code is a defect, not an acceptable shortcut.
