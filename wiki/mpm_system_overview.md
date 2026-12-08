---
id: mpm_system_overview
title: "MPM System — Tổng quan kiến trúc và vận hành"
type: concept
status: draft
tags: [mpm, architecture, overview, laravel, nextjs, postgresql]
last_updated: 2026-12-08
---

# MPM System — Tổng quan kiến trúc và vận hành

> **Nguồn:** tổng hợp từ `E:\www\mpm_fe`, `E:\www\customer-macusa`, `E:\www\mpm-db` và `E:\www\wpm`, snapshot ngày 2026-12-08.
>
> **Phạm vi:** toàn bộ hệ thống MPM/HRM nội bộ MAC USA ONE — không chỉ riêng một repo. WPM là hệ thống vệ tinh quản lý website/domain, dùng chung database `mpm_db` với MPM.

---

## 1. Tóm tắt trong 60 giây

MPM là hệ thống quản trị vận hành cho các project marketing/web/SEO của chuỗi tiệm. Mỗi **Project** là trung tâm: khách hàng, địa điểm, social, bài đăng, task thiết kế, gói dịch vụ, kho ảnh và tài liệu đều gắn với `project_id`.

Hệ thống gồm **4 repository tách biệt**:

| Repo | Vai trò | Công nghệ | Chạy thật? |
|------|---------|-----------|------------|
| `mpm_fe` | Giao diện người dùng + BFF session | Next.js 16, React 19, TypeScript | Có |
| `customer-macusa` | API v2 + admin cũ + queue/jobs | Laravel 12, PHP 8.3, PostgreSQL | Có |
| `mpm-db` (`Mac-Schema-Sync`) | Schema migrations + command gộp dữ liệu | Laravel 12 (chỉ CLI/migration) | Không — repo công cụ |
| `clients-macusaone` | Cổng khách hàng public: live process, review reply, upload media | Next.js 15, React 19, TypeScript | Có |

**Hệ thống vệ tinh:** `wpm` (Web Project Management) là app Laravel/Blade cho web team, dùng chung database `mpm_db` và cung cấp dữ liệu website/domain/uptime cho MPM. WPM không tính vào 4 repo MPM nhưng là dependency vận hành — xem [WPM System Overview](./wpm_system_overview.md).

Điểm cần nhớ:

- Phần lớn request API đi qua BFF `/api/*` của Next.js; middleware gắn `Authorization: Bearer` từ cookie HttpOnly rồi rewrite sang backend. Ngoại lệ: redirect SSO Microsoft, fetch public share phía server và toàn bộ `clients-macusaone` gọi thẳng API host.
- Backend là **modular monolith** (nwidart/laravel-modules): 18 module nghiệp vụ, một database PostgreSQL chung.
- `mpm-db` là **nguồn schema dùng chung** cho các bảng lớn; backend vẫn có migration riêng cho phần module và dữ liệu cũ. Đây là điểm phức tạp nhất khi setup môi trường mới.
- **WPM và MPM dùng chung database `mpm_db`.** WPM ghi `webs`, `domains`, `executions`; MPM đọc các bảng này qua model `App\Models\Web`/`Domain`/`Execution`. Vì vậy `webs`/`domains` là dữ liệu liên hệ thống, không chỉ thuộc MPM.
- API tồn tại song song **v1 (legacy, session/web)** và **v2 (Passport, dùng cho MPM frontend)**. Tính năng mới nên bám v2.

---

## 2. Bối cảnh nghiệp vụ

MPM phục vụ chuỗi tiệm trong hệ sinh thái MAC USA ONE. Các nhóm người dùng chính:

| Nhóm | Công việc trên MPM |
|------|--------------------|
| **Account Manager (AM)** | Quản lý project, duyệt Get Info, theo dõi post/task, gia hạn gói |
| **Sales** | Tạo project/request group, gắn khách hàng, mua gói |
| **Designer** | Nhận task thiết kế, tạo Canva Request, duyệt/xuất ảnh |
| **Content / Social** | Lên lịch bài, duyệt nội dung, đăng qua webhook |
| **Web / SEO** | Cấu hình website, menu, theo dõi live process/SEO |
| **Ops / Super Admin** | Import, merge, phân quyền, cấu hình module, bulk message |
| **Khách hàng** | Điền form Get Info và tải file qua public link, không cần tài khoản |

---

## 3. Kiến trúc tổng thể

