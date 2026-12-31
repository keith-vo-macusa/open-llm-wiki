---
id: wpm_system_overview
title: "WPM — Hệ thống quản trị website/WordPress và quan hệ với MPM"
type: concept
status: draft
tags: [wpm, laravel, wordpress, webops, checkwise, autoupdate, mpm]
last_updated: 2026-12-31
---

# WPM — Hệ thống quản trị website/WordPress và quan hệ với MPM

> **Nguồn:** `E:\www\wpm`, snapshot 2026-12-08; **cập nhật 12-2026** (đến `origin/develop` `cbf7e8d9`, 31/12 PR #643).
> **Trạng thái repo:** branch `main` HEAD `4699b6a2` (#623); `origin/develop` `13c85312` (#620). Repo vẫn đang phát triển tích cực.
> **Đọc kèm:** [MPM System Overview](./mpm_system_overview.md), [MPM Domain Model](./mpm_domain_model.md), [MPM Development Workflow](./mpm_development_workflow.md).

---

## 1. Tóm tắt trong 60 giây

WPM (**Web Project Management**) là ứng dụng nội bộ cho **web team** quản lý hạ tầng website/WordPress của khách: project → website → domain → VPS → provider → tài khoản web → plugin/license → QA → bulk action → task.

Điểm cần nhớ:

- **Không phải một phần của MPM frontend/backend**, nhưng là hệ thống **song song và dùng chung dữ liệu** với MPM.
- Laravel 12 + Blade/AdminLTE/jQuery/Bootstrap 4, **11 module** (`nwidart/laravel-modules`).
- Nguồn schema là `mpm-db`; WPM chỉ có một migration gốc và vài migration trong module.
- Local hiện tại trỏ cùng database `mpm_db` với MPM; MPM đọc trực tiếp `webs`, `domains`, `executions` do WPM ghi.
- Dữ liệu WPM cũ được gộp vào schema MPM bằng `php artisan db:merge-wpm-data` (repo `mpm-db`).
- WPM vẫn giữ vai trò vận hành web (health check, quick login, license, AutoUpdate, CheckWise), không bị thay thế hoàn toàn bởi MPM.

---

## 2. Quan hệ với MPM

```mermaid
flowchart LR
    U[Web team / AM / Tech] --> WPM[Laravel WPM]
    WPM -->|"session + Blade"| WPM
    WPM --> DB[(PostgreSQL mpm_db)]
    MPM[Laravel customer-macusa] --> DB
    MPM -->|"đọc webs / domains / executions"| DB
    WPM -->|"health check, quick login, plugin API"| WP[WordPress sites]
    WPM -->|"OneDrive file URL"| MPM
    WPM -->|"task deep link"| MPM
    MPM -->|"task deep link cho web group"| WPM
```

| Khía cạnh | MPM (`customer-macusa` + `mpm_fe`) | WPM (`wpm`) |
|-----------|-----------------------------------|-------------|
| Người dùng chính | AM, Sales, Designer, Content, Ops | Web, Tech, Admin, AM |
| Trọng tâm | Marketing/client ops: project, post, task, package, review, portal | Hạ tầng web: website, domain, VPS, hosting account, plugin/license |
| UI | Next.js 16 + API v2 | Blade + AdminLTE + jQuery, API v1 nội bộ |
| Auth | Passport + SSO Microsoft | Session web + JWT cho extension |
| Database | `mpm_db` | `mpm_db` (local hiện tại) |
| Schema | `mpm-db` + migration module | `mpm-db` + migration module |
| Quan hệ | Đọc dữ liệu web/uptime từ WPM | Ghi `webs`, `domains`, `executions`; deep link sang MPM |

### 2.1 Dữ liệu dùng chung

Các bảng WPM ghi/đọc mà MPM cũng dùng:

- `projects`, `users`, `customers`, `project_customer` — merge user/project theo email và `(name, package, zipcode)`.
- `webs`, `domains`, `vps`, `providers`, `login_endpoints`, `web_accounts`.
- `executions` — batch run; MPM đọc các run `website_status_check` để tính uptime live process.
- `plugins`, `versions`, `auto_updates`, `check_wises`, `check_wise_users`.
- `tasks`, `task_types`, `groups`, `group_members`, `automation_*` — module Task dùng chung.
- `activity_log`, `media`, `notifications`, `system_settings`, `short_cuts`.

### 2.2 Gộp dữ liệu

`mpm-db` có command:

```bash
php artisan db:merge-wpm-data
```

- Phase A: gộp users WPM + Customer theo email.
- Phase B: gộp projects theo `(name, package, zipcode)`.
- Phase C: migrate toàn bộ bảng WPM (`domains`, `webs`, `web_accounts`, `check_wises`, `auto_updates`, `plugins`, `executions`…) vào schema `public`, refactor FK qua `userMap`/`projectMap`.
- Có `--dry-run`, `--skip-wpm-tables`.
- Mô tả yêu cầu chạy `db:sync-wpm-schema` trước, nhưng command này **không có** trong danh sách command hiện tại của `mpm-db` — cần xác minh khi setup.

### 2.3 Deep link và file

- Task notification: recipient thuộc web group → link `wpm.macusaone.com/tasks/{id}/edit`; còn lại → `mpm.macusaone.com/tasks/{id}/edit`.
- MPM task edit form có link sang WPM project edit khi cần thông tin web.
- OneDrive: WPM set `ONEDRIVE_FILE_BASE_URL=https://mpm.macusaone.com`; request `/storage/onedrive/*` trên WPM redirect sang MPM để stream file (URL unsigned, không cần chung `APP_KEY`).
- MPM và WPM có thể cùng đọc/ghi `projects`; thay đổi schema phải kiểm tra cả hai app.

---

## 3. Stack

| Nhóm | Thành phần |
|------|-----------|
| Runtime | PHP `^8.2`, Laravel 12 |
| UI | Blade, AdminLTE, Bootstrap 4, jQuery, Vite 6, Sass |
| Module | `nwidart/laravel-modules` 12 |
| Auth | Session `web`; JWT `api` (`tymon/jwt-auth`); Sanctum |
| Permission | `spatie/laravel-permission` 6, policy + custom `CheckRoleOrPermission` |
| Data | PostgreSQL (`mpm_db`); Redis/predis sẵn sàng; cache/session/queue mặc định `database` |
| Realtime | Laravel Reverb + Echo (live log AutoUpdate) |
| Bảng | `yajra/laravel-datatables` 12 |
| Excel | `maatwebsite/excel`, PhpSpreadsheet |
| Media | `spatie/laravel-medialibrary` 11, OneDrive custom disk |
| Tích hợp | Google API, Telegram Bot SDK, MacCore WordPress API, Mac Menu Engine, n8n, OneSignal |
| Dev tools | Telescope, Debugbar, Pail, Pint, PHPUnit 11 |
| Runtime tuỳ chọn | Laravel Octane (dependency, chưa bắt buộc) |

`composer.json` yêu cầu PHP `^7.0||^8.2` (thực tế code dùng PHP 8.2+), có `laravel/reverb`, `tymon/jwt-auth`, `kalnoy/nestedset`, `opcodesio/log-viewer`.

---

## 4. Cấu trúc

```text
app/
├── Console/Commands/          # domain, website, wordpress, activity, executions
├── Http/Controllers/          # project, web, domain, vps, provider, account, login endpoint
├── Http/Middleware/           # CheckUserStatus, CheckRoleOrPermission, LogUserRequest
├── Jobs/                      # health check, notification, web actions
├── Models/                    # Project, Web, Domain, Vps, Provider, WebAccount, Task...
├── Policies/                  # Project, Task, ...
├── Repositories/              # contract + eloquent
├── Services/                  # Project, Web, Domain, Vps, Dashboard, Notification, Review...
└── ...

Modules/
├── AutoUpdate/                # bulk WordPress actions + live log
├── CheckWise/                 # QA website + bug list
├── Group/                     # nhóm nội bộ
├── MacMenuImport/             # import menu CSV / Mac Menu Engine
├── MenuLicense/               # license Mac Menu + plugin/version
├── PluginManager/             # catalog plugin/version
├── ProjectVerifier/           # match project từ dữ liệu n8n
├── QuickLogin/                # đăng nhập WordPress tự động
├── Task/                      # task board, automation, Mac Menu AI, Elementor
├── TemplateImporter/          # import template Elementor
└── TrackingTemplate/          # API project/task cho tracking template
```

- Route web UI: `routes/web.php` + `routes/web/*.php`.
- Route API nội bộ: `routes/api.php` + `routes/api/*.php`, prefix `/api/v1`.
- Module API tự prefix `api` + `v1`; một số route dùng middleware `web`/`auth`.
- 11 module đều bật trong `modules_statuses.json`; có thể tắt/bật qua UI Module.

---

## 5. Domain & schema

### 5.1 Thực thể chính

| Entity | Vai trò | Quan hệ |
|--------|---------|---------|
| `Project` | Trung tâm; thông tin khách, gói, AM, web, task | 1-n `Web`, n-n `Customer`, 1-n `Task` |
| `Web` | Một website của project | thuộc `Domain`, `Vps`; 1-n `LoginEndpoint`, `WebAccount` |
| `Domain` | Tên miền, hạn, provider | thuộc `Project`, `Provider`; 1-n `Web` |
| `Vps` | Server/VPS chứa web | 1-n `Web` |
| `Provider` | Nhà cung cấp domain/VPS | 1-n `Domain` |
| `WebAccount` | Tài khoản WordPress của web | thuộc `Web`, `LoginEndpoint`; role admin/tech |
| `LoginEndpoint` | URL login của web | thuộc `Web`; 1-n `WebAccount` |
| `Execution` | Batch run (health check, domain expiry…) | JSON `webs`; trigger name |
| `Plugin`, `Version` | Catalog plugin/version cho Mac Menu/WP | dùng bởi MenuLicense/PluginManager |
| `CheckWise` | Một lượt QA website | thuộc `Web`; 1-n `CheckWiseUser` |
| `AutoUpdate` | Một batch action WordPress | JSON `webs`, `webs_success`, `webs_failed`, `plugins` |
| `Task`, `TaskType` | Task board và form động | dùng chung schema với MPM |
| `Group`, `GroupMember` | Nhóm nội bộ cho assign/notify | n-n `User` |

### 5.2 Schema ownership

- `database/migrations/README.md` ghi rõ: **“Qua bên project Mac-schema-sync tạo migrate”**.
- WPM chỉ có:
  - `2026_06_24_000001_drop_ip_white_lists_table.php`.
  - Migration module: `auto_updates`, `check_wises`, `check_wise_users`, `checkwise_groups`, `checkwise_rules`, `checkwise_group_rule`, `checkwise_rule_webs`.
- Các bảng lõi (`projects`, `webs`, `domains`, `vps`, `providers`, `web_accounts`, `login_endpoints`, `executions`, `plugins`, `versions`) nằm trong `mpm-db/database/migrations`.
- Hệ quả: setup WPM một mình không đủ schema; phải chạy migration từ `mpm-db` trước.

### 5.3 Trạng thái & invariant

- Project: `new → doing → hold/done/cancelled`; `full_name = zipcode + package + name`.
- Web: `status` = `up/down/off`; `is_main`, `is_web_live`, `is_hacked`, `is_updated_form`.
- Web type: `wordpress`, `shopify`, `other`.
- Domain: `expiry_date`, `status`, `provider_id`, `notified_group`.
- License Mac Menu: `mac_menu_license_key`, `version`, `status` (`pending/activate/...`), `date`.
- CheckWise status: `0 fail`, `1 success`, `2 pending`.
- Task: `pending → to_do → in_progress → done`; `cancelled` terminal; done mở lại được.
- `executions.trigger_name` là khoá logic: `website_status_check`, `domain_expiry_batch`, `domain_expiry_and_update_batch`.
- Mỗi web nên có một main web; health check chỉ chạy trên web đủ điều kiện (`getWebsitesForPeriodicCheck`).

---

## 6. Chức năng theo module

### 6.1 Project & hạ tầng web

- CRUD project với form nhiều tab: project info, web info, locations, Mac Menu.
- Tạo project kèm danh sách web; mỗi web gắn domain/VPS/login endpoint/account.
- Import project từ Excel (`ProjectImport`), restore soft-delete, activity log, filter theo AM/assignee/VPS/status/trash.
- Web CRUD: health status, `is_hacked`, `is_updated_form`, loại web, Mac Menu license, duplicate project warning.
- Domain CRUD: expiry, provider, WHOIS/API check, cảnh báo hết hạn qua Telegram.
- VPS/Provider/WebAccount/LoginEndpoint CRUD; DataTables server-side; dropdown cho form project.
- `ProjectGeneralController` và dashboard tổng hợp số project, package, web down.

### 6.2 QuickLogin

- Đăng nhập thẳng vào WordPress admin của khách từ WPM.
- Dùng `login_endpoint.login_url` + `web.mac_menu_license_key` + username.
- Endpoint WordPress: `/?macapi_crm_login=1&auth_key=...&user=...`.
- Nếu user chưa có hoặc bị desync: gọi API `regenerate-password`, lưu `WebAccount`, rồi login lại.
- Role mặc định: `mac-admin` → admin, `mac-tech` → tech.
- Kiểm tra quyền qua `AccessValidator` (admin/tech + phạm vi web).

### 6.3 MenuLicense & PluginManager

- Quản lý license plugin **Mac Menu** theo domain/web.
- Sinh key, đăng ký domain, validate key/URL, push license; trạng thái `pending/activate/...`.
- Catalog `plugins` + `versions`; API cho WordPress kiểm tra plugin/version (`/api/v1/plugins`, `/api/v1/plugins/wp`, `/api/v1/domain/available-plugins`).
- `MenuLicense` dùng GitHub key để cấp `keytoken` cho plugin Mac Menu khi register/validate license.

### 6.4 CheckWise — QA website

- Một lượt QA gắn với `Web`, gồm:
  - **Auto check**: gọi MacCore `wp-json/v1/get-infor` với payload `sitecheck` (checks + page), lưu kết quả vào `check_step_1`.
  - **Manual bugs**: browser extension gửi bug + comment vào `data_json_extensions` qua API `check-wise/ext/bugs`.
- Bug list catalog (`checkwise_bug_lists`): tên, mô tả, penalty, active.
- Rule/group: `checkwise_groups`, `checkwise_rules`, `checkwise_group_rule`, `checkwise_rule_webs` để tự động check theo web.
- Gán user QA (`check_wise_users`), quyền `wpm.checkwise.edit.all/assigned`, gửi thông báo Telegram khi bug mở/fixed.
- Extension API `getWebForExt`, `setWebForExt`, notification; một số route không yêu cầu auth (chỉ dựa vào domain/URL).

### 6.5 AutoUpdate — bulk action WordPress

- Chọn nhiều web bằng URL hoặc keyword project (`bulk-select`).
- Các action (`WebAction`):
  - `update-plugin`, `install-plugin`, `update-setting`, `update-smtp`, `update-password`.
  - `get-info-smtp`, `get-info-dual-price`, `get-info-web-live`, `get-info-sms`, `get-info-mac-menu`, `get-woocommerce`.
  - `custom-api`.
- Mỗi batch tạo `auto_updates`; job chunk mặc định 2 web (có thể override bằng config); gọi MacCore endpoint tương ứng (`update`, `install`, `get-infor`, `set-infor`…).
- Theo dõi progress realtime qua Reverb; hỗ trợ cancel (cache key), retry web fail, export log, giới hạn payload broadcast.
- Command `auto-updates:clean`, `auto-updates:sanitize-messages` (module).

### 6.6 Task & Automation

- Task board Blade, task type form động, subtask (nested set), assignee/group, calendar, bulk reassign, history.
- Automation engine: trigger → condition → action; action gồm tạo task, update project/location, Telegram, PDF + pin, announcement, attach social.
- Tích hợp MPM: task/automation dùng chung bảng; notification chọn host WPM/MPM theo group.
- Mac Menu AI: process/refine/reparse menu, resolve AI choice, job async, analytics; Elementor export page; import/export design project workbook.
- `tasks/review` dùng middleware `n8n.auth` (xem rủi ro).

### 6.7 Group

- CRUD nhóm nội bộ, thành viên, manager; dùng cho assign task và nhận notification.
- Route web `/groups`; không có API riêng.

### 6.8 ProjectVerifier

- API `POST /api/v1/project-verifier/verify` cho n8n/automation.
- Input: `zipcode`, `name`, `address`, `email`.
- Chấm điểm: zipcode 40, name 30, address 20, email 10; threshold 50; tối đa 10 kết quả.
- Bảo vệ bằng header `Project-Verifier-Header` (giá trị mặc định hardcode trong config module).

### 6.9 TrackingTemplate

- API `GET /api/v1/tracking-template/projects` cho hệ thống tracking template.
- Trả project + task done + task type + assignee, filter `updated_after`, `search`.
- Bảo vệ bằng header `Tracking-Template-Header` (mặc định hardcode trong config module).

### 6.10 TemplateImporter & MacMenuImport

- **TemplateImporter**: import page Elementor từ website nguồn sang website đích; yêu cầu cả hai web có Mac Menu license active; hỗ trợ site settings, colors, image state.
- **MacMenuImport**: parse CSV menu → JSON categories/items; import vào Mac Menu Engine qua endpoint WordPress `wp-json/mac-menu/v1/import/json?auth_key=...`.
- **MAC Menu editor/export (PR #624, 24/12, `main` → `develop` #625):** `sortCategoriesById()` / `sortMacMenuRowsByCategoryId()` sắp category theo **`id` tăng dần** trên tab Editor (Handsontable) và **CSV export**; Edit/Preview vẫn sort theo `order`. Export gọi `syncActiveViewToState()` trước khi lấy rows.
- **Website lifecycle draft & task integration (PR #626 → #627, 25/12, `main`):** enum `WebsiteState` (`draft/build/live/suspended/cancelled/deleted`), `WebsiteLifecycleService` (~767 dòng) đảm bảo 1 website `draft` cho task, kế thừa `web_id` theo `parent_task_id`/`triggered_by_task_id`, đồng bộ state/profile/dual price và rollback state khi mở lại task (rule "bắt buộc chọn website khi complete nhóm `TASK_CODES_REQUIRING_WEB_ID`" đã bị BE #1624 gỡ bỏ ở `customer-macusa develop` ngày 28/12); automation action mới `create_website_draft` (`CreateWebsiteDraftActionExecutor`, chỉ `task.created`); endpoint `GET /api/v1/projects/{project}/websites` cho selector; UI task create/edit/board và `web-card.blade.php` hiển thị/chọn website.
- **PHP 8.2 compatibility (PR #628, 25/12, `main`):** bỏ typed class constants (`public const string`/`public const array` → `public const`) trong `TaskTypeCode`, `WebTeamActionDesign`, `WebsiteLifecycle`; thay `json_validate()` bằng `json_decode()` + `json_last_error()`.
- **Bỏ hydrate draft từ project (PR #629, 25/12, `main`):** `WebsiteLifecycleService::ensureDraftWebsiteForTask()` không còn gọi `buildProjectProfileHydration()` → website `draft` tạo mới để trống 7 field profile; việc migrate dữ liệu legacy tách sang command `website:copy-project-design-to-main` của `customer-macusa` (#1612).
- **Bỏ yêu cầu `web_id` khi complete (PR #630, 28/12, `main`):** đồng bộ BE #1624, `resolveWebIdForCompletion()` không còn ném `TaskException` khi chưa chọn website.
- **MacMenu export chịu UTF-8 BOM (PR #631, 28/12, `main`):** `MacMenuWordPressClient::exportJson()` strip BOM ở đầu response WordPress trước `json_decode()`; `customer-macusa` #1625 sau đó tổng quát hoá bằng `JsonBomResponseMiddleware` toàn cục.
- **Super admin check trong task edit (PR #632, 29/12, `main`):** `edit/index.js` đọc `window.TASK_CONFIG?.isSuperAdmin === true` thay vì gọi `window.isSuperAdmin()`; blade `board-panel` và `tasks/edit` truyền `isSuperAdmin` từ `auth()->user()?->isSuperAdmin()`.
- **Khôi phục legacy profile mirror (PR #633, 29/12, `main`):** đồng bộ BE #1644 — `UpdateProjectFieldActionExecutor` ghi lại cả `projects` (gắn `project.activity_meta = ['legacy_profile_mirror' => true]` → `Project::tapActivity()` đưa vào `properties.meta`) lẫn `Web` linked; có TODO dọn bản ghi mirror sau khi reader chuyển hẳn sang `webs.*`.
- **`websites:sync-missing` (PR #634, 29/12, `main`):** tạo bản ghi CheckWise còn thiếu và push license key Mac Menu cho `webs` do customer app ghi thẳng DB (không phát `WebCreated`); tuỳ chọn `--ids`, `--all`, `--limit=20`, `--dry-run`; mặc định chỉ web từ `2026-04-20`. `WebCreatedListener` gọi `CheckWiseService::createForWeb()`.
- **Chuyển model events sang Observers & duplicate web (PR #635–#640, 30/12, `develop` → `main` #639):** xoá Eventy hooks và `WebCreated`/`ProjectAssigneeUpdated`, dùng `WebObserver` (`saving` đồng bộ `state=LIVE` khi `is_web_live`, `created` tạo CheckWise + `afterCommit` push license, `updated` push license khi có `full_url` mới), `ProjectObserver`, `ShortCutObserver`; thay blade hook bằng `@use`/`isModuleEnabled()`/includes. Khi duplicate web: copy profile fields + state `live` và lưu `duplicate_from_web_id` (`mpm-db` #157/#159). **#641**: `WebObserver::updated()` cũng tạo CheckWise còn thiếu cho web cũ (guard `checkWise()->exists()`).
- **Permission Mac Menu (PR #642, 30/12, `main`):** thêm `projects.mac-menu.pull` & `projects.mac-menu.export`; `sync` giờ chỉ push, policy bỏ điều kiện `update()`, đồng bộ với `customer-macusa` #1659 và FE #175.
- **UX sửa thông tin website (PR #643, 31/12, `develop`):** `web-card.blade.php` collapse website profile + chuẩn hoá `web_page_content`; `update.js::syncLoginEndpointsForWebUrl()` chỉ cập nhật `login_url` có hostname trùng `previous-url` hoặc tự thêm `https://{hostname}/mac-login` khi đổi `full_url` (thay ghi đè mọi endpoint).

### 6.11 Dashboard, batch job, log, user/role, module

- Dashboard: project tạo 12 tháng, phân bố package, web down 30 ngày, top web down, timeline down theo giờ/ngày/tuần/tháng/heatmap.
- Batch job: xem `executions` theo trigger; domain expiry, health check, update.
- Activity log + request log (`user_request_logs`, có sanitize query token/password/key).
- User/role/permission: Spatie + role nghiệp vụ `SUPER ADMIN/ADMIN/AM/WEB/TECH`; super admin bypass Gate.
- Module: bật/tắt module qua UI, ghi `modules_statuses.json`.
- Notification: database + Telegram + OneSignal (push theo `uid_{userId}`).

---

## 7. Background jobs & scheduler

Schedule trong `routes/console.php` (timezone `Asia/Ho_Chi_Minh`):

| Command | Tần suất | Việc |
|---------|----------|------|
| `websites:health-check` | mỗi 2 giờ | Check toàn bộ web đủ điều kiện |
| `domain:notify-expiry` | thứ 2, 00:00 | Telegram báo domain sắp hết hạn (group + private AM) |
| `domain:sync-expiry` | hằng ngày 23:59 | WHOIS/API → cập nhật `expiry_date`, provider |
| `websites:discover-contact-urls` | hằng ngày 22:30 | Tìm contact URL và cache |
| `executions:cleanup-website-status-check` | hằng ngày 03:00 | Xoá execution cũ (mặc định 30 ngày) |

### 7.1 Health check

1. `HealthCheckCommand` lấy web eligible, tạo `Execution` trigger `website_status_check`.
2. Dispatch `DispatchWebsiteChecksJob` → check song song bằng HTTP pool.
3. Gọi `https://{domain}/wp-json/v1/site-health` với `auth_key` = Mac Menu license key; timeout 30s; **SSL verify tắt**.
4. Response `success` → web `up`; `result=false` → `is_hacked=true`; lỗi → `down`.
5. Cập nhật `webs.status`, `is_hacked`, có thể `is_updated_form`; ghi kết quả vào `executions.webs` để dashboard/MPM đọc.

### 7.2 Domain expiry

- `domain:sync-expiry` lấy domain sắp hết hạn, gọi API kiểm tra, cập nhật ngày/provider nếu đổi.
- `domain:notify-expiry` nhóm domain theo AM/project, gửi Telegram group và private; ghi execution `domain_expiry_batch`.
- Có command `executions:backfill-health-check-error-messages` để làm sạch message lỗi cURL/HTTP cũ.

### 7.3 Queue

- Queue driver `database`; job AutoUpdate chạy batch/chunk; job health check và notification.
- Deploy phải `php artisan queue:restart` để worker nhận code mới.
- Reverb dùng cho live log AutoUpdate (`BROADCAST_CONNECTION=reverb`).

---

## 8. Auth & phân quyền

- UI web: guard `web` (session), login email/password, `CheckUserStatus` chặn user inactive, `LogUserRequest` ghi request log.
- API extension: `POST /api/loginForExt` → JWT guard `api`, trả token + roles + permissions.
- Role nghiệp vụ: `SUPER ADMIN`, `ADMIN`, `AM`, `WEB`, `TECH`; kết hợp Spatie permission (`wpm.projects.view`, `wpm.projects.edit.all`, `wpm.checkwise.edit.assigned`…).
- `Gate::before` cho SUPER ADMIN bypass toàn bộ.
- Policy: `ProjectPolicy`, `TaskPolicy`; scope private project (`wpm.projects.view.private`).
- API nội bộ thường dùng `auth` session; API cho hệ thống ngoài dùng header tĩnh hoặc JWT.
- Module có thể bị tắt qua `modules_statuses.json`, ảnh hưởng route/menu.

---

## 9. Tích hợp bên ngoài

| Hệ thống | Mục đích | Ghi chú |
|----------|----------|---------|
| **MacCore WordPress API** | health check, get/set info, quick login, plugin update/install, Elementor import/export | endpoint `https://{domain}/wp-json/...` |
| **Mac Menu Engine** | import menu, AI refine/reparse, analytics | `menu-api.kietvh.io.vn`, session cache |
| **templates.macusaone.com** | nguồn template Elementor | TemplateImporter |
| **Telegram Bot** | cảnh báo domain, task, CheckWise, notification | `irazasyed/telegram-bot-sdk` |
| **OneSignal** | push notification cho user | external id `uid_{userId}` |
| **n8n** | webhook review, project update, task review | `N8nHttpClient` + Google Sheet sync |
| **Google API** | export/sync dữ liệu | `google/apiclient` |
| **OneDrive/MPM** | file task, stream file qua MPM | `ONEDRIVE_FILE_BASE_URL` |
| **Reverb** | websocket live log AutoUpdate | Echo client |

---

## 10. API surface

| Nhóm | Prefix | Auth | Mục đích |
|------|--------|------|----------|
| Web UI | `/` | session | Blade screens |
| Nội bộ | `/api/v1/*` | `auth`/`web` | dropdown, datatable, CRUD AJAX, task, domain, web |
| Extension | `/api/loginForExt` | public | lấy JWT cho browser extension |
| WordPress plugin | `/api/v1/websites/check-plugin`, `/api/v1/websites/website-index` | public | plugin/index check |
| CheckWise ext | `/api/v1/websites/check-wise/ext/*` | public (theo domain/URL) | bug/comment từ extension |
| Site check | `/api/v1/websites/site-check/{url}` | public | đọc kết quả QA theo URL |
| ProjectVerifier | `/api/v1/project-verifier/verify` | header `Project-Verifier-Header` | match project |
| TrackingTemplate | `/api/v1/tracking-template/projects` | header `Tracking-Template-Header` | export project/task |
| MenuLicense | `/api/v1/menu-license/*` | public cho WordPress; `web` cho UI | register/validate/license |
| MacMenuImport | `/api/v1/mac-menu/*` | public/engine key | import CSV/Mac Menu Engine |
| Task review | `/api/v1/tasks/review` | `n8n.auth` | nhận review từ n8n |

**Lưu ý:** middleware alias `n8n.auth` được dùng trong route Task nhưng **không tìm thấy đăng ký** trong `bootstrap/app.php`, provider hay module — route này có khả năng lỗi “target class not found” khi gọi.

---

## 11. Môi trường & deploy

### 11.1 Local

```bash
composer install
pnpm install
cp .env.example .env
php artisan key:generate
php artisan migrate
pnpm dev          # Vite
php artisan serve
```

- `.env.example` mặc định `DB_DATABASE=wpm`, nhưng `.env` local hiện tại trỏ `mpm_db`.
- Queue/cache/session dùng `database`; Reverb cần chạy `php artisan reverb:start` nếu test live log.
- Test: `php artisan test`; DB test là SQLite in-memory (khác PostgreSQL ở JSONB/partial index).

### 11.2 Deploy

`.github/workflows/deploy-vps.yml`:

- Trigger push `develop` (dev) / `main` (prod) hoặc `workflow_dispatch`.
- SSH vào VPS, `php artisan down`, `git fetch/reset --hard`, `composer install`, `php artisan optimize:clear`, `pnpm install --frozen-lockfile`, `pnpm build`, `php artisan optimize`, `queue:restart`, reload PHP 8.3 FPM, `php artisan up`.
- **Không chạy migration tự động**; migration phải chạy tay có kiểm soát.
- Workflow in metadata SSH key (length, line count, fingerprint) để debug — không in toàn bộ key nhưng vẫn nên bỏ khi ổn định.
- Không thấy bước chạy test/typecheck trước deploy.

---

## 12. Rủi ro & nợ kỹ thuật

1. **Shared database, hai app cùng ghi.** WPM và MPM cùng đọc/ghi `projects`, `tasks`, `webs`, `executions`; schema đổi ở một app có thể phá app kia. Cần quy ước ownership theo bảng và test tích hợp.
2. **Schema không nằm trong repo WPM.** Phải chạy `mpm-db` migration trước; `db:sync-wpm-schema` được nhắc nhưng không có trong `mpm-db` hiện tại.
3. **Secret hardcode trong config/module.** Ví dụ `Project-Verifier-Header`, `Tracking-Template-Header`, GitHub key Mac Menu, Mac Menu Engine key, n8n token mặc định trong `N8nHttpClient`. Nên chuyển hết sang env và rotate.
4. **Mật khẩu web account lưu plaintext.** `web_accounts.password` là string thường, không cast `encrypted`; DB compromise lộ toàn bộ credential WordPress.
5. **Health check tắt SSL verification** (`verify=false`) và dùng `auth_key` trong payload; nên bật verify và xử lý CA tin cậy.
6. **CheckWise extension API khá mở.** Một số route public chỉ dựa vào `domain`/`full_url`; cần rate limit, ký request hoặc token ngắn hạn.
7. **`n8n.auth` chưa đăng ký.** Route `tasks/review` có thể không gọi được; cần alias/middleware thật hoặc bỏ route.
8. **Task/Automation trùng lặp giữa WPM và MPM.** Cùng bảng nhưng hai codebase executor/notification; dễ lệch hành vi, đặc biệt quiet hours, template, host link.
9. **Test phủ mỏng.** Chủ yếu ProjectVerifier/Task; các luồng AutoUpdate, QuickLogin, health check, domain expiry hầu như không có test end-to-end.
10. **SQLite test khác PostgreSQL.** JSONB, partial index, `ILIKE`, trigram không được test đầy đủ.
11. **README gốc là Laravel boilerplate.** Không mô tả WPM; `AGENTS.md` mới là quy ước code thực tế.
12. **Deploy reset cứng + không migrate.** `git reset --hard` và `php artisan down` có thể gây downtime; migration tay dễ quên.
13. **Module toggle có thể làm mất route/UI.** `modules_statuses.json` là runtime config; tắt sai module ảnh hưởng task/checkwise/plugin.
14. **Dữ liệu nhạy cảm trong URL.** Quick login/license dùng query `auth_key`, có thể lọt log/proxy; cần kiểm tra log masking.

---

## 13. Cập nhật 12-2026 (`main` & `develop`)

| Ngày | PR | Thay đổi |
|------|----|----------|
| 18/12 | #616/#618 | **Push Web Info**: `GET api/websites/{id}/push-web-info/preview`, `POST api/websites/{id}/push-web-info` (`authorize('setInfo', Web::class)`), nút `.btn-push-web-info` + modal so sánh Old/New; `WebInfoValuesMapper` map main location sang 12 field; `PushWebInfoService` gọi `wp-json/v1/get-infor` và `set-infor/jet-engine/options-page` (timeout 60s). FE POST chỉ gửi `_token`, luôn dùng giá trị map từ DB. |
| 18/12 | #617 | Import template: thêm `apply_web_page_content`, `WebPageContentTextIndexMapper` khớp URL → slug → tên (`home`) để thay `data.page.text_index`; project thiếu content → 422. |
| 21/12 | #619/#620 | Chuẩn hoá `email` (`strtolower(trim())`) ở mapper & preview; `booking-link` fallback `tel:{business_phone}` khi trống. |
| 22/12 | #621 | `socialLinksByType()` chỉ lấy social `ACTIVE`; đổi key GMB `google-review-link` → `map-link`; thêm unit test mapper. |
| 23/12 | #622/#623 | `WebInfoValuesMapper::formatBusinessHours()` chuẩn hoá xuống dòng (`\r\n`/`\r`/`\n`) → `<br>` cho `business_hours` khi push lên MacCore (kèm unit test); `project/update.js` đổi `<br>` về xuống dòng ở preview. |

**Rủi ro mới:** `fetchOldWebInfoValues()` tắt TLS verify (`verify => false`); permission UI dùng `wpm.webs.check.info` trong khi endpoint authorize `setInfo`; đổi key `map-link` và loại social inactive có thể làm field cũ trên MacCore không được cập nhật. Chi tiết: [2026-12-23](./mpm_changelog_2026-12-23.md).

---

## 14. Đọc tiếp

- [MPM System Overview](./mpm_system_overview.md) — hệ thống MPM và 4 repo chính
- [MPM Domain Model](./mpm_domain_model.md) — project/task/post/package dùng chung
- [MPM Development Workflow](./mpm_development_workflow.md) — schema, quality gate, deploy
- [MPM Client Portal](./mpm_client_portal.md) — portal khách hàng

Khi tài liệu này khác code trong `E:\www\wpm`, code hiện tại thắng.
