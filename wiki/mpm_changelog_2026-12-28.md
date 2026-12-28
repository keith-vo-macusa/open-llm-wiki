---
id: mpm_changelog_2026-12-28
title: "Nhật ký thay đổi MPM — 2026-12-28"
type: research
status: draft
tags: [mpm, changelog, daily, automation-rule, website, 2026-12-28]
last_updated: 2026-12-28
---

# Nhật ký thay đổi MPM — 2026-12-28

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 28/12 có commit mới trên `mpm_fe origin/main` (#165/#166), `customer-macusa origin/develop` (#1624) + `origin/main` (#1625), `wpm origin/main` (#630/#631); `mpm-db`, `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm_fe` — `4c3809e` · PR #165 · `origin/main`

- `ComboboxSelect` thêm prop **`wrapText`**: khi bật, label/description của option **xuống dòng thay vì truncate** (trigger vẫn cắt gọn); bổ sung `contentFullWidth` ở các combobox trong form automation rule (`create-task-form`, `update-field-form`, `automation-rule-actions-card`, `automation-rule-conditions-card`) và `size="sm"` ở `update-field-form` để tránh bị cắt/tràn trong sheet hẹp.
- Chưa merge ngược vào `develop`.

## 2. `customer-macusa` — `6193a35a9` · PR #1624 (`7199c75b1`, merge `fix/website-complete-without-web-id`) · `origin/develop`

- **Gỡ yêu cầu chọn `web_id` trước khi complete task website:** bỏ khối `in_array($taskTypeCode, WebsiteLifecycle::TASK_CODES_REQUIRING_WEB_ID, true) && is_null($currentWebId) && hasActiveWebsite()` (và `@throws TaskException`) khỏi `WebsiteLifecycleService::resolveWebIdForCompletion()` → **không còn ném `TaskException('Please select a target website before completing this task.')`**; task vẫn complete với `web_id = null`, website state không bị đổi (test `it_completes_suspend_website_without_selected_web_id`, `it_completes_initial_update_menu_without_selected_web_id` cập nhật theo).
- Đây là **thoái lui có chủ đích** so với rule siết chặt thêm trong #626 (25/12); constant `WebsiteLifecycle::TASK_CODES_REQUIRING_WEB_ID` vẫn còn nhưng không còn được dùng để chặn complete.
- Chưa lên `origin/main`.

## 3. Bổ sung 28/12 — `wpm origin/main` (#630/#631, fetch sau)

- **`98988557` · PR #630 (`055b40ed`)** — Đồng bộ với BE #1624: bỏ check `TASK_CODES_REQUIRING_WEB_ID` + `@throws TaskException` khỏi `WebsiteLifecycleService::resolveWebIdForCompletion()` → **không còn ném lỗi khi complete task website mà chưa chọn `web_id`**; test đổi từ `it_throws_when_requiring_web_id_and_none_selected()` sang `it_returns_null_when_requiring_web_id_and_none_selected()`.
- **`55d9ba6f` · PR #631 (`51659fb6`)** — `MacMenuWordPressClient::exportJson()` dùng `preg_replace('/^(?:\s*\xEF\xBB\xBF)+/', '', $body)` để **xoá một hoặc nhiều UTF-8 BOM** ở đầu response WordPress trước `json_decode()`, tránh lỗi cú pháp JSON với một số site.
- Cả 2 chưa có trên `wpm origin/develop`.

## 4. Bổ sung 28/12 (fetch sau) — Mac Menu CSV & JSON BOM toàn cục

- **`mpm_fe` `4c3809e` → `00cc612` · PR #166 (`4688903`, `9bd33c7`) · `origin/main`**: thêm **Export CSV cho Mac Menu** trong `MenuEditorModal` (chỉ tab Project, có `PermissionGuard [SYNC_MAC_MENU, UPDATE_MAC_MENU]`): `taskService.exportMacMenuCsv()` gọi `POST /projects/{projectId}/mac-menu/export-csv` với `{ mac_menu_content }` để **log lịch sử export**, sau đó `downloadMacMenuRowsCsv()` dùng `papaparse` xuất 17 cột chuẩn (`id`, `category_name`, ..., `category_inside_order`) kèm `\uFEFF` BOM cho Excel, invalidate `[PROJECT,'mac-menu','history']`; thêm `useExportMacMenuCsv`. Chưa merge ngược `develop`.
- **`customer-macusa` `407dd7ae5` → `9cb806844` · PR #1625 (`0affab6e9`, `[skip ci]`) · `origin/main`**: thêm **`JsonBomResponseMiddleware`** đăng ký global qua `Http::globalMiddleware()` trong `AppServiceProvider::boot()` → mọi response HTTP có `Content-Type: application/json` hoặc `*+json` đều bị strip **leading UTF-8 BOM/whitespace** (`/^(?:\xEF\xBB\xBF|[ \t\r\n])+/`), log warning khi có thay đổi và xoá header `Content-Length`; kèm 284 dòng test. Đây là bản **tổng quát** cho fix cục bộ `exportJson()` của WPM #631 (viết bằng Guzzle middleware thay vì chỉ `preg_replace` trong một client). Chưa merge ngược `develop`.

## 7. Bổ sung 28/12 (fetch sau) — Manual Post V2 lên `customer-macusa develop`

- **`customer-macusa` `6193a35a9` → `a282f29d6` · PR #1626 (`416c0e568` gốc 22/12, merge `feat/manual_post` 28/12)** — 44 file, +2033 dòng, module **Manual Post API V2** (từng nằm ở nhánh `origin/feat/manual_post` chưa merge, nay vào `develop`):
  - **Model/enum:** `PostType::Manual = 'manual'`, `ManualPostStatus` (`posted`/`scheduled` tính theo `scheduled_time <= nay`), `App\Models\PostEvidence` (bảng `post_evidences`), `Post::scopeManual()`/`scopeWithoutManual()`/`isManual()`/`manualPostStatus()`/`evidences()`, `ManualPostException`, `ManualPostConstant` (`/Report/Digital`, tối đa 5 evidence × 5 MB, `jpg|jpeg|png|webp`).
  - **Endpoint V2 (`auth:api`):** `GET/POST /api/v2/projects/{projectId}/manual-posts`, `GET/POST/DELETE /api/v2/manual-posts/{id}` (POST để update); `ManualPostResource` (kèm `socials`, `evidences`, `created_by`), `PostEvidenceResource`, `index` trả thêm `manual_counts: {posted, scheduled}`; quyền `Post::index|create|view|update|delete`.
  - **Nghiệp vụ (`ManualPostService`):** mỗi `post_dates` tạo 1 row `posts` `type=manual`, `status=posted`, `post_social.status=success` → **không bao giờ bị auto-post/post-now xử lý** (`SocialAutoPostService::getPosts()` thêm `withoutManual()`, `Modules/Post/.../SocialPostNowService` ném 400 cho manual). Evidence upload vào thư mục `/Report/Digital` qua `FileManagerService`, update thay toàn bộ evidence nếu gửi file mới; create yêu cầu `rows[].{post_dates, social_ids, content, evidences}`, kiểm tra social đã kết nối.
  - **Rủi ro triển khai:** **chưa có migration nào tạo bảng `post_evidences`** trong `mpm-db` lẫn `customer-macusa/database/migrations` (bảng chỉ được tạo trong test `CreatesFullSchema`) → phải bổ sung migration trước khi chạy production, nếu không mọi endpoint manual-post sẽ lỗi bảng không tồn tại.

## 10. Bổ sung 28/12 (fetch sau) — Manual Post V2 đổi sang `platforms` & bỏ cột `url` evidence

- **`customer-macusa` `a282f29d6` → `1a700438a` · PR #1627 + #1629 (`de7bf53e5`, 28/12, `develop`)**:
  - **Đổi hợp đồng request:** `social_ids` → **`platforms`** (`rows[].platforms` khi create, `platforms` khi update; giá trị là `SocialType` như `facebook`/`instagram`), `links` giờ key theo **platform** thay vì `social_id`. `ManualPostService::socialIdsByPlatform()` map platform → social duy nhất ở main location; nếu có >1 social cùng platform ném `ManualPostException::duplicatePlatformSocials()` (422), nếu thiếu ném `socialsNotConnected()`.
  - **Bỏ cột `post_evidences.url`** khỏi model/factory/test schema: `PostEvidenceResource::fileUrl()` sinh URL động từ `fileManagerItem.project.project_folder_id + item.path` qua `Storage::disk('onedrive')->url(...)` → link tự theo rename/move trong File Manager.
  - `ManualPostService extends BaseService`, đổi tên method `createManualPosts()`/`updateManualPost()`/`deleteManualPost()`/`findById()` (scoped `manual()`, id loại khác → 404 `ManualPostException::notFound()`); `reportDigitalFolder()` **tự tạo** `/Report` và `/Report/Digital` nếu thiếu (yêu cầu project có `project_folder_id`).
  - `CreatesFullSchema` bổ sung bảng `file_audit_logs`; test `ManualPostApiControllerTest` mở rộng +256 dòng.

## 11. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `00cc612` (28/12, #166) | `1e2fcdd` (25/12, #162) | `main` hơn #164/#165/#166, cần merge ngược `develop` |
| `customer-macusa` | `9cb806844` (28/12, #1625) | `1a700438a` (28/12, #1629) | `main` hơn #1625, `develop` hơn #1624/#1626/#1629 → cần merge 2 chiều |
| `mpm-db` | `fd7a659` (25/12, #151) | `346709e` (24/12, #150) | Đồng bộ (**vẫn thiếu migration `post_evidences`**) |
| `wpm` | `51659fb6` (28/12, #631) | `1debbcbf` (25/12, #626) | `main` hơn #628/#629/#630/#631, cần merge ngược `develop` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 12. Việc tồn đọng

1. **Bắt buộc:** viết migration tạo bảng `post_evidences` (**không có cột `url`**: `post_id`, `file_manager_item_id`, `sequence`, timestamps) trước khi deploy #1626/#1629; đồng thời đối chiếu FE Manual Post đã dùng payload `rows[].platforms` (không còn `social_ids`) và `links[platform]` chưa.
2. Với OneDrive: `PostEvidenceResource` cần `project_folder_id` và `FileManagerItem.path`; nếu thiếu trả `url = null`. Kiểm tra trùng social cùng platform ở main location (sẽ chặn 422 theo #1629).
3. Đối chiếu #1624 (BE) + #630 (WPM) với FE: nếu UI vẫn bắt chọn website trước khi hoàn thành task thì cần nới lại cho khớp backend (cả 2 repo đã bỏ rule, #626 giờ chỉ còn trong lịch sử).
3. Merge `main` → `develop` cho `mpm_fe` (#164/#165/#166), `customer-macusa` (#1625) và `wpm` (#628/#629/#630/#631); đưa `customer-macusa` #1624/#1626 lên `main` khi chốt.
4. FE #166 gọi `POST /projects/{projectId}/mac-menu/export-csv` — endpoint đã có trên cả `customer-macusa` (`routes/api/v1/project.php`, `Modules/Project/routes/V2/mac-menu.php`) lẫn `wpm` (`routes/api/project.php`); cần đối chiếu base URL/axios client FE đang trỏ tới backend nào để log lịch sử export đúng nơi.

---
[← 2026-12-27](./mpm_changelog_2026-12-27.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
