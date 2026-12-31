---
id: mpm_changelog_2026-12-31
title: "Nhật ký thay đổi MPM — 2026-12-31"
type: research
status: draft
tags: [mpm, changelog, daily, assets, timezone, 2026-12-31]
last_updated: 2026-12-31
---

# Nhật ký thay đổi MPM — 2026-12-31

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 31/12 chỉ có commit mới trên `mpm_fe origin/develop` (`100f826`, PR #178); 4 repo còn lại không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit (subject chỉ nhắc assets, nhưng diff còn chứa chỉnh timezone/UI).

---

## 1. `mpm_fe` — `100f826` · PR #178 (`chore(assets): remove Christmas favicons/illustrations and add new goat and 2027 assets`) · `origin/develop`

- **Assets / theme cuối năm:** xoá `Favicon-loading-xmas*.svg`, `Xmas-shelf-tree*.svg`; thêm `Favicon-sidebar-goat*.svg`, `Year-2027*.svg`; `AppLoadingOverlay` đổi từ `XmasShelfTree` sang ảnh `Year-2027.svg` (240×102, dark/light); `dashboard-banner`, `package-distribution`, `team-switcher` cập nhật theo.
- **Sidebar Dev badge:** mở lại mục "Development" nhưng chỉ hiện khi `NEXT_PUBLIC_ENV === 'development'` (kèm `plan-glaze`).
- **Timezone (`API_DATE_TIMEZONE` = `Asia/Ho_Chi_Minh`) nhất quán hơn:** `getMonthDays()` trong `posts-schedule-utils.ts` dùng `TZDate` + `eachDayOfInterval(..., { in: tz(API_DATE_TIMEZONE) })` thay `new Date()` local; `isPastInApiTimezone()`, `getCurrentMonth()`, `getCurrentYear()` trong `date-format-helper.ts` dùng `getTodayInApiTimezone()`; `posts-schedule-view`, `schedule-post-table`, `post-calendar*`, `add-post-form`, `repost-sheet` đổi `format`/`parseISO` sang `formatDateInTimezone`.
- **Form Activity:** `FormCallDetailSection` chuyển nút "Create customer" từ `empty` sang `footer` của combobox (luôn hiển thị dù danh sách có kết quả); `FormRecordSection` đổi `<Input type="file">` sang nút "Choose File" + `<input className="sr-only">` hiển thị tên file / "N files" / "No file chosen".
- Chưa lên `origin/main`.

## 2. Bổ sung 31/12 (fetch sau) — phát hành #178 lên `main`

- `mpm_fe origin/main` `fe18f43` → `d1f68a3` · PR #179: merge `develop` (`caa24fe`) → **`main` = `develop`**, đưa #178 (assets 2027, `TZDate` lịch/đăng bài, form Activity UX) + 2 commit UI polish (`bb7f180`, `caa24fe`) lên production.

## 3. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `d1f68a3` (31/12, #179) | `caa24fe` (30/12) | **Đồng bộ** (`develop ⊆ main`, nội dung bằng nhau) |
| `customer-macusa` | `82b713765` (30/12, #1671) | `bbe00f5d7` (30/12, #1670) | Đồng bộ (`develop ⊆ main`) |
| `mpm-db` | `a80aa2e` (30/12, #158/#160) | `4c845f6` (30/12, #160) | Đồng bộ (`develop ⊆ main`) |
| `wpm` | `f3053c5b` (30/12, #642) | `edd695d6` (30/12, #641) | `develop ⊆ main`; #642 chưa merge ngược |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 4. Việc tồn đọng

1. Kiểm tra trực quan màn hình lịch/đăng bài sau khi đổi sang `TZDate` + `formatDateInTimezone` (đặc biệt ngày "hôm nay", đầu/cuối tháng theo UTC+7).
2. Merge #178 lên `main` khi chốt; vẫn còn WPM #642 chưa merge ngược `develop` và `PermissionSeeder` cần chạy cho `projects.mac-menu.pull`/`export`.

---
[← 2026-12-30](./mpm_changelog_2026-12-30.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
