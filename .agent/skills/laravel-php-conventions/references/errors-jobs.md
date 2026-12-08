# Errors, Logging, Jobs & Mail

## Exceptions

- **Throw domain exceptions**, not generic `Exception`; let the exception handler map them to HTTP status codes.
- Domain exceptions live in `Modules/<Module>/Exceptions/`.
- Prefer **one exception class per domain** (`LocationException`, `PhoneException`, `SocialLinkException`) that accepts a message, over one-off classes per message string. Mirror domain folders under `Exceptions/`.
- **Never wrap an exception in a broader one just to rethrow** — it destroys the original type and turns a 400 into a 500.

Incorrect:

```php
} catch (Throwable $e) {
    throw new Exception('Failed to update record: '.$e->getMessage());
}
```

Correct:

```php
} catch (QueryException $e) {
    throw new ProjectInfoUpdateFailedException(previous: $e);
}
```

## Logging

- Catch `Throwable` **only** for optional side effects that must not fail the main operation — and always log with structured context.

```php
try {
    event(new ProjectInformationApproved($projectInfo));
} catch (Throwable $e) {
    Log::warning('ProjectInformationApproved dispatch failed.', [
        'project_info_id' => $projectInfo->id,
        'error' => $e->getMessage(),
    ]);
}
```

- Repeated try/catch/log blocks → extract one private helper (`dispatchQuietly()`), do not copy-paste.
- Log context is an **array of scalars**: ids, codes, messages. Never log a whole model, request payload, token, password, or customer PII.
- No `dd()`, `dump()`, `var_dump()`, `ray()`, or `error_log()` in committed code.

## Jobs, events, mail

- Anything slow or network-bound (mail, Telegram, Google Sheets, Microsoft Graph, image processing) goes to a **queued job**, not the request cycle.
- `Mail::queue()` over `Mail::send()` unless the caller genuinely needs synchronous sending.
- Jobs must be **idempotent** — they will be retried. Set `$tries` and `$backoff` explicitly.
- Listeners that hit the network implement `ShouldQueue`.
- Never dispatch a job inside a transaction unless using `afterCommit`.
