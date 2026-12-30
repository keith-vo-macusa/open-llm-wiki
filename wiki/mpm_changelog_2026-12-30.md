---
id: mpm_changelog_2026-12-30
title: "Nhật ký thay đổi MPM — 2026-12-30"
type: research
status: draft
tags: [mpm, changelog, daily, migration, auto-post, observer, 2026-12-30]
last_updated: 2026-12-30
---

# Nhật ký thay đổi MPM — 2026-12-30

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 30/12 có commit mới trên `customer-macusa`, `mpm-db`, `wpm`; `mpm_fe` chỉ có `04d82bf` (29/12, ghi ở [2026-12-29](./mpm_changelog_2026-12-29.md)), `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm-db` (Schema & migration)

- **PR #156 (`780cd72`, `develop`) — bổ sung migration cho Manual Post V2** (lấp khoảng trống đã cảnh báo từ 28/12):
  - `2026_12_25_160040_create_post_evidences_table.php`: `post_evidences` (`id`, `post_id` FK `posts` cascade, `file_manager_item_id` nullable, timestamps, index `post_id`) — **không có cột `url` và không có `sequence`**, khớp BE #1629/#1630/#1656.
  - `2026_12_25_160042_add_posted_link_to_post_social_table.php`: thêm `post_social.posted_link` (`string(1000) nullable` sau `posted_id`), khớp BE #1629 map link theo platform.
- **PR #159 (`c7a46b9`, `main`) / #157 (`1deaabe` → `02c9768`, `develop`)**: thêm `webs.duplicate_from_web_id` (`bigInteger nullable`) để truy vết website bị duplicate.

## 2. `customer-macusa` (Backend Laravel)

### 2.1 `origin/main` — `3316f1de0` → `b97dbd1cb`

- **#1655 (`e829f90bf`, `0f11c49de`)**: `SocialPostScheduleBuilder`/`SocialAutoPostService` **nhóm lịch auto-post theo account manager** thay vì per-post, giữ các platform của cùng một post **liền nhau** (contiguous) trong schedule; log đổi `managers`/`per_manager` → `groups`/`per_group`.
- **#1658 (`37565d3ff`)**: `Web` gắn `#[ObservedBy([WebsiteObserver::class])]` → **tự tạo bản ghi CheckWise (+ CheckWiseUser theo `project.assignee_id`) trong transaction khi tạo website**; bỏ phương thức `ensureDraftWebsiteForProject()` gọi lúc mua gói WEB MAIN trong `SubscriptionPurchaseService` (#1660 `266c42148`).
- **#1660 (`903105958`)**: `CheckWise` cast `check_step_2` về `array` (cùng `check_step_1`).

### 2.2 `origin/develop` — `dac69f36a` → `f4f6aeeec` (đã merge `main` qua #1654/#1655/#1656/#1658/#1660)

- **#1654 (`c2afca21f`)**: **Nới validate hoá đơn**: `InvoiceLookupService::assertValidInvoiceUrl()` chỉ còn kiểm tra scheme `http|https` + có host (bỏ whitelist `portal.macusaone.com` và pattern `/invoice/{id}`), `PurchaseProjectPackageRequest`/`RenewProjectPackageRequest` thêm rule `url` cho `invoice_link`; cập nhật JS lookup/preview.
- **#1656 (`1987f8efa`)**: **Bỏ `sequence` khỏi `PostEvidence`** (model, factory, `PostEvidenceResource`, test schema) theo migration #156.

## 3. `wpm` — `origin/develop` `1debbcbf` → `99500dd7`

- **#635–#638**: dọn Eventy hooks không dùng, chuyển sang **Blade `@use` / `isModuleEnabled()` / Blade includes**, và **đổi model events sang Observers** (`WebObserver`, `ProjectObserver`, `ShortCutObserver`): `WebObserver::created()` tự tạo CheckWise (trong transaction) + `afterCommit` push license key, `saving()` đồng bộ `state = LIVE` khi `is_web_live`; xoá `WebCreated`/`ProjectAssigneeUpdated` events và listener cũ.
- **#640 (`36e13a9c`, `d0ac3edf`)**: khi duplicate web, **copy profile fields + đồng bộ state `live`** và lưu **`duplicate_from_web_id`** (theo migration `mpm-db` #157/#159).
- `origin/develop` cũng đã merge `origin/main` (#628–#634).

## 6. Bổ sung 30/12 (fetch sau) — chuyển invoice evidence sang API V2 & CheckWise on update

- **`customer-macusa origin/develop` `f4f6aeeec` → `4665cdbf4` · PR #1661 (`88bc13c87`)**: dời route `GET /package/invoices/{invoice}` (`IrisInvoiceEvidenceController::show`, `{leadId}_{documentId}`) từ `Modules/Package/routes/web.php` sang **`Modules/Package/routes/V2/package.php`** trong group `auth:api`: **`GET /api/v2/packages/invoices/{invoice}`** (tên route `packages.invoices.evidence` giữ nguyên). FE gọi PDF hoá đơn IRIS phải đổi sang API V2 kèm Bearer token.
- **`wpm origin/develop` `99500dd7` → `edd695d6` · PR #641 (`80ffb25f`)**: `WebObserver::updated()` cũng gọi `createCheckWise($web)` → **tự tạo bản ghi CheckWise bị thiếu khi cập nhật web cũ** (có guard `checkWise()->exists()` trước khi lấy project/assignee); `wpm origin/main` `2230e3fc` → `65b20660` (#639 merge `develop`, gồm #635–#641).

## 7. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `aaeb411` (29/12, #171) | `04d82bf` (29/12) | `main` hơn #171, `develop` hơn #171/styling → cần merge 2 chiều |
| `customer-macusa` | `b97dbd1cb` (30/12, #1660) | `4665cdbf4` (30/12, #1661) | `develop` hơn #1654/#1656/#1661; `main` cần merge ngược |
| `mpm-db` | `a35c5d3` (30/12, #159) | `02c9768` (30/12, #157) | Cả 2 có `duplicate_from_web_id`; **#156 (`post_evidences`, `posted_link`) chỉ trên `develop`** |
| `wpm` | `65b20660` (30/12, #639) | `edd695d6` (30/12, #641) | `main` đã merge #635–#640; `develop` hơn #641 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 8. Việc tồn đọng

1. **Deploy `mpm-db` #156 trước** khi chạy Manual Post V2 (#1626/#1629/#1630/#1656) và auto-post lưu `posted_link`; sau đó chạy migration `duplicate_from_web_id` (#159) trước khi WPM #640 duplicate web.
2. `customer-macusa` #1658 tự tạo CheckWise khi tạo `Web` → tránh tạo trùng với `websites:sync-missing` của WPM #634 (đã có guard `checkWise()->exists()` trên WPM); kiểm tra `project.assignee_id` tồn tại.
3. Nới invoice link (#1654) → bỏ whitelist host, rà soát SSRF khi `fetchHtml()` gọi URL tuỳ ý; cân nhắc giới hạn host/network nếu môi trường production không tin link người dùng.
4. Merge ngược `main` → `develop` cho `mpm_fe` (#171) và các hotfix còn lại; chốt screen key `projects.info.edit` vs `projects.info.website.edit` giữa `main`/`develop` của `customer-macusa` (#1646).
5. **Breaking route #1661:** FE/frontend Blade đang tải PDF qua `/package/invoices/{invoice}` (web) phải chuyển sang `GET /api/v2/packages/invoices/{invoice}` với `auth:api`; upstream route web đã bị xoá.

---
[← 2026-12-29](./mpm_changelog_2026-12-29.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
