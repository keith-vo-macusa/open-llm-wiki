# MEMORY.md — Project Memory & User Preferences

This file records project-level context, domain knowledge, and user preferences to ensure continuity across AI sessions.

---

## 1. Project Context

- **Repository Name:** Open LLM-Wiki
- **Purpose:** A clean, minimal, local-first starter template for human-AI collaborative knowledge management.
- **Maintainer / Owner:** izhubs (https://github.com/izhubs)
- **Target Audience:** Developers, researchers, and teams who want to build a long-term knowledge base with AI assistants.
- **Documented system:** MPM — source repos `E:\www\mpm_fe` (Next.js), `E:\www\customer-macusa` (Laravel API), `E:\www\mpm-db` (schema/migrations), `E:\www\clients-macusaone` (Next.js client portal); WPM — source repo `E:\www\wpm` (Laravel web ops, quản lý website/domain, dùng chung database `mpm_db` với MPM).

---

## 2. Operating Preferences

- **Communication Tone:** Direct, technical, and concise. Omit boilerplate pleasantries.
- **File Management:** Keep the root clean. Group knowledge by domain under `wiki/`.
- **Language:** Default to English for public documentation; project notes may use Vietnamese or English as needed.

---

## 3. Current Priorities

- [x] Initial repository structure and operating constitution (`AGENTS.md`).
- [x] Zero-dependency validation script (`scripts/check_docs.py`).
- [x] Ingest initial domain notes into `wiki/` (MPM system documentation, 2026-12-08).
- [x] Ingest SRS Block Web & Design and WPM overview; document gap analysis (`wiki/mpm_web_design_block.md`, `wiki/wpm_system_overview.md`).
- [ ] Chốt các câu hỏi mở của SRS (trạng thái `New`, card creation, Delete flow, mapping field).
- [ ] Triển khai `tasks.web_id` + backfill + API/FE cho block Web & Design.
- [ ] Connect custom skills into `.agent/skills/`.
