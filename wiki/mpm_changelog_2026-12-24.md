---
id: mpm_changelog_2026-12-24
title: "Nhật ký thay đổi MPM — 2026-12-24"
type: research
status: draft
tags: [mpm, changelog, daily, activity, ads, project, 2026-12-24]
last_updated: 2026-12-24
---

# Nhật ký thay đổi MPM — 2026-12-24

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Trang ghi 3 đợt fetch ngày 24/12: **đợt 1** `mpm_fe` #155 (`3d91ba6`); **đợt 2** `mpm_fe` #156 (`4fbab8b`), `customer-macusa` #1587/#1588/#1589 (`2563bac7f`), `mpm-db` #148 (`35e74b0`); **đợt 3** `customer-macusa` #1590 (`fe04d70ee`). `wpm` và `clients-macusaone` không đổi. Mọi nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm_fe` (Frontend Next.js)

### `3d91ba6` · PR #155 (`Chore/sundry`) · `origin/develop`

PR gộp nhiều chỉnh sửa (67 file, +1588/−1045), trọng tâm là **đổi hợp đồng Activity theo BE #1582**, **đồng bộ Ads theo BE #1575**, **chuyển Dual Price Rate sang Core Info** và **sửa upload/filter/task**.

#### 1.1 Activity / Call Summary — khớp Spatie Media Library (BE #1582)

- `activityService.createActivity` bỏ `multipart/form-data`, gửi thẳng JSON `CreateActivityRequest`; `editActivity` đổi từ `POST` multipart `_method: PATCH` sang **`PATCH` JSON** (`/projects/{projectId}/activities/{activityId}`).
- Thêm `activityService.uploadActivityMedia(projectId, { kind: 'recording' | 'transcript', file })` → `POST /projects/{projectId}/activities/files` (multipart `kind` + `file`, có `onUploadProgress`), trả `FileResponse`; kèm 2 hook `useUploadActivityMedia` và `useUploadActivityMediaFile`.
- Payload tạo/sửa Activity thay `recording`/`transcript` (`File`) bằng `recording_media_ids`/`transcript_media_ids` (`number[]`); chi tiết thay `recording_item_id`/`transcript_item_id` và `recording`/`transcript` đơn lẻ bằng `recordings`/`transcripts` (`FileResponse[]`). `mapActivityDetailToFormValues`, `buildCreateActivityRequest`, `map-activity-server-field`, `resetFieldsHiddenByCallStatus` cập nhật theo.
- `FormRecordSection` thay preview đơn file bằng `ActivityMediaUploadField`: **chọn nhiều file, tự upload ngay** khi chọn, theo dõi tiến độ, **retry khi lỗi**, xoá file mới hoặc file cũ (`hiddenExistingIds`); render `ActivityMediaUploadRow` + `ExistingFileAttachmentRow` trong `activity-media-attachment.tsx`. Yêu cầu `project_id` hợp lệ trước khi upload.
- Validation `createActivityFormSchema`: thêm `variant: 'create' | 'schedule'` (chỉ `action: 'save', variant: 'create'` bắt buộc `services` + `call_result`; `ScheduleSheet` dùng `variant: 'schedule'` nên không bắt buộc 2 field này); `ScheduleServiceSection` gọi `clearErrors('services')` khi xoá row.
- `buildActivityName` đổi nhãn call type từ `label` → `code`, bỏ dấu phẩy trước phần zipcode/project; `EditActivityPage` hiển thị tiêu đề `Call Summary #<activityId>` (trước bỏ qua `activityId`); sau khi sửa Activity gọi `handleRefresh()` thay vì `goToActivityList()`.
- **`FormCallDetailSection`**: ô customer dùng `ComboboxCreateEmpty` → mở `NewCustomerModal` khi gõ tên chưa có, tự thêm option mới và `setValue('customer_id', ...)` sau khi tạo — tạo customer ngay trong form Activity.

#### 1.2 Ads Management — khớp BE #1575

