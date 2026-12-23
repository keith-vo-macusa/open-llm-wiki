---
id: mpm_changelog_2026-12-17
title: "Nhật ký thay đổi MPM — 2026-12-17"
type: research
status: draft
tags: [mpm, changelog, daily, ads-management, task-reasons, login-pin, 2026-12-17]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-17

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline.

---

## 1. `mpm_fe` (Frontend Next.js)

- **`421cda6` · PR #139 (`Feat/dealine reason`) · develop (chưa lên main)** — Gộp priority & deadline reason vào API `/task-reasons` (`ReasonType.PRIORITY`/`DEADLINE`, filter `status`, `task_type_id`, options nhận `type`), đồng thời thêm module `task-dealine-reason` gọi `/tasks/deadline-reasons` CRUD + options; task edit dùng `deadline_reason_id` thay reason text; thêm `DeadlineHistoryPopover` (từ `detail.deadline_histories`), `ChangeReasonDialog`, `change-reason-schema.ts`; reason form có tuỳ chọn `requiresNote`.
- **`2a438b0` · chưa merge (`feature/task-baseline-ui`)** — Trang `/task-baseline` (sidebar "Task Baseline") gọi `GET /tasks/dashboard/baseline/trend` (`year`, `month`, `am_ids`) kèm KPI, biểu đồ xu hướng, cảnh báo project, task follow sheet và 474 dòng `task-baseline-data.ts` (dữ liệu preview/mock).
- **`63b4c36` · chưa merge (`feature/ads-package`)** — Prototype Ads Management **khác** #143: `ads-management-service.ts` gọi `/ads-management`, `/dashboard`, `/block-reasons`, `/package-distribution`, `/setup-staff`, `/account-manager-progress`, `/skip-reasons`, `/assign-performance`; `ADS_MANAGEMENT_PERMIS` có thêm `IMPORT`/`EXPORT`.

## 2. `customer-macusa` (Backend Laravel)

- **`2e13a960e` · PR #1534 · develop** — Ra mắt Ads Management API V2 `/api/v2/ads-management` (index/store/show/update, dashboard KPI + pacing banner, block-reasons, package-distribution, setup-staff, account-manager-progress, package-warnings, skip-reasons, assign-performance, export/import Excel qua `ProjectAdsPackageExport`); enum `AdsPackageStatus` (`new`/`doing`/`done`/`skip`), `AdsPackageSkipReason`, `AdsPackageSkipSource`.
- **`6bf4f9569`, `9a9587c9b` · PR #1540, #1550 · develop** — Gom lý do deadline và priority vào chung bảng `task_reasons` với `TaskReasonApiController` (thay 2 controller cũ), `TaskReasonException`, fallback lý do deadline mặc định theo task type (`requires_note`, active) khi cập nhật deadline.
- **`bba42e162`, `c4dbfe844`, `b1fe123b2` · PR #1547, #1545 · develop** — Giải quyết xung đột `Permission` giữa `origin/main` và `develop`; đưa lại trigger `task.created` và System Settings API vào `develop`; `StoreActivityRequest` chấp nhận `parent_activity_id` tuỳ chọn.
- **`ca324e1b9` · PR #1543 · develop** — Thêm `PostMediaType`, `PostType::ADS`, trường `media_type` trong store/update V1/V2 & resource lịch bài.
- **`f1a2811e9` · PR #1542 · develop** — Đổi nhãn dịch vụ `Other` từ `Other: <name>` sang `Other - <name>`, xoá `ActivityNameGenerator`.
- **`7982a562d` · PR #1541 · develop** — Chuyển phân giải timezone khách hàng từ `ActivityResource` sang `ProjectDetailResource`.
- **`235c3e6b3`, `207024c99`, `d32eb80a5` · PR #1537–#1539 · develop** — `NightlyTaskAutoAssignService` gom task chưa giao theo project để cùng một người sở hữu cả batch; bỏ yêu cầu task phải gắn group, chỉ kiểm tra relation.
- **`e4ef6df86`, `35123b4a2` · PR #1535, #1536 · develop** — Đơn giản hoá Turnstile chỉ kiểm tra `siteverify` success (xoá `ValidTurnstile`, `config/services.php`, biến env); đổi PIN sai từ `422` sang **401**; đổi middleware `EnsureClientPortalToken` → `ClientPortalAuthMiddleware`.
- **`49c108000`, `acd6986c2`, `90ebb14df` · develop** — CI: tăng memory limit sinh Scramble OpenAPI cache, thử warm cache từ GitHub Actions rồi revert về sinh trực tiếp trên VPS.
- **`9ade81658`, `ff592f951`, `ea720378a` · PR #1559 · develop** — Thêm `DomainStatus` (null → `active`), `WebType` enum và **xoá** `websites-section.blade.php` (revert UI block websites của 12-14).
- **`fd7505800` · chưa merge (`feature/task-baseline-api`)** — Snapshot baseline task hằng ngày (`task_baseline_daily_task_snapshots`), command `task:snapshot-baseline`/`task:backfill-baseline`, API `GET /api/v2/tasks/dashboard/baseline/trend`.

