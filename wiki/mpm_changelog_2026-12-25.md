---
id: mpm_changelog_2026-12-25
title: "Nhật ký thay đổi MPM — 2026-12-25"
type: research
status: draft
tags: [mpm, changelog, daily, activity, onedrive, 2026-12-25]
last_updated: 2026-12-25
---

# Nhật ký thay đổi MPM — 2026-12-25

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Đợt fetch này chỉ có commit mới trên `customer-macusa origin/develop` (`d1325ed65` → `393509ac8`, PR #1598, 25/12); 4 repo còn lại không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `customer-macusa` (Backend Laravel)

### `71d792fd8` · PR #1598 (`393509ac8`, merge `update/path_base_activities`) · `origin/develop`

- **`ActivityMediaPathGenerator` đổi đường dẫn OneDrive của file Activity:** từ `{project_folder_id}/Call/{media_id}/` sang **`{project_folder_id}/Call/Record/`** (khi `activity_file_kind = recording`) hoặc **`{project_folder_id}/Call/Transcript/`** (khi `activity_file_kind = transcript`), lấy theo custom property `Activity::FILE_KIND_CUSTOM_PROPERTY`. Thêm hằng `CALL_FOLDER`/`RECORDING_FOLDER`/`TRANSCRIPT_FOLDER` và `resolveKindFolder()`; áp dụng cho cả `PendingMedia` scope `activity` (qua `PendingMediaPathGenerator`) lẫn `Activity`.
- **Hệ quả trực tiếp (comment trong code):** các file **cùng tên trong cùng loại sẽ ghi đè nhau** trên OneDrive vì không còn thư mục `{media_id}` để tách; `match()` không có nhánh mặc định nên media thiếu/invalid `activity_file_kind` sẽ ném lỗi khi sinh path.
- Cập nhật unit test `ActivityMediaPathGeneratorTest` (tách 2 test recording/transcript) và `PendingMediaPathGeneratorTest`.

**Rủi ro & migration:** file đã upload trước đổi này vẫn nằm ở `{project_folder_id}/Call/{media_id}/...` → cần backfill/di chuyển file cũ hoặc giữ đường dẫn cũ cho media cũ; đồng thời rà soát trùng tên file khi bật `TASK_MEDIA_DISK=onedrive`. Đĩa `public` (mặc định) không bị ảnh hưởng vì `usesOneDriveDisk()` trả `false`.

## 2. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `6690ce5` (24/12, #158) | #144–#158 chỉ trên `develop` |
| `customer-macusa` | `495f6b22c` (24/12, #1597 revert #1596) | `393509ac8` (25/12, #1598) | `develop` mang thêm #1575/#1576/#1582–#1585/#1586–#1595/#1598 |
| `mpm-db` | `ce2fe30` (11/12, #135) | `346709e` (24/12, #150) | `main` tụt 18 commit migration |
| `wpm` | `bdd0e020` (24/12, #624) | `d2da33ec` (24/12, #625) | `develop` đã merge `main` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 3. Việc tồn đọng

1. Quyết định cách xử lý file Activity đã lưu trên OneDrive ở path cũ `{project_folder_id}/Call/{media_id}/` trước khi deploy #1598 (backfill path/file hoặc giữ generator theo `media.created_at`/disk).
2. Nếu bật `TASK_MEDIA_DISK=onedrive`, chặn trùng tên file trong cùng loại (thêm suffix `media.id` hoặc unique name) để tránh ghi đè recording/transcript.
3. Đảm bảo mọi media Activity có custom property `activity_file_kind` hợp lệ (`recording`/`transcript`), otherwise `resolveKindFolder()` ném lỗi.
4. Các việc tồn đọng từ 24/12 vẫn giữ nguyên (xem [2026-12-24](./mpm_changelog_2026-12-24.md)): breaking `show_website`, FE create/edit ngược điều kiện, `PATCH /api/v2/websites/{id}`, retention file `detached`, CI frontend #133, migration `mpm-db origin/main`.

---
[← 2026-12-24](./mpm_changelog_2026-12-24.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
