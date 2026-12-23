---
id: mpm_backend_architecture
title: "MPM Backend — Kiến trúc Laravel modular monolith"
type: concept
status: draft
tags: [mpm, backend, laravel, php, modular-monolith, api, architecture]
last_updated: 2026-12-23
---

# MPM Backend — Kiến trúc Laravel modular monolith

> **Nguồn:** `E:\www\customer-macusa`, snapshot 2026-12-08; **cập nhật 12-2026** theo [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md). Hiến pháp code gốc: `AGENTS.md` của repo. Tài liệu nghiệp vụ chi tiết nằm trong `docs/`.

---

## 1. Tóm tắt

Backend MPM là **Laravel 12 modular monolith**:

- Một ứng dụng Laravel duy nhất, một database PostgreSQL.
- 18 module nghiệp vụ dưới `Modules/`, quản lý bởi `nwidart/laravel-modules`.
- Code hạ tầng và domain lõi nằm trong `app/` (`App\Models`, `App\Services`, `App\Policies`…).
- API v2 dùng **Laravel Passport**, phục vụ MPM frontend.
- Admin UI cũ (Blade + DataTables) và API v1 vẫn tồn tại song song.

Triết lý: **module sở hữu domain**, layer rõ ràng, business logic trong Service, controller mỏng, response qua Resource/ApiUtil.

---

## 2. Stack

| Thành phần | Phiên bản / ghi chú |
|------------|---------------------|
| PHP | 8.3.x |
| Laravel | 12 |
| Database | PostgreSQL (`mpm_db`) |
| Auth | Laravel Passport 13 + custom passwordless grant |
| Permission | `spatie/laravel-permission` 6 |
| Activity log | `spatie/laravel-activitylog` 4 |
| Media | `spatie/laravel-medialibrary` 11 |
| Module | `nwidart/laravel-modules` 12 |
| API docs | `dedoc/scramble` 0.13 |
| Excel/PDF | `maatwebsite/excel`, `elibyy/tcpdf-laravel` |
| Graph/Drive | `microsoft/microsoft-graph`, `google/apiclient` |
| Telegram | `irazasyed/telegram-bot-sdk` |
| Queue | Database driver (mặc định) |
| Test | PHPUnit 11, SQLite in-memory |
| Static analysis | Larastan level 1 |
| Formatter | Laravel Pint |
| Runtime | PHP-FPM/Nginx; Octane là dependency |
| Timezone | `Asia/Ho_Chi_Minh` |

---

## 3. Bản đồ module

| Module | Trách nhiệm chính |
|--------|-------------------|
| `Auth` | Login, refresh, logout, Microsoft SSO, password reset/change |
| `User` | Profile, CRUD user, status, impersonation |
| `Role` | Role, permission, field permission matrix |
| `Customer` | CRUD khách hàng |
| `Project` | Project, location, project info/Get Info, settings, history, search, Mac Menu, live process, AM dashboard |
| `Package` | Catalog gói, category, mua/gia hạn, subscription, invoice |
| `Post` | Daily/holiday post, calendar, bulk, publish/repost |
| `CanvaRequest` | Canva request, template, image canvas, upload |
| `PoolImage` | Kho ảnh project, upload link công khai, đồng bộ Drive |
| `FileManager` | Virtual file system trên OneDrive, share link, trash, audit, export |
| `Social` | Social account và social manager/webhook |
| `Task` | Task, task type, assignee, group, dashboard, automation, priority reason, task point |
| `Group` | Nhóm nội bộ (member/manager) |
| `GroupRequest` | Yêu cầu tạo nhóm Telegram khách, tích hợp n8n |
| `HolidayPost` | Chiến dịch holiday post và sinh bài hàng loạt |
| `BulkMessage` | Template, lịch gửi tin Telegram, lịch sử gửi |
| `FeedbackBug` | Báo lỗi/feedback nội bộ |
| `ProjectVerification` | Kiểm tra website/domain/VPS (chủ yếu admin UI) |

