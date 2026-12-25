---
id: mpm_changelog_2026-12-25
title: "Nhật ký thay đổi MPM — 2026-12-25"
type: research
status: draft
tags: [mpm, changelog, daily, activity, onedrive, 2026-12-25]
last_updated: 2026-12-25
---

# Nhật ký thay đổi MPM — 2026-12-25

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 25/12 ghi 4 đợt fetch: **đợt 1** `customer-macusa` #1598 (path OneDrive, **đã bị thay ở đợt 4**); **đợt 2** #1599 (gom thông báo dự án); **đợt 3** `mpm_fe` `dec587c` + `customer-macusa` #1600/#1601; **đợt 4** `customer-macusa` #1602 (tách permission website) + #1603/#1604 (di chuyển file Activity vào thư mục tên activity). `mpm-db`, `wpm`, `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `customer-macusa` (Backend Laravel) — đợt 1

### `71d792fd8` · PR #1598 (`393509ac8`, merge `update/path_base_activities`) · `origin/develop` **(đã bị thay bởi #1603/#1604, xem §5)**

- **`ActivityMediaPathGenerator` đổi đường dẫn OneDrive của file Activity:** từ `{project_folder_id}/Call/{media_id}/` sang **`{project_folder_id}/Call/Record/`** (khi `activity_file_kind = recording`) hoặc **`{project_folder_id}/Call/Transcript/`** (khi `activity_file_kind = transcript`), lấy theo custom property `Activity::FILE_KIND_CUSTOM_PROPERTY`. Thêm hằng `CALL_FOLDER`/`RECORDING_FOLDER`/`TRANSCRIPT_FOLDER` và `resolveKindFolder()`; áp dụng cho cả `PendingMedia` scope `activity` (qua `PendingMediaPathGenerator`) lẫn `Activity`.
- **Hệ quả trực tiếp (comment trong code):** các file **cùng tên trong cùng loại sẽ ghi đè nhau** trên OneDrive vì không còn thư mục `{media_id}` để tách; `match()` không có nhánh mặc định nên media thiếu/invalid `activity_file_kind` sẽ ném lỗi khi sinh path.
- Cập nhật unit test `ActivityMediaPathGeneratorTest` (tách 2 test recording/transcript) và `PendingMediaPathGeneratorTest`.

