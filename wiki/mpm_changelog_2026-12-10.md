---
id: mpm_changelog_2026-12-10
title: "Nhật ký thay đổi MPM — 2026-12-10"
type: research
status: draft
tags: [mpm, changelog, daily, website, skills, permissions, 2026-12-10]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-10

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`6c1a924` · PR #107 · main + develop** — Thêm module `/skills` (CRUD `/skills`, `SKILL_PERMIS = skills.*`, i18n `skills.*`); cải tiến lọc task với `createMultiValueSelectFilterConfig` (checkbox, nhóm mục đã chọn, avatar + tên nhóm cho AM/assignee/createdBy); lịch sử task hiện `reason`, thêm tab `pending`.
- **`7de1eec` · PR #108 · main + develop** — Thay trang `/skills` bằng `/task-auto-assign-settings` (`TaskAutoAssignSettingsView`, `SkillListPanel`, create/edit sheet) gọi CRUD `/task-auto-assign-settings`; **đổi quyền** `SKILL_PERMIS` từ `skills.*` sang `task-skills.*` và thêm `TASK_AUTO_ASSIGN_PERMIS` (`task-auto-assign-settings.*`).
- **`dfce407` · PR #109 · main + develop** — `mergeImportedImagesIntoRows`: ảnh import điền vào ô trống đầu tiên sau dòng cuối cùng đã có ảnh thay vì append dòng mới.
- **`0b7eb45` · PR #110 · main + develop** — `PurchasePackageSheet` lấy meta nhóm yêu cầu qua `GET /request-groups/{id}/meta` dựa trên `project.request_group_id` (thay tìm theo `full_name`); `ProjectResponse` bổ sung `request_group_id`.

## 2. `customer-macusa` (Backend Laravel)

- **`8380c7e14`, `c9b68618e`, `7ac6f8921`, `86aecc71a`, `99c728cdc`, `82a6d7071`, `edb44db75`, `1e82e3bca`, `e52b8226b`, `ec616d767` · PR #1499–#1504 · main *(merge 12-11)* — Ra mắt Website API V2**: `GET /api/v2/projects/{id}/websites`, `GET /api/v2/websites/{id}`, `POST /api/v2/websites/{id}/quick-login` (`WebsiteQuickLoginClient` gọi `/api/v1/quick-logins/internal` của WPM); ủy quyền theo project, field `can_quick_login` qua `canAny`, log lần quick-login ra file txt (`WebsiteQuickLoginLogger`); thêm `WebsiteState` + cột `webs.state` rồi gỡ migration; bỏ 2 bản copy `Web` của module Task/ProjectVerification để dùng `App\Models\Web`; cập nhật `AGENTS.md` quy ước đặt tên branch.
- **`656b7f642`, `58470af67`, `6c6d7fdd4`, `973e86bc6` → `356f287d0`, `4d7e56ed9`, `7c61e59c8`, `24650e24f`, `c128ce482`, `9813995ce`, `c8018a3e4`, `bdf8a6f17`, `052123043` · PR #1476 · main** — Gắn `request_group_id` vào `projects` và `ProjectDetailResource`; V2 project create lấy `start_date`/`account_manager_id` khớp default với V1; duyệt request group → tạo project, gửi webhook duyệt **sau khi transaction commit** và rollback nếu webhook lỗi; thêm rồi gỡ `request_group_id` khỏi n8n store; nhóm lại route n8n theo resource, xoá route tìm request group theo full name.
- **`53cd5082d`, `146dbcb04` · PR #1485 · main** — `ProjectData` lưu `request_group_id` lúc tạo từ payload; bổ sung cột `slug` vào schema test.
- **`13ed766fd`, `8ed676b14`, `fe0aaa462`, `c75d51a16` · PR #1486–#1488 · main** — Sửa `occurred_at` sự kiện expired = thời điểm hiện tại; trả placeholder `System` cho history event tự động và `System` làm causer trong `TaskActivityHistoryResource`; xử lý slot quá hạn ngay lúc mua gói (`SubscriptionPurchaseService`).
- **`e82f1a285` · PR #1484 (`!` breaking) · main** — **Ngừng set refresh cookie** (`AuthCookie` bị xoá) ở login/refresh/logout/social callback; `RefreshTokenRequest` chuyển sang nhận `refresh_token` trong body (giữ tương thích tạm cookie cho client cũ). Khớp với đổi auth của FE ở [2026-12-09](./mpm_changelog_2026-12-09.md).
- **`b5c3c6e4d`, `2b206ffba` · PR #1483 · main** — `OneDrivePathResolver` gom phân giải đường dẫn đĩa trong 1 Graph call; cache redirect thumbnail lười trên trình duyệt.
- **`eb095b748` · PR #1481 · main** — Tách nhóm permission (`Project Packages`, `Project Settings`, `Project Mac Menu`, `Users`, `Roles`, `Permissions`, `Socials`…) và rõ tên hiển thị trong `PermissionSeeder`.
- **`b4862dbf9`, `cfbb65ea2`, `cf61c52c1`, `50ca6062e`, `7d293ae6a` · PR #1480, #1490–#1492 · main** — Thêm `PUT /api/v2/users/{id}/skills`, `PUT /api/v2/users/skills/bulk`, `GET /api/v2/skills/options`; kiểm tra `authorize('updateSkills')` trước khi load user; `SkillService` kế thừa `BaseService`.
- **`c3930b10b` · PR #1479 · main** — Thêm `GET /api/v2/request-groups/{id}/meta` trả `meta` (packages/addons/invoice_link/auto_renew/crm_url).
- **`ea4d4de2c` · PR #1477 · main** — Luôn seed slot `canva_request` cho mọi task type có mã `canva_request`.
- **`7e6097eaa` · PR #1489 · main** — Re-apply bộ lọc board tab thống nhất sau revert #1468.
- **`b96e00cbd`, `bbbcee166`, `bb9a5bd72` · PR #1473–#1475 · main** — Thêm `avatar` vào user options response; expose biến `task_type` trong `AutomationContext`; thêm case `ALL` vào `TaskBoardTab`.

## 3. `mpm-db` (Schema & command)

- **`8b22737` · PR #132 (merge `9b5c14d`) · develop ✅, `origin/main` ✅ (qua #133/#135)** — Thêm `projects.request_group_id` (`unsignedBigInteger`, nullable) qua `2026_12_10_091753_add_request_group_id_column_to_projects_table.php`; **không có FK, index hay backfill**.
- **`1d650b5` · PR #133 · develop → `origin/main`** — Đưa `e495452` (12-09) + `8b22737` lên `origin/main`.

## 4. Điểm cần lưu ý

- Cặp PR #107/#108 đổi tên permission `skills.*` → `task-skills.*` trong 1 ngày; cần seed lại permission và `permission:cache-reset` khi deploy.
- `projects.request_group_id` không có ràng buộc FK ở tầng DB; tính toàn vẹn nằm ở tầng ứng dụng.

---
[← 2026-12-09](./mpm_changelog_2026-12-09.md) | [Mục lục](./mpm_changelog.md) | [2026-12-11 →](./mpm_changelog_2026-12-11.md)