## 3. `mpm-db` (Schema & command)

- **`1a07e1e` · PR #143 (merge `a117e13`) · develop ✅, `origin/main` ❌** — 3 migration cho đăng nhập client: `project_login_pins` (`project_id` unique cascade, `pin_hash`), `project_client_tokens` (`token_hash` unique, `expires_at`/`revoked_at` index, `created_ip`, `user_agent`, index `(project_id, revoked_at)`), và `status` default `'active'`, `failed_attempts` int default `0`, `locked_at` trên `project_login_pins`. Chỉ lưu hash, không backfill.
- **`ea5a219` · PR #143 · develop ✅** — Cập nhật `MergeDuplicateProjectsCommand`: thêm `processProjectLoginPins()` vào cả dry-run lẫn merge (nếu `--keep` chưa có PIN thì chuyển PIN từ `--merge`; nếu cả hai có PIN thì giữ PIN `--keep` và xoá PIN kia để duy nhất 1 PIN/project); thêm bảng vào danh sách bỏ qua của `processProjectIdTables()`; kèm 2 feature test. Không đụng `project_client_tokens`.
- **`ef866ce` · PR #144 (merge `a74987e`) · develop ✅** — Tạo `project_ads_packages`: `project_id`/`package_id` `restrictOnDelete`, `performance_id` nullOnDelete, `running_month` `date`, `link_set_ads` string(2048), `status` default `'new'`, `note`, `skip_reason`, `skip_source`; unique `(project_id, package_id, running_month)` + 4 index. Không backfill; `restrictOnDelete` chặn xoá project/package đang có bản ghi ads, `running_month` kiểu `date` cần chuẩn hoá về ngày đầu tháng để tránh lặp.
- **`c27cda6` · PR #145 (merge `d2a2ea4`) · develop ✅** — Gộp deadline reasons vào priority reasons: thêm `priority_reasons.type` default `'priority'` + `requires_note`, đổi unique `name` → `(name, type)`, copy `task_deadline_reasons` sang `type='deadline'`, migrate pivot `task_deadline_reason_task_type` → `priority_reason_task_type`, remap `tasks.deadline_reason_id`, rồi drop 2 bảng deadline; migration tiếp theo rename `priority_reasons` → `task_reasons`, `priority_reason_id` → `task_reason_id`. *(Subject commit nhắc `MergeDuplicateProjectsCommand` nhưng diff chỉ có 2 migration này.)*
- **`b4fb886` · PR #146 (merge `d759681`) · develop ✅** — Thêm `posts.media_type` (`string nullable`) sau `type`, khớp BE #1543.

## 4. Điểm cần lưu ý

- `origin/main` của `mpm-db` vẫn dừng ở 12-11 → toàn bộ bảng PIN/token/ads chưa có trên main.
- Hai prototype Ads Management đối lập (`feature/ads-package` vs #143/`origin/feat/ads-management`) cần chọn một hướng trước khi merge.

---
[← 2026-12-16](./mpm_changelog_2026-12-16.md) | [Mục lục](./mpm_changelog.md) | [2026-12-18 →](./mpm_changelog_2026-12-18.md)
