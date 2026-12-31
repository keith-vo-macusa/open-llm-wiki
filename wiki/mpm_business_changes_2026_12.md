---
id: mpm_business_changes_2026_12
title: "MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026"
type: research
status: draft
tags: [mpm, business, changelog, release, api, permissions, 2026-12]
last_updated: 2026-12-24
---

# MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026

> **Nguồn:** `git log` + diff của `E:\www\mpm_fe`, `E:\www\customer-macusa`, `E:\www\mpm-db` trong khoảng 2026-12-09 → 2026-12-24, đối chiếu với snapshot 2026-12-08 tại [MPM System Overview](./mpm_system_overview.md), [MPM Domain Model](./mpm_domain_model.md) và [MPM API v2 Reference](./mpm_api_v2_reference.md).
>
> **Mục đích:** giải thích **nghiệp vụ đang chạy ra sao** và **thay đổi gì** theo từng domain, kèm API/permission/command/schema để verify. Nhật ký ngày-by-day nằm ở [Nhật ký thay đổi MPM](./mpm_changelog.md). Cách theo dõi nhánh/release nằm ở [mục Cách follow](./mpm_changelog.md) và [mục 11 của MPM Development Workflow](./mpm_development_workflow.md).

---

## 1. Auth, phiên đăng nhập & cổng khách hàng

### 1.1 Nghiệp vụ gốc (snapshot 12-08)

Nhân sự đăng nhập bằng Microsoft SSO (production) hoặc email/password (dev); backend Passport phát `access_token` (TTL 15 phút prod / 2 phút local) + `refresh_token` (30 ngày) set cookie HttpOnly. Next.js BFF giữ **access token** trong cookie `AUTH_TOKEN_COOKIE_NAME`, middleware gắn `Authorization: Bearer` cho mọi `/api/*` trước khi rewrite sang backend.

### 1.2 Thay đổi trong kỳ

| Thay đổi | Repo / PR | Chi tiết kỹ thuật | Trạng thái |
|----------|-----------|-------------------|------------|
| Đổi nơi lưu token | FE #106 (`1d197c0`), BE #1484 (`e82f1a285`) | Cookie `AUTH_TOKEN_COOKIE_NAME` giờ chứa **refresh_token** (HttpOnly); `access_token` lưu trong Zustand `auth-store`; `axiosPrivate` tự gắn `Bearer`; `middleware.ts` chỉ kiểm tra cookie session, **không còn gắn Bearer**; `rehydrateAuthStore` trả `Promise` (`ba3e999`). Backend xoá `AuthCookie`, ngừng set refresh cookie ở login/refresh/logout/social callback; `RefreshTokenRequest` nhận `refresh_token` trong body (vẫn tạm chấp nhận cookie cũ). | `main` |
| BFF viết lại | FE #106 | `/api/auth/session`, `/api/auth/refresh` (đọc body hoặc cookie, trả `access_token` JSON, xoá cookie khi 400/401/403/422), `/api/auth/clear-session`; refresh single-flight trong tab + Web Locks cross-tab giữ nguyên. | `main` |
| ResponseGet Info URL | BE #1555 → #1558 → #1563 | API get-information trả `FrontendUrl::publicGetInformationForm('/public/get-information/{slug}')`, `ProjectInfoService::firstOrCreateInformationForm` thay `ensureForProjectId` (tránh race). **Chuỗi revert kết thúc ở URL frontend** trên `origin/main`. | `main` |
| Responsive form khách | FE #141 (`78da8aa`) | `PublicGetInfoView`/`GetInfoFormFields` sửa `col-span-full`, `min-w-0`, `break-words`, nút submit full-width trên mobile. | `origin/main`-only, chưa vào `develop` |
| Project Login PIN | BE #1526 (`0d578630d`), #1535/#1536; `mpm-db` #143; FE #145 | `GET/POST /api/v2/projects/{id}/login-pin`, `POST .../reset`, `POST /api/v2/public/{slug}/verify-pin`; PIN 6 số chỉ lưu hash trong `project_login_pins`, trả plain 1 lần; sai quá nhiều lần → khoá (`status`, `failed_attempts`, `locked_at`) + `ProjectLoginPinLockedNotification` (database + Telegram), **HTTP 401** thay 422; Cloudflare Turnstile rút gọn còn kiểm tra `siteverify.success`. `MergeDuplicateProjectsCommand` xử lý gộp PIN (giữ PIN `--keep`, chuyển PIN nếu `--keep` trống). FE #145 thêm dropdown `View`/`Reset Pin` + `ResetPinModal` hiện OTP 6 số và `NEXT_PUBLIC_CLIENTS_URL`. | `develop` |
| Client portal scoped token | BE #1526 (`0dec0609f`, `9f64e6a5f`) | `ProjectClientTokenService` + `ClientPortalAuthMiddleware` (tên cũ `EnsureClientPortalToken`) xác thực màn client live process bằng Bearer token có scope; bỏ `PublicApiController`, chuyển sang `ClientPortalApiController`; `PruneClientPortalTokensCommand`; bảng `project_client_tokens` (`token_hash` unique, `expires_at`, `revoked_at`, IP/UA, chỉ lưu hash). **Breaking** cho client cũ. | `develop` |

### 1.3 Cách verify

- Đăng nhập SSO/password → reload → hết hạn access token → refresh single-flight (1 request, không logout khi 5xx/mạng) → logout xoá cookie.
- Kiểm tra `/api/auth/refresh` nhận `refresh_token` trong body và không còn phụ thuộc `Set-Cookie` từ backend.
- Với PIN: tạo/reset/verify PIN, sai nhiều lần → 401 + khoá + thông báo; gộp project có PIN qua `MergeDuplicateProjectsCommand --dry-run` trước.
- Với client portal: dùng scoped Bearer token, không dùng public URL cũ.

---

## 2. Skills & tự gán task (Auto-assign)

### 2.1 Nghiệp vụ

Mỗi nhân sự có danh sách kỹ năng (`skills`); mỗi loại task có cấu hình kỹ năng yêu cầu và bật/tắt tự gán. Đêm có job gán task chưa có assignee cho người phù hợp, dựa trên danh sách nhân sự online và kỹ năng.

### 2.2 Thay đổi trong kỳ