```mermaid
flowchart LR
    U[Trình duyệt] --> FE[Next.js mpm_fe]
    FE -->|"/api/* + Bearer"| API[Laravel customer-macusa]
    C[Khách hàng] --> CP[Next.js clients-macusaone]
    CP -->|"public API + token/slug"| API
    API -.->|"link review / upload"| CP
    W[Laravel WPM] --> DB
    W -->|"health check / quick login"| WP[WordPress sites]
    API -.->|"đọc webs / executions"| DB
    API --> DB[(PostgreSQL mpm_db)]
    API --> Q[(Queue / jobs)]
    Q --> API

    WPM[WPM Laravel] -->|webs / domains / executions| DB
    WPM -->|uptime checks| DB

    FE -->|SSO callback| MS[Microsoft Entra ID]
    API -->|Socialite + Graph| MS
    API --> OD[SharePoint / OneDrive]
    API --> GD[Google Drive]
    API --> CV[Canva API]
    API --> TG[Telegram Bot API]
    API --> N8N[n8n workflows]
    API --> PB[Pabbly / social webhooks]
    API --> SEO[SEO team webhook]
    MDB[mpm-db migrations] -.->|schema| DB
```

### 3.1 Luồng request

1. Trình duyệt gọi `https://<fe-host>/api/<resource>` (Axios `baseURL: '/api'`).
2. `src/middleware.ts` của Next.js đọc cookie access token, gắn `Authorization: Bearer ...`, xóa cookie khỏi header gửi upstream.
3. `next.config.ts` rewrite `/api/:path*` sang `NEXT_PUBLIC_API_URL`.
4. Laravel xác thực bằng Passport guard `api`, xử lý qua Controller → FormRequest → Service → Repository → Resource.
5. Response JSON theo envelope `{ success, message, data, ... }`.

### 3.2 Thành phần hạ tầng

| Thành phần | Vai trò |
|------------|---------|
| **Next.js** | SSR cho public pages, BFF session, proxy API, phục vụ UI |
| **Laravel API** | Nghiệp vụ, phân quyền, queue, scheduler, tích hợp bên thứ ba |
| **PostgreSQL** | Source of truth; dùng JSONB, trigram index, partial unique index |
| **Queue database** | Job nền: upload OneDrive, Canva, export, Telegram |
| **Redis** | Cache/queue hỗ trợ (predis được cài; cấu hình theo môi trường) |
| **VPS + Nginx + PHP-FPM** | Backend; frontend chạy PM2 |
| **GitHub Actions** | CI typecheck/build; deploy theo branch `develop`/`main` |

---

## 4. Bốn repository MPM và hệ thống WPM

### 4.1 `mpm_fe` — Frontend

- Next.js **App Router**, React Compiler bật, TypeScript strict theo cấu hình repo.
- Kiến trúc **domain module + shared**: `app → modules/* → shared`.
- UI: Tailwind CSS 4, shadcn/radix, AG Grid, ECharts, TipTap.
- Data: TanStack Query + `react-query-kit`, Zustand, `nuqs` cho URL state.
- i18n: `next-intl`, locale lưu trong cookie `locale`, không có prefix URL.
- Deploy: GitHub Actions → VPS → PM2 (`mpm-new.macusaone.com`, `mpm-dev.macusaone.com`).

Chi tiết: [MPM Frontend Architecture](./mpm_frontend_architecture.md).

### 4.2 `customer-macusa` — Backend API

- Laravel 12 / PHP 8.3, modular monolith với 18 module.
- Auth: Laravel Passport, custom **passwordless grant** sau khi app kiểm tra credential; Microsoft Socialite cho SSO.
- Phân quyền: Spatie Permission + Policy + field-level permission.
- Tích hợp: Microsoft Graph/OneDrive, Google Drive, Canva, Telegram, n8n, Pabbly, SEO webhook.
- Admin UI cũ (Blade/DataTables) vẫn tồn tại song song API v2.
- Deploy: GitHub Actions → VPS, chạy `php artisan optimize`, reload PHP-FPM; có app API riêng (`mpm-new-api...`).

Chi tiết: [MPM Backend Architecture](./mpm_backend_architecture.md).

### 4.3 `mpm-db` — Schema & data migration

