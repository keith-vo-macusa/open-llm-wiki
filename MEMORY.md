# MEMORY.md — Project Memory & User Preferences

This file records project-level context, domain knowledge, and user preferences to ensure continuity across AI sessions.

---

## 1. Project Context

- **Repository Name:** Open LLM-Wiki
- **Purpose:** A clean, minimal, local-first starter template for human-AI collaborative knowledge management.
- **Maintainer / Owner:** izhubs (https://github.com/izhubs)
- **Target Audience:** Developers, researchers, and teams who want to build a long-term knowledge base with AI assistants.
- **Documented system:** MPM — source repos `E:\www\mpm_fe` (Next.js), `E:\www\customer-macusa` (Laravel API), `E:\www\mpm-db` (schema/migrations), `E:\www\clients-macusaone` (Next.js client portal), `E:\www\wpm` (Laravel web ops, shared DB).
- **Mandatory external skill catalog:** `E:\www\agentic-awesome-skills` (AAS v20.1.0, 2.872+ skills; ~344 MB, không copy toàn bộ vào repo). Theo `AGENTS.md` §3.4, mọi task/câu hỏi đều phải tìm và dùng skill phù hợp (`risk: safe|none`) từ catalog, nêu tên skill đã dùng; fallback offline là các skill đã mirror trong `.agent/skills/`.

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
- [x] Connect custom skills into `.agent/skills/` (`aas_skill_router` + mirrored `wiki-changelog`, `changelog-entry`, `documentation`, `documentation-templates`; full AAS catalog read externally per `AGENTS.md` §3.4).
