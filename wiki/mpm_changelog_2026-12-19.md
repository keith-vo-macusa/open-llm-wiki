---
id: mpm_changelog_2026-12-19
title: "Nhật ký thay đổi MPM — 2026-12-19"
type: research
status: draft
tags: [mpm, changelog, daily, activity, reasons, pending-payment, website-draft, 2026-12-19]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-19

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`333ea95` · PR #140 (`Feat/transcription`) · develop (chưa lên main)** — Module Activity/Call Summary hoàn chỉnh (65 file, ~4.900 dòng): thêm dependency `@lakeshoretim/zip-to-timezone`; API `/projects/{id}/activities` (GET/POST), `/{activityId}` (GET/PATCH multipart), `/{activityId}/customer-recap/send`; tab `activity-list` trong `ProjectInfoView`, trang tạo/sửa activity, `ActivityListTable`, `ScheduleSheet`, các form section (call detail, record/transcript upload, service, callback, recap, sentiment, next action), helper giờ địa phương theo zip, 82 key i18n; invalidate `QUERY_KEY.ACTIVITY` khi refresh thủ công.
- **`d31be1b` · PR #142 (`Feat/reason management`) · develop (chưa lên main)** — Đổi route/sidebar `/priority-reasons` → `/reasons` ("Reason Management"), bỏ filter `type` bắt buộc (mặc định `PRIORITY`), xoá reason chỉ theo `id` (bỏ query param `type` ở `DELETE /task-reasons/{id}`); sửa `PackageItem` render `null` thay `false` cho `renewal_count`; đổi nhãn tab `Activity List` → `Call Summary`.
- **`a98be70` + `9236cc1` · develop (lên main qua #154 / merge `3e24401` ngày 12-23)** — Thêm `ProjectStatus.PENDING_PAYMENT = 'pending_payment'`, badge màu `special`, nhãn i18n `"Pending Payment"` (đổi thành `"Pending payment"` khi merge `main` → `develop` ngày [12-23](./mpm_changelog_2026-12-23.md)).

## 2. `customer-macusa` (Backend Laravel)

- **`9e776981a` · PR #1558 (revert) · main** — Revert #1558→ tạm trả lại route backend `get-information.show` cho URL get-information (sẽ được double-revert ngày [12-21](./mpm_changelog_2026-12-21.md)).
- **`4a034573d` · PR #1559 · develop** — Vòng đời website draft & đồng bộ profile từng website: `WebsiteLifecycleService::ensureDraftWebsiteForProject/ensureDraftWebsiteForTask`; action automation `create_website_draft` với `CreateWebsiteDraftActionExecutor` (chỉ cho trigger `task.created`, bỏ qua task `CANCELLED`); `WebsiteLifecycle::WEBSITE_TASK_CODES`; `SubscriptionPurchaseService` tự tạo draft khi mua MAIN gói `WEB`; template rule inactive trong `AutomationRuleSeeder`.

## 3. `mpm-db` (Schema & command)

- **`b27e8a4` · PR #136 (merge `364533a`, 14/12) · develop ✅** — Migration `add_web_id_to_tasks_table`: `tasks.web_id` `bigInteger nullable` sau `id`, không FK/index (trước đó nằm trên nhánh chưa merge).
- **`dc2c99f` · PR #139 (merge `e013872`) · develop ✅** — `webs.full_url` và `webs.domain_id` đổi sang `nullable` để hỗ trợ website nháp; `down()` ép lại `NOT NULL` (sẽ fail nếu đã có draft website NULL). Cùng đợt merge `7ee6bcb` (#139): cột design `webs.state`, `web_layout`, `color_template`, `content`, `menu_web` (không tạo index dù tên file nhắc "state index") và `dp_show_web`, `dp_reason` (bỏ `dp_rate_unit`/`dp_rate_amount` khỏi `webs`, giữ ở `projects`).

## 4. Điểm cần lưu ý

- FE #140/#142/#`pending_payment` và BE #1559 đều nằm trên `develop`, **chưa lên `origin/main`**; `origin/main` lúc này chỉ nhận revert #1558.
- Module Activity/Call Summary là một trong những khối code mới lớn nhất (~4.900 dòng FE) trong khi CI frontend đã bị gỡ từ [12-14](./mpm_changelog_2026-12-14.md).

---
[← 2026-12-18](./mpm_changelog_2026-12-18.md) | [Mục lục](./mpm_changelog.md) | [2026-12-20 →](./mpm_changelog_2026-12-20.md)