- Tên repo: **Mac-Schema-Sync**.
- Chứa ~200 migration tạo schema PostgreSQL cho MPM và các command gộp dữ liệu:
  - `db:merge-wpm-data` — gộp dữ liệu WPM cũ.
  - `db:merge-customer-data` — gộp dữ liệu customer.
  - `db:backfill-project-from-customer`, `db:repair-activity-log-*`, `db:update-project-notes`.
- **Không phải service runtime**: không có API/UI nghiệp vụ, chỉ artisan command + migration.
- Là nguồn schema quan trọng, nhưng backend vẫn có migration riêng. Xem cảnh báo ở mục 8.
- `db:merge-wpm-data` là command **một lần/legacy** để gộp dữ liệu WPM cũ; hiện WPM và MPM dùng chung `mpm_db`, không cần chạy merge định kỳ.

### 4.4 `clients-macusaone` — Client portal

- Next.js 15 App Router, public cho khách hàng cuối; **không đăng nhập, không BFF**, gọi thẳng API Laravel.
- Ba bề mặt: live process (`/{slug}/live-process`, API v2), review reply (`/reply-review/{token}`, API v1), upload media (`/upload-media/{token}`, API v1).
- Bảo mật bằng slug/token trong URL do backend sinh; i18n en/vi; deploy tại `clients.macusaone.com` / `dev-clients.macusaone.com`.
- Snapshot hiện tại mới hoàn thiện tab Overview; workflow deploy còn là bản VueJS cũ (xem tài liệu chi tiết).

Chi tiết: [MPM Client Portal](./mpm_client_portal.md).

### 4.5 `wpm` — Web Project Management (hệ thống song song)

- Laravel 12 + Blade/AdminLTE/jQuery, 11 module; phục vụ web team/tech/AM.
- Quản lý project → website → domain → VPS → provider → web account → login endpoint; plugin/license Mac Menu; CheckWise; AutoUpdate; task/automation.
- Local trỏ cùng `mpm_db`; schema lõi nằm ở `mpm-db`; WPM ghi `webs`, `domains`, `executions` để MPM đọc cho live process.
- Dữ liệu cũ gộp vào MPM bằng `db:merge-wpm-data`; hai app vẫn chạy song song.

Chi tiết: [WPM System Overview](./wpm_system_overview.md).

---

## 5. Tech stack

| Lớp | Công nghệ chính |
|-----|-----------------|
| **Frontend** | Next.js 16.2.9, React 19.2.4, TypeScript 5, Tailwind CSS 4, shadcn/ui, Radix, Base UI |
| **Data/UI** | TanStack Query 5, react-query-kit 3, Zustand 5, nuqs 2, react-hook-form 7, Zod 4 |
| **Bảng/biểu đồ** | AG Grid 36, TanStack Table 8, ECharts 6, Recharts 3 |
| **Soạn thảo/tài liệu** | TipTap 3, EmbedPDF, pdf-lib, extend-ai docx/xlsx |
| **Backend** | Laravel 12, PHP 8.3, Laravel Passport 13, Laravel Octane (dependency) |
| **Module/Admin** | nwidart/laravel-modules 12, Spatie Permission/ActivityLog/MediaLibrary, Scramble |
| **Tích hợp** | Microsoft Graph 3.5, Google API, Canva OAuth2, Telegram Bot SDK, Maatwebsite Excel |
| **Database** | PostgreSQL; test dùng SQLite in-memory |
| **Queue/Cache** | Database queue mặc định; Redis/predis sẵn sàng |
| **CI/CD** | GitHub Actions, VPS, PM2 (FE), PHP-FPM/Nginx (BE) |

---

## 6. Bản đồ domain

