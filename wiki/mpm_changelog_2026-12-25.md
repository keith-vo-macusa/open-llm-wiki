---
id: mpm_changelog_2026-12-25
title: "Nhật ký thay đổi MPM — 2026-12-25"
type: research
status: draft
tags: [mpm, changelog, daily, activity, onedrive, 2026-12-25]
last_updated: 2026-12-25
---

# Nhật ký thay đổi MPM — 2026-12-25

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 25/12 ghi 2 đợt fetch, đều trên `customer-macusa origin/develop`: **đợt 1** #1598 (`393509ac8`, path OneDrive) và **đợt 2** #1599 (`60c9897a6`, gom thông báo dự án sau commit); 4 repo còn lại không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `customer-macusa` (Backend Laravel)

### `71d792fd8` · PR #1598 (`393509ac8`, merge `update/path_base_activities`) · `origin/develop`

- **`ActivityMediaPathGenerator` đổi đường dẫn OneDrive của file Activity:** từ `{project_folder_id}/Call/{media_id}/` sang **`{project_folder_id}/Call/Record/`** (khi `activity_file_kind = recording`) hoặc **`{project_folder_id}/Call/Transcript/`** (khi `activity_file_kind = transcript`), lấy theo custom property `Activity::FILE_KIND_CUSTOM_PROPERTY`. Thêm hằng `CALL_FOLDER`/`RECORDING_FOLDER`/`TRANSCRIPT_FOLDER` và `resolveKindFolder()`; áp dụng cho cả `PendingMedia` scope `activity` (qua `PendingMediaPathGenerator`) lẫn `Activity`.
- **Hệ quả trực tiếp (comment trong code):** các file **cùng tên trong cùng loại sẽ ghi đè nhau** trên OneDrive vì không còn thư mục `{media_id}` để tách; `match()` không có nhánh mặc định nên media thiếu/invalid `activity_file_kind` sẽ ném lỗi khi sinh path.
- Cập nhật unit test `ActivityMediaPathGeneratorTest` (tách 2 test recording/transcript) và `PendingMediaPathGeneratorTest`.

**Rủi ro & migration:** file đã upload trước đổi này vẫn nằm ở `{project_folder_id}/Call/{media_id}/...` → cần backfill/di chuyển file cũ hoặc giữ đường dẫn cũ cho media cũ; đồng thời rà soát trùng tên file khi bật `TASK_MEDIA_DISK=onedrive`. Đĩa `public` (mặc định) không bị ảnh hưởng vì `usesOneDriveDisk()` trả `false`.

## 2. Đợt 2 — `customer-macusa` `ad34116e2` · PR #1599 (`60c9897a6`, merge `fix/project-change-notification-coalesce`) · `origin/develop`

- **Đổi tên job thông báo:** `App\Jobs\Project\NotifyProjectChangeJob` → **`SendProjectChangeNotificationJob`** (xóa file cũ, thêm file mới ~811 dòng); cập nhật mọi nơi gọi: `CancelExpiredSubscriptionsCommand`, `PackageHoldService`, `SubscriptionRenewalService`, `SubscriptionSyncService`, `ProjectPartialUpdateService`, `ProjectRenewService`, `ProjectService`.
- **Gom thông báo sau khi transaction commit:** thêm `ProjectChangeNotificationCollector` (đăng ký `$this->app->scoped(...)` trong `ProjectServiceProvider`): mọi lần `SendProjectChangeNotificationJob::notify()` (còn gọi `SystemSettingService` kiểm tra `STATUS_GROUP_ID`) chỉ **ghi nhận vào bộ nhớ theo `project_id` + `DB::transactionLevel()`** và đăng ký `DB::afterCommit()`, `DB::afterRollBack()` (bỏ các entry có `level >= level rollback`).
  - Khi outer transaction commit: lấy `before` của entry đầu, gom option (`reason`, `renew_month` lấy giá trị cuối có giá trị); nếu **status dự án đổi** → gửi **1 thông báo toàn dự án** (bỏ `affected_service(s)`); nếu status không đổi → gom `affected_services` **theo `status`**, dedupe theo `type` (`web`/`digital`/`seo`) để gộp nhiều dịch vụ cùng trạng thái vào 1 scope label; entry renew không có affected service gửi riêng.
  - `SubscriptionSyncService::syncFromActivePackages()` bỏ vòng lặp gọi notify riêng từng `affectedService`, chuyển một danh sách `affected_services` vào options.
- **`ProjectStatus`:** thêm `label()` và `options()` sinh từ `cases()`; **nhãn `CANCELLED` đổi `'Cancelled'` → `'Cancel'`** (ảnh hưởng text Telegram/options); `SendProjectChangeNotificationJob` dùng `label()` cho scoped status (`HOLD`/`PENDING_PAYMENT`/`CANCELLED`).
- Thêm `ProjectAccountManagerToken::UNASSIGNED_NAMES` (`'unkown am'`, `'unknown am'`) coi là chưa gán AM; đổi tên test `NotifyProjectChangeJobTest` → `SendProjectChangeNotificationJobTest`, bổ sung test merge rename / merge scoped services / whole-project scope.

**Tác động:** giảm spam Telegram khi một thao tác (renew, hold, expire, sync) sinh nhiều lần cập nhật project trong cùng transaction; thông báo chỉ gửi khi transaction **thực sự commit**, không gửi cho transaction rollback.

## 3. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `6690ce5` (24/12, #158) | #144–#158 chỉ trên `develop` |
| `customer-macusa` | `495f6b22c` (24/12, #1597 revert #1596) | `60c9897a6` (25/12, #1599) | `develop` mang thêm #1575/#1576/#1582–#1585/#1586–#1595/#1598/#1599 |
| `mpm-db` | `ce2fe30` (11/12, #135) | `346709e` (24/12, #150) | `main` tụt 18 commit migration |
| `wpm` | `bdd0e020` (24/12, #624) | `d2da33ec` (24/12, #625) | `develop` đã merge `main` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 4. Việc tồn đọng

1. Quyết định cách xử lý file Activity đã lưu trên OneDrive ở path cũ `{project_folder_id}/Call/{media_id}/` trước khi deploy #1598 (backfill path/file hoặc giữ generator theo `media.created_at`/disk).
2. Nếu bật `TASK_MEDIA_DISK=onedrive`, chặn trùng tên file trong cùng loại (thêm suffix `media.id` hoặc unique name) để tránh ghi đè recording/transcript.
3. Đảm bảo mọi media Activity có custom property `activity_file_kind` hợp lệ (`recording`/`transcript`), otherwise `resolveKindFolder()` ném lỗi.
4. #1599 đổi class job `NotifyProjectChangeJob` → `SendProjectChangeNotificationJob` và nhãn `CANCELLED` → `"Cancel"`; kiểm tra cron/queue/worker nào gọi trực tiếp tên job cũ hoặc so khớp chuỗi `"Cancelled"` trước deploy. Verify thông báo Telegram sau gom (status đổi → 1 thông báo toàn dự án; cùng status nhiều dịch vụ → 1 thông báo scope gộp) và không có notify cho transaction rollback.
5. Các việc tồn đọng từ 24/12 vẫn giữ nguyên (xem [2026-12-24](./mpm_changelog_2026-12-24.md)): breaking `show_website`, FE create/edit ngược điều kiện, `PATCH /api/v2/websites/{id}`, retention file `detached`, CI frontend #133, migration `mpm-db origin/main`.

---
[← 2026-12-24](./mpm_changelog_2026-12-24.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