Ngoài module, `app/Services/` chứa các service lõi dùng chung: `Canva`, `CanvaImage`, `CanvaRequest`, `CloudStorage`, `Customer`, `GoogleDrive`, `N8n`, `Notification`, `OneDrive`, `Post`, `Project`, `Review`, `RolePermission`, `Seo`, `Social`, `SocialManager`, `Support`, `Template`, `User`.

---

## 4. Cấu trúc một module

```text
Modules/<Module>/
├── module.json
├── composer.json
├── app/
│   ├── Console/            # command, scheduled
│   ├── DTOs/
│   ├── Enums/
│   ├── Events/ + Listeners/
│   ├── Exceptions/
│   ├── Http/
│   │   ├── Controllers/Api/V2/...
│   │   ├── Requests/V2/...
│   │   └── Resources/V2/...
│   ├── Jobs/
│   ├── Models/
│   ├── Policies/
│   ├── Providers/
│   ├── Repositories/
│   │   ├── Contracts/
│   │   └── Eloquent/
│   ├── Services/
│   └── Support/
├── database/
│   ├── factories/
│   ├── migrations/         # delta của module (nếu có)
│   └── seeders/
├── routes/
│   ├── api.php
│   ├── web.php
│   ├── console.php
│   └── V1/ V2/
└── tests/
    ├── Feature/
    └── Unit/
```

- `composer.json` map `Modules\<Module>\` → `app/`.
- `module.json` khai báo provider và priority.
- Route provider chuẩn prefix `api`, sau đó `routes/api.php` tự prefix `v1`/`v2` → URL cuối `/api/v2/...`.

---

## 5. Luồng request

```text
Route
  → Controller (mỏng)
      → FormRequest (validate)
      → Service (business logic, transaction)
          → Repository (query/persist)
      → Resource (shape response)
  → ApiUtil::success/error
