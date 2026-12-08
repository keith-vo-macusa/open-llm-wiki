# Architecture & Layering

> Paths like `Modules/<Module>` are examples from the source codebase. In another project, substitute its equivalent structure and keep the same layering intent.

Request flow — do not skip or invert layers:

```text
Route → Controller → FormRequest (validation)
      → Service (business logic, transaction)
      → Repository (persistence)
      → Resource (response shaping)
```

## Controllers

- **Thin.** No business logic, no `DB::` calls, no Eloquent queries beyond route-model binding.
- Never validate inline — use a dedicated `FormRequest` under `Modules/<Module>/Http/Requests/<Domain>/` (V2 under `.../Requests/V2/...`).
- Request strings are already trimmed by global middleware. Do **not** `trim()` validated request fields again (see `security-api.md`).
- Return an API `Resource` (or collection) for models / option lists. Aggregate dashboard DTOs may return the service array directly when the service is already the response contract.
- One public method = one route action.
- **Reuse existing services.** Do not re-implement lookups, ownership checks, or attach/detach logic in the controller.
- **No sibling controllers** for the same resource family (e.g. `*UpdateApiController` when `*ApiController` already owns the resource). Prefer one controller per resource (or clear domain folder) with standard REST actions.

```php
public function approve(ApproveProjectInfoRequest $request, int $id): ProjectInfoResource
{
    $projectInfo = $this->projectInfoService->approve($id, $request->user()->id);

    return new ProjectInfoResource($projectInfo);
}
```

## Services

- All business logic lives here. Constructor-injected, never resolved with `app()` or `resolve()` inside a method.
- A public method should read as a short story: guard → mutate → side effects. Extract private methods once the body passes ~30 lines.
- Services may call other services, but **never** a Controller, Request, or Resource.

## Repositories

- Own query building and persistence for one model.
- No business rules — no status transitions, no event dispatch, no mail.

## Modules

- Code belongs to the module that owns the domain (`Modules/Project/...`, `Modules/Package/...`).
- Cross-module access goes through the other module's **Service**, never its Repository or Model internals.
- Truly shared code (base classes, global enums, shared models) lives in `App\`.
- **Versioned API code** lives under `.../V2/` (Controllers, Requests, Resources as applicable). Do not leave V2 FormRequests in an unversioned sibling folder.
- **Mirror domain folders** across layers. If Controllers use `Location/Phone/` and `Location/SocialLink/`, then Requests, Services, Exceptions, Resources, and Support helpers for that domain use the same folder tree.
- Prefer a small shared helper under `Support/<Domain>/` over scattering magic strings (screen keys, nested field-permission keys) across Requests and Controllers.

## Response envelope

The envelope is always `{ success, message, data }` via `ApiUtil::success(...)`.

- Do **not** nest another `data` key inside `data`. Rename the inner list to a domain word (`groups`, `members`, `items`, ...).
- Eloquent models, picker options, and lists of entities → API `Resource` / `Resource::collection`.
- Pure aggregate already shaped by a Dashboard/Service DTO (KPI, chart series) → plain array from the service is acceptable; document the shape for Scramble.
- Pass the Resource/collection **directly** to `ApiUtil::success`; do **not** call `->resolve()` in the controller.
- Do **not** set `public static $wrap = null` on Resources for this purpose. Avoid `data.data` by naming the payload, not by double-wrapping.

```php
return ApiUtil::success(
    trans('Data has been received successfully.'),
    AssigneeOptionResource::collectionFromMap($map, $type),
    Response::HTTP_OK,
);
```

Incorrect:

```php
$options = AssigneeOptionResource::collection($items)->resolve();

return ApiUtil::success(..., $options); // risk of data.data

public static $wrap = null; // do not add for the ApiUtil envelope
```

Validation stays in a `FormRequest` — never `$request->validate([...])` inline in V2 controllers.

## Refactoring rules

When asked to refactor:

1. Preserve behaviour exactly — same return values, exception classes and messages, log strings and context keys, order of side effects.
2. Prefer extracting private methods over rewriting logic.
3. Keep public method signatures stable. Do not delete public methods (including backward-compatible aliases) without grepping the whole repo and reporting call sites.
4. Do not reformat lines you did not change; keep the diff reviewable.
5. List separately, in the response, any bug or risk you noticed but deliberately did **not** fix.
