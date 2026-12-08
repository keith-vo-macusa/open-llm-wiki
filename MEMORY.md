# MEMORY.md — Project Memory & User Preferences

This file records project-level context, domain knowledge, and user preferences to ensure continuity across AI sessions.

---

## 1. Project Context

- **Repository Name:** Open LLM-Wiki
- **Purpose:** A clean, minimal, local-first starter template for human-AI collaborative knowledge management.
- **Maintainer / Owner:** izhubs (https://github.com/izhubs)
- **Target Audience:** Developers, researchers, and teams who want to build a long-term knowledge base with AI assistants.
- **Documented system:** MPM — source repos `E:\www\mpm_fe` (Next.js), `E:\www\customer-macusa` (Laravel API), `E:\www\mpm-db` (schema/migrations), `E:\www\clients-macusaone` (Next.js client portal), `E:\www\wpm` (Laravel web ops, shared DB).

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
- [ ] Connect custom skills into `.agent/skills/`.
