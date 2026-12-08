# Testing

## When a test is required

| Change | Test required |
|---|---|
| New Service method with business logic | Yes — feature test |
| New endpoint | Yes — feature test hitting the route |
| Bug fix | Yes — regression test that **fails before** the fix |
| Pure refactor (no behaviour change) | No new test; existing suite must pass unchanged |
| New Job / Listener / Command | Yes — feature test |
| Formatting, comments, docblocks | No |

If a task requires a test and you cannot write one (missing factory, untestable dependency), **say so explicitly** instead of skipping silently.

## File location and naming

Tests live inside the module that owns the code, mirroring the source path:

```text
Modules/Project/Services/ProjectInfoService.php
  → Modules/Project/Tests/Feature/Services/ProjectInfoServiceTest.php

Modules/Project/Http/Controllers/ProjectInfoController.php
  → Modules/Project/Tests/Feature/Http/ProjectInfoControllerTest.php
```

- Class name = subject class + `Test`. One test class per subject class.
- `Feature/` for anything touching the database, routes, or multiple classes. `Unit/` only for pure functions with no DB and no container.
- Never create a new test directory structure without checking what already exists.

## Test method structure

- Method name is a full sentence describing behaviour, snake_case, no `test` prefix — use the `#[Test]` attribute.
- One behaviour per test. If the name needs "and", split it.
- Body follows **Arrange / Act / Assert**, separated by blank lines.
- No conditionals, loops, or try/catch in a test body. A test with an `if` is two tests.

```php
#[Test]
public function it_syncs_zipcode_to_the_project_when_info_is_approved(): void
{
    $project = Project::factory()->create(['telegram_group_id' => '123']);
    $projectInfo = ProjectInfo::factory()
        ->for($project)
        ->submitted(['field_zipcode' => '90210'])
        ->create();

    $this->service->approve($projectInfo->id, $this->user->id);

    $this->assertSame('90210', $project->fresh()->zipcode);
}
```

## Test class skeleton

```php
<?php

namespace Modules\Project\Tests\Feature\Services;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Modules\Project\Services\ProjectInfoService;
use PHPUnit\Framework\Attributes\Test;
use Tests\TestCase;

class ProjectInfoServiceTest extends TestCase
{
    use RefreshDatabase;

    private ProjectInfoService $service;

    protected function setUp(): void
    {
        parent::setUp();

        $this->service = app(ProjectInfoService::class);
    }
}
```

- `RefreshDatabase` on any test touching the DB. Never `DatabaseMigrations`, never manually seeded shared state.
- `setUp()` holds only what **every** test in the class needs. Anything used by a subset belongs in the test body or a private helper.
- Resolve the subject from the container (`app()`) so bindings and decorators are exercised.

## Data

- **Always factories.** Never hand-built arrays of fake rows, never `DB::table()->insert()` in a test.
- If a factory is missing, create it under the module's `Database/Factories/`.
- Use factory **states** for domain conditions (`->submitted()`, `->approved()`), not long inline attribute arrays repeated across tests.
- Only specify attributes the assertion depends on. Everything else comes from the factory.
- No random values (`fake()->randomNumber()`) in an asserted field. Tests must be deterministic.
- Freeze time with `$this->travelTo()` when asserting timestamps.

## Faking external boundaries

Never hit a real external service. Fake at the boundary and assert the interaction:

```php
Mail::fake();
Event::fake([ProjectInformationApproved::class]);
Queue::fake();
Http::fake();
Storage::fake('local');
```

- `Event::fake()` with an explicit class list — a blanket fake silently disables model observers and hides bugs.
- Assert the interaction: `Mail::assertQueued(...)`, `Event::assertDispatched(...)`, `Queue::assertPushed(...)`, `Http::assertSent(...)`.
- Do not mock the class under test. Mock only external boundaries (HTTP clients, Graph/Drive SDKs, third-party gateways).
- Prefer a fake implementation of an interface over `Mockery::shouldReceive()->once()` chains that assert call order.

## Assertions

- Assert **behaviour and persisted state**, never internals.
- `assertDatabaseHas` / `assertDatabaseMissing` / `assertDatabaseCount` for DB state; `->fresh()` before asserting on a model you mutated.
- `assertSame()` over `assertEquals()` for scalars. Never `assertTrue(true)` or a test with no assertion.
- Expected exceptions use `$this->expectException(...)` **and** assert that no side effect happened (nothing written, nothing sent).
- HTTP tests assert status **and** payload shape: `$response->assertOk()->assertJsonPath('data.status', 'approved');`
- Never assert on a private method's result — if it feels necessary, the method belongs in its own class.

## Coverage expectations per layer

- **Service**: happy path, each guard/exception branch, and the transaction rollback path (assert nothing persisted and no mail sent).
- **Controller**: authorization (403 for the wrong user), validation (422 for a bad payload), and one happy path. Business rules are the Service's tests.
- **Job**: it performs the work, and it is safe to run twice (idempotency).
- **Multi-tenant code**: always a test proving tenant A cannot read or mutate tenant B's data.