**Rủi ro & migration:** file đã upload trước đổi này vẫn nằm ở `{project_folder_id}/Call/{media_id}/...` → cần backfill/di chuyển file cũ hoặc giữ đường dẫn cũ cho media cũ; đồng thời rà soát trùng tên file khi bật `TASK_MEDIA_DISK=onedrive`. Đĩa `public` (mặc định) không bị ảnh hưởng vì `usesOneDriveDisk()` trả `false`. **Đợt 4 (#1603/#1604) đã thay `Call/Record`/`Call/Transcript` bằng `Call/Pending/{media_id}` → `Call/{activity_name}`.**

## 2. Đợt 2 — `customer-macusa` `ad34116e2` · PR #1599 (`60c9897a6`, merge `fix/project-change-notification-coalesce`) · `origin/develop`

- **Đổi tên job thông báo:** `App\Jobs\Project\NotifyProjectChangeJob` → **`SendProjectChangeNotificationJob`** (xóa file cũ, thêm file mới ~811 dòng); cập nhật mọi nơi gọi: `CancelExpiredSubscriptionsCommand`, `PackageHoldService`, `SubscriptionRenewalService`, `SubscriptionSyncService`, `ProjectPartialUpdateService`, `ProjectRenewService`, `ProjectService`.
- **Gom thông báo sau khi transaction commit:** thêm `ProjectChangeNotificationCollector` (đăng ký `$this->app->scoped(...)` trong `ProjectServiceProvider`): mọi lần `SendProjectChangeNotificationJob::notify()` (còn gọi `SystemSettingService` kiểm tra `STATUS_GROUP_ID`) chỉ **ghi nhận vào bộ nhớ theo `project_id` + `DB::transactionLevel()`** và đăng ký `DB::afterCommit()`, `DB::afterRollBack()` (bỏ các entry có `level >= level rollback`).
  - Khi outer transaction commit: lấy `before` của entry đầu, gom option (`reason`, `renew_month` lấy giá trị cuối có giá trị); nếu **status dự án đổi** → gửi **1 thông báo toàn dự án** (bỏ `affected_service(s)`); nếu status không đổi → gom `affected_services` **theo `status`**, dedupe theo `type` (`web`/`digital`/`seo`) để gộp nhiều dịch vụ cùng trạng thái vào 1 scope label; entry renew không có affected service gửi riêng.
  - `SubscriptionSyncService::syncFromActivePackages()` bỏ vòng lặp gọi notify riêng từng `affectedService`, chuyển một danh sách `affected_services` vào options.
- **`ProjectStatus`:** thêm `label()` và `options()` sinh từ `cases()`; **nhãn `CANCELLED` đổi `'Cancelled'` → `'Cancel'`** (ảnh hưởng text Telegram/options); `SendProjectChangeNotificationJob` dùng `label()` cho scoped status (`HOLD`/`PENDING_PAYMENT`/`CANCELLED`).
- Thêm `ProjectAccountManagerToken::UNASSIGNED_NAMES` (`'unkown am'`, `'unknown am'`) coi là chưa gán AM; đổi tên test `NotifyProjectChangeJobTest` → `SendProjectChangeNotificationJobTest`, bổ sung test merge rename / merge scoped services / whole-project scope.

**Tác động:** giảm spam Telegram khi một thao tác (renew, hold, expire, sync) sinh nhiều lần cập nhật project trong cùng transaction; thông báo chỉ gửi khi transaction **thực sự commit**, không gửi cho transaction rollback.

## 3. Đợt 3 — 25/12 (fetch mới nhất)

### 3.1 `mpm_fe` — `dec587c` (merge `f005747`) · `origin/develop`

- **`buildActivityName` đổi rule đặt tên Activity:** bỏ hoàn toàn ghép `call_type` (`service – callType`) và separator; giờ chỉ lấy **label dịch vụ** (`OTHER` thêm ` - {service_other_name}`), dedupe, rồi `, {zipcode} {project_name}`. Mô tả field cập nhật theo. → Tên Activity ngắn hơn, không còn mã call type (khác BR-13 cũ).
- **Edit Activity:** khoá `call_status` (`FormCallResultSection lockCallStatus`) và chặn `openScheduleFlow()` khi activity đã lưu `call_status`; thêm link `"Create by #<parent_activity_id>"` trên navbar; thay text lỗi đơn giản bằng `TableEmpty` phân biệt **404 / không tìm thấy / không có quyền** vs **lỗi tải** (hiện `error.response.data.message`), kèm 2 key i18n mới.
- **Create Activity:** `ActivityFormCheckModeProvider` đổi `mode="schedule"` → `mode="report"`.
- **UI:** `SectionContainer` dùng `Card`/`CardHeader`/`CardContent`/`CardDescription`/`CardAction`; dọn style `FieldLabel` ở `FormCallResultSection`/`FormNextActionSection`.
- **Task type / task `get_page`:** thêm 4 token `{{project.main_location.socials.facebooks|instagrams|gmbs|yelps}}`; `extra_field.default` có thể là biến template `{{...}}` → `getPageFromProjectTemplate()` khớp `templateVariables` và normalize thành `{ pages }`; thêm `isEmptyGetPageValue()`, nhận diện object có `pages` trong `CreateTaskForm` & `useExtraFieldTemplateDefaults`.

### 3.2 `customer-macusa` — `origin/develop`

- **`9ee3e337a` · PR #1600** — `SendProjectChangeNotificationJob::buildProjectLink()` **chỉ link mã dự án** `(<a href="{projectUrl}">Mã: {id}</a>)`, tên dự án để in đậm không còn là link (trước bọc cả tên trong `<a>`); kèm test.
- **`d9b994bc1` · PR #1601 (`9038b1442`, merge)** — Thêm 5 attribute `#[BodyParameter]` (`color_template`, `web_layout`, `menu_web`, `content` ≤1000 ký tự, `web_page_content` array|null) cho `WebsiteApiController::update` để Scramble sinh tài liệu API đúng (không đổi validation/runtime).

## 5. Đợt 4 — `customer-macusa` `9038b1442` → `3c1e28477` · PR #1602/#1603/#1604 · `origin/develop`

### 5.1 `2f00c662e` · PR #1602 (`95c92a766`) — Tách permission field website

- `UpdateWebsiteRequest` (`PATCH /api/v2/websites/{id}`) đổi `getScreenKey()` từ `projects.info.edit` → **`projects.info.website.edit`**.
- `UpdateProjectRequest` (**V2 + legacy**) **xoá toàn bộ rule/attribute/bypass/prepare** cho `color_template`, `web_layout`, `content`, `menu_web`, `web_page_content` (và các rule lồng `web_page_content.pages.*`) → các field này chỉ còn cập nhật qua `PATCH /api/v2/websites/{id}`.
- `FieldPermissionSeeder`: thêm màn hình **`projects.info.website.edit`** (group `Projects`, name `Project Website Edit`) với 5 field trên và ma trận `view`/`edit` theo role (~7000 dòng seeder); chuẩn hoá display name của `projects.index` về key thường, thêm `mac_menu_content`, `mac_menu_sync`, `web_page_content` và tối ưu query role.

### 5.2 `e17530000` · PR #1603 (`476abc869`) + `c56da83b2` · PR #1604 (`3c1e28477`) — Di chuyển file Activity sau khi lưu

- **Thay thế path #1598:** `ActivityMediaPathGenerator` bỏ `Call/Record`/`Call/Transcript`, dùng `Activity::FOLDER_NAME_CUSTOM_PROPERTY = 'activity_folder_name'`:
  - khi upload tạm (chưa có activity): `{project_folder_id}/Call/Pending/{media_id}/`;
  - sau khi activity lưu và có `activity_folder_name`: `{project_folder_id}/Call/{activity_folder_name}/`.
- Thêm `ActivityMediaFolderService::moveToActivityFolder()`: chạy **sau `DB::transaction` commit** trong `createForProject`/`updateForProject` (`moveMediaAndReload()` + reload activity để trả URL cuối), chọn media collection `recordings`/`transcripts` chưa có `activity_folder_name`, sanitize `$activity->name` bằng `ProjectFolderNameSanitizer`, dùng `Storage::move()` (OneDrive metadata move, **không upload lại**), xoá thư mục `Pending` sau khi move.
- Chịu lỗi mềm: move lỗi chỉ log warning (`ActivityException::mediaMoveFailed()` 500 cho API, không làm fail lưu activity), file giữ ở `Call/Pending` và **sẽ thử lại ở lần lưu Activity sau**; `moveFile()` kiểm tra `exists(targetPath)` khi lỗi để xử lý trường hợp file đã move nhưng chưa kịp save custom property. Có test idempotency, sanitize tên, retry và giữ pending khi lỗi.

## 6. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `f005747` (25/12, `dec587c`) | #144–#158 + `dec587c` chỉ trên `develop` |
| `customer-macusa` | `495f6b22c` (24/12, #1597 revert #1596) | `3c1e28477` (25/12, #1604) | `develop` mang thêm #1575/#1576/#1582–#1585/#1586–#1595/#1598/#1599/#1600/#1601/#1602/#1603/#1604 |
| `mpm-db` | `ce2fe30` (11/12, #135) | `346709e` (24/12, #150) | `main` tụt 18 commit migration |
| `wpm` | `bdd0e020` (24/12, #624) | `d2da33ec` (24/12, #625) | `develop` đã merge `main` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 7. Việc tồn đọng

1. **Đợt 4 thay thế #1598:** chạy seeder `FieldPermissionSeeder` để tạo màn hình `projects.info.website.edit` trước khi dùng `PATCH /api/v2/websites/{id}`; client gửi `color_template`/`web_layout`/`content`/`menu_web`/`web_page_content` sang project update API V2/legacy sẽ bị bỏ qua (xoá rule) → chuyển sang `PATCH /api/v2/websites/{id}`.
2. Với OneDrive: chạy `FieldPermissionSeeder`, rà soát file Activity cũ ở `Call/{media_id}` / `Call/Record` / `Call/Transcript` cần di chuyển sang `Call/{activity_folder_name}` hoặc gắn `activity_folder_name`; mới upload vào `Call/Pending/{media_id}` rồi tự move sau khi lưu activity. Nếu tên activity sanitize trống hoặc move lỗi, file nằm lại `Pending` chờ lần lưu sau.
3. FE #155 vẫn sửa `dp_rate_*` ở Core Info; đảm bảo gọi đúng `PATCH /api/v2/websites/{id}` cho các field website và có permission `projects.info.website.edit`.
4. #1599 đổi class job `NotifyProjectChangeJob` → `SendProjectChangeNotificationJob` và nhãn `CANCELLED` → `"Cancel"`; kiểm tra cron/queue/worker nào gọi trực tiếp tên job cũ hoặc so khớp chuỗi `"Cancelled"` trước deploy. Verify thông báo Telegram sau gom (status đổi → 1 thông báo toàn dự án; cùng status nhiều dịch vụ → 1 thông báo scope gộp) và không có notify cho transaction rollback.
5. `dec587c` thay đổi rule sinh tên Activity (không còn call type) và khoá `call_status` khi edit → đối chiếu với rule nghiệp vụ BR-13 / BE trước merge `develop` → `main`; kiểm tra `get_page` default dạng `{{...}}` với list template variable mới (4 social token).
6. #1600 chỉ link mã dự án trong thông báo Telegram → cập nhật nếu có tài liệu/hướng dẫn mong link vào tên dự án.
7. Các việc tồn đọng từ 24/12 vẫn giữ nguyên (xem [2026-12-24](./mpm_changelog_2026-12-24.md)): breaking `show_website`, FE create/edit ngược điều kiện, `PATCH /api/v2/websites/{id}`, retention file `detached`, CI frontend #133, migration `mpm-db origin/main`.

---
[← 2026-12-24](./mpm_changelog_2026-12-24.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
