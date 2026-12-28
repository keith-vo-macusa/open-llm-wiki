---
id: mpm_changelog_2026-12-25
title: "Nhật ký thay đổi MPM — 2026-12-25"
type: research
status: draft
tags: [mpm, changelog, daily, activity, onedrive, 2026-12-25]
last_updated: 2026-12-25
---

# Nhật ký thay đổi MPM — 2026-12-25

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 25/12 ghi 10 đợt fetch: các đợt 1–8 như dưới đây, **đợt 9 (milestone)** `develop` → `main` cả 3 repo MPM + FE #162, **đợt 10** hotfix trực tiếp trên `main` của `mpm_fe` #164, `customer-macusa` #1612, `wpm` #627/#628. `mpm-db`, `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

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

## 8. Đợt 5 — `customer-macusa` #1605/#1606 (`main`) & #1607 (`develop`)

### 8.1 `629db983e` · PR #1605 + `11e51e606` · PR #1606 · `origin/main` (đã merge vào `develop`)

- **`ProjectPackageOverviewService::buildCyclesSummary()`** sửa anchor hợp đồng: duyệt lineage **theo `id` giảm dần bắt đầu từ period hiện tại** (trước cắt ở cycle 1 đầu tiên theo thứ tự mới nhất → sai khi period backdated), rồi `unique()` theo `cycle_number`.
- **Làm rõ thông báo lỗi validation gói** trên `PackageDurationCalculator`, `PackageHoldService`, `PackageResolver`, `SubscriptionAutoRenewService`, `SubscriptionRenewalService`, `PackageRenewalRuleValidator` (kèm tên gói, trạng thái, ngày, đơn vị hợp lệ).
- **Invariant renewable mới:** `SubscriptionRenewalService::replacePeriod()` chặn **`keepExpiredAt` cùng `autoRenew = true`**, và chặn **start date mới sớm hơn `started_at` của period hiện tại**; `assertRenewAction()` chặn upgrade/downgrade sang chính gói cũ, đổi type/category; `assertCancellable()` sửa thông báo one-time main.

### 8.2 `ee234180d` · PR #1607 (`420b7f405`, merge `feature/package-history-edit-and-rollback`) · `origin/develop`

- **API mới (V1 + V2):** `DELETE /api/v{1,2}/project-package-events/{event}/rollback` → `ProjectPackageApiController::rollbackEvent()`, permission **`project_packages.rollback`** (`Permission::ROLLBACK_PROJECT_PACKAGE`), `ProjectPackagePolicy::rollbackEvent()` (admin/super admin hoặc có permission + view project).
- **`PackageTransactionRollbackService`:** chỉ rollback **giao dịch cuối cùng** trên slot (`lockForUpdate` event/period/slot); chỉ nhận event `CREATED`/`RENEWED`/`UPGRADED`/`DOWNGRADED`/`CANCELLED`; chặn nếu có period mới hơn hoặc event supersede trung gian. Với `CREATED` (hoặc transition không có predecessor) xoá event/period/slot; với `CANCELLED`/transition khôi phục `from_status` của period trước, xoá `ended_at`/`close_reason` và map status slot (`EXPIRED` → `PENDING_PAYMENT`, `SUSPENDED` → `SUSPENDED`, else `ACTIVE`); sau đó `syncFromActivePackages(..., 'Rolled back last package transaction')`.
- **Siết sửa lịch sử (`PackageHistoryEditor` + `UpdateProjectPackageEventRequest`):** bỏ `event_type` khỏi danh sách cột/request được sửa; chặn đổi ngày của period `SUPERSEDED`; tự tính lại `duration_days = max(1, diffInDays(started_at, expired_at))`; cập nhật `ProjectSubscription.started_at` nếu sửa `started_at` của period đầu tiên; gọi `syncFromActivePackages()` sau commit khi ngày thay đổi. `historyForProject()` đổi tên thành `getProjectPackageHistory()`.
- **`Permission` constants:** đổi `priority-reasons.*` → `task-reasons.*`, bổ sung `ads-management.index|create|update|import|export`, `activities.index|create|show|update`, `project_packages.rollback`.

## 11. Đợt 6 — 25/12 (fetch mới nhất)

