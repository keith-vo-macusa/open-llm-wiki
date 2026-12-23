---
id: mpm_changelog_2026-12-14
title: "Nhật ký thay đổi MPM — 2026-12-14"
type: research
status: draft
tags: [mpm, changelog, daily, automation, ci, activity, 2026-12-14]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-14

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`b612fc3` · PR #126 (`style/layout-edit`) · main + develop** — Thiết kế lại `LayoutFieldEditor`/`LayoutPageTab`: lưới cột theo chế độ xem/sửa, thanh màu báo field đã đổi, badge Heading + bộ đếm ký tự, field không phải HTML dùng `Textarea`; `Collapsible` dùng `motion/react` hỗ trợ reduced motion.
- **`5e91121` · PR #127 · main + develop** — **Đổi hợp đồng API lọc project**: bỏ `has_seo_service`, thay bằng `has_seo_web_service`, `has_seo_map_service`, `has_pos_service`; thêm `package_ids`, `assignee_ids` (`no_assignee`), `seo_ids` (`no_seo`); `/packages/options` nhận `type`, `search`, `package_category_code`, `package_category_id`. `Collapsible` chuyển từ `motion/react` sang CSS keyframes (phủ lại #126); `MacMenuField` nhận cờ `show_process`.
- **`9420c78` · PR #128 · main + develop** — Default extra field `MAC_MENU` lấy từ template variable khớp `field.default` (`macMenuFromProjectTemplate`); `replaceTemplateVariables` xử lý giá trị object bằng `JSON.stringify`; `TemplateVariableResponse.value` đổi sang `unknown`; `MacMenuField` đồng bộ `url_domain`.
- **`2eaeedf` · PR #130 · main + develop** — Bổ sung `useExtraFieldTemplateDefaults` áp default template variable khi sửa task, thêm `applyExtraDataTemplateDefaults`, `MenuPreviewModal` khi `show_process=false`, chỉ thay `MAC_MENU` bằng template khi `rows` rỗng.
- **`74443e2`, `edade32`, `27f4345` · PR #134 · main + develop (qua chuỗi #134→#135→#136, xem [12-15](./mpm_changelog_2026-12-15.md))** — Thêm trigger `TriggerType.TASK_CREATED = 'task.created'` cho automation rule: yêu cầu task type trigger, Telegram target `TASK_ASSIGNEES`, cấm nguồn `TRIGGER_TASK_OUTPUT` (chỉ cho `task.completed`), chặn self-loop (tạo task cùng task type) và chặn điều kiện `OR` kết hợp `CREATE_TASK`; thay `Textarea` Telegram bằng `TemplateVariableTextarea` (autocomplete biến `{{...}}`, nhóm Task/Project/Task Type/Request Group/Runtime).
- **`3c23093` · PR #131 · develop (chưa lên main)** — Đổi key `"Unsaved changes"` sang ICU plural (`=0`/`one`/`other`) và truyền `{ count: 0 }` ở `AutomationRuleSheet`.
- **`ff91431` · PR #133 (`chore/remove-ci-workflow`) · develop (chưa lên main)** — **Xoá hoàn toàn `.github/workflows/ci.yml`** (57 dòng): mất job `pnpm typecheck` + `pnpm build` trên PR vào `develop`/`main`.

## 2. `customer-macusa` (Backend Laravel)

- **`139ccc49b` · PR #1515 · main** — Thêm trigger automation `task.created`: event `TaskCreated`, listener `RunTaskCreatedAutomations` (`ShouldQueueAfterCommit` + project lock), `AutomationEngine::handleTaskCreated`, chống self-loop (cấm action `create_task` tạo cùng task type với điều kiện trigger). Khớp với FE #134.
- **`b731ed51e` · PR #1511 · main** — `ProjectTemplateResolver` resolve được biến template dự án và trả về giá trị mảng; cập nhật `ProjectTemplateVariableResource`.
- **`643e211ac` · PR #1513 · develop** *(subject gây hiểu nhầm: "update v2 list filters and query parameters")* — Thực chất thêm **toàn bộ module Activity V2** (45 file): `ActivityApiController`, `ActivityService`, `ActivityResource`, enum hoạt động, `UsZipTimezoneLookup`, route `/api/v2/projects/{projectId}/activities`, policy, test.
- **`02d717fc9` · PR #1514 · develop** — Commit rỗng (chỉ `.gitkeep`).
- **`35d2adb9f`, `0bd28ff91`, `392278f96`, `eec6f52e8`, `173f8f7fc`, `8aae62b7a`, `5cce60cb1`, `b52f73eac`, `d5af8eec9`, `c8d4cb225`, `d37bd954e`, `3a01c663d` · PR #1509, #1516, #1559 · develop** — Hệ thống website theo dự án: migration design (`web_layout`, `color_template`, `content`, `menu_web`, `state`) + dual pricing (`dp_rate_unit`, `dp_rate_amount`, `dp_show_web`, `dp_reason`), `DomainState`, `WebsiteResource`/`WebsiteService`/`WebRepository`; `WebsiteLifecycleService` gán `web_id` cho task theo lineage (`parent_task_id`/`triggered_by_task_id`); block websites + selector trong Blade/JS; `BaseRepository` hỗ trợ `withTrashed`; V2 project list lọc thêm `service/package/web/seo` và token `no_am`/`no_sale`/`no_assignee`/`no_seo`; gom renewal cùng cycle; thêm trait `CreatesFullSchema` + hướng dẫn trong `AGENTS.md`.

## 3. `mpm-db` (Schema & command)

- **`1a8c860` · PR #137 (merge `4ba916a`) · develop ✅, `origin/main` ❌** — Dù subject ghi "add state column to webs table", diff thực tế tạo 2 bảng cho nhật ký hoạt động/cuộc gọi: `activities` (`project_id` cascade, `caller_id`/`created_by`/`customer_id` restrict, `call_date`, `start_time`, `platform`, `duration_seconds`, `report_status` default `'not_reported'`, `call_status`, `internal_summary`, `customer_recap`, `customer_sentiment`, `callback_date`, `callback_reason`, `next_action`, `close_reason`, `parent_activity_id` self-FK, `recording_item_id`, `transcript_item_id` + 4 index) và `activity_services` (`activity_id` cascade, `service`, `call_type`, `result`, `resolution_status` + 2 index). Không backfill; `restrictOnDelete` chặn xóa user/customer còn activity.
- **`364533a` · chưa merge (`feature/add-column-web-to-task-table`)** — Migration `2026_12_14_023713_add_web_id_to_tasks_table.php` thêm `tasks.web_id` (`bigInteger`, nullable), không FK/index.

## 4. Điểm cần lưu ý

- **Mất CI frontend từ #133** là rủi ro lớn nhất của đợt này (xem [Mục lục](./mpm_changelog.md), mục 3).
- Subject commit `1a8c860` (`mpm-db`) và `643e211ac` (backend) không phản ánh đúng nội dung diff — cần đọc diff khi tra cứu.
- Các migration từ hôm nay trên `mpm-db` **chưa lên `origin/main`**.

---
[← 2026-12-13](./mpm_changelog_2026-12-13.md) | [Mục lục](./mpm_changelog.md) | [2026-12-15 →](./mpm_changelog_2026-12-15.md)
