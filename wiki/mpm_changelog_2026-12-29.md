---
id: mpm_changelog_2026-12-29
title: "Nhật ký thay đổi MPM — 2026-12-29"
type: research
status: draft
tags: [mpm, changelog, daily, design-system, notification, 2026-12-29]
last_updated: 2026-12-29
---

# Nhật ký thay đổi MPM — 2026-12-29

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Trang ghi commit ngày 29/12: FE #168 (design system), BE #1643 (cutoff thông báo gói cũ), WPM #632 (super admin check); các commit 28/12 phát hiện cùng đợt fetch ghi ở [2026-12-28](./mpm_changelog_2026-12-28.md) mục 19. Nhận định dựa trên `git diff` thực tế.

---

## 1. `mpm_fe` — `c252097` · PR #168 (`Feat/update ds`) · `origin/develop`

Cập nhật design system quy mô lớn (378 file, −848 net dòng); `origin/develop` cũng đã merge `main` qua `d412134` (gồm #163–#167):

- **Design tokens (`globals.css`, `src/shared/ui/*`)**: chuẩn hoá thang radius, xoá biến màu cũ (`--color-foreground-alt`, `--color-body-background`, `--color-border-0..5`, status/ring/brand tokens cũ), thay `.bg-body-background` → `.bg-background`; cập nhật `Badge` bỏ `color`/`variant="secondary"` deprecated sang variant trực tiếp (`revert`/`amber` → `warning`, pending/default chuẩn hoá) trên toàn bộ status badge; cập nhật `Button`, `Input`, `Select`, `Tabs`, `Timeline`, viewers (`pdf-viewer`, `docx-viewer`, `xlsx-viewer`, `csv-viewer`), `xmas-shelf-tree`.
- **Project Info**: `InfoCard` dùng `Card`/`CardHeader`/`CardTitle`/`CardDescription`/`CardAction`/`CardContent`; `LocationInfoSection` bỏ `InfoCard` sang layout trực tiếp; `edit-core-info-schema` bỏ parse `dp_rate_amount` tuỳ biến sang coercion trực tiếp; cập nhật `WebsiteItem`, `website-state-badge`, `project-status-badge`, `package-package-delivery-status-badge`.
- Ảnh hưởng diện rộng tới UI nhưng **không đổi hợp đồng API**.

## 2. `customer-macusa` — `9643dcd8a` · PR #1643 (`2bee852f1`, `e6d44e4e2`) · `origin/develop`

- Thêm `Support\PackageNotificationPolicy` với **`RENEW_PURCHASE_NOTIFY_CUTOFF = '2026-12-25'`** và `PackageNotificationEvent`: **bỏ qua thông báo thay đổi project** cho event `CREATED`/`RENEWED` có `started_at < 2026-12-25` (dữ liệu backfill lịch sử, tránh spam Telegram), còn lại vẫn gửi; áp dụng cả khi gom nhiều event (`shouldNotifyPackageEvents()`).
- PR #1642 (V2 adjust API) và #1640/#1641 ghi ở [2026-12-28](./mpm_changelog_2026-12-28.md) mục 19.3.

## 3. `wpm` — `1a4687b6` · PR #632 (`bf2bd85c`) · `origin/main`

- `Modules/Task/resources/js/edit/index.js`: đổi kiểm tra super admin từ `typeof window.isSuperAdmin === 'function' && window.isSuperAdmin()` sang **`window.TASK_CONFIG?.isSuperAdmin === true`**; bổ sung `isSuperAdmin: auth()->user()?->isSuperAdmin()` vào `TASK_CONFIG` trong `board-panel.blade.php` và `tasks/edit.blade.php`. Chưa merge vào `develop`.

## 4. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `b756ca6` (29/12, #167) | `d412134` (29/12, #168) | `develop` đã merge `main` (#163–#167) + #168 |
| `customer-macusa` | `ce58fafc8` (28/12) | `9643dcd8a` (29/12, #1643) | `develop` đã chứa `main` + #1640–#1643; `main` cần merge ngược #1640–#1643 |
| `mpm-db` | `ba3ebd0` (28/12, #154) | `8b48b6c` (28/12, #153) | `main` hơn #154 (+ `held_at`), cần merge vào `develop` |
| `wpm` | `1a4687b6` (29/12, #632) | `1debbcbf` (25/12, #626) | `main` hơn #628/#629/#630/#631/#632 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 5. Việc tồn đọng

1. `mpm_fe` #168 đổi design token diện rộng → kiểm tra trực quan các màn hình chính (badge, status, InfoCard, LocationInfoSection, viewers) trước deploy; không tự commit file lạ.
2. `customer-macusa` #1642 thêm `PATCH /api/v2/project-packages/{projectPackage}` → cần cập nhật `wiki/mpm_api_v2_reference.md` (đã ghi) và đối chiếu FE/permission; chạy migration `held_at` (`mpm-db` #154) trước deploy #1638/#1639.
3. Với #1643, xác nhận không còn thông báo Telegram cho event renew/purchase cũ trước `2026-12-25`.
4. Merge ngược `main` → `develop` cho `mpm-db` #154 và `wpm` #628–#632; đối chiếu `customer-macusa` `main`/`develop` (#1638/#1639 vs #1640–#1643).

---
[← 2026-12-28](./mpm_changelog_2026-12-28.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
