---
id: index
title: Wiki Master Index
type: concept
status: verified
tags: [index, navigation]
last_updated: 2026-12-08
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
