---
id: mpm_changelog_2026-12-26
title: "Nhật ký thay đổi MPM — 2026-12-26"
type: research
status: draft
tags: [mpm, changelog, daily, package, label, 2026-12-26]
last_updated: 2026-12-26
---

# Nhật ký thay đổi MPM — 2026-12-26

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 26/12 ghi 4 hotfix liên tiếp trên `customer-macusa origin/main` (đều thuộc nhóm `hotfix/package-label-sync-no-active`, lần lượt #1614 → #1616 → #1618 → #1620), sau đó merge ngược vào `develop` qua #1615/#1617/#1619/#1621. `mpm_fe`, `mpm-db`, `wpm`, `clients-macusaone` không có commit mới trong ngày. Nhận định dựa trên `git diff` thực tế.

---

## 1. `customer-macusa` (Backend Laravel)

Chuỗi sửa **`SubscriptionSyncService::syncFromActivePackages()`** để không làm mất / làm sai nhãn gói `projects.package` khi không còn gói MAIN active:

- **`70c07b829` · PR #1614** — **Giữ nguyên nhãn khi không có gói active:** trước đó `elseif ($this->everyServiceStopped($project))` đặt `package = build(collect())` (xoá nhãn) khi mọi slot đóng; giờ chỉ xoá nhãn nếu từng có MAIN subscription. Bỏ `everyServiceStopped()`.
- **`19097f716` · PR #1616** — **Trì hoãn sync nhãn tới khi apply xong toàn bộ adjust items:** trong `SubscriptionRenewalService::renewWithinTransaction()`, bỏ cờ `$syncedByChild` (từng `hold`/`resume` gọi sync riêng) → gom `affected_services` rồi **chỉ sync 1 lần ở cuối transaction**, kể cả khi payload có `SUSPEND`/`RESUME`.
- **`b4e0204b7` · PR #1618** — **Tạo nhãn `000` cho project chỉ có addon:** `syncFromActivePackages()` xét `$allPackages` (không cần `ProjectSubscription` type MAIN): nếu có period ADDON và không có period MAIN → `package = build(collect())`; ngược lại lấy `activeMains` từ `resolveLabelMainPackages()`.
- **`673f470af` · PR #1620** — **Giữ nhãn khi chỉ còn addon active:** bổ sung `hasMainPeriod`/`hasAddonPeriod` từ `$allPackages` để không ghi đè nhãn MAIN khi còn MAIN bị suspend/stop kèm addon.
- Kèm 9 test mới trong `SubscriptionSyncServiceTest` (suspend từng dịch vụ, suspend/stop toàn bộ, addon-only active/pending_payment/cancelled, addon + MAIN on-hold) và test tích hợp `test_holding_multiple_services_in_one_adjust_keeps_the_project_label()`.

**Tác động nghiệp vụ:** nhãn `projects.package` (chuỗi code 3 vị trí như `SE0`, `SE1`, `000`) giờ phản ánh đúng hợp đồng đã mua thay vì bị xoá oan khi tạm ngưng/hết hạn tất cả MAIN hoặc khi chỉ còn addon.

## 2. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `de6972a` (25/12, #164) | `1e2fcdd` (25/12, #162) | `main` hơn #164 |
| `customer-macusa` | `431d698dd` (26/12, #1620) | `70ecc8ef2` (26/12, #1617, merge `main`) | `develop` đã nhận #1614/#1616/#1618/#1620 qua merge `main` |
| `mpm-db` | `fd7a659` (25/12, #151) | `346709e` (24/12, #150) | Đồng bộ |
| `wpm` | `13eab6d1` (25/12, #628) | `1debbcbf` (25/12, #626) | `main` hơn #628 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 3. Việc tồn đọng

1. Chuỗi hotfix #1614/#1616/#1618/#1620 đã lên cả `main` lẫn `develop` của `customer-macusa`; cần verify trên dữ liệu production với các project `HOLD`/`PENDING_PAYMENT` + addon-only.
2. `mpm_fe` #164 và `wpm` #628 vẫn chưa được merge ngược vào `develop`.

---
[← 2026-12-25](./mpm_changelog_2026-12-25.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