- `CreateAdsPackageForm`/`schema`/`types`/`sheet`: **bỏ `package_id`** khỏi form, payload và schema (không còn dropdown gói DIGITAL); backend tự resolve MAIN/DIGITAL package.
- `EditAdsPackageForm`/`edit-ads-package-schema`: `status = DONE` bắt buộc `link_set_ads` là URL hợp lệ (`linkRequired`/`linkInvalid`); `skip_reason` chỉ hiển thị và bắt buộc khi `status = SKIP`, tự xoá giá trị/lỗi khi đổi sang trạng thái khác.
- `ListAdsView`: **bỏ filter `project_id`**, đổi nhãn filter `Performance` → `PM Set`.

#### 1.3 Project Info — chuyển Dual Price Rate sang Core Info

- `dp_rate_amount`/`dp_rate_unit` dời từ `WEB_DESIGN_FIELDS` + `UpdateWebDesignRequest`/`EditWebDesignSheet` sang **`CORE_INFO_FIELDS` + `UpdateCoreInfoRequest` + `EditCoreInfoSheet`** (nhập số + toggle `%`/`$`), thêm vào `createUpdateCoreInfoSchema` và `mapProjectToCoreInfoFormValues`.
- `WebDesignSection`: chỉ render `InfoCard` "Web & Design" khi có website, thêm mô tả card, icon `GlobeIcon`, gộp header thành `CollapsibleTrigger`; `WebsiteItem` thêm nút copy URL, nút `Edit` (chưa gắn handler), bỏ `FieldValue copyable` và badge `live` trùng; `WebsiteStateBadge` đổi màu/variant (`build` → `revert`, `suspended` → `secondary` + `outline`); `InfoCard` nhận `icon`, bo góc `rounded-3xl`; thêm 3 key mô tả card trong `en.json`.

#### 1.4 Task, Combobox & Upload chung

- `TaskAttachment`: nút Remove trước đây **không có onClick** giờ xoá attachment khỏi state và `media_ids`; bỏ `media_id` trùng, dùng `file.id` làm `media_ids` (khớp `TaskMediaFile`).
- `tasks-status-quick-bar.tsx` thêm `resolveTabOwnedFilters(query)` dùng chung cho `TaskTableView` và tab count: giá trị URL thắng,otherwise lấy filter cấu trúc của tab (`statuses`, `pool_assignment`, `task_type`) ngay từ lần fetch đầu; bỏ `useEffect` đồng bộ trễ sang URL trong `TasksView`.
- `ComboboxSelect`/`ComboboxMultiSelect` hỗ trợ slot `empty`/`footer` nhận `{ keyword }`, trích `ComboboxCreateEmpty` và `resolveComboboxSlot`; `ProjectSelect` refactor dùng `useInfiniteSelectOptions`.
- `useUploadProgress` viết lại theo `requestAnimationFrame`: 1→50 theo axios, 50→90 chờ server, `complete()` animate 90→100 (~3s) rồi giữ 1s mới resolve; `useUploadPendingMediaFiles` và `useCreateFeedback` `await complete()` thay vì `wait(350)`.
- Sửa layout grid `minmax(0,1fr)` trong `LayoutFieldEditor`/`LayoutPageTab`; export `BadgeVariant`/`BadgeColor`.

#### 1.5 Code đang dở (không coi là tính năng phát hành)

- `src/app/(dashboard)/call-summary/page.tsx` mới nhưng chỉ render chữ `test` (`ListActivityView` bị comment), link sidebar `/call-summary` cũng bị comment.
- `src/modules/activity/views/list.txt` (207 dòng) là bản copy danh sách Activity chưa hoàn thiện (thiếu `projectId`, `filterSiteValues`...).

