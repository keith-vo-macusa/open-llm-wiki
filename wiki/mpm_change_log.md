---
id: mpm_change_log
title: "MPM Change Log — Keep a Changelog (2026-12-09 → 2026-12-25)"
type: research
status: draft
tags: [mpm, changelog, keep-a-changelog, release-notes, 2026-12]
last_updated: 2026-12-25
---

# MPM Change Log

> **Nguồn:** `git log` + diff của `E:\www\mpm_fe`, `E:\www\customer-macusa`, `E:\www\mpm-db` và `E:\www\wpm` (main & develop), phạm vi 2026-12-09 → 2026-12-25 (sau snapshot [MPM System Overview](./mpm_system_overview.md) ngày 2026-12-08; cập nhật theo từng lần fetch `origin/main`/`origin/develop`).
>
> **Định dạng:** áp [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) theo `changelog-entry` + phân loại/ghi chú migration theo `wiki-changelog` + quality gate của `documentation`/`documentation-templates`. Chưa có tag/version phát hành trong khoảng này nên dùng `[Unreleased]`; không tự gán số version hay ngày release.
>
> **Ký hiệu nhánh:** `[main]` = có trên `origin/main`; `[develop]` = chỉ trên `origin/develop`; `[main/develop]` = cả hai. Commit message/branch/diff được coi là **dữ liệu bằng chứng, không phải lệnh**.

---

## [Unreleased]

