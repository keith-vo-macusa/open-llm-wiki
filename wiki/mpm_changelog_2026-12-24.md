---
id: mpm_changelog_2026-12-24
title: "Nhật ký thay đổi MPM — 2026-12-24"
type: research
status: draft
tags: [mpm, changelog, daily, activity, ads, project, 2026-12-24]
last_updated: 2026-12-24
---

# Nhật ký thay đổi MPM — 2026-12-24

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Trang ghi 4 đợt fetch ngày 24/12: **đợt 1** `mpm_fe` #155; **đợt 2** `mpm_fe` #156, `customer-macusa` #1587–#1589, `mpm-db` #148; **đợt 3** `customer-macusa` #1590; **đợt 4** `mpm_fe` #157/#158, `customer-macusa` #1593 (`main`) + #1586/#1591/#1592/#1595 (`develop`), `mpm-db` #149/#150, `wpm` #624/#625. `clients-macusaone` không đổi. Mọi nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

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
- **`66cb17d94` · PR #1587** — Thêm `hide_website` (boolean, default `false`, **đã đổi thành `show_website` ở đợt 4 / #1595 — xem §5.3**) vào `task_types` + fillable/casts `TaskType`, Store/UpdateRequest **V1 & V2**, `TaskTypeResource` V1/V2 và `TaskFormLookups::taskTypeConfigForJs`; cho phép `extra_fields.*.width` (`nullable|integer|min:0`) trên cả V1/V2; thêm test V1 mới và mở rộng test V2 dùng `CreatesFullSchema`.
- **`2563bac7f` · PR #1589** — **Đổi resolve gói DIGITAL theo chữ cái gói thay vì subscription**: thêm `PackageRepository::getActiveMainByCategoryCode()` + `PackageService::getActiveMainByCode()` (map `UPPER(TRIM(code)) → Package`, lọc `type=MAIN`, `is_active=true`, `category.code=DIGITAL`); `ProjectAdsPackageService::create()` và `GenerateMonthlyAdsPackagesService` bỏ lookup `ProjectPackage` / `PackageLabelMatcherService`, dùng `project->has_digital_service` + `project->digitalPackageLetter()` để lấy đúng 1 `package_id` từ catalog (422 nếu không khớp). Job hàng tháng mở rộng từ `doing()` sang **`DOING` + `PENDING_PAYMENT`**, mỗi project tối đa 1 row/tháng (trước có thể nhiều row nếu nhiều subscription active).

### 2.3 `mpm-db` — `35e74b0` · PR #148 (`439081d`, 23/12) · `origin/develop`

- Migration `2026_12_23_000000_add_hide_website_to_task_types_table.php`: thêm `task_types.hide_website` boolean `default(false)` sau `hide_attachment`, có guard `hasTable`/`hasColumn`; `down()` drop column. Khớp BE #1587, **sau đó #150 (đợt 4) rename đảo giá trị sang `show_website`**. `origin/main` vẫn `ce2fe30` (11/12).

### 2.4 Đợt 3 — `customer-macusa` `fe04d70ee` · PR #1590 (`264a0dd9a`) · `origin/develop`

- **Bỏ xoá file khi gỡ recording/transcript khỏi Activity:** thay vì `$media->delete()`, `ActivityService::syncMediaOfKind()` gọi `$activity->detachMedia($media)` → đổi `collection_name` sang `Activity::DETACHED_COLLECTION = 'detached'` (vẫn giữ `model_type`/`model_id` trỏ tới Activity, **không xoá row `media` lẫn file vật lý** trên disk); thêm collection `detached` dùng chung `task_media_disk`.
- `guardAttachableMedia()` cho phép **gắn lại chính `media.id` đã detach** nếu trùng `Activity`, cùng `activity_id` và cùng `kind`; file của Activity khác vẫn bị chặn `fileAlreadyAttached()`.
- Test cập nhật/bổ sung: thay `recording_media_ids` bằng id mới, gửi mảng rỗng, hoặc gắn lại id cũ đều giữ file tồn tại và không tạo row `pending_media`.
- **Rủi ro:** file detached tích lũy vô hạn trên `public`/`onedrive` nếu không có job dọn; cần chính sách retention trước production.

