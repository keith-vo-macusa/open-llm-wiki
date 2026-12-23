---
id: mpm_changelog_2026-12-09
title: "Nhật ký thay đổi MPM — 2026-12-09"
type: research
status: draft
tags: [mpm, changelog, daily, auth, auto-assign, onedrive, 2026-12-09]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-09

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`f4551bb` · PR #105 · develop → main (#106)** — Luồng mua gói theo request group: thêm `build-package-label.ts`, tách `PurchasePackageForm`/`PurchasePackageList`, sửa `PurchasePackageSheet`; `EditCoreInfoSheet` nhận `seo_id`/`assignee_id`; thêm `useFindRequestGroupByFullname`, `useResolvePackageLabel`; bộ lọc đa chọn chuyển sang checkbox + icon/avatar (`multi-select.tsx`, `combobox.tsx`).
- **`ba3e999` · main + develop** — `rehydrateAuthStore` trả về `Promise` để axios interceptor/React chờ việc khôi phục phiên.
- **`1d197c0` · PR #106 ("Realse 12/09/2026", squash 130 file) · main + develop** — Release lớn gộp #103–#105: **đổi kiến trúc auth** (`AUTH_TOKEN_COOKIE_NAME` là cookie HttpOnly chứa `refresh_token`; `access_token` lưu trong zustand; viết lại `/api/auth/session`, `/api/auth/refresh`, `/api/auth/clear-session`; `middleware.ts` chỉ kiểm tra cookie session, không còn gắn `Bearer`; `axios-client.ts` gắn Bearer từ zustand + refresh single-flight qua `navigator.locks`). Cùng release: module Task Point (`/task-points`, `TASK_POINT_PERMIS`), gán lại nhiều task (`/tasks/bulk-reassign`), gộp project + `ProjectSettingsSheet` + import/export Excel thiết kế, File Manager V2 chuyển sang 6 bulk-job endpoint bất đồng bộ có polling, quản lý `priority-reasons`, icon Giáng sinh, chèn/xoá dòng trong `MultiplePostsGrid`.
- **`658508d` · chưa merge (`origin/feat/preview-post`)** — Thêm `swiper@^14.5.0`, cập nhật `AnnotateScreenshotModal`, tạo `PreviewImageModal`. **Rủi ro:** `PostTab` mở modal với `useState(true)` kèm 8 ảnh test `picsum.photos` (`TODO: remove after ... test`).
- **`2cf5d83` · chưa merge (`origin/chore/update-filter`)** — Trạng thái sớm của #107: tab `TaskStatus.PENDING`, hiển thị `reason` trong history, filter đa giá trị có avatar; sau được hấp thụ vào #107.

## 2. `customer-macusa` (Backend Laravel)

- **`62f73033f` · PR #1452 · main** *(commit 12-08, merge 12-09)* — Mở rộng API cài đặt hàng loạt cho project (`ProjectSettingApiController`, `IndexBulkProjectSettingsRequest`, `BulkUpdateProjectSettingRequest`, `ProjectSettingsBulkService`): lọc có điều kiện rồi cập nhật nhiều project một lượt.
- **`b4bd648c5` · PR #1453 · main** — Thêm command `tasks:update-deadline` (`--dry-run`, `--export`) tính lại deadline = `start_date` + số ngày làm việc mặc định của task type (`BusinessDays`) cho danh sách `TASK_TYPE_IDS` hardcoded; ghi activity log và xuất Excel.
- **`f9f3e95b1` (#1454) → `0959b7052` (#1455, revert) · main** — Đổi share link File Manager/OneDrive sang scope `existingAccess` rồi revert ngay trong ngày.
- **`71f68a6fe` · PR #1456 · main** — Cập nhật luồng Canva request: `ExtraFieldValue` hỗ trợ giá trị canva, `CollapseTodoCanvaRequestsCommand`, `DailyPostImageService`, `TaskService` đồng bộ slot `canva_request`.
- **`fd3a45a68` (#1457), `1d95ddc71` (#1458), `e7b8c8e32` (#1459), `6d977ed40` (#1460), `9bf47fad9` (#1461), `7160d7337` (#1462), `887d81e35` (#1463), `c65db6364`/`dfeb11fda` (#1466) · main** — Chuyển ảnh bài `POSTED` trên OneDrive sang share `existingAccess`: command `onedrive:convert-posted-shares-to-existing-access` (`--all`, `--project`, `--dry-run`, `--limit`, `--chunk-size`, `--export`), đưa xử lý sang `ConvertPostedSharesChunkJob` trên queue `low`, giới hạn host, đồng bộ URL Canva, và **không thu hồi** permission cũ. Deploy VPS bỏ `composer install` khi `composer.json`/`composer.lock` không đổi.
- **`c561c9665` (#1467) → `22135be03` (#1469; #1468 revert #1467) · main** — Thống nhất filter bảng task về `tab`, lọc daily post theo `code`, pool chỉ theo `tab` và đồng bộ `pool_assignment` với URL.
- **`63aacb3e4` · PR #1470 · main** — API CRUD `/api/v2/skills` (`Skill`, `SkillService`, `SkillPolicy`, gắn `skills` vào `User`) và tính năng tự gán task đêm: `/api/v2/task-auto-assign-settings`, `NightlyTaskAutoAssignService`, `OnlineStaffClient`, `public/online-staff.json`, command `task:auto-assign` chạy 21:00 `Asia/Ho_Chi_Minh`.
- **`3bc910488` · PR #1471 · main** — Thêm `TaskTypeAutoAssignSettingPolicy` + permissions `task-auto-assign-settings.*` vào `Permission`/`PermissionSeeder`; chỉnh `SkillPolicy`.
- **Chưa merge:** `backup/onedrive-existing-access-shares-pre-squash` (lịch sử pre-squash của batch convert, có `--watch` và rate limit Graph); nhóm `feature/seo-silver-gold*` (kiến trúc SEO silver/gold, audit/shadow-compare command, `docs/SEO_SILVER_GOLD_RUNBOOK.md`).

## 3. `mpm-db` (Schema & command)

- **`e495452` · PR #131 (merge `004392c`) · develop ✅, `origin/main` ✅ (qua #133/#135)** — Tạo 3 bảng cho tự gán task: `task_auto_assignments` (`task_id`, `user_id`, `assigned_at`, `released_at` + 2 index), `skills` (`name` unique) + pivot `skill_user`, `task_type_auto_assign_settings` (`task_type_id` unique, `skill_id` nullable, `is_enabled` default `false`). Không backfill.
- **`aa5c2d5` · PR #130 · develop → `origin/main`** — Đẩy các thay đổi trước 12-09 lên `origin/main`, không thêm schema mới.

## 4. Điểm cần lưu ý

- Đây là ngày **bẻ ngoặt kiến trúc auth**: mọi luồng phụ thuộc cookie access token cũ (proxy, impersonation, OAuth callback) phải được kiểm chứng lại; xem [MPM Frontend Architecture](./mpm_frontend_architecture.md) và [MPM Backend Architecture](./mpm_backend_architecture.md) (mô tả snapshot 12-08 đã lỗi thời ở điểm này).
- `tasks:update-deadline` có danh sách `TASK_TYPE_IDS` hardcoded và ghi activity log — chạy `--dry-run` trước.

---
[Mục lục](./mpm_changelog.md) | [2026-12-10 →](./mpm_changelog_2026-12-10.md)
