# Database & Eloquent

## Transactions

- Wrap multi-write operations in `DB::transaction(fn () => ...)`. Prefer it over manual `beginTransaction` / `commit` / `rollBack`.
- **Side effects belong outside the transaction**: mail, events that trigger external HTTP calls, queue dispatch, filesystem writes. A rolled-back transaction must not leave sent emails behind.
- Never call an external API inside a transaction.

```php
$projectInfo = DB::transaction(function () use ($id, $userId) {
    $projectInfo = $this->markAsApproved($id, $userId);
    $this->syncToProjectMainLocation($projectInfo);

    return $projectInfo;
});

$this->dispatchPostApprovalHooks($projectInfo);
```

## Queries

- Always start from `Model::query()` for readability and IDE support.
- **Eager load relations** used in loops or Resources — no N+1. If a `foreach` touches `$item->relation`, add `->with()`.
- Bulk operations use `insert()` / `upsert()` / chunked updates, not a `foreach` of `create()` — unless model events are required (say so in a comment).
- No raw SQL unless there is no Builder equivalent; if raw, always use bindings.
- Concurrency-sensitive reads (status transitions, counters, balances) use `lockForUpdate()` inside a transaction.

## Models

- Models hold: casts, relations, scopes, accessors. Nothing else.
- No business logic, HTTP, or mail in a model or its observers.
- Prefer enum casts over string constants for status columns.
