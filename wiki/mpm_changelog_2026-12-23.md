---
id: mpm_changelog_2026-12-23
title: "Nhật ký thay đổi MPM — 2026-12-23"
type: research
status: draft
tags: [mpm, changelog, daily, ads, package, wpm, 2026-12-23]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-23

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline. Đợt cập nhật này bổ sung các commit `main`/`develop` sau lần ghi trước (08:00 → fetch mới nhất).

---

## 1. `mpm_fe` (Frontend Next.js)

- **`f9fa23f` · PR #154 · `origin/main`** — Thêm `PENDING_PAYMENT` cho project và package: `ProjectStatus.PENDING_PAYMENT`, `ProjectPackageDeliveryStatus.PENDING_PAYMENT`, badge màu `special` ở `project-status-badge` và `package-package-delivery-status-badge`, cập nhật `project-columns.tsx` và i18n `"Pending payment"`.
- **`3e24401` · merge `origin/main` vào `origin/develop` · develop** — Đưa #154 (`PENDING_PAYMENT`) và #141 (responsive Get Info) vào `develop`; hoà nhãn `ProjectStatus.PENDING_PAYMENT` về `"Pending payment"` trùng `en.json` (trước develop có `"Pending Payment"` từ `a98be70`).
- `origin/main` = `f9fa23f` (23/12, #154); `origin/develop` = `3e24401` (23/12) — **đã đồng bộ #141/#154**; #144–#153 vẫn chỉ trên `develop`.

## 2. `customer-macusa` (Backend Laravel)

**`main`:**
- **`b966719a1` · PR #1577 (`7fb8077a9`) · main + develop** — Gọi `expirePastDueSlots($result)` cho **toàn bộ** kết quả renew (thay vì chỉ `new_packages`/addons như #1574): mọi period backdated có `expired_at < now()` chuyển `EXPIRED`, `ProjectSubscription` và `Project` → `PENDING_PAYMENT`, ghi `PackageEventType::EXPIRED`; `cancelExpiredSlot()` chỉ đóng slot khi mọi period đều hết hạn và không phải auto-renew còn hạn.

**`develop`:**
- **`d41802814`, `52d15b2cf` · PR #1575 (`ec434c1d0`) · develop** — Tạo ads package: `POST /api/v2/ads-management` **bỏ `package_id`** khỏi request, `ProjectAdsPackageService::create()` tự lấy gói MAIN/DIGITAL `ACTIVE`/`PENDING_ACTIVATION` (loại `EXPIRED`), 422 nếu không có; bỏ `projectAccessibleRule()` (`can('view', $project)`), đổi `link_set_ads` từ `url:http,https` sang `url`, bỏ rule `prohibited` ở update; cảnh báo lệch gói bằng tiếng Anh kèm `project->full_name` và eager-load `project:id,name,zipcode,package`. Khớp FE #148 (`/package-warnings`, `AssignPerformanceRequest` chỉ `items[]`).
- **`97d98c6b1` · PR #1576 (`784a5a3dc`) · develop** — Thêm command `project:generate-monthly-ads-packages {--month=YYYY-MM}` + `GenerateMonthlyAdsPackagesService`, chạy `monthlyOn(1, '00:00')` `Asia/Ho_Chi_Minh` (`onOneServer`, `withoutOverlapping(60)`), log `generate_monthly_ads_packages.log`, transaction theo chunk 200. Phạm vi `Project::doing()->whereDigitalServiceEnabled()` (ký tự thứ 2 của package ≠ `'0'`); lấy `package_id` từ subscription MAIN/DIGITAL active hoặc fallback `PackageLabelMatcherService`; tạo mỗi cặp `(project_id, package_id, running_month)` một row `status=NEW`, `performance_id=null`, bỏ trùng `skipped_existing`, đếm `unresolved`. Throw nếu catalog không có package DIGITAL MAIN active.

- **`bfa38da40` · PR #1578 · `origin/main`** — **Bật lại** schedule `package:cancel-expired` lúc **02:00 hằng ngày** (`onOneServer`, `withoutOverlapping(60)`, log) sau khi tạm tắt từ #1506: xử lý các slot `ACTIVE` kẹt/legacy đã quá hạn bằng cách expire period, đưa slot sang `pending_payment` và sync status project; **không gửi thông báo AM** trên `main`. `origin/develop` vẫn comment-out schedule này.
- **`4a63ab93d` · PR #1579 · `origin/main`** — Thêm `PENDING` vào enum `TaskBoardTab` (`Modules/Task/app/Enums/Task/TaskBoardTab.php`), khớp FE tab `pending` (#107).
- **`bdcfac9e4`, `6a4f6633e` · PR #1580 · `origin/main`** — `PurchaseProjectPackageRequest` và `RenewProjectPackageRequest` bắt buộc **ít nhất một trong hai** `invoice_link` hoặc `invoice_file` (`required_without`, thông báo "Please provide either an invoice link or upload a file."), kèm feature test mua/gia hạn.
- **`c75c71fa4` · PR #1581 (`0e8eaa36b`) · `origin/main`** — `ProjectPackagePolicy::confirmInvoice()` và `confirmAllInvoices()` cho phép **mọi user có quyền xem project** (kể cả `projects.show-any`) xác nhận hoá đơn, không chỉ AM phụ trách; kèm test.
- **`4aad247c3` · PR #1582 (`561f0c661`) · `origin/develop`** — Chuyển file ghi âm/transcript của Activity từ File Manager item sang **Spatie Media Library**: `ActivityFileKind` (`recording`/`transcript`), `ActivityFileConstant`, `ActivityMediaResource`, `UploadActivityFileRequest`, route mới `POST /api/v2/projects/{projectId}/activities/files` (`uploadFile`), path generator OneDrive `ActivityMediaPathGenerator`/`PendingMediaPathGenerator`, `ActivityPolicy`, 4 permission `activities.index|create|show|update` + seeder; cho phép gắn `media_ids` khi tạo/sửa activity (25 file, ~1.200 dòng, kèm test).
- **`108b40cc7` · PR #1583 (`026e3ef87`) · `origin/develop`** — `ActivityResource` bổ sung avatar của caller.
- **`6773dc5dc` · PR #1584 (`68269c137`) · `origin/develop`** — Đổi caller avatar sang `UserAvatarResource` và eager-load đúng repository + test.
- **`23bb266c3` · PR #1585 (`c13420860`) · `origin/develop`** — Bỏ yêu cầu `confirm_remove_services`: khi cập nhật Activity, dịch vụ có nội dung bị bỏ khỏi payload `services` sẽ tự động xoá thay vì trả 422; xoá `ActivityService::hasContent()`, `confirmRemove` trong `syncServices()` và cập nhật test.
- **`0a1e142a3` · merge `origin/main` → `origin/develop` · develop** — Đưa #1578–#1581 vào `develop`; **schedule `package:cancel-expired` (02:00) giờ bật trên cả `main` lẫn `develop`**.

## 3. `mpm-db` (Schema & command)

- Không có commit mới trong ngày; `origin/develop` = `8d6f8ee` (22/12, #147), `origin/main` = `ce2fe30` (11/12, #135).

## 4. `wpm` (Web ops — repo liên quan, `main` + `develop`)

Các commit này đã lên `origin/main` và được merge vào `origin/develop` trong khoảng 18–22/12 (mới so với snapshot 12-08 của [WPM System Overview](./wpm_system_overview.md)):

- **`06aa055f` · PR #616/#618 (18/12)** — Push Web Info: `GET api/websites/{id}/push-web-info/preview`, `POST api/websites/{id}/push-web-info` (`authorize('setInfo', Web::class)`), nút `.btn-push-web-info` + modal so sánh Old (MacCore)/New; `WebInfoValuesMapper` map main location sang 12 field; `PushWebInfoService` gọi WordPress `wp-json/v1/get-infor` / `set-infor/jet-engine/options-page` (timeout 60s). **Rủi ro:** `fetchOldWebInfoValues()` tắt TLS verify.
- **`ff6961f4` · PR #617 (18/12)** — Import template: thêm `apply_web_page_content`, `WebPageContentTextIndexMapper` khớp URL → slug → tên (kể cả `home`) để thay `data.page.text_index`; project không có content → 422.
- **`83d9fbcc` · PR #619/#620 (21/12)** — Chuẩn hoá `email` về `strtolower(trim())` ở mapper/preview; `booking-link` fallback `tel:{business_phone}` khi trống.
- **`32285fe4` · PR #621 (22/12)** — `socialLinksByType()` chỉ lấy social `ACTIVE`; đổi key GMB `google-review-link` → `map-link`; thêm unit test mapper.
- **`5a654952` · PR #622 (`c9f23b02`), `0957bc08` · PR #623 (`4699b6a2`) (23/12)** — `WebInfoValuesMapper::formatBusinessHours()` chuẩn hoá `\r\n`/`\r` → `\n` rồi đổi sang `<br>` khi map `business_hours` lên MacCore (kèm unit test); `project/update.js` đổi `<br>` về xuống dòng khi hiển thị preview.

`clients-macusaone` không có commit mới trên `main`/`develop` trong khoảng này.

## 5. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `3e24401` (23/12, merge `main`) | Đã đồng bộ #141/#154; #144–#153 vẫn chỉ trên `develop` |
| `customer-macusa` | `0e8eaa36b` (23/12, #1581) | `0a1e142a3` (23/12, merge `main`) | Đã đồng bộ #1578–#1581; `develop` mang thêm #1575/#1576/#1582–#1585; schedule bật trên cả hai nhánh |
| `mpm-db` | `ce2fe30` (11/12, #135) | `8d6f8ee` (22/12, #147) | `main` tụt 15 commit migration |
| `wpm` | `4699b6a2` (23/12, #623) | `13c85312` (21/12, #620) | `main` hơn #622/#623 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 6. Việc tồn đọng

1. Cập nhật local `main` của 3 repo MPM về `origin/main`.
2. Đối chiếu hợp đồng FE `develop` (#144–#153) với BE `develop` trước merge: `web_id`, `/package-warnings`, login PIN reset, cấu trúc auto-assign settings, `action: 'report'` khi edit Activity.
3. Rà soát rủi ro BE #1575 (bỏ `can('view', $project)` khi tạo ads package) và #1576 (job tự tạo `ProjectAdsPackage` lúc 00:00 ngày 1, phụ thuộc catalog MAIN/DIGITAL active).
4. Xem lại `mpm-db` `2026_12_16_140948` (xung đột unique auto-assign) trước khi đưa migration lên `main`; khôi phục CI frontend (#133).
5. `mpm_fe` (#154/#141 qua `3e24401`) và `customer-macusa` (#1578–#1581 qua `0a1e142a3`) đã đồng bộ `main` → `develop`; còn lại cần đối chiếu #1534/#1575/#1576/#1582–#1585 (media library, permission `activities.*`, bỏ `confirm_remove_services`) trước đưa `develop` lên production.
6. FE #151–#153 cần cập nhật theo BE #1582: upload file Activity qua `POST .../activities/files` + gắn `media_ids`, và seed 4 permission `activities.*`.

---
[← 2026-12-22](./mpm_changelog_2026-12-22.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