```

### 5.1 Controller

- Không business logic, không query Eloquent ngoài route-model binding.
- Không validate inline; luôn dùng FormRequest dưới `Http/Requests/...`.
- Một public method = một route action.
- Trả Resource/collection cho entity; aggregate dashboard có thể trả array từ service.

### 5.2 Service

- Nơi duy nhất chứa business rule.
- Constructor injection; không `app()`/`resolve()` trong method.
- Có thể gọi service module khác, không gọi Controller/Request/Resource.
- Transaction cho multi-write; side effect (mail, HTTP, queue, file) đặt **ngoài** transaction.

### 5.3 Repository

- Query building + persistence cho một model.
- Không business rule, không event/mail.

### 5.4 Resource & envelope

Envelope chuẩn:

```json
{
  "success": true,
  "message": "Data retrieved successfully",
  "data": { },
  "extra_data": { }
}
```

Phân trang:

```json
{
  "success": true,
  "data": [ ],
  "pagination": {
    "page_size": 20,
    "page_index": 1,
    "total_page": 10,
    "total": 200
  }
}
```

Cursor pagination dùng `per_page`, `next_cursor`, `prev_cursor`, `has_more`.

Không bọc thêm `data` trong `data`; Resource collection truyền trực tiếp vào `ApiUtil::success`.

---

## 6. Routing & phiên bản API

| Nhóm | Prefix | Auth | Dùng cho |
|------|--------|------|----------|
| API v1 nội bộ | `/api/v1` | `web` + `auth` (session) | Admin cũ, hook n8n, public hook, review |
| API v2 | `/api/v2` | `auth:api` (Passport) | MPM frontend |
| Public v2 | `/api/v2/public/...` | Không hoặc middleware riêng | Get Info, public share, upload ảnh |
| External n8n | `/api/v1/external/n8n/...` | `n8n.auth` | Tạo project/customer, lấy Get Info URL |
| Webhook | `/hooks/...` | Không (CSRF exempt) | Auto-post callback |
| Docs | `/docs/v1`, `/docs/v2` | Basic Auth + restricted | Scramble UI/JSON |

Điểm cần nhớ:

- `routes/api.php` của app chứa route hệ thống và include các route v1; phần lớn route v2 do module load qua `RouteServiceProvider`.
- `FileManager` tự prefix `v2/projects/...` trong file route (không prefix `v2` ở `api.php`).
- `PoolImage` cũng tự prefix `v2` trong file route.
- Route public Get Info dùng `EnsurePublicApiAccess` hoặc `LogActivityAsCustomer` tùy endpoint.

---

## 7. Auth & session

### 7.1 Guard

```php
'guards' => [
    'web' => ['driver' => 'session', 'provider' => 'users'],
    'api' => ['driver' => 'passport', 'provider' => 'users'],
],
```

- Admin UI dùng `web`.
- API v2 dùng `api` (Passport bearer token).
- Spatie role/permission được seed cho guard `web`; `User::getDefaultGuardName()` override trả `web` để `$user->can()` hoạt động dưới guard `api`.

### 7.2 Login

- Endpoint `POST /api/v2/auth/login` nhận email/password.
- `AuthService` kiểm tra credential, rate limit 10 lần/phút, trạng thái user.
- Sau khi xác thực, phát token qua custom **PasswordlessGrant** (`grant_type=passwordless`) — không dùng password grant tiêu chuẩn.
- Response trả `access_token`, `refresh_token`, `user`; refresh token được set vào cookie `mpm_auth_token` (prod) / `mpm_auth_token_dev` (local), HttpOnly, 30 ngày.
- Access token TTL **15 phút** ở production, **2 phút** ở local; refresh token 30 ngày.
- Refresh endpoint đọc refresh token từ body hoặc cookie.
- Logout revoke token và xóa cookie.
- **Cập nhật 12-2026 (#1484, breaking):** `AuthCookie` bị xoá; login/refresh/logout/social callback **không còn set refresh cookie**; `RefreshTokenRequest` nhận `refresh_token` trong body (tạm giữ tương thích cookie cho client cũ). FE lưu refresh token ở cookie HttpOnly riêng, access token trong Zustand. Chi tiết: [mục 1](./mpm_business_changes_2026_12.md).

### 7.3 Microsoft SSO

- `GET /api/v2/auth/microsoft/redirect` → Socialite stateless, prompt `select_account`.
- Callback:
  - Nếu request JSON → trả token.
  - Nếu browser → redirect về `MICROSOFT_FRONTEND_REDIRECT_URL` kèm `access_token` + `refresh_token` (một lần).
- Chỉ email thuộc `MICROSOFT_ALLOWED_DOMAIN` được phép (nếu cấu hình).
- FE đổi refresh token qua BFF và lưu access token vào cookie riêng.

### 7.4 Middleware toàn cục

`bootstrap/app.php`:

- Prepend `TrimStrings`, `ConvertEmptyStringsToNull`, `HandleCors`.
- Web: `SetLocale`, `CheckUserStatus`.
- API: append `CheckUserStatus`.
- Alias: `role`, `permission`, `role_or_permission`, `n8n.auth`, `check_status`.
- CSRF exempt: `/hooks/*`, `/api/v1/external/*`, `/api/v1/tasks/review/*`, `/api/v1/reviews/*`, `/one-drive/*`.

`CheckUserStatus` chặn user inactive: API trả 403, web logout + redirect login.

---

## 8. Phân quyền

Mô hình kết hợp:

| Lớp | Cơ chế |
|-----|--------|
| **Action/Resource** | Spatie RBAC: Permission gán Role, User có Role |
| **Resource-level** | Laravel Policy: kiểm tra permission + ownership (`account_manager_id`,…) |
| **Field-level** | Bảng `field_permissions`: `screen_key`, `field_key`, `role_id`/`user_id`, `can_view`, `can_edit` |
| **Super Admin** | `Gate::before` cho phép mọi ability nếu `isSuperAdmin()` |

### 8.1 Role

`App\Enums\UserRole`:

```text
SUPER ADMIN, ADMIN, AM_MANAGER, AM_SUPERVISOR, AM,
CONTENT, MEDIA MANAGER, MEDIA SUPERVISOR, DESIGNER,
MKT_SUPPORT, SEO, SALE, WEB
```

### 8.2 Field permission

- 3 mức: `RW` (xem + sửa), `R` (chỉ xem), `H` (ẩn).
- Service trung tâm: `App\Services\RolePermission\FieldPermission\...` + `FieldPermissionService`.
- Project detail trả `extra_data.field_permissions` khi `with_permissions=true`; FE dùng để disable field.
- Backend strip field không có quyền trước khi persist; đây là authorization, không chỉ UI.

### 8.3 Policy

Policy nằm ở `app/Policies/`: `ProjectPolicy`, `PostPolicy`, `CustomerPolicy`, `CanvaRequestPolicy`, `TaskTypePolicy`, `RequestGroupPolicy`, `ModulePolicy`…

Ví dụ logic Project: nếu có `projects.show-any` + `projects.update` thì sửa mọi project; ngược lại chỉ sửa project mình là `account_manager_id`.

---

## 9. Database & Eloquent

### 9.1 Đặc điểm schema

- PostgreSQL; nhiều cột **JSONB**: `project_infos.data`, `tasks.extra_data`, `task_types.extra_fields`, `projects.settings`, `automation_rules.conditions/actions`.
- **Partial unique index** cho subscription/package (một kỳ live trên mỗi slot).
- **Trigram index** cho tìm kiếm project/customer.
- Soft delete ở nhiều bảng (`projects`, `tasks`, `customers`, `users`, `file_manager_items`…).
- Activity log ghi thay đổi domain.
- `tasks` dùng **nested set** (`kalnoy/nestedset`) cho subtask.
- Media Library cho attachment task.

### 9.2 Model

Model giữ cast, relation, scope, accessor; không business logic/HTTP/mail.

Ví dụ `Project`:

- Cast `status` → `ProjectStatus`, `settings` → array, `web_page_content`/`mac_menu_content` → array.
- Quan hệ: `locations`, `customers` (M2M), `designImages`, `accountManager`, `sales`, `web`, `seo`, `projectInfo`, `posts`, `projectPackages`, `webs`, `fileManagerItems`, `canvaRequests`, `poolImages`.
- Trait: `ActivityLogTrait`, `ObservantTrait`, `OptimisticLockTrait`, `HasPackageTrait`, `SoftDeletes`.
- `full_name` = `zipcode + package + name`; search dùng raw concat khớp trigram index.

### 9.3 Transaction & concurrency

- Multi-write dùng `DB::transaction`.
- Update project có **optimistic lock**; xung đột trả 409.
- Side effect ngoài transaction; job dispatch `afterCommit` khi cần.
- Query trong vòng lặp phải eager load, tránh N+1.

---

## 10. Async: queue, job, scheduler

### 10.1 Queue

- Mặc định `database`.
- Job tiêu biểu:
  - `CreateOneDriveFolderJob`, `RenameProjectFolderJob`
  - `GenerateWebpThumbnailJob`, `SyncProjectFileManagerJob`, `OneDriveDeltaSyncJob`
  - `ProcessFileManagerOperationJob`, `BuildFileManagerExportJob`, `BuildShareSnapshotJob`
  - `MovePoolImageOnDriveJob`, `SyncPoolImagesChunkJob`, `BackfillPoolImageDriveUrlsJob`
  - `SendGroupedTaskTelegramNotificationsJob`, `SendMacMenuAnalyticsJob`
  - `NotifyFeedbackBugResolvedJob`
  - `ProcessProjectVerificationChunkJob`

Job phải **idempotent**, có `$tries`/`$backoff`; không dispatch trong transaction nếu chưa `afterCommit`.

### 10.2 Scheduler

`routes/console.php` đăng ký:

| Command | Tần suất | Mục đích |
|---------|----------|----------|
| `app:social-auto-post-command` | hourly | Đăng bài đến giờ |
| `app:social-post-watchdog` | hourly | Phát hiện post treo |
| `app:cleanup-post-images` | daily | Dọn ảnh post |
| `app:cleanup-notifications` | daily | Dọn notification |
| `app:cleanup-automation-executions` | daily | Dọn log automation |
| `app:report-automation-failures` | 10 phút | Cảnh báo rule lỗi |
| `app:clear-pending-media` | daily | Xóa media treo >24h |
| `app:backup-database-drive` | daily (prod) | Backup DB lên Drive |
| `app:sync-employee-tele-from-n8n` | daily | Đồng bộ Telegram user |
| `app:sync-tele-users-to-customers` | 5 phút | Map Telegram → customer |
| `app:send-deferred-telegram-messages` | 5 phút | Gửi tin trong quiet hours |
| `app:sync-project-seo-webhook` | 5 phút (prod) | Đồng bộ SEO |
| `task:create-am-assign-tasks` | 5 phút (prod) | Task auto-assign |
| `app:review-sla-auto-publish` | 30 phút (prod) | Auto publish review |
| `project:check-logo-health` | weekly | Kiểm tra logo |
| `passport:purge` | daily | Dọn token hết hạn |
| `task:auto-assign` | **21:00 `Asia/Ho_Chi_Minh`** | Tự gán task đêm theo skills + nhân sự online (#1470) |

**Cập nhật 12-2026:** schedule `package:cancel-expired` (02:00 daily) tạm tắt từ #1506, **đã bật lại từ #1578** (dọn slot `ACTIVE` kẹt/legacy → `pending_payment`, không gửi AM notification) và có trên cả `origin/main` lẫn `origin/develop` qua merge `0a1e142a3`. Các command một lần/dữ liệu mới: `tasks:update-deadline`, `package:sync-start-date-from-history`, `seo:backfill-project-seo-id`, `task:backfill-deadline-change-reason`, `activity-log:clean-noise`, `project:export-overview`, `onedrive:convert-posted-shares-to-existing-access`, `package:delete-project-packages` (xoá dữ liệu), `PruneClientPortalTokensCommand`. Luôn chạy `--dry-run` + backup trước.

---

## 11. Tích hợp bên thứ ba

| Hệ thống | Cách dùng |
|----------|-----------|
| **Microsoft Entra / Socialite** | SSO nội bộ, giới hạn domain |
| **Microsoft Graph / SharePoint** | OneDrive service account, file manager, folder project, thumbnail |
| **Google Drive** | Pool image, ảnh Canva, backup DB |
| **Canva Connect API** | Tạo design từ template, export ảnh, OAuth token |
| **Telegram Bot API** | Thông báo task/post, bulk message, PDF Get Info, alert lỗi 5xx |
| **n8n** | Tạo project/customer, Get Info URL, tạo group Telegram, SEO sync, GMB publish |
| **Pabbly / social webhook** | Đăng Facebook/Instagram/GMB/Yelp qua webhook của `SocialManager` |
| **SEO team webhook** | Đồng bộ dữ liệu SEO 2 chiều |
| **HRM API** | Avatar user (`hrm-api.macusaone.com`) |
| **OneSignal** | Notification (config có sẵn) |

### 11.1 Quy ước tích hợp

- Network call nằm trong **job** hoặc service có timeout/retry, không trong request cycle nếu chậm.
- Credential lấy từ `config()`, không `env()` ngoài config.
- Log context chỉ chứa scalar (id, code, status), không log payload/PII/token.
- Lỗi 5xx gửi alert Telegram qua `Handler::reportable`.

---

## 12. Error handling & logging

`App\Exceptions\Handler`:

- Request JSON hoặc `api/*` → luôn trả envelope lỗi.
- Mapping:
  - Validation → 422 `{ success:false, message, errors }`
  - Authentication → 401
  - Authorization → 403
  - Model not found → 404
  - Optimistic lock → 409
  - Throttle → 429
  - Cloud storage/Graph → 404/403/507 với message thân thiện
  - Còn lại → 500 (`Server Error` khi production)
- Exception ≥500 gửi Telegram alert (nếu cấu hình chat id).
- Log viewer (`opcodesio/log-viewer`) và Telescope chỉ bật local.

---

## 13. Testing & quality

### 13.1 PHPUnit

- Test đặt trong module: `Modules/<Module>/tests/Feature|Unit/...`.
- `phpunit.xml` gom `tests/` + `Modules/*/tests/`.
- DB test: SQLite `:memory:`, `RefreshDatabase`.
- Quy ước:
  - Tên test là câu mô tả hành vi, dùng attribute `#[Test]`.
  - Arrange / Act / Assert.
  - Service: happy path + guard/exception + rollback.
  - Controller: 403, 422, happy path.
  - Job: thực thi + idempotent.
  - Multi-tenant: chứng minh tenant A không đọc/sửa dữ liệu tenant B.