| Thành phần | Chi tiết | PR / ngày |
|------------|----------|-----------|
| API Skills | `/api/v2/skills` CRUD, `/skills/options`, `PUT /users/{id}/skills`, `PUT /users/skills/bulk`; bảng user hiện cột Skills dạng badge; `USER_PERMIS.UPDATE_SKILLS`. | BE #1470, #1480/#1490–#1492; FE #107/#108/#112 (12-09 → 12-11) |
| Đổi permission | `SKILL_PERMIS`: `skills.*` → `task-skills.*`; thêm `TASK_AUTO_ASSIGN_PERMIS = task-auto-assign-settings.*`, `TaskTypeAutoAssignSettingPolicy`. | FE #108, BE #1471 (12-10) |
| Giao diện cấu hình | `/skills` bị thay bằng `/task-auto-assign-settings` (`TaskAutoAssignSettingsView`, `SkillListPanel`, create/edit sheet). | FE #108 (12-10) |
| Job đêm | `NightlyTaskAutoAssignService` + `OnlineStaffClient` + `public/online-staff.json`; command `task:auto-assign` chạy **21:00 `Asia/Ho_Chi_Minh`**; cache lock `task:auto-assign` + `AutoAssignFailureNotifier`. | BE #1470 (12-09), #1533 (12-16) |
| Cải tiến gán batch | Gom task chưa giao **theo project** để cùng một người sở hữu cả batch; bỏ yêu cầu task phải gắn group, chỉ kiểm tra relation. | BE #1537–#1539 (12-17) |
| Tìm task type | `TaskType::searchByName` tìm theo token từ khóa thay `ILIKE` toàn chuỗi. | BE #1529 (12-15) |
| Contract FE mới | #150 đổi payload create/edit/PATCH từ `{task_type_id, skill_id, is_enabled}` sang `{name, group_id, task_types: [{task_type_id, skill_id}], is_enabled}`; lọc thêm `group_id`/`task_type_id`, bảng hiện cột name/group/task_types/skills, switch update lạc quan. | FE #150 (12-22) |
| Schema | `skills`, `skill_user`, `task_auto_assignments`, `task_type_auto_assign_settings` (12-09) → tái cấu trúc cha-con `task_auto_assign_settings` + `group_id` + `task_auto_assign_setting_id` (12-16). | `mpm-db` #131, #140–#142 |

**Rủi ro schema (chưa xử lý):** migration `2026_12_16_140948` tạo thêm `unique(task_type_id)` toàn cục, mâu thuẫn với mô hình nhiều bộ settings theo parent; PR #142 ném `RuntimeException` nếu `task_type_auto_assign_settings` đã có dòng. Xem [2026-12-16](./mpm_changelog_2026-12-16.md).

---

## 3. Project, Request Group & Website

### 3.1 Nghiệp vụ

Project là thực thể trung tâm, gắn với `request_groups` (yêu cầu tạo nhóm Telegram qua n8n), nhiều `webs`, KPI web/design/SEO. AM/Sales mua gói, duyệt Get Info, cấu hình website và quick login.

### 3.2 Thay đổi trong kỳ

