---
id: mpm_changelog_2026-12-12
title: "Nhật ký thay đổi MPM — 2026-12-12"
type: research
status: draft
tags: [mpm, changelog, daily, frontend, multiple-posts-grid, 2026-12-12]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-12

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`cd32768` · PR #125 · main + develop** — `MultiplePostsGrid` có lịch sử undo/redo riêng (`useMultiplePostsGridHistory`) nhờ đăng ký `UndoRedoEditModule`; thêm `grid-selection.ts` lưu/khôi phục vùng chọn và ô focus sau mỗi lần cập nhật; cell renderer (social/date/time) commit ngay vào history; thay `suppress-cell-editor.tsx` bằng `.ts`.

## 2. `customer-macusa` (Backend Laravel)

- Không có commit nào trong ngày.

## 3. `mpm-db` (Schema & command)

- Không có commit nào trong ngày.

## 4. Điểm cần lưu ý

- Thay đổi tập trung vào trải nghiệm chỉnh sửa lưới bài đăng hàng loạt; không đổi hợp đồng API hay schema.

---
[← 2026-12-11](./mpm_changelog_2026-12-11.md) | [Mục lục](./mpm_changelog.md) | [2026-12-13 →](./mpm_changelog_2026-12-13.md)