| Domain | Người dùng chính | Màn hình tiêu biểu | Backend |
|--------|------------------|--------------------|---------|
| **Project** | AM, Ops, Web, SEO | `/projects`, `/projects/[id]`, `/projects/[id]/live-process` | `Modules/Project` + core `App\Models\Project` |
| **Web & Design** | Web, SEO, AM | Tab Project Info | `Modules/Project` + `App\Models\Web`/`Domain` (đọc WPM) |
| **Customer** | AM, Sales | `/customers` | `Modules/Customer` |
| **Get Info** | Khách, AM | `/public/get-information/[slug]`, tab Get Info | `Modules/Project` |
| **Post** | Content, AM | `/posts`, tab Post trong project | `Modules/Post` |
| **Task** | Designer, Web, AM | `/tasks`, `/task-types`, `/tasks/groups` | `Modules/Task` |
| **Automation** | Super Admin | `/automation-rules`, `/automation-rules/dashboard` | `Modules/Task` |
| **Canva** | Designer | `/canva-request`, `/templates` | `Modules/CanvaRequest` |
| **Pool Image** | Designer, khách | Tab File Manager / pool ảnh | `Modules/PoolImage` |
| **File Manager** | AM, Designer, khách | Tab File Manager, `/public/share/[token]` | `Modules/FileManager` |
| **Package** | Sales, AM, Ops | Tab Package trong project | `Modules/Package` |
| **Holiday Post** | Content, AM | `/holiday-posts` | `Modules/HolidayPost` |
| **Bulk Message** | Ops, AM | `/bulk-messages` | `Modules/BulkMessage` |
| **Request Group** | Sales, Ops | `/request-groups` | `Modules/GroupRequest` |
| **Social** | Content, AM | `/socials`, `/social-managers` | `Modules/Social` |
| **User/Role** | Super Admin | `/users`, `/roles`, `/field-permissions` | `Modules/User`, `Modules/Role` |
| **Dashboard** | AM, Web team | `/am-dashboard`, `/task-web-dashboard` | `Modules/Task`, `Modules/Project` |
| **Feedback** | Nội bộ | `/feedbacks` | `Modules/FeedbackBug` |
| **Verify website** | Web, Ops | Admin cũ (DataTables) | `Modules/ProjectVerification` |

Chi tiết thực thể và quan hệ: [MPM Domain Model](./mpm_domain_model.md). Chi tiết block Web & Design và gap SRS: [MPM Web & Design Block](./mpm_web_design_block.md).

---

## 7. Các luồng nghiệp vụ cốt lõi

### 7.1 Đăng nhập

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Next.js
    participant API as Laravel
    participant MS as Microsoft

    U->>FE: Mở /login
    alt Mật khẩu
        U->>FE: email + password
        FE->>API: POST /api/auth/login
        API->>API: Verify credential + issue Passport token
        API-->>FE: access_token + refresh cookie
        FE->>FE: Lưu access token vào cookie HttpOnly qua BFF
    else Microsoft SSO
        U->>MS: Đăng nhập
        MS-->>API: callback
        API-->>FE: /auth/callback?refresh_token=...
        FE->>API: POST /api/auth/refresh
        API-->>FE: access_token mới
    end
    FE->>API: GET /api/user/profile
    FE->>API: GET /api/permissions/me
    FE-->>U: Vào /projects
```

- Access token cookie do FE quản lý; refresh token cookie do API set và được BFF chuyển tiếp (host-only, HttpOnly, SameSite=None khi HTTPS).
- Access token thực tế có TTL **15 phút** ở production (2 phút ở local); cookie FE giữ tối đa 30 ngày để duy trì refresh. Refresh token sống 30 ngày.
- Khi gặp 401, axios interceptor refresh **single-flight** trong tab và dùng **Web Locks** để tránh nhiều tab refresh cùng lúc.
- Refresh token bị từ chối (401/400/422) mới kết thúc phiên; lỗi mạng/5xx không đăng xuất.

### 7.2 Get Info → Project

1. Project mới sinh `ProjectInfo` với `slug` public.
2. AM gửi link `/public/get-information/{slug}` cho khách.
3. Khách submit → `status = submitted`, dữ liệu lưu ở `project_infos.data` (JSONB).
4. AM duyệt → `status = approved`, đồng bộ main location, zipcode, phát event/automation (PDF Telegram, task…).
5. Link public bị khóa sau khi approve.

### 7.3 Daily Post

1. Package code quyết định số bài/tháng và kênh social được bật.
2. Designer tạo **Canva Request** (tool hoặc manual), ảnh cuối cùng nằm trên Google Drive.
3. Content tạo post, gán social, lên lịch.
4. Scheduler/graph đăng qua webhook của từng `SocialManager` (thường là Pabbly).
5. `post_social` cập nhật `pending → processing → success/failed`; có watchdog và retry.

### 7.4 Task & Automation

- Task thuộc project, có `task_type` định nghĩa form động (`extra_fields`), assignee, deadline, subtask.
- Trạng thái: `pending`, `to_do`, `in_progress`, `done`, `cancelled` với transition được validate.
- Khi task đổi trạng thái/hoàn thành, **Automation Engine** chạy rule: tạo task, cập nhật project/location, gửi Telegram, gắn social.
- Rule/run/action execution được lưu để audit và chống chạy trùng.

### 7.5 Package

- Catalog: `PackageCategory` → `Package` (main/addon, fixed/per_unit).
- Project mua gói → `ProjectPackage` (một kỳ hợp đồng) thuộc `ProjectSubscription` (slot dịch vụ).
- Gia hạn, nâng/hạ cấp, tạm dừng, hủy đều ghi `ProjectPackageEvent` (append-only).
- Hóa đơn tháng có thể xác nhận hàng loạt; giá và thời hạn snapshot tại thời điểm mua.

### 7.6 Web & Design (SRS 20/10/2026)

- Mỗi website của project là một thẻ trong tab Project Info; thẻ Main đứng đầu.
- Dữ liệu domain/expiry/main lấy từ WPM; badge và Web URL cập nhật theo task website.
- Trạng thái mục tiêu: `Build → Live ↔ Suspend`, nhánh `Cancel`/`Delete`.
- Hiện trạng: block cũ chỉ có field cấp project; `tasks` chưa có `web_id`; xem gap và kế hoạch tại [MPM Web & Design Block](./mpm_web_design_block.md).

---

## 8. Môi trường & triển khai

### 8.1 Local

| Thành phần | Giá trị quan sát được |
|------------|----------------------|
| Frontend | `pnpm dev` → `http://localhost:3001` |
| Backend | `php artisan serve` → thường `http://localhost:8000` |
| API base FE | `NEXT_PUBLIC_API_URL=http://customer-macusa.test/api/v2` (mẫu hiện tại) |
| Database | PostgreSQL, database `mpm_db` |
| Queue/cache | `database` |
| Test DB | SQLite `:memory:` |

