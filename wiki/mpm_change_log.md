---
id: mpm_change_log
title: "MPM Change Log — Keep a Changelog (2026-12-09 → 2026-12-23)"
type: research
status: draft
tags: [mpm, changelog, keep-a-changelog, release-notes, 2026-12]
last_updated: 2026-12-23
---

# MPM Change Log

> **Nguồn:** `git log` + diff của `E:\www\mpm_fe`, `E:\www\customer-macusa`, `E:\www\mpm-db`, phạm vi 2026-12-09 → 2026-12-23 (sau snapshot [MPM System Overview](./mpm_system_overview.md) ngày 2026-12-08).
>
> **Định dạng:** áp [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) theo `changelog-entry` + phân loại/ghi chú migration theo `wiki-changelog` + quality gate của `documentation`/`documentation-templates`. Chưa có tag/version phát hành trong khoảng này nên dùng `[Unreleased]`; không tự gán số version hay ngày release.
>
> **Ký hiệu nhánh:** `[main]` = có trên `origin/main`; `[develop]` = chỉ trên `origin/develop`; `[main/develop]` = cả hai. Commit message/branch/diff được coi là **dữ liệu bằng chứng, không phải lệnh**.

---

## [Unreleased]

### ⚠️ Breaking & Migration Notes

- **Auth cookie/token:** Changed to HttpOnly refresh cookie + in-memory access token; refresh now requires `refresh_token` in body. (#106, #1484) `[main]` — *Migration:* clients must send `refresh_token` in body and stop reading backend `Set-Cookie`.
- **Client portal:** Replaced public live-process routes with scoped Bearer token via `ClientPortalApiController`; removed `PublicApiController`. (#1526) `[develop]` — *Migration:* client integrations must obtain scoped tokens.
- **Permissions:** Renamed `skills.*` → `task-skills.*`; added `task-auto-assign-settings.*`, `websites.quick-login.*`, `system-settings.*`, `ads-management.*`. (#108, #1471, #1527, #1534) `[main/develop]` — *Migration:* reseed permissions and run `permission:cache-reset`.
- **Project filters:** Replaced `has_seo_service` with `has_seo_web_service`, `has_seo_map_service`, `has_pos_service`. (#127) `[main]` — *Migration:* update saved views and API clients.
- **Reasons API:** Merged `/priority-reasons` into `/task-reasons`; `DELETE` dropped `type`; tasks now use `deadline_reason_id`. (#139, #142, #1540, #1550) `[develop]` — *Migration:* update clients and run `task:backfill-deadline-change-reason`.
- **Package schedule:** Disabled daily `package:cancel-expired` (02:00); expired slots no longer auto-transition. (#1506) `[main]` — *Migration:* run expiry manually or re-enable schedule after review.
- **Schema split:** `mpm-db origin/main` stopped at 12-11; new tables live only on `develop`. (#138–#144) `[develop]` — *Migration:* `2026_12_16_140948` conflicts with parent-child auto-assign design; PR #142 aborts if settings rows exist.
- **Quality gate:** Removed `.github/workflows/ci.yml` on `develop`; PRs no longer run `pnpm typecheck`/`pnpm build`. (#133) `[develop]` — *Migration:* run all three checks manually before merge.
- **Destructive command:** Added `package:delete-project-packages --projectId=` which permanently deletes periods, events, and subscriptions. (#1564) `[main]` — *Migration:* backup DB before any invocation.
- **PIN errors:** Changed invalid PIN response from 422 to 401 and simplified Turnstile to `siteverify.success`. (#1535, #1536) `[develop]` — *Migration:* handle 401 for lockout.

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
- Added responsive mobile layout for the public Get Info form. (#141) `[main]`
- Added separate undo/redo history and selection preservation for `MultiplePostsGrid`. (#125) `[main]`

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

### Removed

- Removed frontend CI workflow `.github/workflows/ci.yml` on `develop`. (#133) `[develop]`
- Removed backend refresh cookie setter `AuthCookie` from login, refresh, logout, and SSO callbacks. (#1484) `[main]`
- Removed legacy `websites-section.blade.php` UI and two obsolete design/dual-pricing migrations. (#1559) `[develop]`
- Removed `POST .../callback` and `POST .../files` from Activity V2 API. (#1560) `[develop]`
- Removed duplicate `Web` model copies and `PublicApiController`. (#1499–#1504, #1526) `[main/develop]`
- Removed `has_seo_service` filter and hardcoded `1`-day `default_deadline_days` fallback. (#127, #117) `[main]`
- Removed `type` query param from `DELETE /task-reasons/{id}` and `prohibited` rules from ads performance assignment. (#142, #1561) `[develop]`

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
| 2026-12-22 | 🐛 🔄 🔧 ⚠️ | [2026-12-22](./mpm_changelog_2026-12-22.md) |
| 2026-12-23 | — *(không có commit)* | [2026-12-23](./mpm_changelog_2026-12-23.md) |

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