### 11.1 `mpm_fe` — `4d801ff` · PR #159 (`612e916`, merge `feature/automation-rule-create-website-draft`) · `origin/develop`

- Thêm `ActionType.CREATE_WEBSITE_DRAFT = 'create_website_draft'` vào enum, option action, `ACTION_DEFAULTS`, `formatActionLine`/`formatActionSubtitle` và log list (fallback dịch tên action).
- Action này **chỉ cho phép với trigger `task.created`**: lọc khỏi dropdown khi trigger khác, hiện lỗi `"create_website_draft is only available for task.created triggers."` và chặn submit; tự xoá action khi đổi trigger sang loại khác; payload normalize chỉ giữ `{ type: 'create_website_draft' }`.

### 11.2 `customer-macusa` — `origin/develop`

- **`d9f924b1d` · PR #1608 (`cfe0c2607`, merge `feat/website-profile-automation-and-api`)**:
  - `PATCH /api/v2/websites/{id}` (`UpdateWebsiteRequest` + Scramble `BodyParameter`) chấp nhận thêm **`dp_show_web`** (`nullable|boolean`) và **`dp_reason`** (`nullable|string|≤1000`); `FieldPermissionSeeder` thêm 2 field này cho màn hình `projects.info.website.edit`.
  - `UpdateProjectFieldActionExecutor`: khi tasktrigger có `web_id` và cột thuộc `WebsiteLifecycle::PROFILE_COLUMNS`, automation **chỉ ghi vào `Web` linked** (`syncProfileField`) thay vì ghi cả `projects` + `Web`; trả thêm `web_id` trong `ActionResult`.
- **`e553df7a1` · PR #1609 (`6cb89e4b9`, merge `feat/move_file_to_trash`)**:
  - `ActivityMediaFolderService` đổi `moveToActivityFolder()` → **`organizeFiles()`**: gọi move vào `Call/{activity_name}` + **`moveDetachedToTrash()`** rồi dispatch **1 `OneDriveDeltaSyncJob`** sau cả hai (sync job debounce 30s nên không dispatch giữa chừng).
  - File `detached` trên OneDrive chuyển sang **`{projectFolderId}/Trash/{baseName} {mediaId}.{ext}`** (`getTrashFilePath()`, suffix `{media id}` khớp rule restore của FileManager) rồi `$media->deleteQuietly()` để FileManager quản lý restore/xoá vĩnh viễn/dọn 30 ngày; không có project folder thì giữ detached. Lỗi move chỉ log warning, thử lại lần lưu sau.

### 11.3 `wpm` — `24d1c0aa` · PR #626 (`1debbcbf`, merge `feature/website-lifecycle-draft`, 45 file / +2113 dòng) · `origin/develop`

- **Website lifecycle & state:** thêm enum `App\Enums\WebsiteState` (`draft`, `build`, `live`, `suspended`, `cancelled`, `deleted`), `TaskTypeCode` (~74 mã), `WebsiteLifecycle` (map task code → state: live/reactivate → `live`, suspend → `suspended`, cancel → `cancelled`; `TASK_CODES_REQUIRING_WEB_ID`; `WEBSITE_TASK_CODES`; `CARRY_OVER_NULLABLE_COLUMNS`; `PROFILE_COLUMNS`), `WebTeamActionDesign`.
- **`WebsiteLifecycleService` (763 dòng):** `ensureDraftWebsiteForTask()` tạo/đảm bảo **1 website `draft`** (`is_main = !hasMainWebsite`, hydrate profile từ project nếu chưa có website nào) và gán `web_id` cho cả task subtree; `resolveInheritedWebId()` kế thừa `web_id` từ `parent_task_id`/`triggered_by_task_id` (trừ `WEBSITE_CREATE_WEBSITE`); `syncBuildStateFromSubtask()` chuyển `draft → build` khi làm subtask design; `resolveWebIdForCompletion()` **bắt buộc chọn website** trước khi complete các task thuộc `TASK_CODES_REQUIRING_WEB_ID`, resolve `WEBSITE_ACTION_DESIGN` theo demo URL; `syncOnCompletion()` cập nhật state + profile + dual pricing (`dp_show_web`, `dp_rate_unit`, `dp_rate_amount`); `rollbackStateOnReopen()` tính lại state.
- **Automation & API:** thêm `ActionType::CREATE_WEBSITE_DRAFT` + `CreateWebsiteDraftActionExecutor`; `TaskCompletionService` resolve `web_id` trước khi complete; `GET /api/v1/projects/{project}/websites` (task selector, `with_trashed`); `TaskApiController` bắt `TaskException` → HTTP 400; form tạo/sửa task, board, blade partials và `website-options.js` thêm chọn website; `web-card.blade.php`.

