---
id: mpm_changelog_2026-12-15
title: "Nhật ký thay đổi MPM — 2026-12-15"
type: research
status: draft
tags: [mpm, changelog, daily, revert, system-settings, login-pin, seo, 2026-12-15]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-15

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`ada70f2` · PR #135 · main + develop** — Revert toàn bộ tính năng `task.created` + `TemplateVariableTextarea` của #134 (xoá 739 dòng, khôi phục 67).
- **`5b23b3b` · PR #136 · main + develop** — Revert của revert #135 → **khôi phục lại toàn bộ #134**; net effect: tính năng vẫn bật.
- **`288c864` · PR #136 · main + develop** — Sửa i18n: bỏ dấu chấm trong 4 key validation automation rule (`task.created` → `task created`) để next-intl không parse thành key lồng; đổi key `"Search variables..."` → `"Search variables"` (giá trị hiển thị giữ nguyên).
- **`05e6e38` · PR #136 · main + develop** — Sửa `TemplateVariableTextarea`: khi chấp nhận gợi ý với con trỏ nằm giữa placeholder (`{project.na|me}`), mở rộng vùng thay thế tới `}` để ra `{project.name}` thay vì `{project.name}me}`.
- **`4bf7161` · PR #137 · develop (chưa lên main)** — `ProjectSearchCommand` hiển thị `ProjectLogo` từ `logo_url`/`logo_thumb_url`, thu gọn giao diện (bỏ badge trạng thái và external-link), thêm thông báo `noSearchResultsFor`, đổi `modal={false}`.

*(#131, #133 được merge vào develop trong ngày; #134/#135/#136 là chuỗi merge trên `main`.)*

## 2. `customer-macusa` (Backend Laravel)

- **`49327879c` · PR #1527 · main** — Thêm System Settings API V2 `/api/v2/system-settings` (index/store/show/update/destroy), `SystemSettingService`, `SystemSettingPolicy`, permissions mới trong `Permission`/`PermissionSeeder`.
- **`8847dfa75` · PR #1517 · main** — `SeoSyncService` đồng bộ `seo_id` từ `seo_sync_events` sang `projects.seo_id`; thêm command một lần `seo:backfill-project-seo-id` (`--dry-run`, `--chunk`, `--project`).
- **`0d578630d`, `8cf29829e`, `85a304816` · PR #1526 · develop** — Project Login PIN: `GET/POST /api/v2/projects/{id}/login-pin`, `POST .../reset`, `POST /api/v2/public/{slug}/verify-pin`; PIN 6 số chỉ lưu hash, trả plain 1 lần; xác thực Cloudflare Turnstile (`ValidTurnstile`, `config/services.php`); tách resource/repository.
- **`9564d9b24` · PR #1525 · develop** — Command `project:export-overview` (`--export`, `--project-ids`) xuất workbook xlsx 4 sheet Projects/Customers/Users/Logs (chỉ lấy log đổi `status`, `account_manager_id`, `package`, `end_date`) với `ActivityLogDatetimeNormalizer`.
- **`e9f192a07` · PR #1524 · develop** — Sau import design project, `DesignProjectImporter` dispatch `SendDailyPostDesignDigestJob` / `DailyPostDesignDigestService` gửi báo cáo AM digest.
- **`28f243dc5` · PR #1520 · develop** — Command `activity-log:clean-noise` (mặc định dry-run, `--apply --force --chunk`) xoá/sửa dòng `model_changes` chỉ khác khoảng trắng hoặc số điện thoại cùng chữ số.
- **`a7d348b1a` · PR #1518 · develop** — `TelegramService::sendMessage` hỗ trợ forum topic qua `chatId/threadId` → `message_thread_id`; đổi `formatExceptionForTelegram` sang HTML, bỏ `escapeMarkdown`, giới hạn parse mode hợp lệ.
- **`1052b706d` · PR #1529 · develop** — Tìm kiếm options task type theo token từ khóa (`TaskType::searchByName`) thay `ILIKE` toàn chuỗi.
- **`5c7deb5f5` · PR #1521 · develop** — `ProjectSearchResultResource` bổ sung `name`, `zipcode`, `package`, `logo_url`.
- **`22081ee13`, `9f5172ccf`, `8a07ffdb2` · PR #1523 · develop** — Nâng `laravel/boost` lên v2, chuyển cấu hình skill sang OpenCode và đồng bộ skills sang `.cursor`/`.claude`.
- **`3e307707c` · PR #1559 · develop** — Căn chỉnh `CreatesFullSchema` với schema pgsql local.
- **`a4f1c8f58` · PR #1530 · develop** — Khởi đầu CRUD `TaskChangeDeadlineReason` V2 (controller, request, resource, repository, exception).
- **Chưa merge (`feature/task-custom-fields-upgrade`)** — 12 commit nâng cấp custom field theo type với value object, canonical storage, validation, UI renderer, chặn regex backreference, kiểm tra min/max/thứ tự (một phần vào #1522 ngày 12-16).

## 3. `mpm-db` (Schema & command)

- Không có commit nào trong ngày.

## 4. Điểm cần lưu ý

- Chuỗi revert #134 → #135 → #136 kết thúc với `task.created` **bật** trên cả `main` và `develop`; cần đối chiếu FE/BE về validation self-loop và OR condition (đã có ở [12-14](./mpm_changelog_2026-12-14.md)).
- `activity-log:clean-noise` và `seo:backfill-project-seo-id` là command ghi dữ liệu; luôn chạy `--dry-run` trước.

---
[← 2026-12-14](./mpm_changelog_2026-12-14.md) | [Mục lục](./mpm_changelog.md) | [2026-12-16 →](./mpm_changelog_2026-12-16.md)
