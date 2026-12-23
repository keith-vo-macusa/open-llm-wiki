---
id: mpm_changelog_2026-12-21
title: "Nhật ký thay đổi MPM — 2026-12-21"
type: research
status: draft
tags: [mpm, changelog, daily, ads-management, pending-payment, get-information, 2026-12-21]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-21

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`78da8aa` · PR #141 · `origin/main`-only (chưa vào develop)** — Sửa responsive form công khai `PublicGetInfoView`/`GetInfoFormFields`: `col-span-2` → `col-span-full`, `max-w-full`, `min-w-0`, `break-words` cho checkbox/radio, thu nhỏ header và nút submit full-width trên mobile.
- **`803f659` · PR #143 (`feat(ads)`) · develop (chưa lên main)** — Module Ads Management hoàn chỉnh (71 file, ~3.400 dòng): 2 trang `/ads-management` và `/ads-management/dashboard`; `adsService` với 13 endpoint (`/ads-management`, `/dashboard`, `/dashboard/block-reasons`, `/package-distribution`, `/setup-staff`, `/account-manager-progress`, `/package-warning`, `/skip-reasons`, `/assign-performance`, `/export`, `/import`, `/{id}` GET/PATCH); create/edit ads package, gán Performance, cảnh báo gói lệch DIGITAL, export/import Excel, biểu đồ tròn `PieChart`; thêm `ADS_MANAGEMENT_PERMIS` (`index`/`create`/`update`), sidebar "Ads Management", 33 key i18n; `FilterOption.icon` nhận `ReactNode` + `renderFilterOptionIcon`.
- **`cb4c49c` · PR #144 (`Feat/website`, trước đó là `ac38a99` trên nhánh chưa merge) · develop** — Chi tiết website trong `Web & Design`: `WebsiteItem` collapsible, `WebsiteStateBadge` (`draft|build|live|suspended|cancelled|deleted`), `DomainStatusBadge` (`active|waiting|transferred|delegate_access`), copy/link `full_url`, `domain.expiry_date`, `color_template`, `web_layout`, `content`, `menu_web`, `dp_show_web`, `dp_reason`; `ListWebsiteResponse` mở rộng và cho phép `full_url`/`domain_id` null; xoá `SRS_MPM_Activity.md`, thêm `WEBSITE_TASK_INTEGRATION.md` (bị xoá ở #153 ngày 12-22).
- **`4a31e26` · PR #145 · develop** — Reset PIN đăng nhập client: `projectClientService` gọi `GET/POST /projects/{id}/login-pin` và `POST .../login-pin/reset`; nút `Client View` → dropdown `View`/`Reset Pin` + `ResetPinModal` hiện PIN 6 số OTP để copy; `env.example` thêm `NEXT_PUBLIC_CLIENTS_URL`.
- **`b5ebb1d` · PR #146 · develop** — Form tạo task có select `Website` (`web_id`) từ `useListWebsites(projectId, with_trashed: false)`; tự clear `web_id` khi đổi project; `WebDesignSection` gọi `with_trashed: true`; clamp `progress > 100` về 100.
- **`9c3f8a6` · PR #147 · develop** — Trích `FieldValue` dùng chung (link mở tab mới + copy, clamp 3 dòng `View more`/`Show less`) cho `digital-info-card`, `integrations-card`, `web-design-section`, `website-item`; `IntegrationsSection` đổi lưới 2 cột sang 1 cột + bổ sung `CRM URL`, đổi nhãn `Folder Project`.
- **`fa8797b` · PR #148 · develop** — Ads: đổi `/ads-management/package-warning` → `/package-warnings`, gom cảnh báo thành `PackageWarningSheet`; `PackageDistribution` chuyển từ ECharts sang Recharts; `EditAdsPackageDialog` tự fetch detail theo `adsPackageId`; `AssignPerformanceRequest` chỉ giữ `items[]`.
- **`b510c8a` · PR #149 · develop** — Form sửa task thêm field `web_id` (`TaskHeadField`, combobox borderless, `with_trashed: false`), cập nhật `edit-task-schema`, `TaskDetailResponse`, `TaskUpdateRequest`.

## 2. `customer-macusa` (Backend Laravel)

- **`efba647d2` · PR #1562 · main** — `StoreSocialRequest`/`UpdateSocialRequest` chuẩn hoá các trường rỗng (`social_id`, `social_manager_id`, `note`, `type`) thành `null` và gộp `parent::messages()`.
- **`3b47be823` · PR #1563 (double-revert) · main** — Revert lại #1558 → **khôi phục URL frontend** `FrontendUrl::publicGetInformationForm('/public/get-information/{slug}')` và `firstOrCreateInformationForm`.
- **`dac8f8e25`, `aa665116c` · PR #1564 · main** — Chuyển slot hết hạn sang `PENDING_PAYMENT` thay `CANCELLED` (thêm `SubscriptionStatus::PENDING_PAYMENT` & `ProjectStatus::PENDING_PAYMENT`; `PackageExpiryService` đánh dấu period `EXPIRED`; `SubscriptionSyncService` dẫn xuất status/label dự án); thêm command **xoá dữ liệu** `package:delete-project-packages --projectId=` xoá period/event/subscription của 1 project trong transaction.
- **`0a1e4537f` · PR #1560 · develop** — Dọn API Activity V2: xoá `POST .../callback` và `POST .../files` cùng policy/request/service; bỏ các field `*_label`; thêm payload `recording`/`transcript` gồm `name`, `mime_type`, `url`, `download_url`.
- **`a2e9e77b0` · PR #1561 · develop** — Bỏ 2 rule `prohibited` (`ids`, `performance_id`) khỏi `AssignProjectAdsPackagePerformanceRequest`.

## 3. `mpm-db` (Schema & command)

- Không có commit nào trong ngày; HEAD `develop` vẫn là `a74987e` (12-17).

## 4. Điểm cần lưu ý

- `package:delete-project-packages --projectId=` là command **xoá vĩnh viễn** dữ liệu gói của một project — không chạy trên production khi chưa backup.
- `origin/main` và `origin/develop` của `mpm_fe` lệch nhau: #141 chỉ có trên `main`, #143–#153 chỉ có trên `develop` (FE `origin/develop` hiện `f87b330`, 22/12; `origin/main` vẫn `78da8aa`, 21/12).
- Nhiều tính năng FE hôm nay (#144 `#145` PIN reset, #146/#149 `web_id`, #148 `/package-warnings`) cần backend tương ứng; đối chiếu hợp đồng trước khi merge `develop` → `main`.

---
[← 2026-12-20](./mpm_changelog_2026-12-20.md) | [Mục lục](./mpm_changelog.md) | [2026-12-22 →](./mpm_changelog_2026-12-22.md)
