---
id: mpm_changelog_2026-12-30
title: "Nhật ký thay đổi MPM — 2026-12-30"
type: research
status: draft
tags: [mpm, changelog, daily, migration, auto-post, observer, 2026-12-30]
last_updated: 2026-12-30
---

# Nhật ký thay đổi MPM — 2026-12-30

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 30/12 có commit mới trên `customer-macusa`, `mpm-db`, `wpm`; `mpm_fe` chỉ có `04d82bf` (29/12, ghi ở [2026-12-29](./mpm_changelog_2026-12-29.md)), `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm-db` (Schema & migration)

- **PR #156 (`780cd72`, `develop`) — bổ sung migration cho Manual Post V2** (lấp khoảng trống đã cảnh báo từ 28/12):
  - `2026_12_25_160040_create_post_evidences_table.php`: `post_evidences` (`id`, `post_id` FK `posts` cascade, `file_manager_item_id` nullable, timestamps, index `post_id`) — **không có cột `url` và không có `sequence`**, khớp BE #1629/#1630/#1656.
  - `2026_12_25_160042_add_posted_link_to_post_social_table.php`: thêm `post_social.posted_link` (`string(1000) nullable` sau `posted_id`), khớp BE #1629 map link theo platform.
- **PR #159 (`c7a46b9`, `main`) / #157 (`1deaabe` → `02c9768`, `develop`)**: thêm `webs.duplicate_from_web_id` (`bigInteger nullable`) để truy vết website bị duplicate.

## 2. `customer-macusa` (Backend Laravel)

### 2.1 `origin/main` — `3316f1de0` → `b97dbd1cb`

- **#1655 (`e829f90bf`, `0f11c49de`)**: `SocialPostScheduleBuilder`/`SocialAutoPostService` **nhóm lịch auto-post theo account manager** thay vì per-post, giữ các platform của cùng một post **liền nhau** (contiguous) trong schedule; log đổi `managers`/`per_manager` → `groups`/`per_group`.
- **#1658 (`37565d3ff`)**: `Web` gắn `#[ObservedBy([WebsiteObserver::class])]` → **tự tạo bản ghi CheckWise (+ CheckWiseUser theo `project.assignee_id`) trong transaction khi tạo website**; bỏ phương thức `ensureDraftWebsiteForProject()` gọi lúc mua gói WEB MAIN trong `SubscriptionPurchaseService` (#1660 `266c42148`).
- **#1660 (`903105958`)**: `CheckWise` cast `check_step_2` về `array` (cùng `check_step_1`).

### 2.2 `origin/develop` — `dac69f36a` → `f4f6aeeec` (đã merge `main` qua #1654/#1655/#1656/#1658/#1660)

- **#1654 (`c2afca21f`)**: **Nới validate hoá đơn**: `InvoiceLookupService::assertValidInvoiceUrl()` chỉ còn kiểm tra scheme `http|https` + có host (bỏ whitelist `portal.macusaone.com` và pattern `/invoice/{id}`), `PurchaseProjectPackageRequest`/`RenewProjectPackageRequest` thêm rule `url` cho `invoice_link`; cập nhật JS lookup/preview.
- **#1656 (`1987f8efa`)**: **Bỏ `sequence` khỏi `PostEvidence`** (model, factory, `PostEvidenceResource`, test schema) theo migration #156.

## 3. `wpm` — `origin/develop` `1debbcbf` → `99500dd7`

