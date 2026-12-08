# Style, Naming & Comments

## Formatting

- PSR-12 + Laravel Pint. **4 spaces**, no tabs. Soft line limit **120**.
- Prefer **single quotes** unless interpolation or embedded quotes are needed: `'Hello'`, `"Hello {$name}"`.
- Prefer short array syntax: `[1, 2]`, never `array(1, 2)`.
- One statement per line — never `foo(); bar();`.
- Always use curly braces for `if` / `else` / `for` / `while` / `foreach`, even for a single line.
- Strict comparisons: `===` / `!==`, never `==` / `!=`.
- Negation spacing follows Pint: `if (! $user)`, not `if (!$user)`.
- Do **not** add `declare(strict_types=1);` to existing files.
- Wrap lines **after commas** and **before operators** (`&&`, `||`, `.`).
- Prefer named arguments when skipping defaults.
- Prefer `$x[] = $y` over `array_push($x, $y)` for a single append.
- Prefer `"Hello {$name}"` over ambiguous `"$name"`; use braces for interpolation.
- Prefer `$user?->profile?->city` and `$bar ?? 'default'` over nested null checks / `isset` ternaries.
- Use `data_get($target, 'path.to.key', $default)` for deep lookups, JSON attributes (`extra_data`, `settings`), mixed object/array structures, or when multiple checks and a default are needed.
- Blank line after a closed `if` / loop block when another statement follows; blank line before a non-early `return` when it improves scanability.
- One blank line between methods; no blank line right after `{` or before `}`.

## Multi-line lists and trailing commas

Whenever an array, `match`, method signature, or function call spans multiple lines with one item per line, **always add a trailing comma** after the last element. Never collapse a multi-line list into one line unless asked.

```php
$config = [
    'driver' => 'mysql',
    'host' => '127.0.0.1',
    'database' => 'app_db',
];

$order = $orderService->create(
    customer: $customer,
    total: $total,
    sendReceipt: true,
);

$label = match ($food) {
    'apple' => 'This food is an apple',
    'cake' => 'This food is a cake',
};
```

## Imports

- **One import per statement.** Never `use App\Models\{A, B};` — Pint expands it and pollutes the diff.
- Alphabetical order; let Pint sort.
- Remove unused imports in every change.
- Never use fully-qualified class names inline; import instead.
- A long import list is a smell of a class doing too much. Split the class.

```php
use App\Models\Project;
use App\Models\ProjectInfo;
use Illuminate\Support\Facades\DB;
```

## Class layout

1. Traits (`use`)
2. Constants — `public` → `protected` → `private`
3. Properties — `public` → `protected` → `private`
4. `__construct` / `__destruct` / other magic methods
5. Methods — `public` → `protected` → `private` (instance then static within visibility if already the local convention)

One blank line between these groups; one blank line between methods.

## Control flow

- Early return over nested `if`. Max one level of nesting where avoidable.
- Prefer built-ins (`in_array`, `collect`, ...) over deep condition trees.

```php
if (! $isAllowed) {
    return;
}

// continue happy path
```

## Presence checks

| Check | True when |
|---|---|
| `isset($x)` | Variable exists and is not `null` (`''`, `0`, `false` still count as set) |
| `empty($x)` / `blank($x)` | `null`, `''`, `0`, `'0'`, `false`, `[]`, unset |
| `filled($x)` | Opposite of `blank()` |

Rules:

- For "present" values (optional query, filter string, null or empty array), use `empty()` / `! empty()` / `filled()` — not `$x === null || $x === []` or `$x !== null && $x !== ''`.
- For **null only**, use `is_null($x)` / `! is_null($x)`, not `=== null` / `!== null`.
- Do not use `empty()` when `0`, `'0'`, or `false` is a real value (counts, ids, flags).
- If a cast, parameter type, or schema already fixes the type, cast once and then check emptiness. Do not `is_string` / `is_array` again.
- Compare enum cases with `Enum::CASE->value`, not `tryFrom()`.
- Do not add a guard, second shape, or alternate format unless the write path or stored data produces it. Read the code that saves the value first.
- A model cast (`array`, enum, date) already fixes the type. Do not `is_array` it again; do not `?? []` a value you will reject when empty.
- One stored format. Normalize input once (e.g. `MM/YYYY` → `YYYY-MM`) and query that value. Do not `whereIn` a list of guessed formats.
- Do not branch for both a raw id and `{id}` unless both are written. A test fixture that invents the second shape is not evidence; fix the fixture.
- **No unrequested fallbacks.** Never chain fallback columns/properties (`$task->completed_at ?? $task->deadline`, `?? $task->start_date`). If a value is null or empty, respect it and let core logic handle or skip it.
- Use `data_get()` for complex access, nested checks, or defaults instead of fragile multi-level `??` chains.

```php
if (! empty($type) && $type !== TaskTypeDefaultAssigneeTokens::TYPE_USER) {
    continue;
}

if (is_null($taskTypeId)) {
    return;
}

$status = data_get($extraData, 'approval.status', 'pending');
$reason = data_get($parentExtra, WebTeamActionDesign::EXTRA_REASON_CHANGE, 'No data available');
```

Use the long / `isset` form only when `0` / `'0'` / `false` must count as present while `null` is different.

## Magic strings → constants

Domain tokens (stream keys, package groups, assignee types, group names used in queries) belong on a `Constants/` class or dedicated token class — never inline in `match` or arrays scattered across services.

- Correct: `WebTeamActionDesign::PACKAGE_GROUP_F`, `TaskTypeDefaultAssigneeTokens::TYPE_USER`
- Incorrect: `'F'`, `'CUSTOM'`, `'user'` duplicated in match arms and `GROUPS` lists.
- Prefer a typed list constant (e.g. `PACKAGE_GROUPS`) for fixed order used by charts/allocation APIs.
- Constant names: `UPPER_SNAKE_CASE`.

## Naming

| Thing | Convention | Example |
|---|---|---|
| File / class / interface / trait | StudlyCase (noun) | `ProjectInfoService.php` |
| Method | camelCase, verb-first | `syncToProjectMainLocation()` |
| Variable / property | camelCase, descriptive | `$approvedProjectInfo` |
| Boolean | `is` / `has` / `can` / `should` prefix | `$isApproved`, `$hasTelegramGroup` |
| Constant | `UPPER_SNAKE_CASE` | `PACKAGE_GROUP_F` |
| DB table | snake_case plural | `project_locations` |
| DB column | snake_case | `approved_at` |
| Config key | snake_case | `app.mail_customer_info` |
| Route name | dot.notation | `projects.infos.approve` |
| Enum | StudlyCase singular, cases `UPPER` | `ProjectInfoStatus::APPROVED` |

- No abbreviations: `$projectInfo`, not `$pi` or `$info`.
- No `$data`, `$result`, `$temp` as final variable names in non-trivial scope.
- No Hungarian type prefixes (`$strName`, `$arrAnimals`, `$intCount`).
- Private helper methods say what they do, not how: `guardApprovable()`, not `checkStatusAndTelegram()`.

## Type hints and docblocks

- Type-hint every parameter and return type. Use `void`, `?Model`, union types where accurate.
- Docblocks only when they add information the signature cannot express: array shapes, `@throws`, generics.

```php
/**
 * @param  array<string, mixed>  $attributes
 *
 * @throws ProjectInfoAlreadyApprovedException
 */
public function approve(int $projectInfoId, array $attributes): ProjectInfo
```

- Do not write a docblock that repeats the signature.

## Comments

- Comments and PHPDoc: **English only**.
- Comment **why**, never **what**.
- Single-line: `// Capitalize like a sentence` (space after `//`).
- Multi-line block comments: align `*`.
- PHPDoc: blank line between description and `@` tags; only when useful.
- No commented-out code — git remembers.
- No changelog comments (`// updated by X on 2026-01-01`).
- Non-obvious business rules, workarounds, and known quirks **must** be commented, with a ticket reference where one exists.
