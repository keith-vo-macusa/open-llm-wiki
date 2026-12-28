---
id: mpm_changelog_2026-12-27
title: "Nhật ký thay đổi MPM — 2026-12-27"
type: research
status: draft
tags: [mpm, changelog, daily, package, notification, event, 2026-12-27]
last_updated: 2026-12-27
---

# Nhật ký thay đổi MPM — 2026-12-27

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 27/12 có PR #1622 trên `customer-macusa origin/main`, sau đó merge ngược vào `develop` qua #1623 (`df1124e80`). `mpm_fe`, `mpm-db`, `wpm`, `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế.

---

## 1. `customer-macusa` (Backend Laravel) — PR #1622 (`407dd7ae5`, merge `hotfix/package-label-sync-no-active`)

### `91d2a0b92` — Chặn thông báo Telegram thừa cho chu kỳ auto-renew / adjust nhiều dịch vụ

- `SubscriptionSyncService::syncFromActivePackages()` thêm tham số **`bool $shouldNotifyProjectChange = true`**: khi `false`, vẫn cập nhật project/status và dispatch event đổi status nhưng **không gọi `SendProjectChangeNotificationJob::notify()`**.
- `SubscriptionAutoRenewService::renewCycle()` gọi sync với `shouldNotifyProjectChange: false` → `package:auto-renew` **không còn xếp hàng thông báo thay đổi project** (có test `AutoRenewPackagesCommandTest::it_auto_renews_packages_without_queueing_a_project_change_notice`).
- `PackageHoldService::hold()`/`resume()` thêm `bool $sync = true`; `SubscriptionRenewalService::renewWithinTransaction()` gọi `sync: false` cho từng `SUSPEND`/`RESUME`, thêm `affected_service` vào mảng và **chỉ sync 1 lần ở cuối** → gom thành một thông báo scope thay vì nhiều thông báo rời rạc.

### `1bb1c526e` — Đổi tên event & listener cascade task

| Cũ | Mới |
|----|-----|
| `Modules\Package\Events\ProjectStatusSyncedFromPackage` | `Modules\Package\Events\ProjectStatusChangedByPackage` |
| `Modules\Task\Listeners\Tasks\CascadeTasksOnPackageProjectStatusSync` | `Modules\Task\Listeners\Tasks\CascadeTasksOnProjectStatusChangedByPackage` |

- Cập nhật đăng ký trong `Modules\Task\Providers\EventServiceProvider` và toàn bộ test liên quan.
- **Breaking cho code gọi trực tiếp:** event/listener cũ không còn tồn tại; các listener/command/job bên ngoài lắng nghe `ProjectStatusSyncedFromPackage` phải đổi sang tên mới. `ShouldDispatchAfterCommit` và logic cascade vẫn giữ nguyên.

### Test & hạ tầng test

- `SubscriptionSyncServiceTest` chuyển từ `RefreshDatabase` sang `CreatesFullSchema`, bổ sung `project_subscriptions` và `project_package_events` vào `fullSchemaTables()`.

## 2. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `de6972a` (25/12, #164) | `1e2fcdd` (25/12, #162) | `main` hơn #164 |
| `customer-macusa` | `407dd7ae5` (27/12, #1622) | `df1124e80` (27/12, #1623) | **Đồng bộ** (đã merge #1622) |
| `mpm-db` | `fd7a659` (25/12, #151) | `346709e` (24/12, #150) | Đồng bộ |
| `wpm` | `13eab6d1` (25/12, #628) | `1debbcbf` (25/12, #626) | `main` hơn #628 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 3. Việc tồn đọng

1. Rà soát mọi reference tới `ProjectStatusSyncedFromPackage` / `CascadeTasksOnPackageProjectStatusSync` (event listener, queue đã tồn tại trong DB trước deploy có thể cần drain trước khi đổi class).
2. Xác nhận Telegram status group không còn nhận thông báo từ `package:auto-renew` (đã có test) nhưng vẫn nhận đúng 1 thông báo khi adjust nhiều dịch vụ.
3. `mpm_fe` #164 và `wpm` #628 vẫn chưa merge ngược vào `develop`.

---
[← 2026-12-26](./mpm_changelog_2026-12-26.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
