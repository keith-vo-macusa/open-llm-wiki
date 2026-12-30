---
id: mpm_changelog_2026-12-29
title: "Nhật ký thay đổi MPM — 2026-12-29"
type: research
status: draft
tags: [mpm, changelog, daily, design-system, notification, 2026-12-29]
last_updated: 2026-12-29
---

# Nhật ký thay đổi MPM — 2026-12-29

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Trang ghi commit ngày 29/12: FE #168 (design system), BE #1643/#1644/#1645/#1646, WPM #632/#633; các commit 28/12 phát hiện cùng đợt fetch ghi ở [2026-12-28](./mpm_changelog_2026-12-28.md) mục 19. Nhận định dựa trên `git diff` thực tế.

---

## 1. `mpm_fe` — `c252097` · PR #168 (`Feat/update ds`) · `origin/develop`

Cập nhật design system quy mô lớn (378 file, −848 net dòng); `origin/develop` cũng đã merge `main` qua `d412134` (gồm #163–#167):

- **Design tokens (`globals.css`, `src/shared/ui/*`)**: chuẩn hoá thang radius, xoá biến màu cũ (`--color-foreground-alt`, `--color-body-background`, `--color-border-0..5`, status/ring/brand tokens cũ), thay `.bg-body-background` → `.bg-background`; cập nhật `Badge` bỏ `color`/`variant="secondary"` deprecated sang variant trực tiếp (`revert`/`amber` → `warning`, pending/default chuẩn hoá) trên toàn bộ status badge; cập nhật `Button`, `Input`, `Select`, `Tabs`, `Timeline`, viewers (`pdf-viewer`, `docx-viewer`, `xlsx-viewer`, `csv-viewer`), `xmas-shelf-tree`.
- **Project Info**: `InfoCard` dùng `Card`/`CardHeader`/`CardTitle`/`CardDescription`/`CardAction`/`CardContent`; `LocationInfoSection` bỏ `InfoCard` sang layout trực tiếp; `edit-core-info-schema` bỏ parse `dp_rate_amount` tuỳ biến sang coercion trực tiếp; cập nhật `WebsiteItem`, `website-state-badge`, `project-status-badge`, `package-package-delivery-status-badge`.
- Ảnh hưởng diện rộng tới UI nhưng **không đổi hợp đồng API**.

## 2. `customer-macusa` — `9643dcd8a` · PR #1643 (`2bee852f1`, `e6d44e4e2`) · `origin/develop`

- Thêm `Support\PackageNotificationPolicy` với **`RENEW_PURCHASE_NOTIFY_CUTOFF = '2026-12-25'`** và `PackageNotificationEvent`: **bỏ qua thông báo thay đổi project** cho event `CREATED`/`RENEWED` có `started_at < 2026-12-25` (dữ liệu backfill lịch sử, tránh spam Telegram), còn lại vẫn gửi; áp dụng cả khi gom nhiều event (`shouldNotifyPackageEvents()`).
- PR #1642 (V2 adjust API) và #1640/#1641 ghi ở [2026-12-28](./mpm_changelog_2026-12-28.md) mục 19.3.

## 3. `wpm` — `1a4687b6` · PR #632 (`bf2bd85c`) · `origin/main`

- `Modules/Task/resources/js/edit/index.js`: đổi kiểm tra super admin từ `typeof window.isSuperAdmin === 'function' && window.isSuperAdmin()` sang **`window.TASK_CONFIG?.isSuperAdmin === true`**; bổ sung `isSuperAdmin: auth()->user()?->isSuperAdmin()` vào `TASK_CONFIG` trong `board-panel.blade.php` và `tasks/edit.blade.php`. Chưa merge vào `develop`.

## 4. Bổ sung 29/12 (fetch sau) — khôi phục legacy profile mirror & đổi lại screen key

### 4.1 `customer-macusa origin/main` — `ce58fafc8` → `8ffc1a88d`; `origin/develop` — `9643dcd8a` → `e52c73d2c`

- **#1646 (`99aaa31e7`, `main`)** — `UpdateWebsiteRequest::getScreenKey()` đổi **`projects.info.website.edit` → `projects.info.edit`** (đảo lại #1602 trên `main`; `develop` vẫn dùng `projects.info.website.edit` → **hai nhánh lệch screen key**, cần chốt trước merge).
- **#1644 (`b2ff95028`, `f34870014`; vào cả `main` và `develop` qua #1645)** — **Khôi phục legacy profile mirror**, đảo lại #1608: khi automation cập nhật field thuộc `WebsiteLifecycle::PROFILE_COLUMNS` và task có `web_id`, ghi **cả `projects` lẫn `Web` linked** (thay vì chỉ `Web`); lần ghi vào `Project` được gắn `properties.meta.legacy_profile_mirror = true` qua `ActivityLogContext::META` (`ActivityPropertiesBuilder`) để dọn dữ liệu cũ sau này; `ActionResult` không còn trả `web_id`.
- Thêm `TODO(LEGACY-PROFILE-MIRROR)` trong `WebsiteLifecycle` & executor: khi reader/template không còn đọc `projects.*` thì bỏ bản ghi mirror, xoá giá trị profile thừa trên `projects` và các row `activity_log` có `properties.meta.legacy_profile_mirror = true`; activity log cũ dùng reason `"Update automation from task {id}"` với changed columns giới hạn trong `PROFILE_COLUMNS`.

### 4.2 `wpm origin/main` — `1a4687b6` · PR #633 (`3885e70a`)

- Đồng bộ legacy mirror với BE #1644: `UpdateProjectFieldActionExecutor` ghi lại vào `projects` (gắn `project.activity_meta = ['legacy_profile_mirror' => true]`) **và** `WebsiteLifecycleService::syncProfileField()`; `Project::tapActivity()` đưa `meta` vào `properties` của activity log; `WebsiteLifecycle` thêm TODO dọn dẹp. Chưa merge vào `develop`.

## 7. Bổ sung 29/12 (fetch sau) — `menu_web`, attach customers, `lead_project`

### 7.1 `mpm_fe`

- **`e83b09d` · PR #170 (`b7720c1`, gốc 28/12) · `origin/main`** — Sửa `menu_web` thành **chuỗi thuần**: `ListWebsiteResponse.menu_web: string` (bỏ union `GetPageValue`), `mapWebsiteToWebDesignFormValues()` map `website.menu_web ?? ''` (trước hardcode `''`), `websiteToUpdateWebDesignRequest()` dùng `website.menu_web ?? ''`, `EditWebDesignSheet` gửi `values.menu_web.trim()` thay `serializeProjectField(website.menu_web) || ...`.
- **`6d89769` · PR #169 · `origin/develop`** — Sau khi tạo customer mới trong `FormCallDetailSection`, gọi **`POST /projects/{projectId}/customers`** (`projectService.attachCustomers`, `useAttachCustomers`, `AttachCustomersRequest { customer_ids: number[] }`) để **đính kèm customer vào project**, invalidate `[QUERY_KEY.PROJECT]` và toast lỗi; `NewCustomerModal` chặn `submit` bubble ra form cha (`preventDefault`/`stopPropagation`); `DateField` bỏ `onChange` trùng giá trị;.style lại nền `bg-transparent` → `bg-background` cho input/select/textarea/combobox (sửa tiếp #168).

### 7.2 `mpm-db` — `72d2018` · PR #155 (`a5d2bf6`) · `origin/develop` & `customer-macusa` — `48c589284` · PR #1647 (`00e5452e1`) · `origin/develop`

- Migration `2026_12_29_120000_create_lead_project_table.php`: tạo **bảng pivot `lead_project`** (`lead_id` bigint không FK, `project_id` FK `projects` cascade, timestamps, unique `(lead_id, project_id)`).
- `App\Models\LeadProject` (fillable `lead_id`, `project_id`, cast integer, relation `project()`) và `Project::leadProjects(): HasMany`; `CreatesFullSchema` bổ sung bảng. Chưa lên `origin/main` của cả 2 repo.

## 10. Bổ sung 29/12 (fetch sau) — bulk message selection & grouped event edit

### 10.1 `customer-macusa origin/main` — `8ffc1a88d` → `3316f1de0` · PR #1650 (`f6696239d`)

- `MessageScheduleApiController::getRecipients()` trả thêm **`extraData.all_ids`** (từ `ProjectEligibilityService::getAllProjectIds($filters)` — tất cả project ID thoả filter, không chỉ trang hiện tại), phục vụ chọn tất cả dự án đủ điều kiện.
- `ProjectSettingsBulkService::buildFilteredQuery()` loại project **không có `telegram_group_id`** (`whereNotNull('projects.telegram_group_id')`) khi cập nhật settings hàng loạt.

### 10.2 `customer-macusa origin/develop` — `48c589284` → `28117dee5` · PR #1648 (`bd6e1bd28` … `8d6af7cd1`)

- **Đổi route V1/V2:** `POST /project-package-events/{event}` → **`PATCH /project-package-events`** (`ProjectPackageApiController::updateEvents()`), nhận `event_ids[]` (+ `auto_renew`, `contract_months` và các field cũ), authorize từng event.
- `UpdateProjectPackageEventRequest` bắt `event_ids` `exists`/`distinct`; khi >1 event kiểm tra **`eventsBelongToSameGroup()`**: cùng project, cùng `RENEWED`, cùng `acted_by`, `meta.reason`, `started_at`, `expired_at` → nếu không báo 422 `"The selected package events must belong to the same renewal group."`
- `PackageHistoryEditor::apply()` → **`applyMany()`**: cập nhật atomically toàn bộ event + twin trong 1 transaction, cho phép sửa `auto_renew`/`contract_months` trên period (kiểm tra coherence + `syncScheduledCycles()`), rồi sync project một lần cho mỗi period bị đổi ngày/chu kỳ; UI Blade `edit-package-event-modal` + `purchased-packages-section/index.js` cập nhật theo.

### 10.3 `mpm_fe origin/develop` — `6d89769` → `071794d`

- `ScheduleProjectSelection`: bỏ checkbox tuỳ biến trong `eligibleRecipientColumns`, dùng **`rowSelection`/`onSelectedRowsChange`** của data-table (giữ selection ngoài trang hiện tại khi đổi filter/trang), đổi nút `"Reset to suggested"` → `"Select suggested"` (`selectSuggestedProjects`, icon `SquareMousePointerIcon`); status dùng `ProjectStatusBadge`.
- `PurchaseEvidenceNotes`: chuyển field `crm_url` lên đầu `FieldGroup` trước `InvoiceEvidenceField`; css/i18n nhỏ.

## 13. Bổ sung 29/12 (fetch sau) — IRIS invoice picker & đồng bộ website WPM

### 13.1 `mpm_fe origin/main` — `e83b09d` → `aaeb411` · PR #171 (`ecbca02`)

- `getCurrentCycle()` trong `monthly-confirm/confirm-current-cycle.ts`: thay vòng lặp ngược tìm entry có `project_package_id` bất kỳ, giờ **`cycles.findLast(c => c.project_package_id === projectPackage.id)`** và guard `cycles?.length`/`projectPackageId == null` → lấy đúng chu kỳ của package hiện tại.

### 13.2 `customer-macusa origin/develop` — `28117dee5` → `dac69f36a` · PR #1649/#1651/#1652/#1653

- Thêm **IRIS invoice picker** (`IrisInvoicePickerService`, dùng `N8nHttpClient` tới `https://n8nvietnam.work/webhook` + `portal.macusaone.com/leads/{id}`):
  - `GET /api/v{1,2}/projects/{project}/packages/iris-invoices?crm_url=` → danh sách invoice (`mpm-iris-lead-invoices`, timeout 25s); `POST .../iris-invoice-details` (`mpm-iris-invoice-detail`, timeout 60s); `GET /package/invoices/{invoice}` (web, pattern `{leadId}_{documentId}`) trả PDF qua `mpm-iris-lead-invoice-pdf`; lỗi kết nối/n8n → `PackageException`.
  - `crm_url` được parse lead ID từ link portal; **khi purchase/renew có `crm_url` hợp lệ, `linkLead()` ghi vào bảng `lead_project`** qua `LeadProjectService::link()` (`firstOrCreate`), nối lead ↔ project vừa tạo ở #1647.
  - `PurchaseProjectPackageRequest`/`RenewProjectPackageRequest` thêm rule `crm_url`; `SubscriptionRenewalService` truyền `crmUrl` xuống purchase/renew; kèm 522 dòng test `IrisInvoicePickerTest`.

### 13.3 `wpm origin/main` — `3b4d1415` → `2230e3fc` · PR #634 (`782ba0d6`)

- Thêm `php artisan websites:sync-missing {--ids=} {--all} {--limit=20} {--dry-run}` (`SyncMissingWebsiteDataCommand`): **tạo bản ghi CheckWise còn thiếu** và **push license key Mac Menu còn thiếu** cho `webs` do customer app ghi thẳng vào shared DB (nên không phát `WebCreated` trên WPM); mặc định chỉ xử lý web từ `2026-04-20`, dùng `--all`/`--ids` cho cũ hơn, `--limit` cho số license push.
- `WebCreatedListener` tách logic sang `CheckWiseService::createForWeb()`; `MenuLicenseService`/`WebRepository`/`CheckWiseRepository` bổ sung query & helper.

## 14. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `aaeb411` (29/12, #171) | `071794d` (29/12) | `main` hơn #171, cần merge ngược `develop` |
| `customer-macusa` | `3316f1de0` (29/12, #1650) | `dac69f36a` (29/12, #1653) | **Lệch 2 chiều:** `main` hơn #1646/#1650, `develop` hơn #1640–#1643/#1647/#1648/#1649/#1651–#1653 |
| `mpm-db` | `ba3ebd0` (28/12, #154) | `72d2018` (29/12, #155) | `main` hơn #154 (`held_at`), `develop` hơn #155 (`lead_project`) → cần merge 2 chiều |
| `wpm` | `2230e3fc` (29/12, #634) | `1debbcbf` (25/12, #626) | `main` hơn #628–#634 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 15. Việc tồn đọng

1. `mpm_fe` #168 đổi design token diện rộng → kiểm tra trực quan các màn hình chính (badge, status, InfoCard, LocationInfoSection, viewers) trước deploy; không tự commit file lạ.
2. `customer-macusa` #1642 thêm `PATCH /api/v2/project-packages/{projectPackage}` → cần cập nhật `wiki/mpm_api_v2_reference.md` (đã ghi) và đối chiếu FE/permission; chạy migration `held_at` (`mpm-db` #154) trước deploy #1638/#1639.
3. Với #1643, xác nhận không còn thông báo Telegram cho event renew/purchase cũ trước `2026-12-25`.
4. Merge ngược `main` → `develop` cho `mpm-db` #154 và `wpm` #628–#633; đối chiếu `customer-macusa` `main`/`develop` (#1638/#1639/#1646 vs #1640–#1643) và **chốt screen key `projects.info.edit` vs `projects.info.website.edit`** trước deploy.
5. Legacy profile mirror (#1644/WPM #633) là giải pháp tạm: cần dọn `projects.*` profile thừa và `activity_log` có `properties.meta.legacy_profile_mirror = true` sau khi mọi reader/template chuyển hẳn sang `webs.*`.
6. **Gap FE↔BE:** FE #169 gọi `POST /projects/{projectId}/customers` nhưng trên `customer-macusa develop` mới chỉ có `GET projects/{id}/customers` (route n8n external) và `POST customers` (n8n), **chưa có endpoint attach customers** → phải bổ sung backend hoặc FE sẽ 404/405. `mpm-db` #155 (`lead_project`) cần merge lên `main` và phối hợp BE #1647. **Migration `post_evidences` vẫn chưa có** dù Manual Post V2 (#1626/#1629) đã vào `customer-macusa develop`.
7. **Breaking contract #1648:** route sửa lịch sử gói đổi `POST /project-package-events/{event}` → `PATCH /project-package-events` với `event_ids[]` bắt buộc cùng nhóm renew; mọi client gọi route cũ sẽ 404/405. FE #071794d dùng `all_ids` từ `getRecipients()` (#1650) → cần merge #1650 vào `develop` trước deploy.
8. IRIS invoice picker (#1649–#1653) phụ thuộc n8n `n8nvietnam.work` và `portal.macusaone.com` → cấu hình/kiểm tra quyền truy cập, chạy `--dry-run` với `websites:sync-missing` trên WPM trước khi push license hàng loạt; merge `mpm-db` #155 (`lead_project`) lên `main` để `linkLead()` không lỗi bảng.

## 16. Bổ sung 29/12 (fetch 30/12) — `mpm_fe` `04d82bf`

- `04d82bf` (`style(ui): add plan-glaze animation utility and commented sidebar item`, `origin/develop`): thêm utility animation `plan-glaze` trong `globals.css` và mục sidebar bị comment trong `nav-main.tsx` (chưa kích hoạt).

---

---
[← 2026-12-28](./mpm_changelog_2026-12-28.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
