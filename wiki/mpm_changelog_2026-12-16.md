---
id: mpm_changelog_2026-12-16
title: "Nhật ký thay đổi MPM — 2026-12-16"
type: research
status: draft
tags: [mpm, changelog, daily, deadline-reason, client-portal, auto-assign, migration, 2026-12-16]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-16

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`107baeb` · develop (chưa lên main)** — `PackageItem` hiển thị thời gian còn lại (tháng/ngày theo UTC+7 qua `getRemainingMonthsDaysInApiTimezone`) và số lần gia hạn (`packageRenewedTimes`); thanh tiến trình đổi `h-1` → `h-3.5`; ẩn tiến trình nếu gói `CANCEL`.
- **`968ad6e` · PR #138 (`hotfix(task)/count-task`) · main + develop** — Sửa lỗi default extra-field bị xoá bởi `reset()` của `EditTaskSheet`: tính field theo trạng thái disabled input/output, áp default trong `queueMicrotask` sau khi template variables tải xong; thêm `tab` (khác `all`) vào query đếm task trong `TasksView`.

## 2. `customer-macusa` (Backend Laravel)

- **`0dec0609f`, `9f64e6a5f` · PR #1526 (`!` breaking) · develop** — Client portal xác thực bằng **scoped Bearer token** (`ProjectClientTokenService`, `EnsureClientPortalToken`, `PruneClientPortalTokensCommand`); màn hình client live process chuyển sang `ClientPortalApiController`, bỏ `PublicApiController`; hardening PIN: khoá sau quá nhiều lần sai + gửi `ProjectLoginPinLockedNotification` qua database và Telegram.
- **`517036732` · PR #1526 · develop** — Dời 3 migration login PIN/client token sang repo `mpm-db`.
- **`a484806d1`, `ebc4a2609`, `fde353944`, `d9717ee38`, `95ca19b5c`, `eca89f51e`, `e647a9886` · PR #1530 · develop** — Lưu `deadline_reason_id` + `deadline_change_reason` trên `tasks` (V1/V2 UpdateTaskRequest, JS modal); command một lần `task:backfill-deadline-change-reason` điền từ activity log; seeder `TaskDeadlineReasonSeeder` với lý do mặc định `Other`; trả `deadline_history` qua `TaskDeadlineHistoryResource` trên task detail V1/V2; đổi tên API sang `task-deadline-reasons`; xoá 4 migration thừa.
- **`24e9182bb` · PR #1532 · develop** — Seeder `TaskDeadlineReasonByTaskTypeSeeder` gán lý do trễ hạn theo từng task type.
- **`47eff7942` · PR #1531 · develop** — Cho phép dán `transcript_text` khi báo cáo/tải file activity (`StoreActivityRequest`, `UploadActivityFilesRequest`, `ActivityService`).
- **`ddc96f2b2` · PR #1522 · develop** — Thêm các type custom field mới cho task (`TaskTypeExtraFieldType`, `TaskTypeExtraFieldsResolver`, catalog & renderer JS).
- **`1f2294dc9` · PR #1533 · develop** — Thiết kế lại auto-assign settings theo nhóm (`TaskAutoAssignSetting` + `TaskAutoAssignSettingPolicy`, API `group_id`), thêm cache lock `task:auto-assign` và `AutoAssignFailureNotifier`.
- **`f6835df75`, `db58410bd` · PR #1559 / chưa merge (`feature/project-web-design-block`)** — Xoá 2 migration design/dual-pricing bị đánh dấu lỗi thời (đã thêm ngày 12-14).

## 3. `mpm-db` (Schema & command)

- **`6028069` · PR #138 (merge `5df18c1`) · develop ✅, `origin/main` ❌** — Chuỗi 4 migration cho lý do đổi deadline: (1) `021034` tạo `task_change_deadline_reasons` + pivot `task_change_deadline_reason_task_type`; (2) `084242` đổi tên thành `task_deadline_reasons`, `task_deadline_reason_task_type`, cột `task_deadline_reason_id`; (3) `084243` thêm `requires_note` bool default `false`; (4) `085136` thêm `tasks.deadline_reason_id` FK nullOnDelete + `tasks.deadline_change_reason` text. Không backfill; phải chạy đúng thứ tự, rollback `084242` cần `renameColumn` (doctrine/dbal).
- **`23d0d22` · PR #140 (merge `b687eb3`) · develop ✅** — Migration `2026_12_16_140948_add_unique_task_type_id_to_task_type_auto_assign_settings_table.php`: kiểm tra duplicate `task_type_id` (`GROUP BY ... HAVING COUNT(*) > 1`) rồi thêm `unique(task_type_id)`.
- **`10d2f95` · PR #141 (merge `bf8dd6a`) · develop ✅** — Viết lại cùng file `140948`: kiểm tra tồn tại constraint qua `pg_constraint` trước khi tạo/xoá để migration chạy lặp an toàn (fix idempotency, không đổi schema cuối).
- **`18e4467` · PR #142 (merge `11217be`) · develop ✅** — Tái cấu trúc auto-assign thành quan hệ cha-con: `101835` thêm `group_id` FK `groups`, bỏ `unique(task_type_id)`, thêm `unique(group_id, task_type_id)`; `110750` tạo bảng cha `task_auto_assign_settings` (`name`, `group_id`, `is_enabled`), bỏ `group_id`/`is_enabled` ở bảng con, thêm `task_auto_assign_setting_id` FK cascade + `unique(task_auto_assign_setting_id, task_type_id)`. **Cả 2 ném `RuntimeException` nếu bảng con đã có dòng** → không backfill, phải dọn/trộn dữ liệu thủ công.
- **`7ee6bcb` · chưa merge (`feature/project-web-design-block`)** — 2 migration có guard `hasTable`/`hasColumn`: thêm `webs.state` + `web_layout`, `color_template`, `content`, `menu_web`; thêm `dp_rate_unit`, `dp_rate_amount`, `dp_show_web`, `dp_reason`. Dù subject nhắc "state index", **không tạo index**; dùng `private const array` (PHP ≥ 8.3) trong khi `composer.json` khai `^8.2`.

## 4. Điểm cần lưu ý

- **Xung đột thiết kế auto-assign:** `140948` chạy cuối cùng lại tạo `unique(task_type_id)` toàn cục, mâu thuẫn với mô hình nhiều bộ settings theo parent của PR #142; cần rà soát/sửa trước khi đưa `mpm-db` lên `main`.
- **Breaking auth client portal:** #1526 thay public route bằng scoped Bearer token; mọi client live process cũ phải cập nhật.
- Migration của `mpm-db` từ 12-14 trở đi vẫn chỉ trên `develop` ([Mục lục](./mpm_changelog.md), mục 2).

---
[← 2026-12-15](./mpm_changelog_2026-12-15.md) | [Mục lục](./mpm_changelog.md) | [2026-12-17 →](./mpm_changelog_2026-12-17.md)
