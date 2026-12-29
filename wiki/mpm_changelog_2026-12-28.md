---
id: mpm_changelog_2026-12-28
title: "Nhật ký thay đổi MPM — 2026-12-28"
type: research
status: draft
tags: [mpm, changelog, daily, automation-rule, website, 2026-12-28]
last_updated: 2026-12-28
---

# Nhật ký thay đổi MPM — 2026-12-28

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 28/12 có commit mới trên `mpm_fe origin/main` (#165/#166), `customer-macusa origin/develop` (#1624) + `origin/main` (#1625), `wpm origin/main` (#630/#631); `mpm-db`, `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm_fe` — `4c3809e` · PR #165 · `origin/main`

- `ComboboxSelect` thêm prop **`wrapText`**: khi bật, label/description của option **xuống dòng thay vì truncate** (trigger vẫn cắt gọn); bổ sung `contentFullWidth` ở các combobox trong form automation rule (`create-task-form`, `update-field-form`, `automation-rule-actions-card`, `automation-rule-conditions-card`) và `size="sm"` ở `update-field-form` để tránh bị cắt/tràn trong sheet hẹp.
- Chưa merge ngược vào `develop`.

## 2. `customer-macusa` — `6193a35a9` · PR #1624 (`7199c75b1`, merge `fix/website-complete-without-web-id`) · `origin/develop`

- **Gỡ yêu cầu chọn `web_id` trước khi complete task website:** bỏ khối `in_array($taskTypeCode, WebsiteLifecycle::TASK_CODES_REQUIRING_WEB_ID, true) && is_null($currentWebId) && hasActiveWebsite()` (và `@throws TaskException`) khỏi `WebsiteLifecycleService::resolveWebIdForCompletion()` → **không còn ném `TaskException('Please select a target website before completing this task.')`**; task vẫn complete với `web_id = null`, website state không bị đổi (test `it_completes_suspend_website_without_selected_web_id`, `it_completes_initial_update_menu_without_selected_web_id` cập nhật theo).
- Đây là **thoái lui có chủ đích** so với rule siết chặt thêm trong #626 (25/12); constant `WebsiteLifecycle::TASK_CODES_REQUIRING_WEB_ID` vẫn còn nhưng không còn được dùng để chặn complete.
- Chưa lên `origin/main`.

## 3. Bổ sung 28/12 — `wpm origin/main` (#630/#631, fetch sau)

- **`98988557` · PR #630 (`055b40ed`)** — Đồng bộ với BE #1624: bỏ check `TASK_CODES_REQUIRING_WEB_ID` + `@throws TaskException` khỏi `WebsiteLifecycleService::resolveWebIdForCompletion()` → **không còn ném lỗi khi complete task website mà chưa chọn `web_id`**; test đổi từ `it_throws_when_requiring_web_id_and_none_selected()` sang `it_returns_null_when_requiring_web_id_and_none_selected()`.
- **`55d9ba6f` · PR #631 (`51659fb6`)** — `MacMenuWordPressClient::exportJson()` dùng `preg_replace('/^(?:\s*\xEF\xBB\xBF)+/', '', $body)` để **xoá một hoặc nhiều UTF-8 BOM** ở đầu response WordPress trước `json_decode()`, tránh lỗi cú pháp JSON với một số site.
- Cả 2 chưa có trên `wpm origin/develop`.

## 4. Bổ sung 28/12 (fetch sau) — Mac Menu CSV & JSON BOM toàn cục

- **`mpm_fe` `4c3809e` → `00cc612` · PR #166 (`4688903`, `9bd33c7`) · `origin/main`**: thêm **Export CSV cho Mac Menu** trong `MenuEditorModal` (chỉ tab Project, có `PermissionGuard [SYNC_MAC_MENU, UPDATE_MAC_MENU]`): `taskService.exportMacMenuCsv()` gọi `POST /projects/{projectId}/mac-menu/export-csv` với `{ mac_menu_content }` để **log lịch sử export**, sau đó `downloadMacMenuRowsCsv()` dùng `papaparse` xuất 17 cột chuẩn (`id`, `category_name`, ..., `category_inside_order`) kèm `\uFEFF` BOM cho Excel, invalidate `[PROJECT,'mac-menu','history']`; thêm `useExportMacMenuCsv`. Chưa merge ngược `develop`.
- **`customer-macusa` `407dd7ae5` → `9cb806844` · PR #1625 (`0affab6e9`, `[skip ci]`) · `origin/main`**: thêm **`JsonBomResponseMiddleware`** đăng ký global qua `Http::globalMiddleware()` trong `AppServiceProvider::boot()` → mọi response HTTP có `Content-Type: application/json` hoặc `*+json` đều bị strip **leading UTF-8 BOM/whitespace** (`/^(?:\xEF\xBB\xBF|[ \t\r\n])+/`), log warning khi có thay đổi và xoá header `Content-Length`; kèm 284 dòng test. Đây là bản **tổng quát** cho fix cục bộ `exportJson()` của WPM #631 (viết bằng Guzzle middleware thay vì chỉ `preg_replace` trong một client). Chưa merge ngược `develop`.

## 7. Bổ sung 28/12 (fetch sau) — Manual Post V2 lên `customer-macusa develop`

- **`customer-macusa` `6193a35a9` → `a282f29d6` · PR #1626 (`416c0e568` gốc 22/12, merge `feat/manual_post` 28/12)** — 44 file, +2033 dòng, module **Manual Post API V2** (từng nằm ở nhánh `origin/feat/manual_post` chưa merge, nay vào `develop`):
  - **Model/enum:** `PostType::Manual = 'manual'`, `ManualPostStatus` (`posted`/`scheduled` tính theo `scheduled_time <= nay`), `App\Models\PostEvidence` (bảng `post_evidences`), `Post::scopeManual()`/`scopeWithoutManual()`/`isManual()`/`manualPostStatus()`/`evidences()`, `ManualPostException`, `ManualPostConstant` (`/Report/Digital`, tối đa 5 evidence × 5 MB, `jpg|jpeg|png|webp`).
  - **Endpoint V2 (`auth:api`):** `GET/POST /api/v2/projects/{projectId}/manual-posts`, `GET/POST/DELETE /api/v2/manual-posts/{id}` (POST để update); `ManualPostResource` (kèm `socials`, `evidences`, `created_by`), `PostEvidenceResource`, `index` trả thêm `manual_counts: {posted, scheduled}`; quyền `Post::index|create|view|update|delete`.
  - **Nghiệp vụ (`ManualPostService`):** mỗi `post_dates` tạo 1 row `posts` `type=manual`, `status=posted`, `post_social.status=success` → **không bao giờ bị auto-post/post-now xử lý** (`SocialAutoPostService::getPosts()` thêm `withoutManual()`, `Modules/Post/.../SocialPostNowService` ném 400 cho manual). Evidence upload vào thư mục `/Report/Digital` qua `FileManagerService`, update thay toàn bộ evidence nếu gửi file mới; create yêu cầu `rows[].{post_dates, social_ids, content, evidences}`, kiểm tra social đã kết nối.
  - **Rủi ro triển khai:** **chưa có migration nào tạo bảng `post_evidences`** trong `mpm-db` lẫn `customer-macusa/database/migrations` (bảng chỉ được tạo trong test `CreatesFullSchema`) → phải bổ sung migration trước khi chạy production, nếu không mọi endpoint manual-post sẽ lỗi bảng không tồn tại.

## 10. Bổ sung 28/12 (fetch sau) — Manual Post V2 đổi sang `platforms` & bỏ cột `url` evidence

- **`customer-macusa` `a282f29d6` → `1a700438a` · PR #1627 + #1629 (`de7bf53e5`, 28/12, `develop`)**:
  - **Đổi hợp đồng request:** `social_ids` → **`platforms`** (`rows[].platforms` khi create, `platforms` khi update; giá trị là `SocialType` như `facebook`/`instagram`), `links` giờ key theo **platform** thay vì `social_id`. `ManualPostService::socialIdsByPlatform()` map platform → social duy nhất ở main location; nếu có >1 social cùng platform ném `ManualPostException::duplicatePlatformSocials()` (422), nếu thiếu ném `socialsNotConnected()`.
  - **Bỏ cột `post_evidences.url`** khỏi model/factory/test schema: `PostEvidenceResource::fileUrl()` sinh URL động từ `fileManagerItem.project.project_folder_id + item.path` qua `Storage::disk('onedrive')->url(...)` → link tự theo rename/move trong File Manager.
  - `ManualPostService extends BaseService`, đổi tên method `createManualPosts()`/`updateManualPost()`/`deleteManualPost()`/`findById()` (scoped `manual()`, id loại khác → 404 `ManualPostException::notFound()`); `reportDigitalFolder()` **tự tạo** `/Report` và `/Report/Digital` nếu thiếu (yêu cầu project có `project_folder_id`).
  - `CreatesFullSchema` bổ sung bảng `file_audit_logs`; test `ManualPostApiControllerTest` mở rộng +256 dòng.

## 13. Bổ sung 28/12 (fetch mới nhất) — tạo sẵn chu kỳ auto-renew & SharePoint evidence

### 13.1 `mpm-db` — `e65cb48` (`main`) / `8b48b6c` (`develop`) · PR #152 (`7b1bfd3`, #153 merge vào develop)

- Migration `2026_12_28_000000_allow_pending_activation_periods_per_subscription.php`: tạo lại index partial **`project_packages_live_period_unique`** trên `(subscription_id)` với điều kiện `WHERE status NOT IN ('superseded', 'pending_activation')` (trước `WHERE status <> 'superseded'`) → **mỗi slot chỉ 1 period "live", nhưng cho phép nhiều period tương lai `pending_activation`** cho hợp đồng auto-renew đã tạo sẵn; `down()` khôi phục điều kiện cũ.

### 13.2 `customer-macusa origin/main` — `fd1d7c36a` · PR #1628 (`cc482fbdd`, `15b6d3a24`) + #1632 (`6df91c074`)

- **Tạo sẵn các chu kỳ hợp đồng auto-renew (`SubscriptionAutoRenewService::ensureScheduledCycles()`):** với MAIN `ACTIVE`, `auto_renew = true`, `contract_months` có giá trị, tạo các row `PENDING_ACTIVATION` cho `cycle_number` từ `current+1` đến `contract_months` (`origin=RENEW`, `is_invoice_confirmed=false`, `started_at`/`expired_at` theo `cycleWindow(anchor, n)`); `missingScheduledCycleNumbers()`, `clearScheduledCycles()`, `shiftScheduledCycles($subscriptionId, $days)`; `catchUpDueCycles()` chỉ chạy khi MAIN `ACTIVE`.
- **Khi auto-renew chạy (`renewCycle()`):** ưu tiên **kích hoạt row `PENDING_ACTIVATION` có sẵn** (`update($attributes)`) thay vì tạo period mới; nếu không có thì fallback tạo như cũ.
- **`ProjectSubscription`** đổi `currentPackage()` loại thêm `PENDING_ACTIVATION`, thêm `scheduledPackages()`, `latestPackage()`, `displayPackage()` (current hoặc latest nếu slot đã đóng); `ProjectPackageOverviewService` lấy current/display qua subscription, thêm **`contract_end_date`** (hạn cuối hợp đồng lấy từ cycle cuối) và gộp `scheduledPackages` vào `cycles_summary` (`PENDING_ACTIVATION` → chưa xác nhận hoá đơn); `ProjectPackageOverviewItemResource` thêm field.
- **Chặn "sống lại" chu kỳ đã huỷ (`15b6d3a24`)** và cập nhật `PackageTransactionRollbackService` (xoá scheduled cycles khi rollback create/transition, bỏ `PENDING_ACTIVATION` khỏi kiểm tra "có period mới hơn", gọi `ensureScheduledCycles()` khi rollback cancel); cập nhật `SubscriptionRenewalService`/`SubscriptionSyncService`/`PackageHoldService`/`docs/subscription-lifecycle.md`.
- **Command backfill:** `php artisan package:backfill-auto-renew-cycles {--project=*} {--dry-run}` (`BackfillAutoRenewCyclesCommand`, lazyById 100) tạo các cycle `PENDING_ACTIVATION` còn thiếu cho hợp đồng cũ; `VerifyPackageDataCommand` bổ sung kiểm tra.
- #1632 (`6df91c074`) dời lookup current/scheduled package sang `ProjectSubscription`. PR #1631 (`20d413383`) merge `main` → `develop`.

### 13.3 `customer-macusa origin/develop` — `baf48f0a5` · PR #1630 (`44da59357`): SharePoint link cho evidence

- `ManualPostResource` trả `evidences` với **`url = $evidence->web_url`** (không còn dùng `PostEvidenceResource`); `PostEvidence::$web_url` là thuộc tính **runtime, không phải cột DB**.
- `ManualPostService::loadEvidenceWebUrls()` gom `storage_id` của `fileManagerItem` theo post, gọi **`OneDriveDriveOperations::batchCreateOrganizationViewLinks()`** 1 batch (có cache), gán link SharePoint vào `$evidence->web_url`; lỗi OneDrive chỉ log warning, không làm fail request. Bỏ eager `evidences.fileManagerItem.project` (chỉ cần `evidences.fileManagerItem`).

## 16. Bổ sung 28/12 (fetch sau) — tinh chỉnh overview & lịch sử auto-renew

- **`customer-macusa` `fd1d7c36a` → `dad782a3a` (`main`) / `20d413383` → `c1a7812fc` (`develop`)** — #1633 (`6688ceb1d`, `62a286719`), #1635 (`77f3642a7`), #1637 (`1bd4efad0`):
  - **`ProjectPackageOverviewItemResource` bỏ 3 field `remaining_days`, `remaining_months`, `progress_percent`** (xoá `calculateProgress()`); **`expired_at` ở overview = `contract_end_date`** (hạn cuối hợp đồng auto-renew) nếu có, nếu không lấy `expired_at` của period; `started_at` dùng `usage_started_at ?? started_at`; vẫn giữ `contract_end_date`, `ended_at`.
  - **`ProjectPackageHistoryResource`**: với event `CREATED`/`RENEWED`/`UPGRADED`/`DOWNGRADED` của cycle 1 thuộc hợp đồng `auto_renew` + `contract_months`, kéo `periodTo = started_at + contract_months` (hiển thị khoảng toàn hợp đồng thay vì 1 kỳ).
  - **`ProjectPackageOverviewService` ẩn event auto-renew khỏi lịch sử** (`meta.auto_renew_cycle = true`, do `SubscriptionAutoRenewService::renewCycle()` gắn) ở `getProjectPackageHistory()`, `historyForSubscription()`, `lineageHistoryEvents()`; test đổi reason mẫu từ `"Auto-renewed package cycle."` sang `"Batch renewal cycle."`.

## 17. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `00cc612` (28/12, #166) | `1e2fcdd` (25/12, #162) | `main` hơn #164/#165/#166, cần merge ngược `develop` |
| `customer-macusa` | `dad782a3a` (28/12, #1637) | `c1a7812fc` (28/12, #1636) | Cần merge 2 chiều: `develop` hơn #1624/#1626/#1629/#1630, `main` hơn #1637 |
| `mpm-db` | `e65cb48` (28/12, #152) | `8b48b6c` (28/12, #153) | **Đồng bộ** (vẫn thiếu migration `post_evidences`) |
| `wpm` | `51659fb6` (28/12, #631) | `1debbcbf` (25/12, #626) | `main` hơn #628/#629/#630/#631, cần merge ngược `develop` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 18. Việc tồn đọng

1. **Bắt buộc:** viết migration tạo bảng `post_evidences` (**không có cột `url`**: `post_id`, `file_manager_item_id`, `sequence`, timestamps) trước khi deploy #1626/#1629; đồng thời đối chiếu FE Manual Post đã dùng payload `rows[].platforms` (không còn `social_ids`) và `links[platform]` chưa.
2. Với OneDrive: `PostEvidenceResource` cần `project_folder_id` và `FileManagerItem.path`; nếu thiếu trả `url = null`. Kiểm tra trùng social cùng platform ở main location (sẽ chặn 422 theo #1629).
3. Đối chiếu #1624 (BE) + #630 (WPM) với FE: nếu UI vẫn bắt chọn website trước khi hoàn thành task thì cần nới lại cho khớp backend (cả 2 repo đã bỏ rule, #626 giờ chỉ còn trong lịch sử).
3. Merge `main` → `develop` cho `mpm_fe` (#164/#165/#166), `customer-macusa` (#1625) và `wpm` (#628/#629/#630/#631); đưa `customer-macusa` #1624/#1626 lên `main` khi chốt.
4. FE #166 gọi `POST /projects/{projectId}/mac-menu/export-csv` — endpoint đã có trên cả `customer-macusa` (`routes/api/v1/project.php`, `Modules/Project/routes/V2/mac-menu.php`) lẫn `wpm` (`routes/api/project.php`); cần đối chiếu base URL/axios client FE đang trỏ tới backend nào để log lịch sử export đúng nơi.
5. **Deploy #1628/#1632 + `mpm-db` #152 theo thứ tự:** chạy migration mở index `project_packages_live_period_unique`, rồi `php artisan package:backfill-auto-renew-cycles --dry-run` trước khi chạy thật (tạo `PENDING_ACTIVATION` cho hợp đồng cũ); đảm bảo mọi code đọc `currentPackage()` / `cycles_summary` / `contract_end_date` đã cập nhật theo mô hình slot. FE cần hiển thị `contract_end_date` và chu kỳ scheduled nếu muốn phản ánh toàn hợp đồng.
6. #1630 (SharePoint evidence link) dùng `batchCreateOrganizationViewLinks()` → cần kiểm tra quyền organization-view của OneDrive/SharePoint và `storage_id` của FileManagerItem; `url = null` nếu thiếu `storage_id`.
7. **Breaking API response #1633/#1637:** FE không còn nhận `remaining_days`/`remaining_months`/`progress_percent` trong package overview; `expired_at` giờ là hạn cuối hợp đồng auto-renew. Cập nhật FE/IOS nếu đang đọc 3 field progress, và kiểm tra lịch sử gói không còn các event `meta.auto_renew_cycle`.

## 19. Bổ sung 28/12 (fetch 29/12) — `held_at`, adjust API V2, doing scope

### 19.1 `mpm-db` — `e65cb48` → `ba3ebd0` · PR #154 (`c0a01ec`) · `origin/main`

- Migration `2026_12_28_000001_add_held_at_to_project_packages_table.php`: thêm `project_packages.held_at` (`dateTime nullable` sau `activated_at`) + **backfill** từ `project_package_events` (`event_type='suspended'`, `occurred_at` mới nhất) cho các row `status='suspended'`, chunk 200; `down()` drop column.

### 19.2 `customer-macusa origin/main` — `dad782a3a` → `ce58fafc8`

- **#1638 (`c00e8a499`)**: `SubscriptionSyncService::deriveProjectStatus()` chỉ trả `DONE` khi **có ít nhất 1 slot ADDON `DONE` và không có slot MAIN nào (mọi trạng thái)**; trước đó chỉ kiểm tra không có MAIN *live* → project có MAIN cancelled/suspended bị thành `DONE` sai.
- **#1639 (`987929fd6`)**: `PackageResolver::resolveItem()` chặn **bonus duration/quantity khi `auto_renew` monthly bật** (`"Bonus is not allowed when auto-renew monthly is enabled."`).
- **`ce58fafc8` (không PR số)**: `PackageHoldService::hold()` ghi `held_at` (từ `startedAt` payload khi adjust hoặc `now()`), `resume()` tính `heldDays`/`heldFromExpired` từ `held_at` thay vì event `SUSPENDED` và xoá `held_at` khi kết thúc hold; `ProjectPackage` fillable/casts thêm `held_at`.

### 19.3 `customer-macusa origin/develop` — `c1a7812fc` → `9643dcd8a` (các PR mới, riêng #1643 ghi ở trang 29/12)

- **#1640 (`8eb70bbe0`, `def9ee503`)**: `Project::scopeDoing()` giờ gồm **`DOING` + `PENDING_PAYMENT`**; `scopeWhereServiceAt()`/`scopeWhereDigitalServiceEnabled()` chuyển từ parse chuỗi `projects.package` sang **kiểm tra `projectSubscriptions` MAIN `ACTIVE`/`PENDING_PAYMENT` theo category** (fallback chuỗi cũ khi chưa có subscription); `SocialAutoPostService` và `GenerateMonthlyAdsPackagesService` dùng `->doing()`.
- **#1641 (`93f6e58ef`)**: resolve project service scopes từ `projectSubscriptions`.
- **#1642 (`c260bb4c1`, `313c8b75b`, `d1d8df80c`, `504b15648`)**: thêm **V2 Adjust Package API** `PATCH /api/v2/project-packages/{projectPackage}` (`AdjustProjectPackageRequest extends BaseApiRequest`, `ProjectPackagePolicy::adjust()` cho admin hoặc có `UPDATE_PROJECT`/`PURCHASE_PROJECT_PACKAGE` + view project): cập nhật `start_date`, `to_expired_at`, `duration_value/unit`, `amount`, `bonus_*`, `cycle_number`, `contract_months`, `auto_renew`, hoá đơn; ghi event **`PackageEventType::ADJUSTED`** kèm `adjusted_fields`, `before`/`after`; `ProjectPackageCycleSyncService` kiểm tra coherence (expiry > start, `auto_renew` bắt buộc `contract_months`, `cycle_number <= contract_months`), tự làm mới `duration_days`, sync scheduled cycles & project.

### 19.4 `mpm_fe origin/main` — `00cc612` → `b756ca6` · PR #167 (`ee0a009`, gốc 28/12)

- Tập trung hằng timezone/format vào `src/shared/constants/timezone.ts` (`API_DATE_TIMEZONE = 'Asia/Ho_Chi_Minh'`, `CENTRAL_TIMEZONE = API_DATE_TIMEZONE`, các format); `formatApiDate()` dùng `in: tz`, `parseApiDate()` dựng `TZDate` nửa đêm theo `API_DATE_TIMEZONE` (tránh lệch UTC); `DatePicker`/`DateTimePicker` thêm prop `timezone`, `disableRule past/future` so sánh chuỗi ngày trong tz; `DateTimeInput` chặn vòng lặp `onChange` do round-trip `TZDate` ↔ local Date; sửa visibility website field trong `EditTaskSheet`.

---
[← 2026-12-27](./mpm_changelog_2026-12-27.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
