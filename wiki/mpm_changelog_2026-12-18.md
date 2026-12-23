---
id: mpm_changelog_2026-12-18
title: "Nhật ký thay đổi MPM — 2026-12-18"
type: research
status: draft
tags: [mpm, changelog, daily, get-information, deadline-history, activity, 2026-12-18]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-18

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- Không có commit nào trong ngày.

## 2. `customer-macusa` (Backend Laravel)

- **`9175e726a` · PR #1555 · main** — API lấy URL get-information trả về **URL frontend** (`FrontendUrl::publicGetInformationForm`) thay vì route backend; đổi `ProjectInfoService::ensureForProjectId` → `firstOrCreateInformationForm` (`firstOrCreate` tránh race). *(Bị revert ngày 12-19 rồi double-revert ngày 12-21; net effect: trả URL frontend.)*
- **`fbf02ac3d`, `f702d8413`, `fb773845b` · PR #1551–#1553 · develop** — Sửa lịch sử đổi deadline: chuẩn hoá ngày về timezone app (`config('app.timezone')`), `reason` trả chuỗi tên thay vì mảng, mỗi dòng history mang `deadline_reason_id`/`deadline_change_reason` riêng từ activity properties (fallback `properties.reason` cho bản ghi cũ).
- **`d30d0a874`, `cecdcf9f8`, `a752ee70c` · PR #1554, #1556, #1557 · develop** — Format rules validation trong `IndexActivityRequest`/`StoreActivityRequest`, cho phép không truyền sort, cập nhật phân giải timezone và định dạng timestamp trong `ActivityResource`.
- **`c5c98aa89`, `a6477adb5`, `a310f144f` · PR #1559 · develop** — Dùng filter `with_trashed` cho website, nạp `web_type` cho webs trong live process, chỉnh mảng test.

## 3. `mpm-db` (Schema & command)

- Không có commit nào trong ngày.

## 4. Điểm cần lưu ý

- Chuỗi revert URL get-information: xem [12-19](./mpm_changelog_2026-12-19.md) và [12-21](./mpm_changelog_2026-12-21.md) để biết trạng thái cuối cùng.
- `6bf6b61bd` trên nhánh chưa merge `fix/task-deadline-history-timezone` trùng nội dung `fb773845b`.

---
[← 2026-12-17](./mpm_changelog_2026-12-17.md) | [Mục lục](./mpm_changelog.md) | [2026-12-19 →](./mpm_changelog_2026-12-19.md)