- Không xóa test nếu chưa được duyệt.

### 13.2 Công cụ

```bash
./vendor/bin/pint                 # format
php artisan test --compact        # test
./vendor/bin/phpstan analyse      # Larastan level 1
```

- CI/deploy chưa chạy test tự động; cần chạy local trước khi PR.
- `Scramble` sinh docs v2 tại `/docs/v2` (Basic Auth).

---

## 14. Deploy

`.github/workflows/deploy-vps.yml`:

- Push `develop` → dev; push `main` → production; hỗ trợ `workflow_dispatch`.
- Runner build Vite assets, scp lên VPS.
- SSH:
  1. `php artisan down`
  2. `git fetch` + `reset/pull`
  3. `composer install` (prod: `--no-dev --optimize-autoloader`)
  4. `php artisan optimize:clear` + `optimize`
  5. `php artisan queue:restart`
  6. dev: seed `PermissionSeeder`, clear/cache Scramble
  7. giải nén `public/build`
  8. reload PHP-FPM
  9. `php artisan up`
- Production có app chính và app API riêng.
- **Migration không tự chạy** — phải chạy tay và có backup.

---

## 15. Quy ước code quan trọng (tóm tắt từ `AGENTS.md`)

- Không đổi behavior khi refactor.
- Không bịa API/model/column; đọc code trước.
- Luôn chạy Pint trước khi kết thúc.
- Không thêm dependency nếu không được yêu cầu.
- Không sửa `.env`, migration đã chạy production, hoặc secret.
- Không fallback field/column ngoài yêu cầu.
- Field permission là một phần authorization, không chỉ UI.
- Response không double-wrap `data`.
- Side effect ngoài transaction; job `afterCommit`.
- Commit theo Conventional Commits, scope là module slug.
- PR mô tả rõ "What changed", "What did NOT change", "Assumptions & risks", "How to test".

