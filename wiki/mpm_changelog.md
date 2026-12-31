---
id: mpm_changelog
title: "Nhật ký thay đổi MPM theo ngày — 2026-12-09 → 2026-12-31"
type: concept
status: draft
tags: [mpm, changelog, daily, index, git]
last_updated: 2026-12-31
---

# Nhật ký thay đổi MPM theo ngày — 2026-12-09 → 2026-12-31

> **Nguồn:** `git log` + `git show` trên 3 repo `E:\www\mpm_fe`, `E:\www\customer-macusa`, `E:\www\mpm-db`, từ sau snapshot [MPM System Overview](./mpm_system_overview.md) ngày 2026-12-08 đến 2026-12-31.
>
> **Cách đọc:** mỗi ngày là một trang riêng, gộp đủ 3 repo. `main` = đã lên `origin/main`; `develop` = chỉ có trên `origin/develop`; `chưa merge` = còn trên nhánh feature/hotfix. Commit merge trùng lặp đã khử; số PR lấy từ merge commit. Ngày tính theo commit date.

---

## 1. Mục lục theo ngày

| Ngày | Tóm tắt | Trang |
|------|---------|-------|
| 2026-12-09 | Đổi kiến trúc auth (refresh cookie + zustand), Skills/Auto-assign API, OneDrive `existingAccess`, bảng auto-assign | [mpm_changelog_2026-12-09.md](./mpm_changelog_2026-12-09.md) |
| 2026-12-10 | Module Skills → Auto-assign settings, Website API V2, `request_group_id`, user skills bulk, bỏ refresh cookie | [mpm_changelog_2026-12-10.md](./mpm_changelog_2026-12-10.md) |
| 2026-12-11 | 14 PR frontend (website/quick-login, skills, deadline business day), `start_date` từ lịch sử, tạm tắt schedule hết hạn gói | [mpm_changelog_2026-12-11.md](./mpm_changelog_2026-12-11.md) |
| 2026-12-12 | Undo/redo riêng cho `MultiplePostsGrid` | [mpm_changelog_2026-12-12.md](./mpm_changelog_2026-12-12.md) |
| 2026-12-13 | Chỉ có nhánh chưa merge: Manual Post + `DateMultiplePicker` | [mpm_changelog_2026-12-13.md](./mpm_changelog_2026-12-13.md) |
| 2026-12-14 | Trigger automation `task.created`, đổi hợp đồng filter project, xoá CI workflow, module Activity V2, bảng `activities` | [mpm_changelog_2026-12-14.md](./mpm_changelog_2026-12-14.md) |
| 2026-12-15 | Chuỗi revert/khôi phục `task.created`, System Settings API V2, Project Login PIN, `seo_id` backfill, export overview | [mpm_changelog_2026-12-15.md](./mpm_changelog_2026-12-15.md) |
| 2026-12-16 | Client portal scoped token, deadline reasons trên task, custom field types, auto-assign theo nhóm, 4 migration deadline reason | [mpm_changelog_2026-12-16.md](./mpm_changelog_2026-12-16.md) |
| 2026-12-17 | Ads Management API + migration, gom `task_reasons`, Post `ADS`, PIN/token tables, `MergeDuplicateProjectsCommand` | [mpm_changelog_2026-12-17.md](./mpm_changelog_2026-12-17.md) |
| 2026-12-18 | URL get-information trả frontend, sửa timezone lịch sử deadline, validation Activity | [mpm_changelog_2026-12-18.md](./mpm_changelog_2026-12-18.md) |
| 2026-12-19 | Module Activity/Call Summary (FE), Reason Management, `pending_payment`, revert URL get-information, website draft lifecycle | [mpm_changelog_2026-12-19.md](./mpm_changelog_2026-12-19.md) |
| 2026-12-20 | Chỉ có nhánh nguồn của PR #143 (Ads Management) | [mpm_changelog_2026-12-20.md](./mpm_changelog_2026-12-20.md) |
| 2026-12-21 | Ads Management FE (#143–#148), PIN reset, `web_id` trên task, responsive Get Info (#141), `PENDING_PAYMENT` + command xoá package | [mpm_changelog_2026-12-21.md](./mpm_changelog_2026-12-21.md) |
| 2026-12-22 | Auto-assign settings (#150), Activity form (#151–#153), hotfix package #1574, media sync, `transcript_text`, validation Activity | [mpm_changelog_2026-12-22.md](./mpm_changelog_2026-12-22.md) |
| 2026-12-23 | Expire backdated renew (#1577), daily sweep (#1578), hoá đơn (#1580/#1581), FE `pending_payment` (#154), Activity media (#1582–#1585) + merge main→develop, ads tháng (#1576), WPM push web-info | [mpm_changelog_2026-12-23.md](./mpm_changelog_2026-12-23.md) |
| 2026-12-24 | FE #155–#158 (Activity media, Ads, Core Info, clipboard, task grid/website/PM), BE #1586–#1595 (`show_website`, bỏ giới hạn upload, Ads resolve, detach media, website design API, role canonical, `end_date`), `mpm-db` #148–#150, `wpm` #624/#625 | [mpm_changelog_2026-12-24.md](./mpm_changelog_2026-12-24.md) |
| 2026-12-25 | **Phát hành `develop` → `main` cả 3 repo** (FE #163, BE #1549, DB #151); FE #162 permission guard/upload busy; hotfix `main`: FE #164, BE #1612/#1613, WPM #627/#628/#629 | [mpm_changelog_2026-12-25.md](./mpm_changelog_2026-12-25.md) |
| 2026-12-26 | BE #1614/#1616/#1618/#1620 giữ nhãn `projects.package` khi hết MAIN active / chỉ còn addon; gom sync khi adjust nhiều dịch vụ | [mpm_changelog_2026-12-26.md](./mpm_changelog_2026-12-26.md) |
| 2026-12-27 | BE #1622 chặn thông báo auto-renew (`shouldNotifyProjectChange`), đổi tên event/listener `ProjectStatusChangedByPackage` | [mpm_changelog_2026-12-27.md](./mpm_changelog_2026-12-27.md) |
| 2026-12-28 | FE #165/#166/#167; BE #1624–#1642, WPM #630/#631; DB #152/#154 — Manual Post V2, scheduled auto-renew, `held_at`, V2 adjust API | [mpm_changelog_2026-12-28.md](./mpm_changelog_2026-12-28.md) |
| 2026-12-29 | FE #168–#171; BE #1643–#1653 (legacy mirror, `lead_project`, grouped event edit, IRIS invoice picker, `all_ids`); DB #155; WPM #632–#634 | [mpm_changelog_2026-12-29.md](./mpm_changelog_2026-12-29.md) |
| 2026-12-30 | **Phát hành `develop` → `main` 4 repo**; DB #156–#160; BE #1654–#1671 (IRIS picker + cache 5 phút, PDF stream, `lead_project.document_id`, Mac Menu permissions); FE #172/#173/#175/#176/#177; WPM #635–#642 | [mpm_changelog_2026-12-30.md](./mpm_changelog_2026-12-30.md) |
| 2026-12-31 | FE #178/#179 + polish (`default_deadline_days` optional, assets 2027, `TZDate`); WPM #643 collapse profile & sync login endpoint | [mpm_changelog_2026-12-31.md](./mpm_changelog_2026-12-31.md) |

---

## 2. Trạng thái nhánh tại 2026-12-24 (sau fetch mới nhất)

| Repo | `main` (local) | `origin/main` | `develop` / `origin/develop` | Độ lệch |
|------|----------------|---------------|------------------------------|---------|
| `mpm_fe` | `3d1c8aa` (12-16, #138) | `d1f68a3` (12-31, #179) | `82613d3` (12-31) | `develop` hơn `default_deadline_days` optional + dev navbar |
| `customer-macusa` | `ae6b6e5f4` (12-22, #1571) | `82b713765` (12-30, #1671) | `bbe00f5d7` (12-30, #1670) | **Đồng bộ** (`develop ⊆ main`, nội dung bằng nhau) |
| `mpm-db` | `d9759ff` (11-12, #113) | `a80aa2e` (12-30, #158/#160) | `4c845f6` (12-30, #160) | **`develop ⊆ main`**; #156/#160 đã lên cả 2 |
| `wpm` | — | `f3053c5b` (12-30, #642) | `cbf7e8d9` (12-31, #643) | `main` hơn #642, `develop` hơn #643 → cần merge 2 chiều |
| `clients-macusaone` | — | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

---

## 3. Chủ đề xuyên suốt & rủi ro cần theo dõi

1. **Đổi hợp đồng xác thực (12-09 / 12-10):** cookie HttpOnly giờ chứa `refresh_token`, `access_token` nằm trong zustand; backend ngừng set refresh cookie (`AuthCookie` bị xoá), `RefreshTokenRequest` đọc `refresh_token` từ body; middleware Next không còn tự gắn `Bearer`. Xem [2026-12-09](./mpm_changelog_2026-12-09.md) và [2026-12-10](./mpm_changelog_2026-12-10.md).
2. **CI frontend bị gỡ (12-14):** `ff91431` (#133, `develop`) xoá `.github/workflows/ci.yml` → không còn `pnpm typecheck`/`pnpm build` trên PR, trong khi #140/#143 thêm ~8.000 dòng. Nên khôi phục quality gate trước khi đưa `develop` lên `main`.
3. **Chuỗi `pending_payment` & daily sweep (12-11 → 12-23):** slot hết hạn chuyển từ `CANCELLED` sang `PENDING_PAYMENT`; schedule `package:cancel-expired` (02:00) tạm tắt từ #1506 và **đã bật lại qua #1578, hiện bật trên cả `main` và `develop`** (`0a1e142a3`; không gửi AM notification, chỉ expire period/slot + sync project status); #1571–#1574/#1577/#1580/#1581 và FE #154 đã lên `main`. Từ 12-23 purchase/renew API bắt buộc `invoice_link` hoặc `invoice_file` (#1580), và mọi user có quyền xem project được xác nhận hoá đơn (#1581).
4. **Chuỗi revert:** `task.created` + `TemplateVariableTextarea` bị revert rồi khôi phục (#134→#135→#136, net effect: bật); URL get-information trả frontend → revert → double-revert (#1555→#1558→#1563, net effect: trả URL frontend); filter task #1467→#1468→#1469; share `existingAccess` #1454→#1455 rồi làm lại #1457–#1466; **#1596 (auto-post/post-now cho `PENDING_PAYMENT`) → #1597 revert ngay trên `main`, net effect = 0** (12-24).
5. **Hợp đồng API/permission đổi nhiều:** `/priority-reasons` → `/task-reasons`, `DELETE` bỏ param `type`, `deadline_reason_id` thay reason text, `skills.*` → `task-skills.*`, `task-auto-assign-settings.*`, `has_seo_service` → `has_seo_web_service`/`has_seo_map_service`/`has_pos_service`, `websites.quick-login.admin|tech`, `ads-management.index|create|update`, `system-settings.*`, `ProjectStatus::PENDING_PAYMENT`, `PostType::ADS`. Cần đối chiếu FE/BE trước deploy.
6. **Schema & migration rủi ro:** PR #142 (`18e4467`) chặn chạy nếu `task_type_auto_assign_settings` đã có dòng; migration `140948` xung đột thiết kế với unique toàn cục `task_type_id`; chuỗi rename deadline reason `021034`→`084242`→`084243`→`085136` phải chạy liên tục; `mpm-db` `origin/main` đang bỏ lỡ toàn bộ migration từ 12-14. Chi tiết trong [2026-12-16](./mpm_changelog_2026-12-16.md).
7. **Command ghi/xoá dữ liệu:** `package:delete-project-packages --projectId=` (xoá period/event/subscription), `tasks:update-deadline`, `task:backfill-deadline-change-reason`, `package:sync-start-date-from-history`, `seo:backfill-project-seo-id`, `activity-log:clean-noise` (dry-run mặc định), `onedrive:convert-posted-shares-to-existing-access`, `task:auto-assign`, `project:export-overview`. Luôn `--dry-run` và backup trước khi chạy production.
8. **Nhánh chưa merge đáng chú ý:** `feature/task-baseline-api` + `feature/task-baseline-ui`, `feature/seo-silver-gold*`, `origin/feat/preview-post` (mở modal test với ảnh `picsum.photos`), `feature/ads-package` (prototype trùng/trái #143). Đã merge vào `develop`: `origin/feat/website` (#144), `hotfix/package-resume-pending-payment` (#1574), `feature/add-column-web-to-task-table` (#136), `feature/project-web-design-block` (#139), `update/migrate_transcript_text` (#147), **`feat/manual_post` (#1626, 28/12 — nhưng thiếu migration `post_evidences`)**.
9. **Ads & Activity contract mới (12-21 → 12-24):** FE #148 đổi `/package-warning` → `/package-warnings`, #150 đổi payload auto-assign, #151–#153 đổi form edit Activity (`_method: PATCH`, `action: 'report'`, mode validate), **#155 đã theo kịp BE #1582**: create/edit Activity gửi JSON (`recording_media_ids`/`transcript_media_ids`, edit dùng `PATCH`), upload riêng `POST .../activities/files` với `kind` + `file`, đọc `recordings`/`transcripts`; FE #155 cũng bỏ `package_id` ở form create Ads và bắt buộc URL `link_set_ads` khi `DONE`. BE #1575 bỏ `can('view', $project)` khi tạo ads package và tự resolve `package_id`, #1576 tự tạo `ProjectAdsPackage` hàng tháng lúc 00:00 ngày 1; `mpm-db` #145 gộp `task_deadline_reasons` vào `task_reasons`. Đối chiếu FE/BE/DB và seed permission trước merge `develop` → `main`.
10. **WIP trong FE #155 & chuyển field Dual Price Rate (12-24):** `dp_rate_amount`/`dp_rate_unit` dời từ Web & Design sang Core Info (`CORE_INFO_FIELDS`, `UpdateCoreInfoRequest`) → rà soát field permission và payload backend; `/call-summary` chỉ render `test`, `activity/views/list.txt` là bản nháp, nút `Edit` trên `WebsiteItem` chưa có handler, CI frontend vẫn bị tắt (#133). Chưa nên đưa `develop` lên production khi chưa dọn các đoạn này.
11. **Upload Activity không giới hạn (BE #1588, 12-24):** xoá `ActivityFileConstant` (500 MB + whitelist extension/MIME), set `media-library.max_file_size = PHP_INT_MAX`, dùng collection tạm `activity_pending_attachments` (tránh `onlyKeepLatest(20)`); chỉ còn chặn ở PHP/proxy, cần quy trình dọn file abandoned và cân nhắc whitelist trước production.
12. **Task type & Ads resolve (BE #1587/#1589/#1595 + `mpm-db` #148/#150, 12-24):** **`hide_website` đã bị thay bằng `show_website` đảo giá trị** (`NOT hide_website`) trên API V1/V2 + `form-config` + DB — mọi client phải đổi field và đảo boolean; `extra_fields.*.width` (`1–4`) lên cả V1/V2; FE #157 có điều kiện `show_website` **ngược** giữa create (`showWebsite`) và edit (`!showWebsite`). Ads create và job tháng resolve `package_id` từ `project->digitalPackageLetter()` khớp `code` catalog DIGITAL MAIN active (bỏ subscription/`PackageLabelMatcherService`), job thêm `PENDING_PAYMENT`, tối đa 1 gói/project/tháng.
13. **Detached Activity media (BE #1590, 12-24):** bỏ file khi gỡ recording/transcript → chuyển sang collection `detached`, giữ row `media` + file vật lý và cho phép gắn lại cùng `media.id`/`kind`; cần job dọn file detached trên `public`/OneDrive trước production.
14. **Website design, role & subscription dates (12-24):** `webs.web_page_content` + `PATCH /api/v2/websites/{id}` + `SUBJECT_WEB` history (`#1586/#1591`, `mpm-db` #149), chạy `website:backfill-web-page-content` sau migration; role name chuẩn `UPPER_SNAKE_CASE` + chặn canonical duplicate và bảo vệ `SUPER_ADMIN` (#1592); #1593 (`main`, merge vào `develop`) đổi `end_date` theo `deriveProjectDates()` để phản ánh slot `pending_payment`/đóng.
15. **OneDrive Activity path (BE #1598 → #1603/#1604, 12-25):** #1598 (`Call/Record`/`Call/Transcript` theo `activity_file_kind`) **đã bị thay**: upload tạm vào `{project_folder_id}/Call/Pending/{media_id}/`, sau khi lưu Activity `ActivityMediaFolderService` move (metadata, không upload lại) sang `Call/{sanitized activity_name}/` ghi vào `activity_folder_name`; lỗi move chỉ log warning, file chờ lần lưu sau. File cũ cần backfill trước khi bật `TASK_MEDIA_DISK=onedrive`.
16. **Project change notification coalescing (BE #1599/#1600, 12-25):** đổi `NotifyProjectChangeJob` → `SendProjectChangeNotificationJob`, gom mọi notice trong cùng transaction qua `ProjectChangeNotificationCollector` + `DB::afterCommit`/`afterRollBack` (status đổi → 1 notice toàn dự án; cùng status → gộp dịch vụ theo `web`/`digital`/`seo`); nhãn `ProjectStatus::CANCELLED` đổi `'Cancelled'` → `'Cancel'`; #1600 chỉ link mã dự án trong thông báo Telegram. Cần rà soát caller/queue dùng tên job cũ và chuỗi `"Cancelled"` trước deploy.
17. **Activity name & call status lock (FE `dec587c`, 12-25):** `buildActivityName` bỏ ghép `call_type`, chỉ dùng label dịch vụ + zipcode/project; edit Activity khoá `call_status` nếu đã lưu và chặn `openScheduleFlow`; create đổi check-mode sang `report`; `get_page` hỗ trợ default dạng `{{...}}` từ template variable + 4 token social. Đối chiếu rule BR-13/BE trước merge.
18. **Tách permission website (BE #1602, 12-25):** `PATCH /api/v2/websites/{id}` dùng screen `projects.info.website.edit` (5 field `color_template`, `web_layout`, `content`, `menu_web`, `web_page_content`); `UpdateProjectRequest` V2 + legacy **xoá** các field này → bắt buộc chạy `FieldPermissionSeeder` và chuyển client sang endpoint website trước merge `develop` → `main`.
19. **Renew invariants & rollback giao dịch gói (BE #1605/#1606 `main`, #1607 `develop`, 12-25):** cấm `keepExpiredAt` khi `autoRenew` bật, cấm start date trước `started_at` hiện tại, anchor cycle summary theo id giảm dần từ period hiện tại; #1607 thêm `DELETE /api/v{1,2}/project-package-events/{event}/rollback` + permission `project_packages.rollback` (xoá event/period/slot hoặc khôi phục trạng thái trước, chỉ giao dịch cuối) và siết sửa lịch sử (bỏ `event_type`, chặn đổi ngày `SUPERSEDED`). Reseed permission và cẩn thận với endpoint rollback mang tính xoá dữ liệu.
20. **Website lifecycle draft 3 chiều (FE #159/#160, BE #1608/#1609, WPM #626, 12-25):** cùng thêm action `create_website_draft` (chỉ `task.created`), `dp_show_web`/`dp_reason` trên `PATCH /api/v2/websites/{id}` + permission `projects.info.website.edit`, automation chỉ ghi profile vào `Web` khi task có `web_id`, WPM `WebsiteLifecycleService` quản lý draft→build→live và bắt buộc chọn website trước khi complete; BE #1609 đưa file `detached` sang `Trash` FileManager + 1 `OneDriveDeltaSyncJob`; FE #160 chuyển hẳn Web Design form/layout sang `PATCH /websites/{id}` và bỏ 3 field URL khỏi form; BE #1610 giữ folder đầu tiên của activity và đánh số trùng tên folder/file OneDrive. Đối chiếu hợp đồng 3 repo + reseed permission trước merge.
21. **Organize Activity files bất đồng bộ (BE #1611, 12-25):** `ActivityService` dispatch `OrganizeActivityFilesJob` (`afterCommit`, `WithoutOverlapping`, 5 tries) thay gọi trực tiếp `ActivityMediaFolderService` → response vẫn trả URL `Call/Pending` tới khi job chạy xong; FE cần reload/poll Activity và queue worker phải available.
22. **Milestone 25/12 — develop → main + FE #162:** cả 3 repo MPM đã đồng bộ `main`/`develop` (FE #163 `f0fa251`, BE #1549 `9d12f0c95`, DB #151 `fd7a659`) → mọi mục `[develop]` trước đây nay có trên `main`; deploy theo thứ tự `mpm-db` → `customer-macusa` (seed permission, queue worker) → `mpm_fe`; CI frontend vẫn tắt (#133). FE #162 thêm `ACTIVITY_PERMIS` guard cho trang/tab Activity và chặn Save khi còn media upload (`ActivityMediaUploadBusyProvider`).
23. **Hotfix trực tiếp trên `main` (đợt 10, 25/12):** `mpm_fe` #164 đổi badge Web URL theo `is_web_live`; `customer-macusa` #1612 thêm `website:copy-project-design-to-main`, #1613 + `wpm` #629 bỏ hydrate draft website từ `projects`; `wpm` #627 (merge #626 lên `main`) + #628 bỏ cú pháp PHP 8.3 để tương thích PHP 8.2. `customer-macusa` đã merge ngược qua #1623; `mpm_fe` #164 và `wpm` #628/#629 vẫn chưa có trên `develop`.
24. **Nhãn gói & thông báo auto-renew (BE #1614/#1616/#1618/#1620/#1622, 26–27/12):** `syncFromActivePackages()` giữ `projects.package` khi hết MAIN active hoặc chỉ còn addon, bỏ `everyServiceStopped()`, sync 1 lần sau khi apply xong adjust items; thêm `shouldNotifyProjectChange: false` để `package:auto-renew` không xếp hàng `SendProjectChangeNotificationJob`, `hold`/`resume` gom affected services; **đổi tên event `ProjectStatusSyncedFromPackage` → `ProjectStatusChangedByPackage` và listener `CascadeTasksOnPackageProjectStatusSync` → `CascadeTasksOnProjectStatusChangedByPackage`** (breaking cho code lắng nghe trực tiếp, cần drain queue cũ trước deploy).
25. **Gỡ bắt buộc `web_id` khi complete (BE #1624 `develop`, WPM #630 `main`, 28/12):** cả hai repo bỏ check `TASK_CODES_REQUIRING_WEB_ID` trong `resolveWebIdForCompletion()` → task website complete được dù chưa chọn website, không ném `TaskException` như rule thêm ở #626 (25/12). Cần đối chiếu lại với UI/validation FE trước deploy. FE #165 (`main`) thêm `wrapText`/`contentFullWidth` cho combobox; #166 (`main`) thêm Export CSV Mac Menu (gọi `POST /projects/{id}/mac-menu/export-csv` để log rồi tải CSV 17 cột có BOM). WPM #631 (`main`) xoá UTF-8 BOM trong `MacMenuWordPressClient::exportJson()`; BE #1625 (`main`) tổng quát hoá bằng `JsonBomResponseMiddleware` đăng ký `Http::globalMiddleware()` cho mọi JSON response.
26. **Manual Post V2 (BE #1626/#1629/#1630, 28/12, `develop`):** merge `feat/manual_post` với `PostType::Manual`, bảng `post_evidences` (**bỏ cột `url`**), API V2 `/projects/{projectId}/manual-posts` & `/manual-posts/{id}`, evidence `/Report/Digital`, loại manual khỏi auto-post/post-now. **Hợp đồng đổi `social_ids` → `platforms`, `links[social_id]` → `links[platform]`**, chặn 422 nếu trùng social cùng platform. #1630 trả `evidences[].url` từ **SharePoint organization view link** sinh batch qua `OneDriveDriveOperations::batchCreateOrganizationViewLinks()` (runtime `$web_url`, không lưu DB). **Chưa có migration `post_evidences` trong `mpm-db` hay `customer-macusa`** → bắt buộc bổ sung trước deploy; đối chiếu payload FE.
27. **Tạo sẵn chu kỳ auto-renew (BE #1628/#1632/#1633/#1635/#1637 + `mpm-db` #152, 28/12):** migration nới partial unique index `project_packages_live_period_unique` thành `status NOT IN ('superseded','pending_activation')` → 1 live period + nhiều `PENDING_ACTIVATION` tương lai/slot; `ensureScheduledCycles()` tạo sẵn đến `contract_months`, `renewCycle()` kích hoạt row có sẵn và gắn `meta.auto_renew_cycle = true`, `ProjectSubscription::currentPackage/scheduledPackages/displayPackage`, overview thêm `contract_end_date` + `cycles_summary` gồm scheduled, command `package:backfill-auto-renew-cycles --dry-run`, rollback/cancel dọn scheduled cycles; **#1633/#1637 bỏ `remaining_days`/`remaining_months`/`progress_percent` khỏi overview resource, `expired_at` = `contract_end_date`, #1635 ẩn event `auto_renew_cycle` khỏi lịch sử**. Deploy: migration → backfill → code; đối chiếu FE đọc 3 field progress đã bỏ.
28. **Hold/Adjust/Scope & cutoff thông báo (28–29/12):** `mpm-db` #154 + BE #1638/#1639 thêm `project_packages.held_at` (backfill từ event `suspended`), `resume()` tính `heldDays` từ `held_at`, chặn bonus khi auto-renew monthly, `DONE` chỉ cho addon-only không có MAIN slot; #1640–#1642 `Project::scopeDoing()` gồm `PENDING_PAYMENT`, `scopeWhereServiceAt()` check subscription MAIN, thêm `PATCH /api/v2/project-packages/{projectPackage}` (`PackageEventType::ADJUSTED`, `ProjectPackageCycleSyncService`); #1643 bỏ thông báo `CREATED`/`RENEWED` có `started_at < 2026-12-25`. FE #167 chuẩn hoá timezone/date-fns, #168 update design system diện rộng; WPM #632 lấy `isSuperAdmin` từ `TASK_CONFIG`.
29. **Đảo lại legacy profile mirror & screen key (BE #1644/#1646, WPM #633, 29/12):** automation profile lại ghi **cả `projects` lẫn `Web`** (hoàn tác #1608), đánh dấu `properties.meta.legacy_profile_mirror = true` trên activity log để dọn sau; `UpdateWebsiteRequest` trên `main` đổi screen key về `projects.info.edit` (hoàn tác #1602) nhưng `develop` vẫn `projects.info.website.edit` → **lệch 2 nhánh, cần chốt trước merge**.
30. **`menu_web`, attach customers & `lead_project` (FE #169/#170, BE #1647, DB #155, 29/12):** `menu_web` trên `ListWebsiteResponse` là chuỗi thuần (#170); FE #169 tự gọi `POST /projects/{id}/customers` khi tạo customer trong form Activity **nhưng backend chưa có endpoint này**; thêm bảng pivot `lead_project` (`lead_id`, `project_id` cascade, unique cặp) + model `LeadProject` + `Project::leadProjects()` (mới trên `develop`).
31. **Grouped event edit & bulk-message `all_ids` (BE #1648 `develop`, #1650 `main`, FE `071794d`, 29/12):** route sửa lịch sử gói đổi `POST /project-package-events/{event}` → **`PATCH /project-package-events`** (`event_ids[]` cùng nhóm renew, `auto_renew`/`contract_months` sửa được, `PackageHistoryEditor::applyMany()`); `getRecipients()` trả thêm `all_ids`, `ProjectSettingsBulkService` loại project thiếu `telegram_group_id`; FE dùng `rowSelection` + nút "Select suggested". Cần đồng bộ #1650 sang `develop` và cập nhật client gọi route cũ.
32. **IRIS invoice picker & đồng bộ website (BE #1649/#1651/#1652/#1653 `develop`, WPM #634 `main`, FE #171 `main`, 29/12):** thêm API lấy danh sách/chi tiết/PDF hoá đơn IRIS qua n8n theo `crm_url` và **tự link `lead_project` khi purchase/renew có `crm_url`** (cần migration #155 trên `main`); WPM thêm `websites:sync-missing` tạo CheckWise & push licensekey cho web do customer app ghi trực tiếp; FE #171 sửa `getCurrentCycle()` khớp `projectPackage.id`.
33. **Migration Manual Post & website duplicate (30/12):** `mpm-db` #156 cuối cùng bổ sung `post_evidences` (không `url`/`sequence`) + `post_social.posted_link`, #157/#159 thêm `webs.duplicate_from_web_id`; BE #1655 nhóm auto-post theo account manager + giữ platform liền nhau, #1658/`WebsiteObserver` tự tạo CheckWise khi tạo `Web` (bỏ tạo draft website lúc mua gói WEB), #1654 nới invoice link về bất kỳ URL `http|https` hợp lệ (rủi ro SSRF cần rà soát), #1656 bỏ `sequence`; WPM #635–#640 chuyển model events sang Observers, xoá Eventy hooks và copy profile/state khi duplicate web; **#1661/#1663 dời + stream PDF IRIS qua `GET /api/v2/packages/invoices/{invoice}` (inline) và `.../download` (attachment, `auth:api`)**; **WPM #641 & BE #1662 đồng bộ `WebsiteObserver`/`WebObserver` (tạo CheckWise khi created/updated, set `state=LIVE` khi `is_web_live`), BE #1662 bỏ check `web_live_url` lúc complete `WEBSITE_LIVE_WEBSITE`**; **FE #172 IRIS picker UI + BE #1665/#1666 chấp nhận path `/packages/invoices/...`; BE #1664 chuẩn hoá tên folder sanitize & rewrite URL OneDrive/Canva**; `mpm-db` #160 thêm `lead_project.id` + `document_id`, BE #1667/#1669 lưu document IRIS vào `lead_project`.
34. **Milestone 30/12 — `develop ⊆ main` cả 4 repo & permission Mac Menu:** #174 (FE), #1668 (BE), #158 (DB), #639 (WPM) đưa toàn bộ develop lên `main`; riêng `mpm_fe` #175, `customer-macusa` #1659, `wpm` #642 thêm permission **`projects.mac-menu.pull`** & **`projects.mac-menu.export`** (tách push/pull/export, bỏ `update()` khỏi policy) → **phải chạy `PermissionSeeder`**, key `projects.mac-menu.sync` giờ = push-only. FE #175/#177 & BE #1659/#1671 đã merge ngược; riêng WPM #642 vẫn chỉ trên `main`. BE #1670 cache IRIS list/details 5 phút + prefetch `defer()` + `Cache::lock` 65s (cần driver hỗ trợ lock); FE #176 dùng `useIrisInvoiceDetails` dạng `createQuery` + `useQueries` chunk 4 bật dần.

---

## 4. Cách follow / theo dõi thay đổi

### 4.1 Theo dõi nhánh nào

| Repo | Nhánh cần theo dõi | Ý nghĩa |
|------|--------------------|---------|
| `mpm_fe` | `origin/main` (prod), `origin/develop` | #163 đã đưa `develop` → `main`, sau đó #164 hotfix trực tiếp trên `main` (cần merge ngược) |
| `customer-macusa` | `origin/main`, `origin/develop` | #1549 đã đưa `develop` → `main`; #1612–#1622 hotfix trên `main` đã merge ngược vào `develop` (#1623) |
| `mpm-db` | `origin/main`, `origin/develop` | #151 đã đồng bộ; `origin/main` không còn tụt 18 migration |

Local `main` của cả 3 repo đều có thể tụt hậu `origin/main` → luôn `git fetch --prune` và đối chiếu `origin/*` trước khi kết luận trạng thái deploy. Nhánh `feature/*`, `hotfix/*`, `origin/feat/*` chỉ được ghi chú mục "chưa merge", không coi là đã phát hành.

### 4.2 Quy trình cập nhật nhật ký

```text
1. git -C <repo> fetch --prune
2. git -C <repo> log origin/main origin/develop --date=short --since=<ngày cuối cùng đã ghi>
   --pretty=format:'%h|%ad|%s'      (thêm --all để phát hiện nhánh chưa merge)
3. git show --stat <sha> + đọc diff thực tế — subject có thể sai nội dung
   (ví dụ mpm-db 1a8c860 tạo activities, backend 643e211ac thêm Activity V2)
4. Khử commit merge trùng; gắn PR từ merge commit; phân loại main / develop / chưa merge
5. Ghi vào wiki/mpm_changelog_YYYY-MM-DD.md theo đúng 3 repo
6. Cập nhật mục 2 (trạng thái nhánh), mục 3 (rủi ro) ở trang này,
   và [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)
   nếu đổi API/permission/schema/nghiệp vụ
7. Đăng ký link trong wiki/README.md rồi chạy: python scripts/check_docs.py
```

Trong kỳ 2026-12-09 → 12-23: `mpm_fe` #103–#153, `customer-macusa` #1452–#1577, `mpm-db` #130–#147, `wpm` #616–#623. Ngày tính theo **commit date**, không phải ngày merge.

> **Tự động hoá (local, đang tạm dừng):** job `MPM wiki hourly changelog sync` (`aut_2a1293bca001gP2a28yjVMvGiU`, mỗi 1 giờ, `Asia/Bangkok`) fetch 5 repo, bỏ qua nếu không có commit mới trên `origin/main`/`origin/develop`, ngược lại cập nhật nhật ký + [Change Log](./mpm_change_log.md), chạy `check_docs.py` rồi tự commit/push. Có thể tạm dừng qua automation `pause`.
>
> **Tự động hoá (cloud, GitHub Actions):** `.github/workflows/mpm-wiki-sync.yml` + `scripts/sync_mpm_changelog.py` chạy cron `0 * * * *` (UTC) hoặc `workflow_dispatch`, dùng AI API OpenAI-compatible (mặc định OpenCode: `AI_BASE_URL=https://opencode.ai/zen/v1`, `AI_MODEL=opencode-go/hy4-flash`) để đọc diff thực tế và cập nhật wiki, sau đó validate bằng `check_docs.py` rồi commit/push. Cần 2 secret: `AI_API_KEY` (key OpenCode) và `MPM_REPOS_TOKEN` (PAT đọc 5 repo private); có thể đổi `AI_BASE_URL`/`AI_MODEL`/`AI_API_FORMAT` qua repository variables. Không lưu key trong repo.

### 4.3 Đọc theo mục đích

| Cần biết gì | Đọc trang nào |
|-------------|---------------|
| Tổng hợp thay đổi theo chuẩn Keep a Changelog (Added/Changed/Fixed/Removed + Breaking) | [MPM Change Log](./mpm_change_log.md) |
| Hôm nay/số PR nào đổi gì, commit nào thuộc nhánh nào | Trang ngày tương ứng trong mục 1 |
| Nghiệp vụ chạy ra sao, endpoint/permission/command/schema đổi thế nào, cách verify | [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md) |
| branch, setup, migration, quality gate, deploy, rollback | [MPM Development Workflow](./mpm_development_workflow.md) |
| Kiến trúc và quy ước từng lớp | [Frontend](./mpm_frontend_architecture.md), [Backend](./mpm_backend_architecture.md), [Domain Model](./mpm_domain_model.md), [API v2](./mpm_api_v2_reference.md) |

> Các trang kiến trúc gốc ghi snapshot 2026-12-08; những điểm đã đổi từ 12-09 được chú thích "Cập nhật 12-2026" ngay tại mục liên quan. Khi hai nguồn mâu thuẫn, **code hiện tại + nhật ký ngày thắng**.

---

## 5. Đọc tiếp

- [MPM Change Log — Keep a Changelog](./mpm_change_log.md)
- [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)
- [MPM System Overview](./mpm_system_overview.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
