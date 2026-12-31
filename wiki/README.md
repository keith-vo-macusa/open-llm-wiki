---
id: index
title: Wiki Master Index
type: concept
status: verified
tags: [index, navigation]
last_updated: 2026-12-31
---

# Wiki Master Index

This is the primary catalog of all knowledge assets stored in this repository. Every document created under `wiki/` must be cataloged below.

---

## 1. Operating Procedures (SOPs)

- [sample_sop.md](./sample_sop.md): Standard Operating Procedure template for routine workflows.
- [mpm_development_workflow.md](./mpm_development_workflow.md): Setup môi trường, schema workflow, quality gate, Git/PR và deploy cho hệ thống MPM.

---

## 2. Concepts & Architecture

- [mpm_system_overview.md](./mpm_system_overview.md): Tổng quan hệ thống MPM — 4 repo, kiến trúc, luồng nghiệp vụ và rủi ro.
- [mpm_frontend_architecture.md](./mpm_frontend_architecture.md): Kiến trúc Next.js, module/shared, BFF session, phân quyền và quy ước frontend.
- [mpm_backend_architecture.md](./mpm_backend_architecture.md): Laravel modular monolith, layering, auth, phân quyền, queue và tích hợp.
- [mpm_domain_model.md](./mpm_domain_model.md): Thực thể, ERD, trạng thái và invariant của domain MPM.
- [mpm_client_portal.md](./mpm_client_portal.md): Cổng khách hàng public — live process, review reply, upload media, i18n và deploy.
- [wpm_system_overview.md](./wpm_system_overview.md): Hệ thống web ops Laravel/Blade — website, domain, quick login, CheckWise, AutoUpdate và quan hệ với MPM.

---

## 3. Decisions & Research

- [laravel_rust_guide.md](./laravel_rust_guide.md): Tổng quan, cài đặt, workflow và trade-offs của Laravel Rust (beta 2026).
- [mpm_api_v2_reference.md](./mpm_api_v2_reference.md): Hợp đồng response, auth, rate limit và danh mục endpoint API v2.
- [mpm_seo_sync_events_analysis.md](./mpm_seo_sync_events_analysis.md): Phân tích bảng `seo_sync_events`, dữ liệu SEO và luồng xử lý backend/n8n.
- [mpm_seo_sync_gold_plan.md](./mpm_seo_sync_gold_plan.md): Phương án chuẩn hóa `seo_sync_events` thành Silver/Gold và cập nhật live process admin/client (v2 — đã review source, có test matrix và source audit).

---

## 4. Nhật ký thay đổi MPM theo ngày (2026-12-09 → 2026-12-31)

