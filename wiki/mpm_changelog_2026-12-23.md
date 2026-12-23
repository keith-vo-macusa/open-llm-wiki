---
id: mpm_changelog_2026-12-23
title: "Nhật ký thay đổi MPM — 2026-12-23"
type: research
status: draft
tags: [mpm, changelog, daily, snapshot, 2026-12-23]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-23

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. Thay đổi trong ngày

- **`mpm_fe`:** không có commit nào.
- **`customer-macusa`:** không có commit nào.
- **`mpm-db`:** không có commit nào.

## 2. Trạng thái repo tại thời điểm ghi

| Repo | `main` (local) | `origin/main` | `develop` |
|------|----------------|---------------|-----------|
| `mpm_fe` | `3d1c8aa` (12-16) | `78da8aa` (12-21, #141) | `803f659` (12-21, #143) |
| `customer-macusa` | `ae6b6e5f4` (12-22, #1571) | `a1fd281ef` (12-22, #1573) | `35c6294ca` (12-22) |
| `mpm-db` | `d9759ff` (11-12) | `ce2fe30` (12-11, #135) | `a74987e` (12-17, #144) |

## 3. Công việc còn tồn đọng trước khi deploy tiếp

1. Cập nhật local `main` của cả 3 repo về `origin/main`.
2. Quyết định merge `develop` → `main`: `mpm_fe` đang hơn 13 commit (Activity #140, deadline reasons #139, Reason Management #142, Ads #143, `pending_payment`, project logos, xoá CI #133); `mpm-db` hơn 15 commit migration; `customer-macusa` mang các thay đổi breaking (#1526 client portal token, #1559 gỡ UI website).
3. Khôi phục CI frontend (`pnpm typecheck`/`pnpm build`) trước khi merge khối code mới; xem [2026-12-14](./mpm_changelog_2026-12-14.md).
4. Rà soát migration `2026_12_16_140948` của `mpm-db` và chạy thử trên DB có dữ liệu; xem [2026-12-16](./mpm_changelog_2026-12-16.md).
5. Quyết định bật lại schedule `package:cancel-expired` hoặc chạy thủ công; merge `hotfix/package-resume-pending-payment`; xem [2026-12-22](./mpm_changelog_2026-12-22.md).

---
[← 2026-12-22](./mpm_changelog_2026-12-22.md) | [Mục lục](./mpm_changelog.md)