### 8.2 Deploy

- **Frontend:** push `develop`/`main` → GitHub Actions build → rsync VPS → `pm2 reload`.
- **Backend:** push `develop`/`main` → GitHub Actions build Vite → SSH → `git reset/pull` → `composer install` → `php artisan optimize` → `queue:restart` → reload PHP-FPM.
- Production có **2 app backend**: main app và API app (`mpm-new-api.macusaone.com`).
- Migration **không chạy tự động** trong workflow deploy — cần chạy tay có kiểm soát.

Chi tiết quy trình: [MPM Development Workflow](./mpm_development_workflow.md).

---

## 9. Quy ước tài liệu & code

- Hiến pháp gốc của backend: `E:\www\customer-macusa\AGENTS.md` — rất chi tiết về layering, naming, test, commit, PR.
- Frontend: `E:\www\mpm_fe\README.md` — quy tắc module, naming, checklist feature.
- Tài liệu nghiệp vụ gốc nằm trong `E:\www\customer-macusa\docs\`:
  - `PROJECT.md`, `DAILY_POSTS.md`, `GET_INFO.md`, `TASK_MODULE.md`, `TASK_BOARD.md`, `TASK_AUTOMATION.md`
  - `CANVA_REQUEST.md`, `POOL_IMAGE.md`, `FILE_MANAGER.md`, `HOLIDAY_POST.md`
  - `GROUP_MODULE.md`, `GROUP_REQUEST.md`, `PERMISSION_ARCHITECTURE.md`, `SEO_SYNC_EVENTS.md`
- SRS Block Web & Design: `docs/SRS_MPM_Block WEB & DESIGN.md` (v1.0, 20/10/2026).
- Khi tài liệu wiki này khác source docs, **source docs + code hiện tại thắng**.

---

## 10. Rủi ro & điểm cần lưu ý

Các điểm dưới đây là quan sát từ code, không phải yêu cầu sửa ngay:

1. **Schema phân mảnh giữa `mpm-db` và backend.** Nhiều bảng lớn nằm ở `mpm-db`; backend có bản sao lịch sử và migration delta của module. Setup DB mới cần biết thứ tự chạy, tránh chạy trùng migration tạo bảng.
2. **v1 và v2 song song.** Admin cũ dùng session/web; MPM dùng Passport. Sửa một domain có thể phải kiểm tra cả hai luồng.
3. **Frontend README lệch thực tế.** README nhắc `docs/superpowers/specs/...` không còn trong repo; quy ước barrel `index.ts` chỉ áp dụng một phần (nhiều page import trực tiếp `views/...`).
4. **Tên thư mục lỗi chính tả** `src/modules/message-shedule` (thiếu `c`) — cần giữ nhất quán khi refactor.
5. **Debug log trong BFF refresh:** `src/app/api/auth/refresh/route.ts` còn `console.log('upstream', upstream)` — nên gỡ trước khi coi là production-ready.
6. **TLS verification bị tắt** trong `PabblyClient` (`Http::withoutVerifying()`), làm giảm an toàn kênh gọi webhook.
7. **Giá trị mặc định nhạy cảm trong `config/services.php`:** một số token/URL n8n có default hardcode. Nên chuyển hoàn toàn sang env và rotate token.
8. **Access token TTL ngắn nhưng cookie 30 ngày** — token hết hạn sau 15 phút (prod), cookie tồn tại 30 ngày và refresh token 30 ngày. Cần đảm bảo refresh rotation và revoke hoạt động đúng khi logout/đổi thiết bị.
9. **Root dashboard `/` là placeholder** (`<div>page</div>`); người dùng được redirect về `/projects`.
10. **Không có test frontend tự động**; CI chỉ typecheck + build. Backend có test PHPUnit khá phủ.
11. **Client portal có workflow deploy lệch.** `clients-macusaone` vẫn dùng workflow tên “Deploy VueJS” và copy `dist/*`, trong khi Next.js build ra `.next`; cần xác minh cơ chế serve thật.
12. **WPM và MPM cùng ghi schema `mpm_db`.** `projects`, `tasks`, `webs`, `executions` bị hai codebase đọc/ghi; đổi schema hoặc logic ở một app phải kiểm tra app còn lại. Thay đổi `webs`/`domains` phải đặt migration ở `mpm-db`.
13. **Block Web & Design chưa theo SRS.** `WebDesignSection` hiện là field cấp project, không render card theo từng website; SRS yêu cầu badge/URL theo task. Xem [MPM Web & Design Block](./mpm_web_design_block.md).
14. **Task chưa gắn website.** `tasks` không có `web_id`, nên không thể cập nhật đúng thẻ khi project có nhiều website. Đây là blocker P0 của SRS.

---

## 11. Thuật ngữ

| Thuật ngữ | Nghĩa |
|-----------|-------|
| **AM** | Account Manager — người quản lý project/khách |
| **Project** | Một tiệm/khách đang được phục vụ; thực thể trung tâm |
| **Location** | Địa điểm kinh doanh; mỗi project có nhiều location, một main |
| **Social** | Kênh Facebook/Instagram/GMB/Yelp gắn với location |
| **Get Info** | Form khảo sát khách qua link public, gắn 1-1 với project |
| **Daily Post** | Bài đăng social theo lịch của project |
| **Holiday Post** | Chiến dịch bài đăng ngày lễ, sinh hàng loạt từ pool nội dung |
| **Canva Request** | Đơn yêu cầu thiết kế ảnh qua Canva hoặc upload tay |
| **Pool Image** | Kho ảnh dự trữ của project, khách có thể upload qua link |
| **Task Type** | Loại công việc định nghĩa form động và quy tắc assign |
| **Automation Rule** | Rule trigger → condition → action khi có event |
| **Package** | Gói dịch vụ (main/addon) được bán cho project |
| **Subscription** | Slot dịch vụ của project theo category, chứa nhiều kỳ gia hạn |
| **Request Group** | Yêu cầu tạo nhóm Telegram khách, xử lý qua n8n |
| **Bulk Message** | Gửi tin hàng loạt tới nhóm Telegram của nhiều project |
| **BFF** | Backend-for-Frontend — lớp Next.js giữ session/proxy |
| **WPM** | Hệ thống quản lý website/domain/VPS, dùng chung `mpm_db` với MPM |
| **Website card** | Thẻ hiển thị một website trong block Web & Design |
| **Badge** | Nhãn trạng thái website: Build / Live / Suspend / Cancel / Delete |
| **Web Information** | Nhóm field website bên WPM: domain, Web URL, Web Type, Status, VPS… |
| **Status Live** | Trạng thái uptime `up / down / off` của website, lấy từ `webs.status` |

---

## 12. Đọc tiếp

- [WPM System Overview](./wpm_system_overview.md)
- [MPM Web & Design Block](./mpm_web_design_block.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
- [MPM Client Portal](./mpm_client_portal.md)