**Trạng thái nhánh:** `mpm_fe origin/main` = `f9fa23f` (23/12, #154); `origin/develop` = `3d91ba6` (24/12, #155). #155 **chỉ có trên `develop`**.

## 2. Đợt 2 — commit mới các repo ngày 24/12

### 2.1 `mpm_fe` — `4fbab8b` · PR #156 · `origin/develop`

- `MultiplePostsGrid` dùng lại helper clipboard có sẵn (`escapeClipboardCell`, `isPasteableField`, `mapClipboardCellsToFields` từ `@/shared/lib/ag-grid`): **escape khi copy**, paste map theo field của cột hiển thị bắt đầu từ ô focus (trước lọc riêng danh sách cột pasteable → lệch cột khi có cột trung gian không pasteable), vẫn parse `schedule_date`/`schedule_time`.
- Bỏ `wrapText: true`, đổi sang `cellStyle: { whiteSpace: 'pre-wrap' }` + `content-start` để giữ xuống dòng `Alt+Enter` từ Excel thay vì bị gộp; xoá import `useState` thừa trong create-ads-package-form.

### 2.2 `customer-macusa` — `origin/develop`

- **`d56ccaf35` · PR #1588 (`df47a35d7`, merge)** — **Bỏ toàn bộ giới hạn định dạng/kích thước** khi upload file Activity: xoá `ActivityFileConstant` (500 MB, danh sách extension/MIME), bỏ `max:512000` và kiểm tra extension trong `UploadActivityFileRequest` (vẫn yêu cầu `project_folder_id` nếu `TASK_MEDIA_DISK=onedrive`), bỏ `acceptsMimeTypes` trên collection `recordings`/`transcripts`, set `media-library.max_file_size = PHP_INT_MAX` trong `ActivityServiceProvider`; đổi collection tạm sang `PendingMedia::ACTIVITY_PENDING_COLLECTION = 'activity_pending_attachments'` để **không bị `onlyKeepLatest(20)`** dọn như `pending_attachments`. Giờ chỉ còn giới hạn cấu hình PHP (`upload_max_filesize`/`post_max_size`) và disk.
- **`66cb17d94` · PR #1587** — Thêm `hide_website` (boolean, default `false`) vào `task_types` + fillable/casts `TaskType`, Store/UpdateRequest **V1 & V2**, `TaskTypeResource` V1/V2 và `TaskFormLookups::taskTypeConfigForJs`; cho phép `extra_fields.*.width` (`nullable|integer|min:0`) trên cả V1/V2; thêm test V1 mới và mở rộng test V2 dùng `CreatesFullSchema`. FE cần đọc `hide_website` để ẩn field website và `extra_fields.*.width` để đặt độ rộng.
- **`2563bac7f` · PR #1589** — **Đổi resolve gói DIGITAL theo chữ cái gói thay vì subscription**: thêm `PackageRepository::getActiveMainByCategoryCode()` + `PackageService::getActiveMainByCode()` (map `UPPER(TRIM(code)) → Package`, lọc `type=MAIN`, `is_active=true`, `category.code=DIGITAL`); `ProjectAdsPackageService::create()` và `GenerateMonthlyAdsPackagesService` bỏ lookup `ProjectPackage` / `PackageLabelMatcherService`, dùng `project->has_digital_service` + `project->digitalPackageLetter()` để lấy đúng 1 `package_id` từ catalog (422 nếu không khớp). Job hàng tháng mở rộng từ `doing()` sang **`DOING` + `PENDING_PAYMENT`**, mỗi project tối đa 1 row/tháng (trước có thể nhiều row nếu nhiều subscription active).

### 2.3 `mpm-db` — `35e74b0` · PR #148 (`439081d`, 23/12) · `origin/develop`

- Migration `2026_12_23_000000_add_hide_website_to_task_types_table.php`: thêm `task_types.hide_website` boolean `default(false)` sau `hide_attachment`, có guard `hasTable`/`hasColumn`; `down()` drop column. Khớp BE #1587. `origin/main` vẫn `ce2fe30` (11/12).

### 2.4 Đợt 3 — `customer-macusa` `fe04d70ee` · PR #1590 (`264a0dd9a`) · `origin/develop`

- **Bỏ xoá file khi gỡ recording/transcript khỏi Activity:** thay vì `$media->delete()`, `ActivityService::syncMediaOfKind()` gọi `$activity->detachMedia($media)` → đổi `collection_name` sang `Activity::DETACHED_COLLECTION = 'detached'` (vẫn giữ `model_type`/`model_id` trỏ tới Activity, **không xoá row `media` lẫn file vật lý** trên disk); thêm collection `detached` dùng chung `task_media_disk`.
- `guardAttachableMedia()` cho phép **gắn lại chính `media.id` đã detach** nếu trùng `Activity`, cùng `activity_id` và cùng `kind`; file của Activity khác vẫn bị chặn `fileAlreadyAttached()`.
- Test cập nhật/bổ sung: thay `recording_media_ids` bằng id mới, gửi mảng rỗng, hoặc gắn lại id cũ đều giữ file tồn tại và không tạo row `pending_media`.
- **Rủi ro:** file detached tích lũy vô hạn trên `public`/`onedrive` nếu không có job dọn; cần chính sách retention trước production.

### 2.5 Các repo còn lại

`wpm` (`4699b6a2` / `13c85312`) và `clients-macusaone` (`b3a3f28` / `827df9a`): **không có commit mới** trên `main`/`develop`.

## 3. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `4fbab8b` (24/12, #156) | #144–#156 chỉ trên `develop` |
| `customer-macusa` | `0e8eaa36b` (23/12, #1581) | `fe04d70ee` (24/12, #1590) | Đã đồng bộ #1578–#1581; `develop` mang thêm #1575/#1576/#1582–#1585/#1587–#1590 |
| `mpm-db` | `ce2fe30` (11/12, #135) | `35e74b0` (24/12, #148) | `main` tụt 16 commit migration |
| `wpm` | `4699b6a2` (23/12, #623) | `13c85312` (21/12, #620) | `main` hơn #622/#623 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 4. Việc tồn đọng

1. **Đối chiếu hợp đồng Activity FE #155 ↔ BE #1582:** FE giờ gửi JSON `recording_media_ids`/`transcript_media_ids`, `PATCH` JSON khi edit, upload riêng qua `POST .../activities/files` (`kind` + `file`) — bỏ hẳn multipart `_method: PATCH`; kiểm tra backend chấp nhận `PATCH` và trả `recordings`/`transcripts` mảng `FileResponse`.
2. **Ads FE #155 ↔ BE #1575:** form create không còn gửi `package_id`; form edit chặn `DONE` thiếu `link_set_ads` URL hợp lệ — khớp rule `url` của backend.
3. **Dual Price Rate:** trên `develop`, `dp_rate_amount`/`dp_rate_unit` chỉ còn sửa được ở Core Info sheet; verify field permission `canViewField`/`canEditField` cho 2 field này và payload `UpdateCoreInfoRequest` ở backend.
4. Xem lại #155 các đoạn WIP (`/call-summary` render `test`, `list.txt`, nút `Edit` trên `WebsiteItem` chưa gắn handler) trước khi merge `develop` → `main`; khôi phục CI frontend (#133).
5. `mpm-db` `origin/main` vẫn dừng 12-11; migration `2026_12_16_140948` xung đột unique auto-assign chưa xử lý; migration #148 (`hide_website`) chỉ mới trên `develop`.
6. Rà soát rủi ro #1588 (bỏ mọi giới hạn extension/MIME/500 MB khi upload Activity) trước production: nên chặn ở proxy/PHP (`upload_max_filesize`) và cân nhắc whitelist lại nếu không muốn nhận file tuỳ ý; collection tạm mới `activity_pending_attachments` cần có quy trình dọn file abandoned.
7. Đối chiếu FE với BE #1587 (`task_types.hide_website`, `extra_fields.*.width`) và #1589 (Ads resolve theo `digitalPackageLetter()` + bao gồm `PENDING_PAYMENT`, tối đa 1 gói/project/tháng) trước merge `develop` → `main`.
8. #1590 giữ lại `media` + file vật lý trong collection `detached` khi gỡ file Activity: cần job retention/dọn file detached (đặc biệt trên OneDrive) để tránh tích lũy dung lượng; FE không cần đổi gì vì `media.id` cũ có thể gắn lại.

---
[← 2026-12-23](./mpm_changelog_2026-12-23.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