- **#635–#638**: dọn Eventy hooks không dùng, chuyển sang **Blade `@use` / `isModuleEnabled()` / Blade includes**, và **đổi model events sang Observers** (`WebObserver`, `ProjectObserver`, `ShortCutObserver`): `WebObserver::created()` tự tạo CheckWise (trong transaction) + `afterCommit` push license key, `saving()` đồng bộ `state = LIVE` khi `is_web_live`; xoá `WebCreated`/`ProjectAssigneeUpdated` events và listener cũ.
- **#640 (`36e13a9c`, `d0ac3edf`)**: khi duplicate web, **copy profile fields + đồng bộ state `live`** và lưu **`duplicate_from_web_id`** (theo migration `mpm-db` #157/#159).
- `origin/develop` cũng đã merge `origin/main` (#628–#634).

## 6. Bổ sung 30/12 (fetch sau) — chuyển invoice evidence sang API V2 & CheckWise on update

- **`customer-macusa origin/develop` `f4f6aeeec` → `4665cdbf4` · PR #1661 (`88bc13c87`)**: dời route `GET /package/invoices/{invoice}` (`IrisInvoiceEvidenceController::show`, `{leadId}_{documentId}`) từ `Modules/Package/routes/web.php` sang **`Modules/Package/routes/V2/package.php`** trong group `auth:api`: **`GET /api/v2/packages/invoices/{invoice}`** (tên route `packages.invoices.evidence` giữ nguyên). FE gọi PDF hoá đơn IRIS phải đổi sang API V2 kèm Bearer token.
- **`wpm origin/develop` `99500dd7` → `edd695d6` · PR #641 (`80ffb25f`)**: `WebObserver::updated()` cũng gọi `createCheckWise($web)` → **tự tạo bản ghi CheckWise bị thiếu khi cập nhật web cũ** (có guard `checkWise()->exists()` trước khi lấy project/assignee); `wpm origin/main` `2230e3fc` → `65b20660` (#639 merge `develop`, gồm #635–#641).

## 9. Bổ sung 30/12 (fetch sau) — đồng bộ lifecycle với WPM & stream PDF IRIS

### 9.1 `customer-macusa origin/main` — `b97dbd1cb` → `358d7653c` · PR #1662 (`73c273230`)

- **Đồng bộ `WebsiteObserver` với `WebObserver` của WPM:** `saving` đặt `state = WebsiteState::LIVE` khi `is_web_live`; `created` **và `updated`** đều gọi `createCheckWise($website)` (guard `checkWise()->exists()`, transaction, gắn `CheckWiseUser` theo `project.assignee_id`); `Web::checkWise(): HasOne`; kèm `WebsiteObserverTest` + `WebFactory`.
- **`WebsiteLifecycleService` bỏ `resolveWebIdForLiveTask()`**: task `WEBSITE_LIVE_WEBSITE` khi complete giờ **chỉ trả `$currentWebId`**, không còn so khớp `web_live_url` với URL website và không còn ném lỗi bắt duplicate/tạo website trong WPM trước khi complete (khớp chiều gỡ rule của #1624).

### 9.2 `customer-macusa origin/develop` — `4665cdbf4` → `1404decc2` · PR #1663 (`08b79b6c2`, `27c3e1b4a`)

- **Stream PDF hoá đơn IRIS từ upstream** thay vì đọc toàn bộ body: `N8nHttpClient::getStream()` (`withOptions(['stream' => true])`), `IrisInvoicePickerService::pdf()` trả `?StreamInterface`.
- Thay `IrisInvoiceEvidenceController` bằng **`IrisInvoiceEvidenceApiController`** (trong group `auth:api` V2): `show()` → `inline`, thêm **`download()` → `attachment`** tại **`GET /api/v2/packages/invoices/{invoice}/download`**; cả hai trả `StreamedResponse` chunk 8192 byte, `Content-Type: application/pdf`, `Content-Disposition` tên `invoice_{documentId}.pdf`, 404 nếu upstream rỗng.

## 12. Bổ sung 30/12 (fetch sau) — IRIS picker UI, frontend invoice path & folder rewrite

### 12.1 `mpm_fe origin/develop` — `04d82bf` → `2a7bacd` · PR #172 (`Feat/package invoice`)

- **UI chọn hoá đơn IRIS**: thêm `LoadInvoiceModal` (nhập lead URL/ID portal, gọi `useIrisInvoices` + `useIrisInvoiceDetails` batch 4–5 `document_ids`), `InvoiceListRow`, `SelectedIrisInvoiceCard`, `InvoiceEvidenceField` mở rộng, `iris-invoice-format.ts`; tích hợp vào purchase/renew/confirm-all-invoices; thêm `src/app/(public)/projects/invoices/[id]/page.tsx` xem PDF; helper `normalizePortalLeadCrmUrl`, `buildIrisInvoiceEvidencePath('/packages/invoices/{leadId}_{docId}')`, `buildIrisInvoiceViewPath('/projects/invoices/{id}')`; dùng `axiosPrivate.get('/packages/invoices/{id}')` Bearer + `useDownloadPackageInvoicePdf`.
- Thêm tài liệu bàn giao `iris-invoice-picker-api.md` (135 dòng) mô tả luồng list/detail/evidence; **lưu ý tài liệu này vẫn ghi route PDF web `/package/invoices/{invoice}` (`auth` session), đã lỗi thời so với BE #1661/#1663 chuyển sang `/api/v2/packages/invoices/{invoice}` (`auth:api`)**.

### 12.2 `customer-macusa origin/develop` — `1404decc2` → `5b2d5eb97` · PR #1665 (`647c175bd`)

- Thêm `Support\InvoiceLink` + `Rules\ValidInvoiceLink`: **chấp nhận đường dẫn tương đối `/projects/invoices/{id}`** (khớp FE view page) bên cạnh URL đầy đủ; `resolve()` ghép `FrontendUrl::resolve()` khi cần; thay rule `url` ở `PurchaseProjectPackageRequest`, `RenewProjectPackageRequest`, `ConfirmInvoiceRequest`, `UpdateProjectPackageEventRequest`, `AdjustProjectPackageRequest`, `ValidatesRequestGroupPurchaseMeta`; `ProjectPackageResource`/`ProjectPackageHistoryResource` resolve link.

### 12.3 `customer-macusa origin/main` — `358d7653c` → `c33615baa` · PR #1664 (`a5f5d7c83`, `e301fd80b`)

- **Chuẩn hoá tên folder dự án & viết lại URL còn trỏ tên cũ**: `ProjectFolderService::create()` dùng `ProjectFolderNameSanitizer::sanitize($project->full_name)`; `ProjectMarketingPathUrl::extractMismatchedFolderName()`/`rewriteFolderName()`; thêm `PoolImageUrlRewriteService` + `RewritePoolImageUrlsJob` và refactor `PostImageUrlRewriteService`, `ProjectLogoUrlRewriteService`, `RewritePostImageUrlsCommand`, `RewriteProjectLogoUrlCommand`, `RenameProjectFolderJob`, `OneDrivePoolDeltaSyncService` dùng chung logic sanitize/rewrite (kể cả link Canva).

## 15. Bổ sung 30/12 (fetch sau) — phát hành `develop` → `main` 4 repo + permission Mac Menu

### 15.1 Milestone: `develop ⊆ origin/main` trên cả 4 repo

`mpm_fe` #174 (`54f0cdd`), `customer-macusa` #1668 (`65ec04e31`), `mpm-db` #158 (`a80aa2e`), `wpm` #639 (`65b20660`) đã đưa toàn bộ `develop` lên `main` (bao gồm `mpm-db` #155/#156/#157, Manual Post V2, IRIS picker, WPM observers). Các hotfix mới nhất nằm **trên `main`, chưa merge ngược vào `develop`**.

### 15.2 `mpm-db` — `a80aa2e` (`main`) / `4c845f6` (`develop`) · PR #160 (`4c3fc22`)

- Migration `2026_12_30_000000_add_id_and_document_id_to_lead_project_table.php`: thêm **`lead_project.id`** (PK `id()->first()`) và **`document_id` (`string nullable`)** để lưu document hoá đơn IRIS đã gắn với lead/project.

### 15.3 `customer-macusa`

- **#1666 (`345a172b7`)**: `InvoiceLink::RELATIVE_PATH_PATTERN` đổi `/projects/invoices/...` → **`/packages/invoices/...`** (khớp route V2 #1661/#1663).
- **#1667 (`ea78bd20f`) + #1669 (`d577e1bb5`)**: `LeadProjectService::link($leadId, $projectId, $documentId)` lưu/cập nhật `document_id`; `IrisInvoicePickerService::parseInvoiceReference()` trích `(lead_id, document_id)` từ `/packages/invoices/{leadId}_{documentId}`; `linkLead()` truyền `invoiceUrl`, và **`confirmInvoice()` / `updateEvents()`** gọi `linkInvoiceDocument()` khi `invoice_url` thay đổi.
- **#1659 (`5b9585ee0`, `main`)**: thêm permission **`projects.mac-menu.pull`** và **`projects.mac-menu.export`** (`PermissionSeeder`), bỏ điều kiện `update()` khỏi policy: `syncMacMenuToWeb` chỉ cần `SYNC_MAC_MENU` (giữ key `sync` = push only), `syncMacMenuFromWeb` cần `PULL_MAC_MENU`, `exportMacMenuCsv` cần `EXPORT_MAC_MENU`, `listMacMenuWebs` = push OR pull; **cần reseed permission**.

### 15.4 `mpm_fe`

- **#173 (`5f80ffd`, `develop` → `main`)**: thêm trang public `/packages/invoices/[id]` (`usePackageInvoicePdf`, nhúng `<iframe>`), `confirmInvoiceDefaultValues(crmUrl = '')` nhận `crm_url` ban đầu, cập nhật schema confirm/renew.
- **#175 (`6652418`, `main`)**: thêm `PULL_MAC_MENU`/`EXPORT_MAC_MENU` vào `PROJECT_PERMIS`, bọc 4 nút Push/Pull/Edit/Process của `MacMenuTab` bằng `PermissionGuard` tương ứng + export CSV guard `SYNC_MAC_MENU`/`UPDATE_MAC_MENU` từ #166.

### 15.5 `wpm` — `f3053c5b` · PR #642 (`631fd752`, `main`)

- Đồng bộ #1659: thêm `PULL_MAC_MENU`/`EXPORT_MAC_MENU`, policy bỏ `update()` và dùng permission riêng cho push/pull/export, cập nhật UI Mac Menu; kèm `ProjectPolicyMacMenuTest`.

## 18. Bổ sung 30/12 (fetch sau) — cache IRIS invoice 5 phút & đồng bộ hoàn toàn `main`/`develop`

- **`customer-macusa` `65ec04e31` → `82b713765` (`main`) / `0bc03fa86` → `bbe00f5d7` (`develop`) · PR #1670 (`38df4bd0c`), #1671 (merge)**: `IrisInvoicePickerService` **cache danh sách & chi tiết hoá đơn IRIS 5 phút**:
  - `list()` dùng `Cache::remember('package.iris_invoices.{leadId}', 5 phút)`; sau khi có payload gọi `prefetchInvoiceDetails()` qua `defer()` (chạy sau response, guard `Cache::has` + `Cache::lock` 65s, lỗi chỉ log warning, bỏ qua nếu không lấy được lock) để làm nóng cache chi tiết cho toàn bộ `document_id`.
  - `details()` cache theo key `package.iris_invoice_details.{leadId}.{sha256(sorted document_ids)}` (5 phút), dùng `Cache::lock(...)->block(65s)` chống đọi n8n trùng lặp; sắp xếp lại `details` theo đúng thứ tự `document_ids` yêu cầu.
  - Thêm 235 dòng test trong `IrisInvoicePickerTest`. Lưu ý: nếu dùng cache driver không hỗ trợ `Cache::lock` (vd `file`/`array`?), cần cấu hình `database`/`redis` để prefetch & lock hoạt động đúng.
- **`mpm_fe origin/develop` `5f80ffd` → `54f0cdd`**: merge `main` (#171/#175) → **`main` = `develop`**; `customer-macusa` #1671 cũng đưa #1659 vào `develop` → **`main` = `develop`**.

## 21. Bổ sung 30/12 (fetch 31/12) — FE tối ưu lấy chi tiết hoá đơn IRIS

- **`mpm_fe` `54f0cdd` → `fe18f43` (`main`) / `84f6664` (`develop`) · PR #176, #177**:
  - `useIrisInvoiceDetails` đổi từ `createMutation` sang **`createQuery`** (`queryKey: [QUERY_KEY.PROJECT, 'iris-invoice-details']`) để tận dụng React Query cache (khớp cache 5 phút của BE #1670).
  - `LoadInvoiceModal` bỏ vòng lặp `mutateAsync` thủ công + state `detailsById`/`loadingDetailIds`, dùng **`useQueries`** chia `document_ids` thành chunk 4 (`DETAILS_CHUNK_SIZE`), bật dần `index <= activeChunkIndex` sau khi chunk trước `isFetched` (giảm tải n8n, vẫn giữ thứ tự); `InvoiceEvidenceField` thêm nút **"Get invoice"** thay tự mở modal lúc paste; `SelectedIrisInvoiceCard` hiển thị thêm `bill_to`, `invoice_date`/`due_date`/`paid_date`, badge số lượng; `PackageHistorySheet` chỉnh class timeline dot.

## 24. Bổ sung 30/12 (fetch 31/12) — FE polish nhỏ

- `mpm_fe origin/develop` `100f826` → `caa24fe` (`bb7f180`, `caa24fe`): dashboard `SidebarInset` thêm nền `bg-destructive/10` khi `NEXT_PUBLIC_ENV=development`, `PostTab` thêm `bg-card`, `Button` outline dùng `bg-background`, `InvoiceEvidenceField` InputGroup `size="sm"`, comment lại animation chuyển panel của `LoadInvoiceModal` và badge Dev trong `nav-main.tsx`; chỉnh format code. Chưa lên `main`.

## 25. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `d1f68a3` (31/12, #179) | `caa24fe` (30/12) | **Đồng bộ** (`develop ⊆ main`, #178 + polish đã lên `main`) |
| `customer-macusa` | `82b713765` (30/12, #1671) | `bbe00f5d7` (30/12, #1670) | **Đồng bộ** (`develop ⊆ main`, nội dung bằng nhau) |
| `mpm-db` | `a80aa2e` (30/12, #158/#160) | `4c845f6` (30/12, #160) | **`develop ⊆ main`**; nội dung bằng nhau |
| `wpm` | `f3053c5b` (30/12, #642) | `edd695d6` (30/12, #641) | **`develop ⊆ main`**; #642 chưa merge ngược `develop` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 23. Việc tồn đọng

1. **Deploy `mpm-db` #156 trước** khi chạy Manual Post V2 (#1626/#1629/#1630/#1656) và auto-post lưu `posted_link`; sau đó chạy migration `duplicate_from_web_id` (#159) trước khi WPM #640 duplicate web.
2. `customer-macusa` #1658 tự tạo CheckWise khi tạo `Web` → tránh tạo trùng với `websites:sync-missing` của WPM #634 (đã có guard `checkWise()->exists()` trên WPM); kiểm tra `project.assignee_id` tồn tại.
3. Nới invoice link (#1654) → bỏ whitelist host, rà soát SSRF khi `fetchHtml()` gọi URL tuỳ ý; cân nhắc giới hạn host/network nếu môi trường production không tin link người dùng.
4. Merge ngược `main` → `develop` cho `mpm_fe` (#171) và các hotfix còn lại; chốt screen key `projects.info.edit` vs `projects.info.website.edit` giữa `main`/`develop` của `customer-macusa` (#1646).
5. **Breaking route #1661/#1663:** FE/frontend Blade đang tải PDF qua `/package/invoices/{invoice}` (web) phải chuyển sang `GET /api/v2/packages/invoices/{invoice}` (inline) hoặc `.../download` (attachment) với `auth:api`; upstream route web đã bị xoá.
6. #1662 bỏ kiểm tra `web_live_url` khi complete `WEBSITE_LIVE_WEBSITE` → rà soát lại luồng FE/WPM trước khi merge `develop`/`main` của `customer-macusa` để tránh lệch rule giữa 2 nhánh.
7. FE `iris-invoice-picker-api.md` (#172) còn ghi route PDF web cũ → cập nhật tài liệu theo BE #1661/#1663 (`/api/v2/packages/invoices/{invoice}` + `/download`), đồng thời đối chiếu #1665 chấp nhận `/projects/invoices/{id}` với FE view page.
8. #1664 thay đổi tên folder sanitized → chạy job rewrite URL (`RewritePoolImageUrlsJob`, `RewritePostImageUrlsCommand`, `RewriteProjectLogoUrlCommand`) với `--dry-run` trước khi viết lại OneDrive/Canva hàng loạt.
9. **Permission Mac Menu (#1659 FE/WPM/BE + #175 FE):** bắt buộc chạy `PermissionSeeder` để cấp `projects.mac-menu.pull` và `projects.mac-menu.export`; kiểm tra lại role đang dùng `projects.mac-menu.sync` (giờ là push-only) trước deploy.
10. Merge ngược hotfix `main` → `develop` cho `wpm` #642 (FE #175/#177 & BE #1659/#1671 đã xong); kiểm tra `CACHE_DRIVER` hỗ trợ lock (`database`/`redis`) để cache & prefetch IRIS #1670 hoạt động đúng, nếu không `Cache::lock()->block()` có thể không chờ được.

---
[← 2026-12-29](./mpm_changelog_2026-12-29.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