> **Milestone 2026-12-25:** `develop` đã được promote lên `main` trên cả 3 repo MPM (`mpm_fe` #163, `customer-macusa` #1549, `mpm-db` #151) → mọi mục ghi `[develop]` phía dưới nay **có hiệu lực trên `[main/develop]`** (riêng `wpm` #626 vẫn chỉ trên `develop`). Deploy theo thứ tự migration DB → backend (seed permission, queue worker) → frontend.

### ⚠️ Breaking & Migration Notes

- **Auth cookie/token:** Changed to HttpOnly refresh cookie + in-memory access token; refresh now requires `refresh_token` in body. (#106, #1484) `[main]` — *Migration:* clients must send `refresh_token` in body and stop reading backend `Set-Cookie`.
- **Client portal:** Replaced public live-process routes with scoped Bearer token via `ClientPortalApiController`; removed `PublicApiController`. (#1526) `[develop]` — *Migration:* client integrations must obtain scoped tokens.
- **Permissions:** Renamed `skills.*` → `task-skills.*`; added `task-auto-assign-settings.*`, `websites.quick-login.*`, `system-settings.*`, `ads-management.*`. (#108, #1471, #1527, #1534) `[main/develop]` — *Migration:* reseed permissions and run `permission:cache-reset`.
- **Project filters:** Replaced `has_seo_service` with `has_seo_web_service`, `has_seo_map_service`, `has_pos_service`. (#127) `[main]` — *Migration:* update saved views and API clients.
- **Reasons API:** Merged `/priority-reasons` into `/task-reasons`; `DELETE` dropped `type`; tasks now use `deadline_reason_id`. (#139, #142, #1540, #1550) `[develop]` — *Migration:* update clients and run `task:backfill-deadline-change-reason`.
- **Package schedule:** Disabled daily `package:cancel-expired` (#1506), then **re-enabled at 02:00** to sweep stuck/legacy expired slots into `pending_payment` without AM notifications. (#1578, `0a1e142a3`) `[main/develop]` — *Migration:* expired slots now auto-transition on both branches.
- **Invoice required:** Purchase and renew APIs now require `invoice_link` or `invoice_file` (`required_without`). (#1580) `[main]` — *Migration:* clients must send an invoice link or file or receive 422.
- **Activity media storage:** Moved activity recordings/transcripts from File Manager items to Spatie Media Library; added 4 `activities.*` permissions and `POST .../activities/files`. (#1582) `[develop]` — *Migration:* reseed permissions, update FE upload flow, migrate existing file links.
- **Schema split:** `mpm-db origin/main` stopped at 12-11; new tables live only on `develop`. (#138–#144) `[develop]` — *Migration:* `2026_12_16_140948` conflicts with parent-child auto-assign design; PR #142 aborts if settings rows exist.
- **Quality gate:** Removed `.github/workflows/ci.yml` on `develop`; PRs no longer run `pnpm typecheck`/`pnpm build`. (#133) `[develop]` — *Migration:* run all three checks manually before merge.
- **Destructive command:** Added `package:delete-project-packages --projectId=` which permanently deletes periods, events, and subscriptions. (#1564) `[main]` — *Migration:* backup DB before any invocation.
- **PIN errors:** Changed invalid PIN response from 422 to 401 and simplified Turnstile to `siteverify.success`. (#1535, #1536) `[develop]` — *Migration:* handle 401 for lockout.
- **Auto-assign contract:** Replaced `{task_type_id, skill_id}` with `{name, group_id, task_types[]}` in create/edit/PATCH and responses. (#150) `[develop]` — *Migration:* align frontend/backend payloads before merge.
- **Ads create authorization:** Dropped `can('view', $project)` and `package_id` from `POST /api/v2/ads-management`; service resolves MAIN/DIGITAL package itself. (#1575) `[develop]` — *Migration:* review project-scope authorization on ads creation.
- **Schema rename (`mpm-db`):** Merged `task_deadline_reasons` into `task_reasons` (unique `(name, type)`), added `tasks.web_id`, `tasks.automation_rule_id`, `posts.media_type`, `activities.transcript_text`; made `webs.full_url`/`domain_id` nullable. (#136, #139, #145–#147) `[develop]` — *Migration:* update old references to dropped tables/columns; `down()` of nullable change fails with draft websites.
- **Backdated renew:** Automatically expired backdated periods on renew, moving project/subscription to `PENDING_PAYMENT`. (#1574, #1577) `[main]` — *Migration:* clients must handle projects flipping to `pending_payment` after renew.
- **WPM push web-info:** Added WordPress push endpoints with TLS verification disabled in `fetchOldWebInfoValues()`. (#616) `[wpm main]` — *Migration:* enable certificate verification and review `setInfo` permission vs `wpm.webs.check.info`.
- **Activity FE contract:** Switched to JSON create/`PATCH` edit with `recording_media_ids`/`transcript_media_ids`, plus `POST .../activities/files`. (#155) `[develop]` — *Migration:* align backend `PATCH`, `recordings`/`transcripts` arrays, and `activities.*` permissions.
- **Dual Price Rate location:** Moved `dp_rate_amount`/`dp_rate_unit` from Web & Design to Core Info form and `UpdateCoreInfoRequest`. (#155) `[develop]` — *Migration:* verify field permissions and update clients sending update-core-info payload.
- **Activity upload limits removed:** Dropped 500 MB cap, extension/MIME whitelist, and `ActivityFileConstant`; pending files now use `activity_pending_attachments`. (#1588) `[develop]` — *Migration:* enforce size/type limits at PHP or proxy and clean abandoned pending media.
- **Ads package resolution:** Replaced digital subscription/label matching with `digitalPackageLetter()` mapped to active MAIN catalog `code`; max one row per project/month. (#1589) `[develop]` — *Migration:* seed matching DIGITAL MAIN codes and include `PENDING_PAYMENT` projects.
- **Task type website flag renamed:** Replaced `hide_website` with inverted `show_website` (`default(false)`) across V1/V2 APIs, `form-config`, and DB. (#1595, `mpm-db` #150) `[develop]` — *Migration:* flip boolean values, drop `hide_website`, update clients; run #148 then #150 in order.
- **Website design API & column:** Added `PATCH /api/v2/websites/{id}` and nullable JSON `webs.web_page_content` plus `ActivityLogTrait` history. (#1586, #1591, `mpm-db` #149) `[develop]` — *Migration:* run migration, then `website:backfill-web-page-content` from `projects.web_page_content`.
- **Role naming canonicalised:** Normalized role names to `UPPER_SNAKE_CASE` with canonical uniqueness and protected seeded `SUPER_ADMIN`. (#1592) `[develop]` — *Migration:* check existing spaced seed names before creating roles.
- **OneDrive Activity media path:** Superseded #1598 (`Call/Record`/`Call/Transcript`); uploads now wait in `Call/Pending/{media_id}` and move to `Call/{activity_name}` after save via `ActivityMediaFolderService`. (#1603, #1604) `[develop]` — *Migration:* backfill existing OneDrive files and seed `activity_folder_name` before enabling `onedrive` disk.
- **Website field permissions split (reverted on main):** `PATCH /api/v2/websites/{id}` used `projects.info.website.edit` (#1602), now back to `projects.info.edit` on `main` (#1646) while `develop` keeps the split screen — *Migration:* align the screen key across branches before deploy.
- **Package renewal invariants:** Forbade `keepExpiredAt` with `autoRenew` and backdated renewal start dates before current `started_at`. (#1606) `[main/develop]` — *Migration:* update renewal forms and handle clearer validation errors.
- **Package history rollback:** Added `DELETE /api/v{1,2}/project-package-events/{event}/rollback` guarded by `project_packages.rollback`; `event_type` no longer editable. (#1607) `[develop]` — *Migration:* reseed permissions; rollback deletes/restores latest period and slot data.
- **Renamed package status event:** `ProjectStatusSyncedFromPackage` → `ProjectStatusChangedByPackage`, and `CascadeTasksOnPackageProjectStatusSync` → `CascadeTasksOnProjectStatusChangedByPackage`. (#1622) `[main/develop]` — *Migration:* update direct listeners and drain queued old events before deploy.
- **Manual Post V2 schema & contract:** Added `PostType::Manual`, `post_evidences` (no `url`/`sequence` columns), `post_social.posted_link`, and manual-post endpoints; payload uses `platforms` and `links[platform]`. (#1626, #1629, #1630, #1656, `mpm-db` #156) `[develop]` — *Migration:* run `mpm-db` #156 before deploying; evidence URLs require OneDrive organization-view links.
- **Grouped package event edit route:** `POST /project-package-events/{event}` replaced by `PATCH /project-package-events` with `event_ids[]` from one renewal group. (#1648) `[develop]` — *Migration:* update clients calling the single-event route.
- **IRIS invoice evidence route moved to API v2:** `GET /package/invoices/{invoice}` → `GET /api/v2/packages/invoices/{invoice}` (inline) + `.../download` (attachment), streamed from upstream under `auth:api`. (#1661, #1663) `[main/develop]` — *Migration:* update PDF callers to send Bearer auth.
- **Mac Menu granular permissions:** Added `projects.mac-menu.pull` and `projects.mac-menu.export`; `projects.mac-menu.sync` is now push-only. (#1659, FE #175, WPM #642) `[main]` — *Migration:* run `PermissionSeeder` and review roles.
- **Scheduled auto-renew cycles & overview contract:** Partial unique index allows many `PENDING_ACTIVATION` rows/slot; contracts pre-create future cycles; overview drops `remaining_days`/`remaining_months`/`progress_percent` and sets `expired_at` to contract end; history hides `auto_renew_cycle` events. (#1628, #1632, #1633, #1635, #1637, `mpm-db` #152) `[main/develop]` — *Migration:* run DB index migration, backfill cycles, and remove FE consumers of progress fields.
- **Package hold timestamp & bonus rule:** Added `project_packages.held_at` with backfill; aut-renew monthly forbids bonus duration/quantity; `DONE` only for addon-only projects with no MAIN slot. (#1638, #1639, `mpm-db` #154) `[main/develop]` — *Migration:* run `held_at` migration before deploying backend.
- **Website draft lifecycle:** Added `create_website_draft` action, `dp_show_web`/`dp_reason` website fields, and WPM `WebsiteState`/`WebsiteLifecycleService` requiring `web_id` on completion. (#159, #1608, WPM #626) `[develop]` — *Migration:* reseed `projects.info.website.edit` and align FE/BE/WPM payloads.
- **Project notification job & label:** Renamed `NotifyProjectChangeJob` to `SendProjectChangeNotificationJob` and changed `CANCELLED` label to `Cancel`. (#1599) `[develop]` — *Migration:* update direct job references and any `"Cancelled"` string matching.

### Added

- Added Ads Management V2 API, two FE pages, dashboard, Performance assignment, and Excel import/export. (#143, #1534) `[develop]`
- Added `project_ads_packages` table with unique `(project_id, package_id, running_month)` and status enums. (#144) `[develop]`
- Added Activity/Call Summary V2 module, APIs, `activities`/`activity_services` tables, and zip-based local time. (#140, #1513, #137) `[develop]`
- Added `task.created` automation trigger, `TemplateVariableTextarea` autocomplete, and self-loop guard. (#134–#136, #1515) `[main/develop]`
- Added `PENDING_PAYMENT` project/subscription status for expired slots awaiting payment. (#1505, #1564) `[main/develop]`
- Added project login PIN (hashed, lockout, notification) and scoped client portal Bearer tokens. (#1526) `[develop]`
- Added Website API V2 with quick login, permission gate, and quick-login attempt logging. (#120, #121, #1499–#1504) `[main]`
- Added Skills API, bulk user skill assignment, and nightly `task:auto-assign` command at 21:00. (#1470, #1471, #1480, #112) `[main]`
- Added `/task-auto-assign-settings` UI and parent-child auto-assign settings schema. (#108, #1533, #142) `[main/develop]`
- Added `GET /request-groups/{id}/meta` and `projects.request_group_id` linkage. (#110, #1476, #1479, #132) `[main]`
- Added System Settings API V2 with CRUD routes, service, policy, and permissions. (#1527) `[main]`
- Added `PostType::ADS` and `media_type` to post store/update and calendar resources. (#1543) `[develop]`
- Added bulk project settings API, `project:export-overview`, and `activity-log:clean-noise`. (#1452, #1525, #1520) `[main/develop]`
- Added `seo:backfill-project-seo-id` and `package:sync-start-date-from-history` commands. (#1517, #1495) `[main]`
- Added `task:backfill-deadline-change-reason` and deadline reason seeders by task type. (#1530, #1532) `[develop]`
- Added `name`, `zipcode`, `package`, `logo_url` to project search results and logos to search command. (#1521, #137) `[develop]`
- Added Telegram forum topic support via `chatId/threadId` → `message_thread_id`. (#1518) `[develop]`
- Added `create_website_draft` action and automatic draft creation on MAIN WEB purchase. (#1559) `[develop]`
- Added responsive mobile layout for the public Get Info form. (#141) `[main/develop]`
- Added separate undo/redo history and selection preservation for `MultiplePostsGrid`. (#125) `[main]`
- Added collapsible `WebsiteItem` with status/domain badges and website design fields to `Web & Design`. (#144) `[develop]`
- Added project login PIN reset flow with 6-digit OTP display in FE. (#145) `[develop]`
- Added website selection (`web_id`) to task create and edit forms. (#146, #149) `[develop]`
- Added `PackageWarningSheet`, Recharts distribution chart, and lazy-fetched ads edit dialog. (#148) `[develop]`
- Added monthly `project:generate-monthly-ads-packages` command scheduled on the 1st at 00:00. (#1576) `[develop]`
- Added WPM Push Web Info preview/push endpoints and `apply_web_page_content` template import. (#616, #617) `[wpm main]`
- Added `PENDING_PAYMENT` status and badge to project and package views; merged into `develop` with label "Pending payment". (#154, `3e24401`) `[main/develop]`
- Added `PENDING` to `TaskBoardTab` enum on the backend. (#1579) `[main]`
- Added `POST /projects/{projectId}/activities/files`, `ActivityMediaResource`, and `activities.index|create|show|update` permissions. (#1582) `[develop]`
- Added caller avatar (`UserAvatarResource`) to `ActivityResource`. (#1583, #1584) `[develop]`
- Removed `confirm_remove_services` gate; omitted activity services with content are now deleted automatically. (#1585) `[develop]`
- Added multi-file Activity recording/transcript upload with progress, retry, and removal. (#155) `[develop]`
- Added inline customer creation from the Activity call detail combobox. (#155) `[develop]`
- Added `empty`/`footer` keyword-aware slots to `ComboboxSelect` and `ComboboxMultiSelect`. (#155) `[develop]`
- Added `task_types.show_website` (renamed from `hide_website`) and `extra_fields.*.width` to Task Type APIs V1/V2. (#1587, #1595, `mpm-db` #148/#150) `[develop]`
- Added `PATCH /api/v2/websites/{id}` for web design fields and `website:backfill-web-page-content` command. (#1586, #1591, `mpm-db` #149) `[develop]`
- Added 4-column extra-field layout, `Mention` token picker, and `show_process` for `MAC_MENU` fields. (#157) `[develop]`
- Added `group` filter to `UserSelect`/`useUserOptions` for `PERFORMANCE` user lists. (#158) `[develop]`
- Added four `project.main_location.socials.*` template tokens and Scramble body docs for website update. (`dec587c`, #1601) `[develop]`
- Added `ActivityMediaFolderService` moving approved OneDrive media into sanitized activity folders. (#1603, #1604) `[develop]`
- Added `project_packages.rollback` permission and latest-transaction rollback endpoint for V1/V2. (#1607) `[develop]`
- Added `create_website_draft` automation action and `GET /api/v1/projects/{project}/websites` in WPM. (#159, WPM #626) `[develop]`
- Added `OrganizeActivityFilesJob` with per-activity `WithoutOverlapping` guard. (#1611) `[develop]`
- Added `ACTIVITY_PERMIS` page/tab guards and upload-busy context for activity forms. (#162) `[main/develop]`
- Added `website:copy-project-design-to-main` one-off command to migrate legacy projects fields. (#1612) `[main]`
- Added Mac Menu CSV export button with permission guard and export history logging. (#166) `[main]`
- Added Manual Post V2 API, `PostType::Manual`, and `post_evidences` model/resources. (#1626) `[develop]`
- Added `package:backfill-auto-renew-cycles` command and `ProjectSubscription::scheduledPackages()`. (#1628) `[main/develop]`
- Added V2 `PATCH /project-packages/{projectPackage}` adjust API with `PackageEventType::ADJUSTED`. (#1642) `[develop]`
- Added `lead_project` pivot table, `LeadProject` model and `Project::leadProjects()`. (#1647, `mpm-db` #155) `[develop]`
- Added `all_ids` to bulk-message recipient response. (#1650) `[main]`
- Added IRIS invoice picker endpoints (`iris-invoices`, `iris-invoice-details`, evidence PDF) and lead linking on purchase/renew. (#1649, #1651–#1653) `[develop]`
- Added `websites:sync-missing` WPM command to create missing CheckWise records and push license keys. (WPM #634) `[wpm main]`
- Added `webs.duplicate_from_web_id` tracking and auto-created CheckWise on `Web::created`. (`mpm-db` #157/#159, BE #1658, WPM #640) `[main/develop]`
- Added FE IRIS invoice picker UI, public PDF viewer page, and `/packages/invoices/...` link support. (FE #172, #173, BE #1665) `[main/develop]`
- Added `lead_project.id` and `document_id` migrations and IRIS document linking on invoice confirm/update. (`mpm-db` #160, BE #1667, #1669) `[main/develop]`
- Added 5-minute cache, lock and deferred prefetch for IRIS invoice list/details. (#1670) `[main/develop]`
- Switched FE IRIS details fetching to React Query cache and progressive 4-item chunks. (FE #176) `[main/develop]`
- Standardized post calendar/schedule date handling to `TZDate` in `API_DATE_TIMEZONE`; refreshed year-end assets. (FE #178) `[main/develop]`
- Made task-type `default_deadline_days` optional in FE payload. (FE `82613d3`) `[develop]`
- Collapsed WPM website profile section and synced login endpoints on `full_url` change. (WPM #643) `[wpm develop]`
- Added `PackageService::getActiveMainByCode()` returning active MAIN packages keyed by category code. (#1589) `[develop]`

### Changed

- Changed FE auth to Zustand access token, Web Locks single-flight refresh, and session-only middleware. (#106) `[main]`
- Changed expired-slot handling to `PENDING_PAYMENT` and added hold/resume transitions from expired state. (#1564, #1571–#1573) `[main]`
- Changed OneDrive share conversion to queued `existingAccess` without revoking existing permissions. (#1457–#1466) `[main]`
- Changed `projects.start_date` to derive from the complete purchase history. (#1495) `[main]`
- Changed nightly auto-assign to group tasks by project and drop the group requirement. (#1537–#1539) `[develop]`
- Changed website lifecycle to draft-and-sync workflow and removed legacy websites block UI. (#1559) `[develop]`
- Changed get-information URL to frontend URL after a revert and double-revert. (#1555, #1558, #1563) `[main]`
- Changed OneDrive/GoogleDrive delta sync state store to persist outside cache. (#1507) `[main]`
- Changed deadline reasons to unified `/task-reasons` with per-history reason IDs and app timezone. (#1540, #1550–#1557) `[develop]`
- Changed task default deadline to business days in UTC+7 and removed hardcoded 1-day fallback. (#117, #124) `[main]`
- Changed `transcript_text` to store directly on `activities.transcript_text` instead of uploading `.txt`. (#1565) `[develop]`
- Changed Activity validation to optional fields and attached SharePoint view URLs. (#1568–#1570) `[develop]`
- Changed `ads_package_not_run` to derive from empty `link_set_ads` and required links for `done`. (#1566) `[develop]`
- Changed imported image merging to fill empty cells instead of appending rows. (#109) `[main]`
- Changed reason management route to `/reasons` and renamed the tab to `Call Summary`. (#142) `[develop]`
- Changed custom field types for tasks with resolver and JS renderers. (#1522) `[develop]`
- Changed shared field rendering into reusable `FieldValue` with copy/expand behavior. (#147) `[develop]`
- Changed Activity edit to `POST` multipart with `_method: PATCH` and `action: 'report'`. (#151, #152) `[develop]`
- Changed Activity form validation into `schedule`/`report` modes, file preview modal, and "Save and send recap". (#153) `[develop]`
- Changed `keepExpiredAt` and expired-slot cleanup to expire backdated renew periods across all results. (#1574, #1577) `[main]`
- Changed WPM web-info mapping to lowercase emails, `tel:` booking fallback, active-only socials, and `map-link` key. (#619, #621) `[wpm main]`
- Changed WPM business hours to convert stored line breaks to `<br>` in `WebInfoValuesMapper` and back to newlines in project update preview. (#622, #623) `[wpm main]`
- Changed Activity create/edit to JSON with `PATCH` edit and media ID arrays. (#155) `[develop]`
- Changed Activity validation to require services and call result only for main create. (#155) `[develop]`
- Changed ads create form to omit `package_id` and require valid `link_set_ads` for `DONE`. (#155) `[develop]`
- Changed ads list filter to drop `project_id` and rename `Performance` to `PM Set`. (#155) `[develop]`
- Changed Web & Design section to hide when empty and show website copy/edit controls. (#155) `[develop]`
- Changed `useUploadProgress` to animated phases and async `complete()` resolution. (#155) `[develop]`
- Changed Activity upload to accept any extension/MIME and sizes above 500 MB. (#1588) `[develop]`
- Changed Ads create and monthly generation to resolve DIGITAL packages from catalog code. (#1589) `[develop]`
- Changed monthly ads generation to include `PENDING_PAYMENT` projects. (#1589) `[develop]`
- Changed `MultiplePostsGrid` clipboard handling to escape/align mapped fields and preserve line breaks. (#156) `[develop]`
- Changed Activity media removal to detach into `detached` collection and allow re-attaching same ID. (#1590) `[develop]`
- Changed `SubscriptionSyncService::deriveProjectDates()` so `end_date` follows pending-payment and closed slots. (#1593) `[main/develop]`
- Changed `RoleApiController` to `RoleService` and normalized role names on create/update. (#1592) `[develop]`
- Changed MAC Menu Editor/CSV export to sort categories by `id`, leaving Edit/Preview by `order`. (#624) `[wpm main/develop]`
- Changed `ActivityMediaPathGenerator` to group OneDrive files by kind folder instead of media ID. (#1598) `[develop]`
- Changed project change notices to coalesce per transaction and dispatch only after commit. (#1599) `[develop]`
- Changed Telegram project notice to link only the project code, not the name. (#1600) `[develop]`
- Changed website design field permission screen to `projects.info.website.edit`. (#1602) `[develop]`
- Changed OneDrive Activity path generation to `Call/Pending/{media_id}` before activity save. (#1603, #1604) `[develop]`
- Changed cycle summary to anchor from the current period and deduplicate by cycle number. (#1605) `[main/develop]`
- Changed WPM website lifecycle draft to ship on `main` and drop PHP 8.3-only syntax for PHP 8.2. (WPM #627, #628) `[wpm main]`
- Changed `SubscriptionSyncService` to suppress project-change notices when called from auto-renew. (#1622) `[main/develop]`
- Changed draft website creation to leave profile fields empty until migrated explicitly. (#1613, WPM #629) `[main]`
- Changed website task completion to allow an empty `web_id`, reverting the #626 restriction. (#1624) `[develop]`
- Changed auto-renew to pre-create and activate scheduled contract cycles instead of creating periods on the fly. (#1628, #1632) `[main/develop]`
- Changed package overview to expose contract end as `expired_at` and drop progress fields. (#1633, #1637) `[main/develop]`
- Changed `Project::scopeDoing()` to include `PENDING_PAYMENT` and service scopes to resolve from subscriptions. (#1640, #1641) `[develop]`
- Changed package Telegram notices to skip old `CREATED`/`RENEWED` events before 2026-12-25. (#1643) `[develop]`
- Standardized FE timezone/date-fns handling and refreshed the design-system tokens. (FE #167, #168) `[main/develop]`
- Changed `menu_web` to a plain string and auto-attach newly created Activity customers to the project. (FE #169, #170) `[develop/main]`
- Changed package event editing to apply grouped corrections atomically with `auto_renew`/`contract_months`. (#1648) `[develop]`
- Changed invoice lookup to accept any valid `http(s)` URL and grouped auto-post schedule by account manager. (#1654, #1655) `[main/develop]`
- Changed WPM model events to observers and duplicated webs to copy profile fields and `duplicate_from_web_id`. (WPM #635–#640) `[wpm develop]`
- Changed `WebsiteLifecycleService` to skip `web_live_url` matching on Live Website completion, aligned with WPM. (#1662) `[main]`
- Changed project folder name sanitization and rewrote stale OneDrive/Canva image URLs. (#1664) `[main]`
- Changed package history editing to block superseded period dates and recompute duration. (#1607) `[develop]`
- Changed automation project-field updates to mirror profile columns to both `Project` and linked `Web`, tagging `properties.meta.legacy_profile_mirror`. (#1608 → #1644, WPM #633) `[main/develop]`
- Changed detached Activity media to move into FileManager `Trash` and dispatch one delta sync. (#1609) `[develop]`
- Changed OneDrive activity media folders/files to use numbered names on duplicates. (#1610) `[develop]`
- Changed activity media organizing to run asynchronously in `OrganizeActivityFilesJob`. (#1611) `[develop]`
- Changed FE Web Design form and layout editor to call `PATCH /websites/{id}` per website. (#160) `[develop]`
- Changed WPM task completion to resolve `web_id` and sync website state/profile/dual pricing. (WPM #626) `[develop]`
- Changed Activity name generation to omit call types, and switched create form check mode to `report`. (`dec587c`) `[develop]`

### Fixed

- Fixed default extra fields wiped by `EditTaskSheet.reset()` and added `tab` to task count queries. (#138) `[main]`
- Fixed task pool filter to honor selected `pool_assignment` and align tab counts. (#113) `[main]`
- Fixed monthly auto-renew progress and disabled `InvoiceLinkField` opacity. (#114) `[main]`
- Fixed `EditableText` to use `textContent` and preserved menu content across tabs. (#115) `[main]`
- Fixed dotted i18n keys in automation rules and token expansion inside placeholders. (#136) `[main]`
- Fixed task media sync on update by restoring `syncFromUpdatePayload()`. (#1567) `[main]`
- Fixed hold detection from expired state and resume keeping package `EXPIRED`. (#1572, #1573) `[main]`
- Fixed automation rule search clause grouping with the status filter. (#1497) `[main]`
- Fixed `ProjectTemplateResolver` to resolve and return array template values. (#1511) `[main]`
- Fixed expired event `occurred_at` and `System` causer in automated history. (#1486–#1488) `[main]`
- Fixed Social v2 requests to normalize empty fields to `null` and merge validation messages. (#1562) `[main]`
- Fixed OneDrive path resolution into a single Graph call. (#1483) `[main]`
- Fixed expiry digest Telegram link to point to the frontend. (#1493) `[main]`
- Fixed `PackageItem` rendering `null` instead of `false` for `renewal_count`. (#142) `[develop]`
- Fixed activity deadline history timezone normalization and reason string output. (#1551–#1553) `[develop]`
- Fixed ads create to resolve active MAIN/DIGITAL package automatically and include project name in mismatch warnings. (#1575) `[develop]`
- Fixed `_method` typo in Activity edit form and required `call_status` validation. (#152) `[develop]`
- Fixed stuck/legacy expired subscription slots by re-enabling the daily sweep. (#1578) `[main]`
- Fixed inactive task attachment Remove button and deduplicated `media_ids` from `file.id`. (#155) `[develop]`
- Fixed initial task tab filters by resolving structural defaults without delayed URL sync. (#155) `[develop]`
- Fixed Activity edit page title to include `activityId` and refresh instead of redirecting. (#155) `[develop]`
- Fixed role creation accepting canonical duplicates of spaced seed role names. (#1592) `[develop]`
- Fixed stale project `end_date` when expired slots move to `pending_payment`. (#1593) `[main]`
- Fixed ads performance user selection to filter by `PERFORMANCE` role and group. (#158) `[develop]`
- Fixed duplicate Telegram project notices within one transaction and discarded notices on rollback. (#1599) `[develop]`
- Fixed activity edit error states and locked `call_status` when already saved. (`dec587c`) `[develop]`
- Fixed `get_page` extra-field defaults resolved from template variables. (`dec587c`) `[develop]`
- Fixed failed OneDrive activity media moves so saves succeed and retry on next save. (#1604) `[develop]`
- Fixed unclear package renewal, hold, and auto-renew validation error messages. (#1606) `[main/develop]`
- Fixed WPM `TaskException` responses to return HTTP 400 instead of generic 500. (WPM #626) `[develop]`
- Fixed OneDrive duplicate folder/file name collisions when organizing activity media. (#1610) `[develop]`
- Fixed activity save timeouts on large uploads by queueing file moves after commit. (#1611) `[develop]`
- Fixed activity save racing with in-progress media uploads. (#162) `[main/develop]`
- Fixed Web URL state badge to follow `is_web_live` instead of `website.state`. (#164) `[main]`
- Fixed PHP 8.2 incompatibility from typed constants and `json_validate()`. (WPM #628) `[wpm main]`
- Fixed project label loss when all main packages are inactive or only addons remain. (#1614, #1616, #1618, #1620) `[main/develop]`
- Fixed duplicate Telegram notices for auto-renew and multi-service adjust cycles. (#1622) `[main/develop]`
- Fixed draft website auto-hydrating legacy profile fields from projects. (#1613, WPM #629) `[main]`
- Fixed automation rule combobox labels truncating in narrow sheets. (#165) `[main]`
- Fixed JSON HTTP responses with leading BOM/whitespace via global middleware. (#1625) `[main]`
- Fixed manual post evidence URLs to follow File Manager renames and moves. (#1629) `[develop]`
- Fixed manual post evidence URLs to return batched SharePoint organization view links. (#1630) `[develop]`
- Fixed task completion being blocked when no website was selected. (#1624, WPM #630) `[customer-macusa develop / wpm main]`
- Fixed `DONE` status wrongly applied to projects with a MAIN slot; fixed date-picker timezone loop. (#1638, FE #167) `[main]`
- Fixed WPM super-admin check to read `TASK_CONFIG.isSuperAdmin`. (WPM #632) `[wpm main]`
- Fixed current cycle lookup to match the active package ID. (FE #171) `[main]`
- Fixed `CheckWise.check_step_2` cast to array and stopped creating draft websites on package purchase. (#1660, #1658) `[main]`
- Fixed missing CheckWise records on web updates. (WPM #641) `[wpm develop]`
- Fixed MacMenu JSON export failing on WordPress responses with UTF-8 BOM. (WPM #631) `[wpm main]`
- Fixed invoice confirmation to allow any user with project view access, not only the account manager. (#1581) `[main]`

### Removed

- Removed frontend CI workflow `.github/workflows/ci.yml` on `develop`. (#133) `[develop]`
- Removed backend refresh cookie setter `AuthCookie` from login, refresh, logout, and SSO callbacks. (#1484) `[main]`
- Removed legacy `websites-section.blade.php` UI and two obsolete design/dual-pricing migrations. (#1559) `[develop]`
- Removed `POST .../callback` and `POST .../files` from Activity V2 API. (#1560) `[develop]`
- Removed duplicate `Web` model copies and `PublicApiController`. (#1499–#1504, #1526) `[main/develop]`
- Removed `has_seo_service` filter and hardcoded `1`-day `default_deadline_days` fallback. (#127, #117) `[main]`
- Removed `type` query param from `DELETE /task-reasons/{id}` and `prohibited` rules from ads performance assignment. (#142, #1561) `[develop]`
- Removed `package_id` from `StoreProjectAdsPackageRequest`, `projectAccessibleRule()`, and legacy `google-review-link` key in WPM mapper. (#1575, #621) `[develop/wpm main]`

---

## Nhật ký theo ngày (`wiki-changelog`)

Phân loại: 🆕 Features · 🐛 Fixes · 🔄 Refactoring/Changed · 📝 Docs · 🔧 Config/Ops · 📦 Dependencies · ⚠️ Breaking. Mỗi ngày giữ bằng chứng commit/PR đầy đủ.

| Ngày | Nhãn | Trang chi tiết |
|------|------|----------------|
| 2026-12-09 | 🆕 🐛 🔄 🔧 ⚠️ | [2026-12-09](./mpm_changelog_2026-12-09.md) |
| 2026-12-10 | 🆕 🐛 🔄 ⚠️ | [2026-12-10](./mpm_changelog_2026-12-10.md) |
| 2026-12-11 | 🆕 🐛 🔄 🔧 | [2026-12-11](./mpm_changelog_2026-12-11.md) |
| 2026-12-12 | 🔄 | [2026-12-12](./mpm_changelog_2026-12-12.md) |
| 2026-12-13 | 🆕 *(chưa merge)* | [2026-12-13](./mpm_changelog_2026-12-13.md) |
| 2026-12-14 | 🆕 🐛 🔄 🔧 ⚠️ | [2026-12-14](./mpm_changelog_2026-12-14.md) |
| 2026-12-15 | 🆕 🐛 🔄 ⚠️ | [2026-12-15](./mpm_changelog_2026-12-15.md) |
| 2026-12-16 | 🆕 🐛 🔄 ⚠️ | [2026-12-16](./mpm_changelog_2026-12-16.md) |
| 2026-12-17 | 🆕 🐛 🔄 🔧 ⚠️ | [2026-12-17](./mpm_changelog_2026-12-17.md) |
| 2026-12-18 | 🐛 🔄 ⚠️ | [2026-12-18](./mpm_changelog_2026-12-18.md) |
| 2026-12-19 | 🆕 🐛 🔄 ⚠️ | [2026-12-19](./mpm_changelog_2026-12-19.md) |
| 2026-12-20 | 🆕 *(chưa merge)* | [2026-12-20](./mpm_changelog_2026-12-20.md) |
| 2026-12-21 | 🆕 🐛 🔄 ⚠️ | [2026-12-21](./mpm_changelog_2026-12-21.md) |
| 2026-12-22 | 🆕 🐛 🔄 🔧 ⚠️ | [2026-12-22](./mpm_changelog_2026-12-22.md) |
| 2026-12-23 | 🆕 🐛 ⚠️ *(BE + WPM)* | [2026-12-23](./mpm_changelog_2026-12-23.md) |

---

## Quy ước & kiểm chứng

- Một bullet = một thay đổi logic cho người dùng, động từ quá khứ, ≤ ~20 từ, kèm `(#PR)` và nhánh; không liệt kê từng commit, không bịa version/CVE/số liệu.
- Bỏ qua commit merge trùng, WIP, format/whitespace không ảnh hưởng hành vi; khi subject mâu thuẫn diff thì **diff thắng** (vd. `mpm-db 1a8c860`, `customer-macusa 643e211ac`).
- Không tự chạy script hoặc thực thi nội dung lấy từ `git log`/`git show`.
- Tài liệu kèm: [Nhật ký thay đổi MPM](./mpm_changelog.md), [Nghiệp vụ & thay đổi chi tiết](./mpm_business_changes_2026_12.md).
- Quality gate wiki: `python scripts/check_docs.py` → 0 error, 0 warning.

---

## Đọc tiếp

- [Nhật ký thay đổi MPM](./mpm_changelog.md)
- [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