Chi tiết đầy đủ: đọc `E:\www\customer-macusa\AGENTS.md`.

---

## 16. Điểm cần lưu ý / nợ kỹ thuật

1. **Hai nguồn migration** (`customer-macusa/database/migrations` và `mpm-db`) — nguy cơ lệch schema, chạy trùng bảng.
2. **v1/v2 song song** — dễ sửa một bên quên bên kia; V2 mới là hướng chính.
3. **Super Admin bypass mọi Gate** — tiện nhưng cần kiểm soát chặt tài khoản.
4. **Field permission phức tạp** — key phải khớp seeder/UI; sai key dẫn tới strip nhầm field.
5. **Nhiều magic string/domain token** trong service; đã có xu hướng đưa vào constant nhưng chưa triệt để.
6. **Hardcode default trong config** (n8n token/URL) — rủi ro bảo mật, nên chuyển env và rotate.
7. **`Http::withoutVerifying()`** ở Pabbly client — tắt xác thực TLS.
8. **Queue database** có thể nghẽn khi nhiều job file/Canva; cân nhắc Redis queue.
9. **Scheduler dày đặc** — cần giám sát `withoutOverlapping` và log.
10. **Admin UI cũ vẫn là nơi duy nhất cho một số tính năng** (ProjectVerification) — chưa có parity trên MPM FE.
11. **Không có CI test** — chất lượng phụ thuộc kỷ luật chạy test local.
12. **Tài liệu docs/ có file encoding lỗi** (mất dấu tiếng Việt) — nên chuẩn hóa UTF-8 khi chỉnh sửa.

---

## 17. Đọc tiếp

- [MPM System Overview](./mpm_system_overview.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
