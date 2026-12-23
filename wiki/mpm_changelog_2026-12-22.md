---
id: mpm_changelog_2026-12-22
title: "Nhật ký thay đổi MPM — 2026-12-22"
type: research
status: draft
tags: [mpm, changelog, daily, package, hotfix, activity, manual-post, 2026-12-22]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-22

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- Không có commit nào trong ngày.

## 2. `customer-macusa` (Backend Laravel)

**Hotfix `main` (chuỗi `pending_payment` / hold / resume):**
- **`0dd31d7b6` · PR #1567 · main** — Khôi phục `taskMediaSyncService->syncFromUpdatePayload()` trong `TaskService::updateTask` để `media_ids` gắn `pending_media` vào collection `task_attachments`.
- **`3a05e0562` · PR #1571 · main** — Cho phép đưa gói vào hold khi ở trạng thái `ACTIVE`, `PENDING_ACTIVATION` hoặc `EXPIRED` (pending payment); mở transition `SUSPENDED → PENDING_PAYMENT`; cập nhật JS nút hold cho add-on expired.
- **`1d085fcc2` (#1572), `318628605` (#1573) · main** — Khi resume hold từng ở `EXPIRED`, giữ `ProjectPackage` = `EXPIRED` và đặt subscription = `PENDING_PAYMENT` (thay vì kích hoạt lại `ACTIVE`); mở rộng phát hiện `heldFromExpired` khi `fromExpiredAt < heldSince->occurred_at` cho hold `ACTIVE` quá hạn. *(Đã lên `origin/main` qua `a1fd281ef`, nhưng local `main` dừng ở #1571.)*

**develop:**
- **`5f9bf1f6f` · PR #1565 · develop** — `transcript_text` lưu trực tiếp trên cột `activities.transcript_text` thay vì tạo file `.txt` upload lên File Manager.
- **`ef797f8ab` · PR #1566 · develop** — Bắt buộc `link_set_ads` khi chuyển/sửa gói ads sang `done` (kể cả xoá link trên gói `done`); `ProjectAdsPackageRepository` tính `ads_package_not_run` theo `link_set_ads` trống thay vì status `new`/`doing`.
- **`2ba500bf4`, `e6263585c`, `42aa73f32` · PR #1568–#1570 · develop** — Nới validation báo cáo activity (bỏ branch rules theo `call_status`, `services`/`start_time`/`platform`/`call_status` thành optional); `ActivityResource` thêm `name`, `mime_type`, `download_url`; `ActivityService::attachFileViewUrls()` lấy SharePoint view URL qua `getInternalShareUrls` cho `store`/`show`/`update` (Graph lỗi chỉ log warning, `url = null`).

**Chưa merge:**
- **`25ac77572` · `hotfix/package-resume-pending-payment` (HEAD nhánh)** — Public hoá `SubscriptionPurchaseService::expirePastDueSlots()` và gọi trong `SubscriptionRenewalService` cho `new_packages`/addons có start date quá khứ; nới rule `keepExpiredAt` chỉ giữ `expired_at` cũ khi `started_at <= keptExpiry`.
- **`d61e327a0` · `origin/feat/manual_post`** — Module Manual Post V2 hoàn chỉnh (36 file, migration `manual_posts`/`manual_post_evidences`): routes `/api/v2/projects/{projectId}/manual-posts` (GET/POST) và `/api/v2/manual-posts/{id}` (GET/POST update/DELETE), `ManualPostService`/`ManualPostPolicy`/resources, upload evidence đánh số vào thư mục `report-digital`, trả `manual_posts` + `manual_counts` trong `listProjectPosts`, tích hợp lịch calendar. Khớp với FE [12-13](./mpm_changelog_2026-12-13.md), cả hai vẫn chưa merge.

## 3. `mpm-db` (Schema & command)

- Không có commit nào trong ngày; HEAD `develop` vẫn là `a74987e` (12-17).

## 4. Điểm cần lưu ý

- Schedule `package:cancel-expired` vẫn bị tắt từ [12-11](./mpm_changelog_2026-12-11.md); các hotfix hôm nay chỉ xử lý hành vi hold/resume, không tự khôi phục lịch.
- `hotfix/package-resume-pending-payment` (`25ac77572`) chứa fix bổ sung cho renew slot quá hạn, **chưa merge** vào `origin/main`.

---
[← 2026-12-21](./mpm_changelog_2026-12-21.md) | [Mục lục](./mpm_changelog.md) | [2026-12-23 →](./mpm_changelog_2026-12-23.md)
