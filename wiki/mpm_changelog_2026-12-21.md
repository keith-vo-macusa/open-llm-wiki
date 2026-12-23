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
- **`ac38a99` · PR #144 · chưa merge (`origin/feat/website`)** — Chi tiết website trong `WebDesignSection`: tách `WebsiteItem` (thông tin domain/state/design, collapsible), thêm `DomainStatusBadge` (`active`/`waiting`/`transferred`/`delegate_access`), `WebsiteStateBadge` (`draft`/`build`/`live`/`suspended`/`cancelled`/`deleted`), mở rộng `ListWebsiteResponse` (`web_layout`, `color_template`, `content`, `menu_web`, `dp_show_web`, `dp_reason`, `deleted_at`), xoá `SRS_MPM_Activity.md`, thêm `WEBSITE_TASK_INTEGRATION.md`. **Lưu ý:** phần lớn grid `FieldInfo` trong `WebDesignSection` bị comment-out.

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
- `origin/main` và `origin/develop` của `mpm_fe` lệch nhau: #141 chỉ có trên `main`, #143 chỉ có trên `develop`.

---
[← 2026-12-20](./mpm_changelog_2026-12-20.md) | [Mục lục](./mpm_changelog.md) | [2026-12-22 →](./mpm_changelog_2026-12-22.md)