- [mpm_change_log.md](./mpm_change_log.md): Change Log chuẩn Keep a Changelog (Added/Changed/Fixed/Removed + Breaking & Migration Notes), áp skill `wiki-changelog`/`changelog-entry`.
- [mpm_business_changes_2026_12.md](./mpm_business_changes_2026_12.md): Tổng hợp nghiệp vụ, API/permission/command/schema mới và cách verify theo từng domain.
- [mpm_changelog.md](./mpm_changelog.md): Mục lục timeline, trạng thái nhánh/deploy, cách follow và rủi ro xuyên suốt giữa `mpm_fe`, `customer-macusa`, `mpm-db`.
- [mpm_changelog_2026-12-09.md](./mpm_changelog_2026-12-09.md): Đổi kiến trúc auth, Skills/Auto-assign API, OneDrive `existingAccess`, bảng auto-assign.
- [mpm_changelog_2026-12-10.md](./mpm_changelog_2026-12-10.md): Skills → Auto-assign settings, Website API V2, `request_group_id`, bỏ refresh cookie.
- [mpm_changelog_2026-12-11.md](./mpm_changelog_2026-12-11.md): 14 PR frontend, `start_date` từ lịch sử, tạm tắt schedule hết hạn gói, `webs.state`.
- [mpm_changelog_2026-12-12.md](./mpm_changelog_2026-12-12.md): Undo/redo riêng cho `MultiplePostsGrid`.
- [mpm_changelog_2026-12-13.md](./mpm_changelog_2026-12-13.md): Nhánh chưa merge Manual Post + `DateMultiplePicker`.
- [mpm_changelog_2026-12-14.md](./mpm_changelog_2026-12-14.md): Trigger `task.created`, đổi filter project, xoá CI workflow, Activity V2, bảng `activities`.
- [mpm_changelog_2026-12-15.md](./mpm_changelog_2026-12-15.md): Revert/khôi phục `task.created`, System Settings API, Login PIN, `seo_id` backfill.
- [mpm_changelog_2026-12-16.md](./mpm_changelog_2026-12-16.md): Client portal scoped token, deadline reasons, custom field types, auto-assign theo nhóm.
- [mpm_changelog_2026-12-17.md](./mpm_changelog_2026-12-17.md): Ads Management API + migration, `task_reasons`, Post `ADS`, PIN/token tables.
- [mpm_changelog_2026-12-18.md](./mpm_changelog_2026-12-18.md): URL get-information trả frontend, lịch sử deadline/Activity.
- [mpm_changelog_2026-12-19.md](./mpm_changelog_2026-12-19.md): Activity/Call Summary FE, Reason Management, `pending_payment`, website draft.
- [mpm_changelog_2026-12-20.md](./mpm_changelog_2026-12-20.md): Nhánh nguồn của PR #143 (Ads Management), không có commit mainline.
- [mpm_changelog_2026-12-21.md](./mpm_changelog_2026-12-21.md): Ads Management FE, responsive Get Info, `PENDING_PAYMENT`, command xoá package.
- [mpm_changelog_2026-12-22.md](./mpm_changelog_2026-12-22.md): Hotfix package hold/resume, media sync, `transcript_text`, Manual Post BE (chưa merge).
- [mpm_changelog_2026-12-23.md](./mpm_changelog_2026-12-23.md): Không có commit mới; trạng thái nhánh và việc tồn đọng.
- [mpm_changelog_2026-12-24.md](./mpm_changelog_2026-12-24.md): FE #155–#158, BE #1586–#1595, `mpm-db` #148–#150, `wpm` #624 — Activity media, Ads, `show_website`, website design API, role canonical.
- [mpm_changelog_2026-12-25.md](./mpm_changelog_2026-12-25.md): Activity OneDrive path/detached/Trash/job, website API & `show_website`, release `develop` → `main`, hotfix #1612/#1613/#164/#627/#628/#629.
- [mpm_changelog_2026-12-26.md](./mpm_changelog_2026-12-26.md): BE #1614/#1616/#1618/#1620 giữ nhãn dự án khi không có MAIN active / chỉ còn addon.
- [mpm_changelog_2026-12-27.md](./mpm_changelog_2026-12-27.md): BE #1622 chặn thông báo auto-renew, đổi tên event/listener cascade task.
- [mpm_changelog_2026-12-28.md](./mpm_changelog_2026-12-28.md): FE #165/#167; BE #1624–#1642 (Manual Post V2, scheduled auto-renew cycles, `held_at`, V2 adjust API); DB #152/#154; WPM #630/#631.
- [mpm_changelog_2026-12-29.md](./mpm_changelog_2026-12-29.md): FE #168–#171; BE #1643–#1653 (legacy mirror, grouped event edit, IRIS invoice picker); DB #155; WPM #632/#633.
- [mpm_changelog_2026-12-30.md](./mpm_changelog_2026-12-30.md): DB #156–#160; BE #1654–#1671 (IRIS picker/cache, PDF stream, Mac Menu permissions); FE #172/#173/#175/#176/#177; WPM #635–#642.
- [mpm_changelog_2026-12-31.md](./mpm_changelog_2026-12-31.md): FE #178 — assets 2027, timezone `TZDate` cho lịch/đăng bài, UI chọn file & customer form Activity.