## 12. Đợt 7 — 25/12 (fetch mới nhất)

### 14.1 `mpm_fe` — `612e916` → `4bfb04e` · PR #160 + fix i18n · `origin/develop`

- **`766d529` · PR #160 (`feat(project): refactor web design management to use individual website APIs`)**: Web Design chuyển từ `UpdateProject` sang **`PATCH /api/v2/websites/{websiteId}`** (`projectWebsiteService.updateWebsite`, hook `useUpdateWebsite` xử lý conflict `isProjectInfoConflictError` → mở modal server-data-updated, invalidate `[QUERY_KEY.PROJECT, 'websites']`).
  - Bỏ `domain_url`, `web_demo_url`, `web_live_url` khỏi `WEB_DESIGN_FIELDS`, `createUpdateWebDesignSchema`, `UpdateWebDesignRequest`, defaults; `ListWebsiteResponse` mở rộng đầy đủ field website (`web_page_content`, `web_layout`, `color_template`, `content`, `menu_web`, `dp_show_web`, `dp_reason`, ...).
  - Thêm `mapWebsiteToWebDesignFormValues()` / `websiteToUpdateWebDesignRequest()`; `EditWebDesignSheet` nhận `website` và reset form chỉ khi đổi `website.id` (giữ dirty field nếu layout save refresh website); `WebDesignSection` lưu `editingWebsite`/`layoutWebsite` và gọi layout modal theo từng website; `WebsiteItem` gắn nút `Edit` vào `onEdit`, thêm "Open all pages" cho `web_page_content` và hiển thị `dp_rate_amount` cạnh `dp_show_web`.
- **`4bfb04e`**: đổi key i18n `create_website_draft is only available for task.created triggers.` → `create_website_draft is only available for task created triggers` và chỉnh style sheet automation.

### 14.2 `customer-macusa` — `6cb89e4b9` → `579cfbfd7` · PR #1610 (`afcf24eea`) · `origin/develop`

- `ActivityMediaFolderService` **xử lý trùng tên folder & file trên OneDrive**:
  - `resolveFolderName()`: activity giữ nguyên folder đã gán cho file đầu tiên (kể cả khi đổi tên activity); nếu chưa có, lấy `ProjectFolderNameSanitizer::sanitize(activity.name)` rồi thêm `(1)`, `(2)`... nếu activity khác trong cùng project đã dùng tên đó (so sánh `mb_strtolower` vì OneDrive không phân biệt hoa/thường).
  - Khi target file name đã có (`OneDrive 409 nameAlreadyExists`): `moveUnderNumberedName()` đổi tên thành `call 1.mp3`, `call 2.mp3`... (tối đa 3 lần, liệt kê lại thư mục mỗi lần để tránh race) và `$media->saveQuietly()` để media observer không rename file ở path cũ; `moveFile()` giờ trả `bool` phân biệt *đã move ở lần trước* (source gone) vs *file khác cùng tên* (source còn); `moveToTrash()` dùng `moveFileOrFail()`.

## 14. Đợt 8 — 25/12 (fetch mới nhất)

### 14.1 `mpm_fe` — `4bfb04e` → `1b1a485` · `origin/develop`