| Nhóm | Chi tiết | PR / ngày |
|------|----------|-----------|
| Liên kết Request Group | Thêm `projects.request_group_id` (không FK/index); `ProjectDetailResource` trả field; `GET /request-groups/{id}/meta` (packages/addons/invoice_link/auto_renew/crm_url); `PurchasePackageSheet` lấy meta theo `request_group_id` thay tìm theo `full_name`; duyệt request group → tạo project, **webhook sau khi transaction commit**, rollback nếu lỗi; nhóm lại route n8n, xoá route tìm theo full name. | `mpm-db` #132; BE #1476/#1479/#1485; FE #110 (12-10) |
| Lọc & hiển thị project | Bỏ `has_seo_service`, thay `has_seo_web_service`/`has_seo_map_service`/`has_pos_service`; thêm `package_ids`, `assignee_ids` (`no_assignee`), `seo_ids` (`no_seo`), `/packages/options` nhận `type`/`search`/`package_category_*`; `ProjectSearchResultResource` thêm `name`, `zipcode`, `package`, `logo_url`; `ProjectSearchCommand` hiển thị `ProjectLogo`. | FE #127 (12-14), #137 (12-15); BE #1521 (12-15), #1509/#1516 (12-14) |
| Start date & SEO owner | `projects.start_date` tính từ **toàn bộ** lịch sử mua + `package:sync-start-date-from-history`; `SeoSyncService` đồng bộ `seo_id` từ `seo_sync_events` + `seo:backfill-project-seo-id`; `EditCoreInfoSheet` nhận `seo_id`/`assignee_id`. | BE #1495 (12-11), #1517 (12-15); FE #105 (12-09) |
| Website API V2 | `GET /api/v2/projects/{id}/websites`, `GET /api/v2/websites/{id}`, `POST /api/v2/websites/{id}/quick-login` → `WebsiteQuickLoginClient` gọi `/api/v1/quick-logins/internal` (WPM), trả `login_url` mở tab mới; `can_quick_login` qua `canAny` + guard `websites.quick-login.admin|tech`; log lần quick-login ra file txt (`WebsiteQuickLoginLogger`); bỏ 2 bản copy `Web` dùng `App\Models\Web`. | BE #1499–#1504; FE #120/#121/#123 (12-10/11) |
| Website design & vòng đời | `webs.state` + cột design (`web_layout`, `color_template`, `content`, `menu_web`) + dual pricing (`dp_rate_unit`, `dp_rate_amount`, `dp_show_web`, `dp_reason`); `WebsiteLifecycleService` gán `web_id` cho task theo lineage (`parent_task_id`/`triggered_by_task_id`); `DomainState`/`DomainStatus`; **draft website** tự tạo khi mua MAIN gói `WEB` hoặc action `create_website_draft` (chỉ `task.created`, bỏ qua `CANCELLED`); UI block websites bị gỡ (#1559), UI chi tiết website #144 vẫn chưa merge. | BE #1509/#1516/#1559; FE #144 (chưa merge); `mpm-db` #134, #137 |
| Bulk settings & export | API cài đặt hàng loạt project; `project:export-overview` (4 sheet Projects/Customers/Users/Logs); `activity-log:clean-noise` (dry-run mặc định). | BE #1452 (12-09), #1525/#1520 (12-15) |
| Chi tiết website & gắn task | FE #144 `WebsiteItem` collapsible + badge domain/state + `WEBSITE_TASK_INTEGRATION.md` (sau xoá ở #153); #146/#149 thêm select `Website` (`web_id`) vào form tạo/sửa task; `ListWebsiteResponse` mở rộng và cho phép `full_url`/`domain_id` null; `mpm-db` #136 (`tasks.web_id`), #139 (design columns + `webs.full_url`/`domain_id` nullable, **không có index `state`**). | FE #144/#146/#149 (12-21), `mpm-db` #136/#139 |

---

## 4. Package, `pending_payment` & Ads Management

### 4.1 Nghiệp vụ gốc

`ProjectSubscription` (slot WEB/SEO/DIGITAL) chứa nhiều kỳ `ProjectPackage`; mua/gia hạn/nâng hạ/hold/huỷ đều ghi `ProjectPackageEvent` append-only. Khi hết hạn, kỳ chuyển `expired` và subscription bị huỷ (`cancelled`).

### 4.2 Thay đổi quan trọng nhất: trạng thái `pending_payment`

Từ 12-11 đến 12-22, hệ thống chuyển sang mô hình **giữ chỗ chờ thanh toán** thay vì huỷ ngay:

```text
active / pending_activation / expired(pending_payment)
   → hold (suspended)  → resume
       ├─ hold từ ACTIVE       →ACTIVE (trừ khi fromExpiredAt < heldSince → PENDING_PAYMENT)
       └─ hold từ EXPIRED      →ProjectPackage = EXPIRED, Subscription = PENDING_PAYMENT
SUSPENDED → PENDING_PAYMENT (transition mới)
```

| Thay đổi | PR / ngày | Trạng thái |
|----------|-----------|------------|
| Thêm `SubscriptionStatus::PENDING_PAYMENT`, `ProjectStatus::PENDING_PAYMENT`; `PackageExpiryService` chuyển slot hết hạn sang `pending_payment` thay `cancelled`; `SubscriptionSyncService` dẫn xuất status/label dự án | BE #1505 (12-11, `develop`) → #1564 (`main`, 12-21); FE `a98be70`/`9236cc1` (12-19) | `main` |
| Schedule `package:cancel-expired` (02:00 hằng ngày): tạm dừng #1506 → **bật lại #1578** để dọn slot `ACTIVE` kẹt/legacy (expire period, slot → `pending_payment`, sync project status; **không gửi AM notification**) | BE #1506 (12-11), #1578 + merge `0a1e142a3` (12-23) | bật trên cả `origin/main` và `origin/develop` |
| Bắt buộc `invoice_link` **hoặc** `invoice_file` khi mua/gia hạn qua API (`required_without`) + feature test | BE #1580 (12-23) | `origin/main` |
| FE hiển thị `PENDING_PAYMENT` cho project & package (badge `special`, i18n `"Pending payment"`) | FE #154 (12-23), merge `3e24401` | `origin/main` + `origin/develop` |
| Xác nhận hoá đơn: mọi user có quyền xem project (kể cả `show-any`) được `confirmInvoice`/`confirmAllInvoices`, không chỉ AM | BE #1581 (12-23) | `origin/main` |
| **Invariant gia hạn & rollback giao dịch gói (25/12):** #1605 anchor `buildCyclesSummary()` theo `id` giảm dần từ period hiện; #1606 cấm `keepExpiredAt` + `autoRenew`, cấm start date trước `started_at` hiện tại, làm rõ error message; #1607 thêm `DELETE /api/v{1,2}/project-package-events/{event}/rollback` (`project_packages.rollback`) chỉ rollback giao dịch cuối (`CREATED`/`RENEWED`/`UPGRADED`/`DOWNGRADED`/`CANCELLED`), xoá/khôi phục period+slot rồi sync project; sửa lịch sử bỏ `event_type`, chặn đổi ngày `SUPERSEDED`, tính lại `duration_days`. | BE #1605/#1606 (25/12), #1607 (25/12) | `main`+`develop` |
| **Nhãn gói & thông báo auto-renew (26–27/12):** #1614/#1616/#1618/#1620 `syncFromActivePackages()` giữ `projects.package` khi hết MAIN active / chỉ còn addon (`hasMainPeriod`/`hasAddonPeriod` từ `$allPackages`, bỏ `everyServiceStopped()`), `renewWithinTransaction()` bỏ `$syncedByChild` → sync 1 lần cuối transaction; #1622 thêm `shouldNotifyProjectChange: false` (auto-renew không queue `SendProjectChangeNotificationJob`), `hold`/`resume` có `sync: false`, đổi event `ProjectStatusSyncedFromPackage` → `ProjectStatusChangedByPackage` + listener `CascadeTasksOnPackageProjectStatusSync` → `CascadeTasksOnProjectStatusChangedByPackage`. | BE #1614/#1616/#1618/#1620/#1622 (26–27/12) | `main`+`develop` |
| **Tạo sẵn chu kỳ auto-renew (28/12):** `mpm-db` #152 nới partial unique index `project_packages_live_period_unique` → `status NOT IN ('superseded','pending_activation')`; BE #1628/#1632 `ensureScheduledCycles()` tạo sẵn `PENDING_ACTIVATION` đến `contract_months`, `renewCycle()` kích hoạt row có sẵn + `meta.auto_renew_cycle=true`, `ProjectSubscription::currentPackage()`/`scheduledPackages()`/`displayPackage()`, overview thêm `contract_end_date` + `cycles_summary` gồm scheduled, chặn hồi sinh chu kỳ đã huỷ, rollback dọn scheduled; command `package:backfill-auto-renew-cycles {--project=*} {--dry-run}`. **#1633/#1637 bỏ `remaining_days`/`remaining_months`/`progress_percent`, `expired_at` overview = `contract_end_date`**, #1635 ẩn event `auto_renew_cycle` khỏi lịch sử, `ProjectPackageHistoryResource` kéo `periodTo` cycle 1 tới hạn hợp đồng. | `mpm-db` #152, BE #1628/#1632/#1633/#1635/#1637 (28/12) | `main`+`develop` |
| **Hold, Adjust API & notification cutoff (28–29/12):** `mpm-db` #154 thêm `project_packages.held_at` + backfill từ event `suspended`; BE #1638 `DONE` chỉ khi có ADDON `DONE` và không có MAIN slot nào, #1639 chặn bonus khi `auto_renew` monthly, hold/resume dùng `held_at`; #1640 `Project::scopeDoing()` = `DOING`+`PENDING_PAYMENT`, `scopeWhereServiceAt()` check `projectSubscriptions` MAIN theo category (fallback chuỗi package); #1642 `PATCH /api/v2/project-packages/{projectPackage}` + event `ADJUSTED` + `ProjectPackageCycleSyncService`; #1643 `PackageNotificationPolicy` bỏ thông báo `CREATED`/`RENEWED` có `started_at < 2026-12-25`. FE #167 tập trung timezone/date-fns, #168 update design token/badge/InfoCard. | `mpm-db` #154, BE #1638–#1643, FE #167/#168 (28–29/12) | `main`+`develop` (BE #1640–#1643 chỉ `develop`) |
| **`lead_project` & Activity customer attach (29/12):** `mpm-db` #155 + BE #1647 thêm bảng pivot `lead_project` (`lead_id`, `project_id` FK cascade, unique `(lead_id, project_id)`), `LeadProject`, `Project::leadProjects()`. FE #169 gọi `POST /projects/{id}/customers` sau khi tạo customer trong `NewCustomerModal` của form Activity (**endpoint backend chưa có**); FE #170 sửa `menu_web` thành `string` thuần trong `ListWebsiteResponse`/form. | `mpm-db` #155, BE #1647, FE #169/#170 (29/12) | `develop` (FE #170 `main`) |
| **Grouped event edit & bulk-message `all_ids` (29/12):** BE #1648 đổi `POST /project-package-events/{event}` → `PATCH /project-package-events` (`event_ids[]` cùng nhóm `RENEWED`, cùng project/actor/reason/ngày; sửa `auto_renew`, `contract_months` + `PackageHistoryEditor::applyMany()` atomically + `syncScheduledCycles()`); BE #1650 `getRecipients()` trả `all_ids`, `ProjectSettingsBulkService` loại dự án không có `telegram_group_id`; FE dùng `rowSelection` + "Select suggested". | BE #1648 (`develop`), #1650 (`main`), FE `071794d` (`develop`) | 29/12 |
| **IRIS invoice picker & lead link (29/12, #1649–#1653 `develop`):** `IrisInvoicePickerService` gọi n8n `n8nvietnam.work` (`mpm-iris-lead-invoices`, `mpm-iris-invoice-detail`, `mpm-iris-lead-invoice-pdf`) theo `crm_url` (`portal.macusaone.com/leads/{id}`); API V1/V2 `GET .../iris-invoices`, `POST .../iris-invoice-details`, web `GET /package/invoices/{leadId}_{documentId}`; purchase/renew có `crm_url` → `LeadProjectService::link()` ghi `lead_project`; FE #171 `getCurrentCycle()` khớp `projectPackage.id`. WPM #634 `websites:sync-missing` tạo CheckWise & push licensekey cho web do customer app ghi thẳng DB. | BE #1649/#1651–#1653, FE #171, WPM #634 (29/12) | `develop` (BE/FE), `main` (WPM/FE #171) |
| **Auto-post, invoice URL & CheckWise observer (30/12):** BE #1655 `SocialPostScheduleBuilder` nhóm lịch auto-post theo account manager + giữ platform của cùng post liền nhau; #1654/#1665/#1666 `InvoiceLookupService` chấp nhận mọi URL `http|https` (bỏ whitelist portal, **rủi ro SSRF**) và `InvoiceLink`/`ValidInvoiceLink` chấp nhận path `/packages/invoices/{leadId}_{docId}`; #1658/#1662 `Web` gắn `WebsiteObserver` tự tạo `CheckWise` + `CheckWiseUser` lúc `created`/`updated`, set `state=LIVE` khi `is_web_live`, bỏ tự tạo draft website khi mua gói WEB MAIN và bỏ check `web_live_url` khi complete `WEBSITE_LIVE_WEBSITE`; #1660 cast `check_step_2` → array; #1661/#1663 chuyển PDF IRIS sang API V2 stream (`inline`/`download`) và FE #172/#173 thêm UI picker + trang public PDF; #1667/#1669 lưu `document_id` vào `lead_project`; #1664 chuẩn hoá folder name sanitize + rewrite URL OneDrive/Canva. `mpm-db` #156 bổ sung `post_evidences` + `post_social.posted_link`, #157/#159 thêm `webs.duplicate_from_web_id`, #160 thêm `lead_project.id` + `document_id`; WPM #635–#641 chuyển model events sang `WebObserver`/`ProjectObserver`/`ShortCutObserver`, xoá Eventy hooks, duplicate web copy profile + state. **#174 (FE)/#1668 (BE)/#158 (DB)/#639 (WPM) đưa `develop` → `main`; #175 (FE)/#1659 (BE)/#642 (WPM) tách permission `projects.mac-menu.pull` & `projects.mac-menu.export` (`sync` = push-only), cần `PermissionSeeder`; #1670 cache danh sách & chi tiết IRIS 5 phút + prefetch `defer()` + `Cache::lock` 65s (cần cache driver hỗ trợ lock); FE #176/#177 chuyển `useIrisInvoiceDetails` sang `createQuery` + `useQueries` chunk 4 bật dần, thêm nút "Get invoice" và hiển thị `bill_to`/`invoice_date`/`due_date`/`paid_date`.** | BE #1654–#1671, FE #172/#173/#175/#176/#177, `mpm-db` #156–#160, WPM #635–#642 (30/12) | `develop ⊆ main` cả 4 repo; `main` = `develop` trên FE/BE/DB (WPM #642 mới trên `main`) |
| Link expiry Telegram trỏ về frontend | BE #1493 (12-11) | `main` |
| **Gom thông báo thay đổi project sau commit (25/12):** `NotifyProjectChangeJob` → `SendProjectChangeNotificationJob` + `ProjectChangeNotificationCollector` (`scoped`, `DB::afterCommit`/`afterRollBack`); status đổi → 1 notice toàn dự án, cùng status → gộp dịch vụ `web`/`digital`/`seo`; `ProjectStatus::label()` đổi nhãn `CANCELLED` → `"Cancel"`; `ProjectAccountManagerToken::UNASSIGNED_NAMES` (`unkown am`, `unknown am`); #1600 chỉ link mã dự án `(<a>Mã: {id}</a>)`, tên dự án in đậm không link | BE #1599/#1600 (25/12, `develop`) | `develop` |
| `start_date` từ toàn bộ lịch sử mua | BE #1495 (12-11) | `main` |
| Cho phép hold ở `ACTIVE`/`PENDING_ACTIVATION`/`EXPIRED`; mở `SUSPENDED → PENDING_PAYMENT` | BE #1571 (12-22) | `main` |
| Resume từ `EXPIRED` giữ `EXPIRED` + subscription `PENDING_PAYMENT`; mở rộng phát hiện `heldFromExpired` | BE #1572/#1573 (12-22) | `origin/main` (local `main` thiếu) |
| Expire slot mới có start date quá khứ khi renew + nới `keepExpiredAt` (không còn throw 400 nếu renew sau hạn) | BE #1574 `25ac77572` (12-22) | `main` + `develop` |
| Expire **toàn bộ** period backdated sau renew (không chỉ slot mới); project/subscription → `PENDING_PAYMENT`; `cancelExpiredSlot()` chỉ đóng slot khi mọi period hết hạn | BE #1577 `b966719a1` (12-23) | `main` + `develop` |
| Command xoá dữ liệu `package:delete-project-packages --projectId=` (xoá period/event/subscription trong transaction) | BE #1564 (12-21) | `main` — **nguy hiểm, backup trước** |

### 4.3 Ads Management (mới)

- **Nghiệp vụ:** theo dõi và phân phối gói quảng cáo (`project_ads_packages`) theo tháng chạy (`running_month`), gán Performance, đánh dấu `new/doing/done/skip`, lý do skip, cảnh báo lệch gói DIGITAL, export/import Excel.
- **BE #1534 (12-17, `develop`):** `/api/v2/ads-management` (index/store/show/update, `/dashboard` KPI + pacing banner, `/dashboard/block-reasons`, `/package-distribution`, `/setup-staff`, `/account-manager-progress`, `/package-warning`, `/skip-reasons`, `/assign-performance`, `/export`, `/import`); enum `AdsPackageStatus`, `AdsPackageSkipReason`, `AdsPackageSkipSource`.
- **FE #143 (12-21, `develop`):** 2 trang `/ads-management`, `/ads-management/dashboard`, 13 endpoint trong `adsService`, `ADS_MANAGEMENT_PERMIS` (`index`/`create`/`update`), `FilterOption.icon` nhận `ReactNode`, 33 key i18n.
- **`mpm-db` #144 (12-17, `develop`):** bảng `project_ads_packages` (`restrictOnDelete` với projects/packages, unique `(project_id, package_id, running_month)`, `running_month` kiểu `date` → cần chuẩn hoá ngày đầu tháng).
- **12-21 FE #148:** đổi `/ads-management/package-warning` → `/package-warnings`, gom cảnh báo vào `PackageWarningSheet`, `PackageDistribution` sang Recharts, `EditAdsPackageDialog` tự fetch detail, `AssignPerformanceRequest` chỉ giữ `items[]`.
- **12-22 (#1566):** bắt buộc `link_set_ads` khi chuyển gói sang `done`; `ads_package_not_run` tính theo `link_set_ads` trống thay theo status.
- **12-23 BE #1575:** `POST /api/v2/ads-management` **bỏ `package_id`** khỏi request, service tự lấy gói MAIN/DIGITAL `ACTIVE`/`PENDING_ACTIVATION` (422 nếu thiếu); **bỏ `projectAccessibleRule()` (`can('view', $project)`)** → rủi ro scope; nới `link_set_ads` thành `url`; cảnh báo lệch gói kèm `project->full_name`.
- **12-23 BE #1576:** command `project:generate-monthly-ads-packages {--month=YYYY-MM}` + schedule `monthlyOn(1, '00:00')` `Asia/Ho_Chi_Minh` tự tạo row `NEW` cho mọi project `doing` có digital service (ký tự thứ 2 của package ≠ `'0'`), lấy `package_id` từ subscription active hoặc `PackageLabelMatcherService`, bỏ trùng `(project_id, package_id, running_month)`, chunk 200 trong transaction, log `generate_monthly_ads_packages.log`.
- **12-24 BE #1589 + FE #155:** resolve gói đổi từ subscription/`PackageLabelMatcherService` sang **`project->digitalPackageLetter()` khớp `code` gói MAIN/DIGITAL `is_active` trong catalog** (`PackageService::getActiveMainByCode`), yêu cầu `has_digital_service`; job mở rộng `DOING` + `PENDING_PAYMENT`, tối đa **1 row/project/tháng** (log `no_digital_package_for_code`). FE create bỏ `package_id`, edit bắt buộc URL `link_set_ads` khi `DONE`, bỏ filter `project_id`.
- **12-24 BE #1587/#1595 + `mpm-db` #148/#150 + FE #156/#157:** `task_types.show_website` boolean default `false` (**đổi từ `hide_website` với giá trị đảo `NOT hide_website`**) + `extra_fields.*.width` (`nullable|integer|min:0`) trên API V1/V2 & `form-config`; FE #157 thêm lưới 4 cột, `extra_fields[].show_process` (`MAC_MENU`), `Mention` token picker, toggle website (điều kiện create/edit đang ngược nhau); #156 `MultiplePostsGrid` giữ xuống dòng Excel (`pre-wrap`) và sửa lệch cột copy/paste. FE #158 lọc user chọn Performance theo `roles[]=PERFORMANCE&group=PERFORMANCE`.
- **12-24 BE #1586/#1591 + `mpm-db` #149 + #1602/#1608 (25/12):** thêm `webs.web_page_content` (JSON nullable) + `PATCH /api/v2/websites/{id}` (`color_template`, `web_layout`, `menu_web`, `content`, `web_page_content`, **#1608 thêm `dp_show_web` boolean & `dp_reason` ≤1000**), `WebsiteLifecycle` carry-over/PROFILE columns thêm `web_page_content`, `Web` dùng `ActivityLogTrait` + `ProjectHistoryFieldMap::SUBJECT_WEB`, command `website:backfill-web-page-content` copy từ `projects.web_page_content` sang website `is_main` (dry-run mặc định). **#1602:** màn hình permission tách sang `projects.info.website.edit` (FieldPermissionSeeder), 5 field website bị xoá khỏi `UpdateProjectRequest` V2 + legacy → chỉ update qua `PATCH /api/v2/websites/{id}` (**#1646 đã đảo `getScreenKey()` về `projects.info.edit` trên `main`, `develop` vẫn giữ `projects.info.website.edit`**); ~~#1608 chỉ ghi `Web`~~ → **#1644 (BE) + #633 (WPM) khôi phục legacy profile mirror**: automation ghi cả `projects` lẫn `Web`, gắn `properties.meta.legacy_profile_mirror = true` trên activity log của `Project` để dọn dẹp sau.
- **12-24 BE #1592:** helper `uperSnakeCaseString()` chuẩn hoá tên role về `UPPER_SNAKE_CASE`; `StoreRoleRequest`/`RoleService` chặn trùng canonical (kể cả seed có dấu cách) và bảo vệ role `SUPER_ADMIN` (403).
- **12-24 BE #1593 (`main`, merge `develop`):** `SubscriptionSyncService::deriveProjectDates()` tính `end_date` = expiry sớm nhất của slot còn chạy, hoặc ends muộn nhất của slot `PENDING_PAYMENT` + slot đã đóng khi không còn slot chạy; sửa `end_date` bị cũ khi slot expired chuyển `pending_payment`.
- **Trùng lặp:** nhánh `feature/ads-package` (`63b4c36`) là prototype khác service/permission (`IMPORT`/`EXPORT`) — không merge nhầm.

---

## 5. Task, Reasons & Automation

### 5.1 Nghiệp vụ

Task thuộc project, do `task_type` định nghĩa form động (`extra_fields`) + deadline mặc định; thay đổi deadline phải có lý do; Automation Rule chạy trigger → điều kiện → action (tạo task, gửi Telegram, cập nhật field, tạo website draft…), có chống chạy trùng và chống self-loop.

### 5.2 Thay đổi trong kỳ

| Nhóm | Chi tiết | PR / ngày |
|------|----------|-----------|
| Deadline mặc định | `default_deadline_days` không còn ép `1` khi sửa task type (#117); khi tạo task dùng `addBusinessDaysInApiTimezone` (Thứ 2–6, UTC+7, rơi cuối tuần dời Thứ 2) (#124); command `tasks:update-deadline` tính lại theo lịch sử + `--dry-run`/`--export` (#1453). | FE 12-11, BE 12-09 |
| Lý do đổi deadline & Reason Management | Lưu `deadline_reason_id` + `deadline_change_reason` trên `tasks`; `/task-deadline-reasons` → gom chung với priority thành `/task-reasons` (`ReasonType.PRIORITY`/`DEADLINE`, `requires_note`); `DELETE /task-reasons/{id}` bỏ param `type`; route FE `/priority-reasons` → `/reasons`; `DeadlineHistoryPopover`, `ChangeReasonDialog`; seeder `Other` + `TaskDeadlineReasonByTaskTypeSeeder`; `task:backfill-deadline-change-reason`; `deadline_history` trả `deadline_reason_id` riêng từng dòng, `reason` là chuỗi tên, chuẩn hoá timezone app. | BE #1530/#1532/#1540/#1550/#1551–#1557; FE #139/#142; `mpm-db` #138 (12-16 → 12-19) |
| Trigger `task.created` | Event `TaskCreated` + `RunTaskCreatedAutomations` (`ShouldQueueAfterCommit` + project lock) + `AutomationEngine::handleTaskCreated`; chặn self-loop (`create_task` cùng task type), chặn `OR` kết hợp `CREATE_TASK`, cấm `TRIGGER_TASK_OUTPUT`; FE `TemplateVariableTextarea` autocomplete biến `{{...}}`. **Chuỗi revert #134→#135→#136: net effect bật**, kèm fix i18n key không chấm và sửa thay thế token giữa placeholder. | BE #1515 (12-14), #1545/#1547; FE #134–#136 |
| Manual Post V2 (28–30/12, #1626/#1629/#1630/#1656) | `PostType::Manual = 'manual'`, `ManualPostStatus` (`posted` nếu `scheduled_time <= nay`, else `scheduled`), bảng `post_evidences` (**không có cột `url`/`sequence`**, migration `mpm-db` #156 ngày 30/12) + `post_social.posted_link`, API V2 `GET/POST /api/v2/projects/{projectId}/manual-posts` + `GET/POST/DELETE /api/v2/manual-posts/{id}`, `ManualPostResource`, `manual_counts` (`posted`/`scheduled`). **#1629 đổi `social_ids` → `platforms`, `links[social_id]` → `links[platform]`**, tự tạo `/Report` + `/Report/Digital`, 422 nếu trùng social cùng platform; **#1630** `evidences[].url` lấy từ **SharePoint organization view link** sinh batch (`OneDriveDriveOperations::batchCreateOrganizationViewLinks()`, runtime `$web_url`, lỗi chỉ log warning); `ManualPostService` tạo 1 post/ngày `status=posted`, `post_social.status=success`, evidence ≤5 ảnh ≤5MB (`jpg/jpeg/png/webp`); `SocialAutoPostService` dùng `withoutManual()`, `SocialPostNowService` chặn 400. | BE #1626/#1629/#1630/#1656, `mpm-db` #156 |
| Automation khác | Nhóm điều kiện search với filter `status`, đổi action `list` → `index` (#1497); expose biến `task_type` trong `AutomationContext` (#1474); action `create_website_draft` chỉ cho `task.created` (#1559); Telegram hỗ trợ forum topic `message_thread_id` (#1518). | 12-10 → 12-19 |
| Extra field `get_page` & token (25/12) | `extra_field.default` có thể là `{{...}}` → `getPageFromProjectTemplate()` khớp `templateVariables` rồi normalize `{ pages }`; thêm `isEmptyGetPageValue()`; bổ sung 4 token `{{project.main_location.socials.facebooks|instagrams|gmbs|yelps}}`; form-task nhận diện object có `pages`. | FE `dec587c` (25/12, `develop`) |
| `create_website_draft` automation (25/12 → 28/12) | Action `create_website_draft` chỉ dùng với trigger `task.created` (FE #159 lọc/xoá action khi đổi trigger; WPM executor gọi `WebsiteLifecycleService::ensureDraftWebsiteForTask()`); WPM #626 thêm `WebsiteState`, `WebsiteLifecycleService` (draft→build→live, inherited `web_id`, sync profile/dual price), `GET /api/v1/projects/{project}/websites`, `TaskException` → 400. **BE #1624 (28/12, `develop`) gỡ rule "bắt buộc chọn website trước complete"** (`TASK_CODES_REQUIRING_WEB_ID` không còn chặn), `#1613`/WPM `#629` gỡ hydrate draft từ `projects`. | FE #159, WPM #626/#629, BE #1613/#1624 |
| FE Web Design theo từng website (25/12) | **#160:** `EditWebDesignSheet` + layout modal + `WebsiteItem` gọi `PATCH /api/v2/websites/{id}` (`useUpdateWebsite`, conflict modal, invalidate `[PROJECT,'websites']`); bỏ `domain_url`/`web_demo_url`/`web_live_url` khỏi `WEB_DESIGN_FIELDS`/schema/type; `ListWebsiteResponse` mở rộng đủ field website; thêm nút "Open all pages" cho `web_page_content` và hiển thị `dp_rate_amount` cạnh `dp_show_web`; **#164 (`main`)** badge Web URL theo `is_web_live`; **#165 (`main`)** `wrapText` combobox form automation. | FE #160/#164/#165 (25–28/12, `main`) |
| Mac Menu CSV & JSON BOM (28/12) | **FE #166 (`main`):** Export CSV trong `MenuEditorModal` (tab Project, guard `SYNC_MAC_MENU`/`UPDATE_MAC_MENU`) gọi `POST /projects/{id}/mac-menu/export-csv` để log rồi Papa.unparse 17 cột + BOM `\uFEFF` tải file; **BE #1625 (`main`):** `JsonBomResponseMiddleware` (`Http::globalMiddleware()`) strip BOM/whitespace đầu mọi response `application/json`/`*+json` + log warning (tổng quát hoá fix cục bộ WPM #631). | FE #166, BE #1625 (28/12, `main`) |
| Command migrate legacy design (25/12) | **BE #1612 (`main`):** `php artisan website:copy-project-design-to-main [--dry-run] [--only-empty] [--project=] [--chunk=200]` copy 7 field (`color_template`, `web_layout`, `menu_web`, `content`, `web_page_content`, `dp_show_web`, `dp_reason`) từ `projects` sang `webs.is_main = true` qua `WebsiteService::update()`; bỏ nguồn `null`, chỉ update field khác nhau, không xoá/sửa `projects`. | BE #1612 (25/12, `main`) |
| Task khác | Bulk reassign `/tasks/bulk-reassign`, Task Point `/task-points` (#106); filter đa giá trị có checkbox/avatar, tab `pending`, lịch sử hiện `reason` (#107); tab Pool tôn trọng `pool_assignment` (#113); `tab` khác `all` vào query đếm task + sửa default extra-field sau `reset()` (#138); custom field types mới (#1522); `taskMediaSyncService->syncFromUpdatePayload()` khôi phục media sync khi update (#1567). | 12-09 → 12-22 |

---

## 6. Activity / Call Summary & OneDrive share

### 6.1 Nghiệp vụ Activity/Call Summary

Ghi nhận từng cuộc gọi/tương tác với khách hàng theo project: ngày/giờ, nền tảng, thời lượng, dịch vụ, trạng thái báo cáo, tóm tắt nội bộ, recap khách, cảm xúc, lịch hẹn gọi lại, file ghi âm/transcript; hỗ trợ tính giờ địa phương theo zipcode của khách và gửi recap cho khách.

| Thành phần | Chi tiết | PR / ngày |
|------------|----------|-----------|
| Schema | Bảng `activities` (FK `project_id` cascade, `caller_id`/`created_by`/`customer_id` restrict, 4 index) + `activity_services` (2 index) + `activities.transcript_text` (`longText nullable`); `tasks.web_id` **đã merge** vào `develop` (#136). | `mpm-db` #137 (12-14), #147 (12-22), #136 (12-19) |
| API BE | Module Activity V2 (45 file): `/api/v2/projects/{projectId}/activities`, `ActivityApiController`/`ActivityService`/`ActivityResource`, `UsZipTimezoneLookup`; cho phép dán `transcript_text` (#1531) rồi lưu thẳng vào `activities.transcript_text` (#1565); payload `recording`/`transcript` gồm `name`/`mime_type`/`url`/`download_url`, bỏ endpoint `POST .../callback` và `POST .../files` (#1560); `attachFileViewUrls()` lấy SharePoint view URL qua Graph (lỗi chỉ log warning). | BE #1513, #1531, #1560, #1565, #1568–#1570 |
| FE | Module Activity/Call Summary (65 file, ~4.900 dòng): `/projects/{id}/activities`, `customer-recap/send`, tab `activity-list` → đổi nhãn `Call Summary`, `ActivityListTable`, `ScheduleSheet`, `@lakeshoretim/zip-to-timezone`, 82 key i18n. | FE #140/#142 (12-19) |
| FE form edit & validation | #151–#153: submit edit qua `POST` multipart `_method: PATCH` + `action: 'report'`; tách mode validate `schedule` / `report`; hiện đồng thời file + `transcript_text`; preview audio/video/text, nút `Save and send recap`, map lỗi 422 file. **#155 thay thế hợp đồng này:** create/edit gửi JSON, edit dùng `PATCH`, `variant: 'create'` chỉ bắt buộc `services` + `call_result` trên form tạo chính, `ScheduleSheet` dùng `variant: 'schedule'`. | FE #151–#153 (12-22), #155 (12-24) |
| BE media library & permissions | #1582 chuyển recording/transcript từ File Manager item sang **Spatie Media Library** (`ActivityFileKind`, `ActivityMediaResource`, `ActivityMediaPathGenerator`, `PendingMediaPathGenerator`), thêm `POST /api/v2/projects/{projectId}/activities/files`, gắn `media_ids` lúc create/update, 4 permission `activities.index|create|show|update`; #1583/#1584 thêm caller avatar qua `UserAvatarResource`; #1585 bỏ `confirm_remove_services` (xoá dịch vụ có nội dung tự động khi bị bỏ khỏi payload). | BE #1582–#1585 (12-23, `develop`) |
| FE media upload & customer | **#155:** `recording_media_ids`/`transcript_media_ids` (`number[]`) thay `File`; detail đọc `recordings`/`transcripts` (`FileResponse[]`); upload nhiều file tự động qua `POST .../activities/files` (`kind`, `file`) với progress/retry/xoá; tạo customer ngay trong `FormCallDetailSection` qua `NewCustomerModal` và gán `customer_id`. | FE #155 (12-24, `develop`) |
| BE bỏ giới hạn upload | **#1588:** xoá `ActivityFileConstant` (500 MB, extension/MIME), bỏ `max:512000` + kiểm tra extension, bỏ `acceptsMimeTypes`, set `media-library.max_file_size = PHP_INT_MAX`; file tạm chuyển sang collection `activity_pending_attachments` (tránh `onlyKeepLatest(20)`); vẫn yêu cầu `project_folder_id` nếu disk `onedrive`. | BE #1588 (12-24, `develop`) |
| BE detach thay vì xoá file | **#1590:** khi update bỏ `media_id` khỏi `recording_media_ids`/`transcript_media_ids`, `syncMediaOfKind()` gọi `Activity::detachMedia()` → chuyển sang collection `detached` (giữ row `media`, `model` = Activity và file vật lý); `guardAttachableMedia()` cho phép gắn lại đúng `media.id` đã detach cùng `kind`/activity. Cần retention dọn file detached. | BE #1590 (12-24, `develop`) |
| BE path OneDrive Activity | **#1598 → #1603/#1604 → #1609 → #1610 → #1611 (25/12):** upload tạm vào `{project_folder_id}/Call/Pending/{media_id}/`; **#1611** sau commit dispatch `OrganizeActivityFilesJob` (`afterCommit`, `WithoutOverlapping("activity-files:{id}")`, 5 tries / backoff 30s / timeout 600s) thay gọi trực tiếp, nên **response vẫn trả URL `Call/Pending` tới khi job chạy xong** (client reload/poll để lấy URL cuối). Job gọi `ActivityMediaFolderService::organizeFiles()`: gán `activity_folder_name` (`sanitize(activity.name)`, **#1610 giữ folder đầu tiên kể cả sau rename, thêm `(1)`/`(2)` nếu trùng tên activity khác trong project case-insensitive**) và move (OneDrive metadata `Storage::move`, không upload lại) sang `Call/{activity_folder_name}/`, xoá thư mục Pending; **#1609** chuyển file `detached` sang `{projectFolderId}/Trash/{baseName} {mediaId}.{ext}` + `$media->deleteQuietly()` (FileManager quản lý restore/xoá vĩnh viễn/dọn 30 ngày) rồi dispatch **1 `OneDriveDeltaSyncJob`** (debounce 30s); **#1610** xử lý trùng tên file bằng `call 1.mp3`, `call 2.mp3` (≤3 lần) + `saveQuietly()`, phân biệt 409 nameAlreadyExists vs đã move ở lần trước. Lỗi move chỉ log warning, thử lại lần lưu sau. Chỉ áp dụng khi `TASK_MEDIA_DISK=onedrive`; file cũ cần backfill. | BE #1598/#1603/#1604/#1609/#1610/#1611 (25/12, `develop`) |
| FE tên Activity & khoá call status | **`dec587c` (25/12):** `buildActivityName` bỏ ghép `call_type`, chỉ `label dịch vụ` (`OTHER - {name}`) + `zipcode project name`; edit khoá `call_status` nếu đã lưu + chặn `openScheduleFlow`, thêm link `parent_activity_id` và `TableEmpty` cho lỗi 404/quyền; create đổi `checkMode` sang `report`. | FE `dec587c` (25/12, `main/develop`) |
| FE permission & upload busy guard | **`1e2fcdd` · #162 (25/12):** `ACTIVITY_PERMIS` (`activities.index\|create\|show\|update`) bảo vệ trang create/edit và tab `Call Summary`; `ActivityMediaUploadBusyProvider` + ref đồng bộ chặn Save/schedule/recap khi còn file đang upload; payload luôn gửi `recording_media_ids`/`transcript_media_ids` (mảng rỗng nếu không có). | FE #162 (25/12, `main/develop`) |

### 6.2 OneDrive share & File Manager

- **Nghiệp vụ:** ảnh bài đã `POSTED` cần share dạng `existingAccess` để khách/đối tác xem mà không tạo permission organization/anonymous mới.
- **Thay đổi (12-09, #1454→#1455 revert, rồi #1457–#1466):** command `onedrive:convert-posted-shares-to-existing-access` (`--all`, `--project`, `--dry-run`, `--limit`, `--chunk-size`, `--export`), `ConvertPostedSharesChunkJob` trên queue `low`, giới hạn host, đồng bộ URL Canva, **không thu hồi** permission cũ; deploy VPS bỏ `composer install` khi lockfile không đổi.
- **Khác:** `CloudStorageSyncStateStore` lưu delta sync ngoài cache (#1507); `OneDrivePathResolver` gom phân giải đường dẫn trong 1 Graph call (#1483); File Manager V2 dùng 6 bulk-job async có polling (FE #106).

---

## 7. Hợp đồng API, permission & schema mới cần đối chiếu

| Nhóm | Cũ (12-08) | Mới (12-2026) | Nơi áp dụng |
|------|-----------|---------------|-------------|
| Auth | cookie access token + Bearer từ middleware | cookie refresh_token + Bearer từ Zustand; refresh trong body | FE #106, BE #1484 |
| Permission | `skills.*`, `priority-reasons.*` | `task-skills.*`, `task-auto-assign-settings.*`, `websites.quick-login.admin|tech`, `system-settings.*`, `ads-management.index|create|update`, `users.update-skills`, `client-portal.*`, `activities.index|create|show|update` | BE #1471/#1481/#1484/#1527/#1534/#1582; FE #108/#121/#143 |
| Project filter | `has_seo_service` | `has_seo_web_service`, `has_seo_map_service`, `has_pos_service`, `package_ids`, `assignee_ids`, `seo_ids` | FE #127, BE #1509/#1516 |
| Reasons | `/priority-reasons`, 2 controller riêng | `/reasons`, `/task-reasons`, `DELETE` bỏ param `type`, `deadline_reason_id` | FE #139/#142, BE #1540/#1550 |
| Website | admin verification + quick login cũ | `/api/v2/websites/{id}/quick-login`, `can_quick_login`, scoped client portal token; `tasks.web_id`, `webs` design columns + nullable `full_url`/`domain_id` | BE #1499–#1504/#1526; `mpm-db` #136/#139 |
| Ads | `/ads-management/package-warning`, yêu cầu `package_id` + `can('view', $project)` | `/ads-management/package-warnings`, service resolve MAIN/DIGITAL theo `digitalPackageLetter()`↔catalog `code`, `AssignPerformanceRequest` chỉ `items[]`; job `DOING`+`PENDING_PAYMENT` tối đa 1 row/project/tháng; FE create bỏ `package_id`, edit bắt buộc URL `link_set_ads` khi `DONE`, bỏ filter `project_id` | FE #148/#155, BE #1575/#1576/#1589 |
| Auto-assign | `{task_type_id, skill_id, is_enabled}` | `{name, group_id, task_types[], is_enabled}`, lọc `group_id`/`task_type_id` | FE #150, BE #1533 |
| Activity files | File Manager item relations, giới hạn 500 MB + whitelist | Spatie Media Library + `POST /projects/{projectId}/activities/files` + `media_ids`, **bỏ mọi giới hạn extension/MIME/size** (`activity_pending_attachments`); caller avatar `UserAvatarResource`; FE gửi JSON create/`PATCH` edit + `recording_media_ids`/`transcript_media_ids` | BE #1582–#1584/#1588, FE #155 |
| Task type | `hide_description`, `hide_attachment` | `show_website` (thay `hide_website` đảo giá trị, cột + API V1/V2 + form-config) và `extra_fields.*.width`, `show_process` (`MAC_MENU`) | BE #1587/#1595, FE #157, `mpm-db` #148/#150 |
| Website design | chỉ cột trên `projects` (`web_page_content`) | `webs.web_page_content` + `PATCH /api/v2/websites/{id}` + history `SUBJECT_WEB` + backfill | BE #1586/#1591, `mpm-db` #149 |
| Role name | unique chính xác (`MEDIA MANAGER`) | `UPPER_SNAKE_CASE` + unique canonical + chặn role `SUPER_ADMIN` | BE #1592 |
| Dual Price Rate | `dp_rate_amount`/`dp_rate_unit` trong Web & Design | Dời sang Core Info (`CORE_INFO_FIELDS`, `UpdateCoreInfoRequest`, toggle `%`/`$`) | FE #155 |
| Bảng/cột mới | — | `skills`, `skill_user`, `task_auto_assignments`, `task_type_auto_assign_settings`, `task_auto_assign_settings`, `activities` (+ `transcript_text`), `activity_services`, `project_login_pins`, `project_client_tokens`, `project_ads_packages`, `task_reasons` + pivot (gom dari `priority_reasons` + `task_deadline_reasons`), `system_settings`, `tasks.web_id`, `tasks.automation_rule_id`, `posts.media_type` | `mpm-db` #131/#136/#137/#138/#139/#142/#143/#144/#145/#146/#147; BE #1527 |

---

## 8. Chuỗi revert & trạng thái cuối cùng

| Tính năng | Chuỗi | Kết quả cuối |
|-----------|-------|--------------|
| Trigger `task.created` + `TemplateVariableTextarea` | FE #134 → #135 (revert) → #136 (revert của revert) | **Bật** trên `main` + `develop`, kèm 2 fix i18n/token |
| URL get-information | BE #1555 (frontend) → #1558 (revert về backend) → #1563 (double-revert) | **Trả URL frontend** trên `origin/main` |
| Share OneDrive `existingAccess` | #1454 → #1455 (revert) → #1457–#1466 (làm lại, không revoke) | **Áp dụng** trên `main` |
| Filter task/pool | #1467 → #1468 (revert) → #1469 (re-apply) | **Áp dụng** trên `main` |
| UI block websites | #1509/#1516 (thêm) → #1559 (xoá `websites-section.blade.php`, xoá 2 migration) | **Gỡ** trên `develop` |

---

## 9. Rủi ro vận hành cần nhớ

1. **Schedule `package:cancel-expired` đã bật lại** (#1578, 02:00, không gửi AM notification) trên cả `main` và `develop` (`0a1e142a3`) → expired slot tự chuyển `pending_payment` hằng ngày; purchase/renew từ chối 422 nếu thiếu cả `invoice_link` lẫn `invoice_file` (#1580).
2. **CI frontend bị xoá** (#133, `develop`) → không còn `pnpm typecheck`/`pnpm build` trên PR.
3. **Migration `mpm-db` chỉ cập nhật `origin/main` đến 12-11**; toàn bộ schema mới nằm trên `develop`, trong đó `140948` xung đột thiết kế auto-assign và PR #142 chặn khi bảng đã có dòng.
4. **Command ghi/xoá dữ liệu:** `package:delete-project-packages`, `tasks:update-deadline`, `task:backfill-deadline-change-reason`, `package:sync-start-date-from-history`, `seo:backfill-project-seo-id`, `activity-log:clean-noise`, `onedrive:convert-posted-shares-to-existing-access`, `task:auto-assign`, `project:export-overview`. Luôn `--dry-run` + backup.
5. **Nhánh chưa merge dễ nhầm:** `feature/ads-package` (prototype trái #143), `origin/feat/preview-post` (mở modal test với ảnh `picsum.photos`), `feature/task-baseline-api`+`ui` (có 474 dòng mock), `origin/feat/manual_post`, `feature/seo-silver-gold*`. Đã vào `develop`: `origin/feat/website` (#144), `hotfix/package-resume-pending-payment` (#1574), #136/#139/#145/#146/#147 migration.
6. **Ads scope & job tự động (12-23):** #1575 bỏ `can('view', $project)` khi tạo ads package; #1576 tự sinh `ProjectAdsPackage` lúc 00:00 ngày 1 cho mọi project DOING có digital service, cần review quyền và catalog MAIN/DIGITAL active trước khi merge `develop`.
7. **Expire backdated renew (#1574/#1577):** renew sau hạn không còn throw 400 mà tự expire period backdated và đẩy project sang `PENDING_PAYMENT`; client cần xử lý trạng thái mới.
8. **WPM push web-info (#616/#621):** tắt TLS verify khi đọc MacCore, đổi key `google-review-link` → `map-link` và chỉ lấy social `ACTIVE`; xem [WPM System Overview](./wpm_system_overview.md).

---

## 10. Đọc tiếp

- [MPM Change Log — Keep a Changelog](./mpm_change_log.md) — danh mục thay đổi theo chuẩn Keep a Changelog
- [Nhật ký thay đổi MPM](./mpm_changelog.md) — timeline từng ngày và trạng thái nhánh
- [MPM System Overview](./mpm_system_overview.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
- [WPM System Overview](./wpm_system_overview.md)