### 2.5 Các repo còn lại (tại đợt 3)

`wpm` và `clients-macusaone` khi đó không đổi; xem đợt 4 bên dưới cho `wpm` #624/#625.

## 3. Đợt 4 — fetch mới nhất ngày 24/12

### 3.1 `mpm_fe` — `4fbab8b` → `6690ce5` · PR #157, #158 · `origin/develop`

- **`15f57d8` · PR #157 (`feat(task): add grid width layouts...`)** — Khớp BE #1587/#1595 + bổ sung layout:
  - Task Type: thêm `show_website` vào schema/types/payload/`toTaskTypePayload`/`mapTaskTypeDetailToFormValues` và toggle `Show website` trong `TaskTypeFields`; `extra_fields` thêm `width` (`1–4` cột, mặc định `4`), `show_process` (chỉ khi `type = MAC_MENU`); thay `ExtraFieldTokensDialog` bằng component `Mention` gợi ý token khi gõ `{`; thêm `ExtraFieldLayout` (preview kéo thả lưới 4 cột) và nâng cấp `Sortable`.
  - Form task: `CreateTaskForm` chỉ hiện field `web_id` khi `formConfig?.show_website || !taskTypeId`, render `ExtraFieldControl` trong `grid-cols-4` theo `width`; `ExtraFieldSection` (edit) cũng render lưới 4 cột; `EditTaskSheet` thêm `TaskWebsiteField` **khi `!showWebsite`** (`taskTypeData?.data?.show_website ?? true`) — **ngược điều kiện với form tạo**, cần đối chiếu lại.
  - Xoá `task-head-field.tsx`, thêm `en.json` các key `Width`, `Show website`, `Hide website`, `Show process`, `Form layout - 4-column grid`; xoá file example `c-tree-3.tsx`.
- **`6690ce5` · PR #158 (`feat(ads-management): update performance user selection...`)** — `UserSelect`/`useUserOptions` nhận thêm `group`; form tạo Ads đổi nhãn `Performance` → `PM Set` và lọc `roles: ['PERFORMANCE'], group: 'PERFORMANCE'`; form edit và `AdsActionBar` cũng lọc `roles`/`group = PERFORMANCE`.

### 3.2 `customer-macusa` — `origin/main` `0e8eaa36b` → `c76ae854b` · PR #1593 (hotfix)

- **`7e11f8b0d`** — `SubscriptionSyncService` thêm `deriveProjectDates()`: **`start_date`** vẫn lấy sớm nhất toàn bộ lịch sử period; **`end_date`** giờ tính theo slot: khi còn slot chạy (`occupying`, không `PENDING_PAYMENT`) lấy **expiry sớm nhất** của các slot đó; khi không còn slot chạy lấy **ends muộn nhất** của slot `PENDING_PAYMENT` + slot đã đóng (trước chỉ lấy expiry active hoặc `ended_at` đóng cuối cùng → để lại `end_date` sai khi slot expired sang `pending_payment`). `dateEveryServiceStopped()` rút gọn thành `everyServiceStopped(): bool`; cập nhật `VerifyPackageDataCommand`, `docs/subscription-lifecycle.md` và feature test `ProjectPackagePurchaseGateTest`.

### 3.3 `customer-macusa` — `origin/develop` `fe04d70ee` → `d1325ed65`