- `1b1a485`: xoá nốt `domain_url`/`web_demo_url`/`web_live_url` khỏi `mapProjectToWebDesignFormValues()` (dọn sau #160).
- `c5530c7` · PR #161: sửa căn phải cột `Projects` trong `reason-block.tsx` (`text-right`) và đặt `size: 110` cho 3 cột số trong `setup-staff.tsx` của Ads dashboard.

### 14.2 `customer-macusa` — `579cfbfd7` → `8f7e95b11` · PR #1611 (`a1e353ff1`, merge `update/move_file_in_job`) · `origin/develop`

- **Chuyển tổ chức file Activity sang queue:** thêm `OrganizeActivityFilesJob` (`$tries = 5`, `$backoff = 30s`, `$timeout = 600s`, `WithoutOverlapping("activity-files:{id}")` releaseAfter 30s / expireAfter 660s, log lỗi khi failed); `ActivityService::createForProject()`/`updateForProject()` bỏ gọi trực tiếp `ActivityMediaFolderService::organizeFiles()` + reload, thay bằng `OrganizeActivityFilesJob::dispatch($activity->id)->afterCommit()` và trả `$activity` ngay.
- **Lý do:** mỗi file tốn nhiều Graph call tuần tự → save nhiều file vượt request time limit; job idempotent (service chỉ xử lý file chưa move). **Hệ quả:** trước khi job chạy xong, URL file trong response vẫn trỏ `Call/Pending` → client phải reload Activity để lấy URL cuối.

## 15. Đợt 9 — phát hành `develop` → `main` trên 3 repo + FE #162

### 15.1 `mpm_fe` — `1e2fcdd` · PR #162 · `origin/develop` (và đã lên `main` qua #163)

- Thêm `ACTIVITY_PERMIS` (`activities.index|create|show|update`) vào `permission.constant.ts`; bọc trang create bằng `PagePermissionGuard [CREATE]`, trang edit `[UPDATE, SHOW]`, tab `Call Summary` trong `ProjectInfoView` bằng `PermissionGuard [INDEX]`.
- Thêm `ActivityMediaUploadBusyProvider` / `useIsActivityMediaUploading` / `useReportActivityMediaUploading` / `ActivityMediaUploadBusyRefSync`: `ActivityMediaUploadRow` báo trạng thái upload theo `clientId`, `FormRecordSection` gom danh sách upload đang chạy; nút Save và `onSubmit`/`openScheduleFlow`/`handleSaveBeforeSendRecap` **chặn lưu khi còn file đang upload** (dùng cả context lẫn `ref` đồng bộ `useLayoutEffect`).
- `buildCreateActivityRequest()` luôn gửi `recording_media_ids`/`transcript_media_ids` (mảng rỗng nếu không có, thay vì bỏ key).

### 15.2 Milestone promote `develop` → `main` (25/12)

| Repo | `origin/main` cũ → mới | Merge PR | Nội dung được đưa lên `main` |
|------|------------------------|----------|------------------------------|
| `mpm_fe` | `f9fa23f` → `f0fa251` (`= develop 1e2fcdd`) | #163 | Toàn bộ #144–#162 (Activity V2 media, Ads, `show_website`, Core Info, automation `create_website_draft`, upload busy guard, ...) — CI frontend vẫn bị xoá (#133) |
| `customer-macusa` | `f2addd391` → `9d12f0c95` (`= develop 8f7e95b11`) | #1549 | Toàn bộ #1575/#1576/#1582–#1585/#1586–#1611 (Activity media/detached/Trash/job, `PATCH /websites/{id}`, permission split, rollback gói, notification coalescing, ...) |
| `mpm-db` | `ce2fe30` → `fd7a659` (`= develop 346709e`) | #151 | **18 migration từ 12-14 → 12-24** (`activities`, `tasks.web_id`, `webs` design/`web_page_content`, `project_login_pins`, `project_client_tokens`, `project_ads_packages`, `task_reasons`, `task_types.show_website`, ...) + cập nhật `MergeDuplicateProjectsCommand` |

→ Từ 25/12, **không còn độ lệch `main` / `develop` trên 3 repo MPM**; mọi mục trước đây ghi `[develop]` trong wiki nay có hiệu lực trên `main`. Riêng `wpm` vẫn có #626 chỉ trên `develop`.

## 16. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `de6972a` (25/12, #164) | `1e2fcdd` (25/12, #162) | `main` hơn #164 (`develop` cần merge ngược) |
| `customer-macusa` | `8285f6fc8` (25/12, #1612) | `8f7e95b11` (25/12, #1611) | `main` hơn command copy thiết kế web (`develop` cần merge ngược) |
| `mpm-db` | `fd7a659` (25/12, #151) | `346709e` (24/12, #150) | **Đồng bộ** (`main` = nội dung `develop`) |
| `wpm` | `13eab6d1` (25/12, #628) | `1debbcbf` (25/12, #626) | `main` đã merge #627/#628 (`develop` cần merge ngược) |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 17. Việc tồn đọng

1. **Đợt 4 thay thế #1598:** chạy seeder `FieldPermissionSeeder` để tạo màn hình `projects.info.website.edit` trước khi dùng `PATCH /api/v2/websites/{id}`; client gửi `color_template`/`web_layout`/`content`/`menu_web`/`web_page_content` sang project update API V2/legacy sẽ bị bỏ qua (xoá rule) → chuyển sang `PATCH /api/v2/websites/{id}`.
2. Với OneDrive: chạy `FieldPermissionSeeder`, rà soát file Activity cũ ở `Call/{media_id}` / `Call/Record` / `Call/Transcript` cần di chuyển sang `Call/{activity_folder_name}` hoặc gắn `activity_folder_name`; mới upload vào `Call/Pending/{media_id}` rồi tự move sau khi lưu activity. Nếu tên activity sanitize trống hoặc move lỗi, file nằm lại `Pending` chờ lần lưu sau.
3. FE #155 vẫn sửa `dp_rate_*` ở Core Info; đảm bảo gọi đúng `PATCH /api/v2/websites/{id}` cho các field website và có permission `projects.info.website.edit`.
4. #1599 đổi class job `NotifyProjectChangeJob` → `SendProjectChangeNotificationJob` và nhãn `CANCELLED` → `"Cancel"`; kiểm tra cron/queue/worker nào gọi trực tiếp tên job cũ hoặc so khớp chuỗi `"Cancelled"` trước deploy. Verify thông báo Telegram sau gom (status đổi → 1 thông báo toàn dự án; cùng status nhiều dịch vụ → 1 thông báo scope gộp) và không có notify cho transaction rollback.
5. `dec587c` thay đổi rule sinh tên Activity (không còn call type) và khoá `call_status` khi edit → đối chiếu với rule nghiệp vụ BR-13 / BE trước merge `develop` → `main`; kiểm tra `get_page` default dạng `{{...}}` với list template variable mới (4 social token).
6. #1600 chỉ link mã dự án trong thông báo Telegram → cập nhật nếu có tài liệu/hướng dẫn mong link vào tên dự án.
7. #1607 thêm permission `project_packages.rollback` → reseed permissions trước khi dùng `DELETE .../rollback`; endpoint rollback **xoá dữ liệu lịch sử/period** (chỉ giao dịch cuối), cần xác nhận người dùng & audit rõ ràng trước khi mở cho non-admin. Verify `PackageHistoryEditor` không còn chấp nhận `event_type`.
8. #1605/#1606 chặn `keepExpiredAt` khi `autoRenew` bật và chặn start date trước `started_at` hiện tại → đối chiếu FE form renew/gia hạn để hiển thị lỗi mới.
9. **Đồng bộ 3 chiều website lifecycle (đợt 6):** FE #159 + BE #1608 + WPM #626 cùng thêm `create_website_draft`, `dp_show_web`/`dp_reason`, `web_id` trên task → cần đối chiếu payload/permission (`projects.info.website.edit`) và luồng draft → build → live trước merge `develop`; chạy `FieldPermissionSeeder` sau #1608.
10. `#1609` chuyển file `detached` vào `Trash` của FileManager → rà soát policy/retention 30 ngày và tránh xung đột tên khi restore (suffix `{media id}`).
11. #160 (FE) + #1608/#1602 (BE) + #626 (WPM) đã khớp luồng qua `PATCH /api/v2/websites/{id}` và `create_website_draft`; kiểm tra field permission `projects.info.website.edit` sau khi bỏ `domain_url`/`web_demo_url`/`web_live_url` khỏi form Web Design, và verify i18n key mới của automation.
12. #1610 (BE) giữ folder đầu tiên của activity (kể cả sau rename) và đánh số trùng tên folder/file OneDrive → kiểm tra khả năng tương thích với FileManager restore/dọn `Trash` và `OneDriveDeltaSyncJob`.
13. #1611 chuyển organize file sang `OrganizeActivityFilesJob` → response Activity trả URL `Call/Pending` cho tới khi job xong; FE cần reload Activity (hoặc poll) để lấy URL cuối, và đảm bảo queue worker chạy `WithoutOverlapping` đúng key `activity-files:{id}`.
14. **Milestone 25/12 (đã lên `main`):** deploy theo thứ tự `mpm-db` #151 (18 migration, lưu ý `2026_12_16_140948` xung đột unique auto-assign & #150 invert `hide_website` → `show_website`) → `customer-macusa` #1549 (chạy `FieldPermissionSeeder`/`PermissionSeeder`, đảm bảo queue worker cho `OrganizeActivityFilesJob`, `TASK_MEDIA_DISK` và backfill file OneDrive cũ) → `mpm_fe` #163; **CI frontend vẫn bị tắt (#133)** và WPM #626 vẫn chỉ trên `develop`.
15. Các việc tồn đọng từ 24/12 vẫn giữ nguyên (xem [2026-12-24](./mpm_changelog_2026-12-24.md)): breaking `show_website`, FE create/edit ngược điều kiện, CI frontend #133.

## 18. Đợt 10 — hotfix trực tiếp trên `main` (25/12, fetch mới nhất)

### 18.1 `mpm_fe` — `f0fa251` → `de6972a` · PR #164 (`cc32b56`) · `origin/main`

- `WebsiteItem`: badge trạng thái ở dòng **Web URL** đổi từ `website.state` sang **`website.is_web_live ? <WebsiteStateBadge state="live" /> : null`** → chỉ hiện badge `Live` khi website thực live, không còn phản ánh `state` (`draft`/`build`/`suspended`...). Chưa merge ngược vào `develop`.

### 18.2 `customer-macusa` — `9d12f0c95` → `8285f6fc8` · PR #1612 (`5009eebee`, `[skip ci]`) · `origin/main`

- Thêm one-off command **`php artisan website:copy-project-design-to-main`** (`CopyProjectWebDesignToMainWebsiteCommand`): copy 7 field `color_template`, `web_layout`, `menu_web`, `content`, `web_page_content`, `dp_show_web`, `dp_reason` từ `projects` sang bản `webs.is_main = true`; tuỳ chọn `--dry-run`, `--chunk=200`, `--project=`, `--only-empty`; bỏ nguồn `null`, chỉ update field khác nhau qua `WebsiteService::update()`, không xoá/sửa `projects`. Chưa merge ngược vào `develop`.

### 18.3 `wpm` — `bdd0e020` → `13eab6d1` · PR #627 + #628 · `origin/main`

- **#627 (`6eacc8c9`):** merge `develop` (#626 website lifecycle draft + task integration, 45 file) lên `main`.
- **#628 (`d2e45b5c`, hotfix PHP 8.2):** bỏ typed class constants (`public const string` / `public const array` → `public const`) trong `TaskTypeCode`, `WebTeamActionDesign`, `WebsiteLifecycle`; thay `json_validate()` (PHP 8.3) bằng `json_decode()` + `json_last_error()` trong `WebsiteLifecycleService::decodeValidJsonString()` → tương thích PHP 8.2. `develop` chưa có hotfix này.

> **Lưu ý nhánh:** sau đợt 10, `main` hơn `develop` trên `mpm_fe`, `customer-macusa`, `wpm` → cần merge ngược `main` → `develop` để tránh mất hotfix ở lần release sau.

## 19. Bổ sung 25/12 — ngừng hydrate draft website từ `projects` (fetch 28/12)

- **`customer-macusa` `dcfa2cb35` · PR #1613 (`f27de4efa`, `[skip ci]`) · `main`** và **`wpm` `9f91448e` · PR #629 (`e750778c`) · `main`**: bỏ `buildProjectProfileHydration($project)` khỏi `WebsiteLifecycleService::ensureDraftWebsiteForTask()` → khi tạo website `draft` mới **không còn tự động copy 7 field profile từ `projects`** (`color_template`, `web_layout`, `menu_web`, `content`, `web_page_content`, `dp_show_web`, `dp_reason`), chỉ tạo draft rỗng với `project_id`, `state=draft`, `is_main`, `is_web_live=false`. Việc migrate dữ liệu legacy tách riêng sang command `website:copy-project-design-to-main` (#1612).
- Cả 2 hotfix đã được merge ngược vào `develop` của `customer-macusa` (#1615/#1617/#1619/#1621/#1623); `wpm develop` chưa có #629.

---
[← 2026-12-24](./mpm_changelog_2026-12-24.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
