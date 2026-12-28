---
id: mpm_changelog_2026-12-28
title: "Nhật ký thay đổi MPM — 2026-12-28"
type: research
status: draft
tags: [mpm, changelog, daily, automation-rule, website, 2026-12-28]
last_updated: 2026-12-28
---

# Nhật ký thay đổi MPM — 2026-12-28

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Ngày 28/12 có commit mới trên `mpm_fe origin/main` (#165), `customer-macusa origin/develop` (#1624) và `wpm origin/main` (#630/#631); `mpm-db`, `clients-macusaone` không đổi. Nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm_fe` — `4c3809e` · PR #165 · `origin/main`

- `ComboboxSelect` thêm prop **`wrapText`**: khi bật, label/description của option **xuống dòng thay vì truncate** (trigger vẫn cắt gọn); bổ sung `contentFullWidth` ở các combobox trong form automation rule (`create-task-form`, `update-field-form`, `automation-rule-actions-card`, `automation-rule-conditions-card`) và `size="sm"` ở `update-field-form` để tránh bị cắt/tràn trong sheet hẹp.
- Chưa merge ngược vào `develop`.

## 2. `customer-macusa` — `6193a35a9` · PR #1624 (`7199c75b1`, merge `fix/website-complete-without-web-id`) · `origin/develop`

- **Gỡ yêu cầu chọn `web_id` trước khi complete task website:** bỏ khối `in_array($taskTypeCode, WebsiteLifecycle::TASK_CODES_REQUIRING_WEB_ID, true) && is_null($currentWebId) && hasActiveWebsite()` (và `@throws TaskException`) khỏi `WebsiteLifecycleService::resolveWebIdForCompletion()` → **không còn ném `TaskException('Please select a target website before completing this task.')`**; task vẫn complete với `web_id = null`, website state không bị đổi (test `it_completes_suspend_website_without_selected_web_id`, `it_completes_initial_update_menu_without_selected_web_id` cập nhật theo).
- Đây là **thoái lui có chủ đích** so với rule siết chặt thêm trong #626 (25/12); constant `WebsiteLifecycle::TASK_CODES_REQUIRING_WEB_ID` vẫn còn nhưng không còn được dùng để chặn complete.
- Chưa lên `origin/main`.

## 3. Bổ sung 28/12 — `wpm origin/main` (#630/#631, fetch sau)

- **`98988557` · PR #630 (`055b40ed`)** — Đồng bộ với BE #1624: bỏ check `TASK_CODES_REQUIRING_WEB_ID` + `@throws TaskException` khỏi `WebsiteLifecycleService::resolveWebIdForCompletion()` → **không còn ném lỗi khi complete task website mà chưa chọn `web_id`**; test đổi từ `it_throws_when_requiring_web_id_and_none_selected()` sang `it_returns_null_when_requiring_web_id_and_none_selected()`.
- **`55d9ba6f` · PR #631 (`51659fb6`)** — `MacMenuWordPressClient::exportJson()` dùng `preg_replace('/^(?:\s*\xEF\xBB\xBF)+/', '', $body)` để **xoá một hoặc nhiều UTF-8 BOM** ở đầu response WordPress trước `json_decode()`, tránh lỗi cú pháp JSON với một số site.
- Cả 2 chưa có trên `wpm origin/develop`.

## 4. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `4c3809e` (28/12, #165) | `1e2fcdd` (25/12, #162) | `main` hơn #164/#165, cần merge ngược `develop` |
| `customer-macusa` | `407dd7ae5` (27/12, #1622) | `6193a35a9` (28/12, #1624) | `develop` hơn #1624, chưa lên `main` |
| `mpm-db` | `fd7a659` (25/12, #151) | `346709e` (24/12, #150) | Đồng bộ |
| `wpm` | `51659fb6` (28/12, #631) | `1debbcbf` (25/12, #626) | `main` hơn #628/#629/#630/#631, cần merge ngược `develop` |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 5. Việc tồn đọng

1. Đối chiếu #1624 (BE) + #630 (WPM) với FE: nếu UI vẫn bắt chọn website trước khi hoàn thành task thì cần nới lại cho khớp backend (cả 2 repo đã bỏ rule, #626 giờ chỉ còn trong lịch sử).
2. Merge ngược `main` → `develop` cho `mpm_fe` (#164/#165) và `wpm` (#628/#629/#630/#631); đưa `customer-macusa` #1624 lên `main` khi chốt.

---
[← 2026-12-27](./mpm_changelog_2026-12-27.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