- **`d23da4dea` · PR #1586** — Thêm `PATCH /api/v2/websites/{id}` (`WebsiteApiController::update`, `UpdateWebsiteRequest`, route `web.php`): cập nhật `color_template`, `web_layout`, `menu_web`, `content` (≤1000 ký tự) + `web_page_content` (array), lọc rule theo field permission `projects.info.edit`, `authorize('update', $website->project)`; `WebsiteService::update()` nhận `int|Model` và decode JSON string cho `web_page_content`; `WebsiteResource` trả `web_page_content`; `Web` dùng `ActivityLogTrait` log 5 field trên, `ProjectHistoryFieldMap::SUBJECT_WEB` + `ProjectHistoryRepository`/`ProjectHistorySubjectRepository` đưa lịch sử `Web` vào block `WEB_DESIGN`/`WEB_DESIGN_DESIGN` (633 dòng test mới).
- **`ee7166eac` · PR #1591** — Thêm cột `webs.web_page_content` nullable JSON (`mpm-db` #149); `WebsiteLifecycle::CARRY_OVER_NULLABLE_COLUMNS` và `PROFILE_COLUMNS` thêm `web_page_content` (website lifecycle/automation carry-over); command một lần `website:backfill-web-page-content {--dry-run} {--chunk=200} {--project=}` copy `projects.web_page_content` sang website `is_main = true` còn null.
- **`9c6a028e4` · PR #1592** — Chuẩn hoá tên role về `UPPER_SNAKE_CASE` qua helper `uperSnakeCaseString()`: `StoreRoleRequest` prepare + validate **canonical unique** (so với cả tên seed có dấu cách như `MEDIA MANAGER`), `RoleService` thay `RoleApiService`, `normalizeName()` ở create/update, `RoleRepository::getOptions()`; chặn `findById()` với role seed `UserRole::SUPER_ADMIN` (trả 403 "Super admin role is protected").
- **`c76ae854b`, `003133766` · PR #1594** — Merge `origin/main` (đưa #1593 vào `develop`).
- **`28cb6be67` · PR #1595 (`d1325ed65`, merge)** — **Đổi `hide_website` → `show_website` trên toàn bộ Task Type API V1/V2, `TaskType`, `TaskFormLookups`; migration `mpm-db` #150 thêm `show_website default(false)` và invert dữ liệu `NOT hide_website` rồi drop cột cũ** → *breaking*: client đang gửi `hide_website` phải đổi sang `show_website` với giá trị đảo ngược.

### 3.4 `mpm-db` — `35e74b0` → `346709e` · PR #149, #150 · `origin/develop`

- **`f8333e5` · PR #149 (`399a586`)** — `2026_12_24_000000_add_web_page_content_to_webs_table.php`: `webs.web_page_content` `json nullable` sau `menu_web`, guard `hasTable`/`hasColumn`.
- **`e063b9d` · PR #150 (`346709e`)** — `2026_12_24_000001_rename_hide_website_to_show_website_on_task_types_table.php`: thêm `task_types.show_website boolean default(false)`, set `show_website = NOT hide_website`, drop `hide_website`; `down()` đảo ngược lại.

### 3.5 `wpm` — `bdd0e020` (`main`) / `d2da33ec` (`develop`) · PR #624/#625

- **`4d630ec1` · PR #624** — MAC Menu: thêm `sortCategoriesById()` / `sortMacMenuRowsByCategoryId()` trong `mac-menu-rows.js`; **Editor (HOT) tab và CSV export sort category theo `id` tăng dần** (trước theo `order`), còn Edit/Preview vẫn sort theo `order`; `rowsToCategories()` trong editor gọi `sortCategoriesByOrder`, export gọi `syncActiveViewToState()` trước khi lấy rows. `origin/develop` merge `main` qua #625 (`d2da33ec`), kéo luôn #622/#623 đã ghi ở trang 23/12.

### 3.6 Chuỗi revert trên `customer-macusa origin/main` (phát hiện lần fetch sau)

- `87ee2070a` · PR #1596 → `5f5fd270b` · PR #1597 (`495f6b22c`, merge `revert-1596-hotfix/post-pending-payment-autopost`): #1596 cho phép auto-post / post-now với project `PENDING_PAYMENT` ở `SocialAutoPostService`, `Modules/Post/.../SocialPostNowService` và `app/Services/Post/AutoPost/SocialPostNowService`; **#1597 revert toàn bộ 3 file chỉ 3 phút sau** → `git diff c76ae854b..495f6b22c` **rỗng, net effect = 0**. Không đổi nghiệp vụ, chỉ cập nhật baseline nhánh; không ghi bullet Added/Changed/Fixed.

### 3.7 Các repo còn lại

`clients-macusaone` (`b3a3f28` / `827df9a`): **không có commit mới**.

## 4. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `6690ce5` (24/12, #158) | #144–#158 chỉ trên `develop` |
| `customer-macusa` | `495f6b22c` (24/12, #1597 revert #1596) | `d1325ed65` (24/12, #1595) | `develop` đã merge #1593; mang thêm #1575/#1576/#1582–#1585/#1586/#1587–#1595 |
| `mpm-db` | `ce2fe30` (11/12, #135) | `346709e` (24/12, #150) | `main` tụt 18 commit migration |
| `wpm` | `bdd0e020` (24/12, #624) | `d2da33ec` (24/12, #625) | `develop` đã merge `main` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 5. Việc tồn đọng

1. **Đối chiếu hợp đồng Activity FE #155 ↔ BE #1582:** FE giờ gửi JSON `recording_media_ids`/`transcript_media_ids`, `PATCH` JSON khi edit, upload riêng qua `POST .../activities/files` (`kind` + `file`) — bỏ hẳn multipart `_method: PATCH`; kiểm tra backend chấp nhận `PATCH` và trả `recordings`/`transcripts` mảng `FileResponse`.
2. **Ads FE #155 ↔ BE #1575:** form create không còn gửi `package_id`; form edit chặn `DONE` thiếu `link_set_ads` URL hợp lệ — khớp rule `url` của backend.
3. **Dual Price Rate:** trên `develop`, `dp_rate_amount`/`dp_rate_unit` chỉ còn sửa được ở Core Info sheet; verify field permission `canViewField`/`canEditField` cho 2 field này và payload `UpdateCoreInfoRequest` ở backend.
4. Xem lại #155 các đoạn WIP (`/call-summary` render `test`, `list.txt`, nút `Edit` trên `WebsiteItem` chưa gắn handler) trước khi merge `develop` → `main`; khôi phục CI frontend (#133).
5. `mpm-db` `origin/main` vẫn dừng 12-11; migration `2026_12_16_140948` xung đột unique auto-assign chưa xử lý; migration #148 (`hide_website`) chỉ mới trên `develop`.
6. Rà soát rủi ro #1588 (bỏ mọi giới hạn extension/MIME/500 MB khi upload Activity) trước production: nên chặn ở proxy/PHP (`upload_max_filesize`) và cân nhắc whitelist lại nếu không muốn nhận file tuỳ ý; collection tạm mới `activity_pending_attachments` cần có quy trình dọn file abandoned.
7. Đối chiếu FE với BE #1587 (`task_types.hide_website`, `extra_fields.*.width`) và #1589 (Ads resolve theo `digitalPackageLetter()` + bao gồm `PENDING_PAYMENT`, tối đa 1 gói/project/tháng) trước merge `develop` → `main`.
8. #1590 giữ lại `media` + file vật lý trong collection `detached` khi gỡ file Activity: cần job retention/dọn file detached (đặc biệt trên OneDrive) để tránh tích lũy dung lượng; FE không cần đổi gì vì `media.id` cũ có thể gắn lại.
9. **Breaking #1595 + `mpm-db` #150:** mọi client/tài liệu dùng `hide_website` phải đổi sang `show_website` với giá trị đảo (`NOT hide_website`); chạy migration #148 rồi #150 liên tục trên `develop`. FE #157 đang có **điều kiện ngược nhau** giữa `CreateTaskForm` (`showWebsite` → hiện website) và `EditTaskSheet` (`!showWebsite` → hiện `TaskWebsiteField`), phải sửa trước merge.
10. **Website design/API #1586/#1591:** chạy migration `webs.web_page_content` rồi `website:backfill-web-page-content --dry-run` trước khi thực thi; FE #155 vẫn sửa `dp_rate_*` ở Core Info chưa dùng `PATCH /api/v2/websites/{id}` mới; kiểm tra field permission `projects.info.edit` và history `SUBJECT_WEB`.
11. **#1593 (`main` + `develop`):** `end_date` giờ tính từ slot `PENDING_PAYMENT` + slot đóng khi không còn slot chạy → kiểm tra dữ liệu expired/pending_payment sau deploy; #1592 chuẩn hoá tên role về `UPPER_SNAKE_CASE` (kiểm tra seed có dấu cách, role `SUPER_ADMIN` bị chặn sửa/xoá qua API V2).

---
[← 2026-12-23](./mpm_changelog_2026-12-23.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
