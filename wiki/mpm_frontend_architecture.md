---
id: mpm_frontend_architecture
title: "MPM Frontend — Kiến trúc Next.js và quy ước module"
type: concept
status: draft
tags: [mpm, frontend, nextjs, react, typescript, architecture]
last_updated: 2026-12-08
---

# MPM Frontend — Kiến trúc Next.js và quy ước module

> **Nguồn:** `E:\www\mpm_fe`, snapshot 2026-12-08. Đọc kèm `README.md` của repo và [MPM System Overview](./mpm_system_overview.md).

---

## 1. Tóm tắt

`mpm_fe` là ứng dụng **Next.js App Router** cho hệ thống MPM/HRM. Kiến trúc theo hướng **domain module**:

```text
src/app  →  src/modules/*  →  src/shared
```

- `app/` chỉ chứa route, layout, metadata và page mỏng.
- `modules/<domain>/` chứa toàn bộ logic của domain: API, query, schema, component, view, type.
- `shared/` chứa UI kit, app shell, hạ tầng dùng chung và store toàn cục.
- `shared` **không được** import ngược từ `modules`.

Đây là quy ước mục tiêu. Trong thực tế repo đã tiến hóa và có vài chỗ lệch — xem mục 3.3.

---

## 2. Stack

| Nhóm | Thư viện / phiên bản |
|------|---------------------|
| Framework | Next.js **16.2.9** (App Router), React **19.2.4**, TypeScript 5 |
| Styling | Tailwind CSS 4, `tw-animate-css`, shadcn/ui 4, Radix UI, Base UI |
| Data fetching | TanStack Query 5, `react-query-kit` 3, Axios 1.18 |
| State | Zustand 5 (global), `nuqs` 2 (URL state) |
| Form | React Hook Form 7 + Zod 4 |
| Bảng | AG Grid 36 (enterprise), TanStack Table 8, TanStack Virtual |
| Biểu đồ | ECharts 6, Recharts 3 |
| Soạn thảo | TipTap 3 |
| Tài liệu | EmbedPDF, `pdf-lib`, `@extend-ai/react-docx`, `@extend-ai/react-xlsx` |
| i18n | `next-intl` 4.13 |
| Kéo thả | `@dnd-kit`, `@xyflow/react` |
| Runtime | Node 24.x, pnpm 11.9 |
| Kiểm thử | **Không có test runner**; CI chỉ typecheck + build |

---

## 3. Cấu trúc thư mục

### 3.1 Cây chính

```text
src/
├── app/
│   ├── (auth)/                 # login, forgot-password, reset password
│   ├── (dashboard)/            # toàn bộ màn hình nội bộ
│   ├── (public)/public/        # get-information, share link
│   ├── api/auth/               # BFF: session, refresh, clear-session
│   ├── auth/callback/          # Microsoft SSO callback
│   ├── layout.tsx
│   └── globals.css
├── modules/                    # 27 domain module
├── shared/
│   ├── ui/                     # shadcn + design system
│   ├── components/             # app shell, data-grid, filter, provider
│   ├── lib/                    # axios, query client, auth, filter engine
│   ├── stores/                 # Zustand stores
│   ├── types/                  # ApiResponse, User, Permission…
│   ├── configs/                # sidebar
│   ├── constants/              # permission keys, query keys, locale
│   ├── hooks/
│   ├── actions/                # server actions (set-locale)
│   └── assets/
├── i18n/
├── messages/                   # en.json (+ locale khác)
├── assets/
├── middleware.ts
└── components/examples/
```

### 3.2 Module hiện có

| Module | Vai trò | Số file |
|--------|---------|--------:|
| `project` | Project info, Web & Design, location, post, task, file manager, package, history, live process | 378 |
| `task` | Task board, form động, subtask, calendar, history | 138 |
| `holiday-post` | Chiến dịch holiday post | 56 |
| `task-type` | Cấu hình loại task, extra fields | 56 |
| `message-shedule` | Lịch gửi tin hàng loạt (tên có typo) | 49 |
| `canva-request` | Yêu cầu thiết kế Canva | 48 |
| `automation-rule` | Rule automation + dashboard | 46 |
| `bug-report` / `media` | Báo lỗi, upload/đính kèm | 45 / 18 |
| `bulk-message` | Template và lịch sử tin Telegram | 45 |
| `field-permission` | Ma trận quyền theo field | 38 |
| `customer` | Khách hàng | 37 |
| `auth` | Login, SSO callback, profile, password | 35 |
| `post` | Lịch đăng bài toàn hệ thống | 35 |
| `group` | Nhóm nội bộ | 34 |
| `task-web-dashboard` | Dashboard web team | 34 |
| `request-group` | Yêu cầu tạo nhóm Telegram | 33 |
| `user`, `role`, `social`, `social-manager`, `reason-manager` | CRUD và cấu hình | 21–31 |
| `system` | Module registry + guard | 9 |
| `package`, `package-category` | Hook dữ liệu gói dịch vụ | 6 / 5 |
| `am-dashboard` | Dashboard Account Manager | 27 |
| `template` | Template Canva | 24 |

### 3.3 Quy tắc phụ thuộc — và thực tế

**Quy ước trong README:**

1. `app` chỉ import `@/modules/<name>` (barrel) hoặc `@/shared/*`.
2. Module A chỉ import module B qua `@/modules/b`, không deep import.
3. `shared` không import `modules/*`.
4. Không tạo lại layer toàn cục kiểu `hooks/auth`, `services/`, `@types/auth`.

**Thực tế cần biết:**

- Nhiều module **không có** `index.ts` ở root (`project`, `task`, `customer`, `post`…). Page đang import trực tiếp `@/modules/project/views/projects-view`, `@/modules/task/views/tasks-view`.
- Các module có barrel: `auth`, `automation-rule`, `field-permission`, `template` và một số module nhỏ.
- Vì vậy khi thêm module mới: **tạo barrel** và ưu tiên import qua barrel; khi sửa module cũ, giữ nguyên style hiện có để diff nhỏ.
- Deep import chéo module vẫn tồn tại (ví dụ `project` dùng type của `task-type`, `social`, `customer`). Quy tắc "chỉ qua barrel" là mục tiêu dài hạn, không phải hiện trạng tuyệt đối.

---

## 4. Anatomy của một module

```text
modules/<domain>/
├── index.ts            # public API (nếu có)
├── api/                # gọi HTTP, map DTO
├── queries/            # createQuery / createMutation
├── params/             # nuqs parsers cho URL state
├── schemas/            # Zod schema cho form
├── types/              # DTO, enum, response type
├── components/         # UI theo domain
├── views/              # page-level composition
├── hooks/              # hook riêng domain
├── stores/             # Zustand riêng domain
├── constants/          # option, key, config
└── lib/                # helper thuần domain
```

### 4.1 Luồng dữ liệu chuẩn

```text
View/Component
   → useXxx (react-query-kit)
       → xxxService (axios)
           → /api/* (Next BFF)
               → Laravel /api/v2/*
```

Ví dụ thực tế:

- `modules/project/api/project-service.ts` khai báo `projectService` với các method `list`, `getProject`, `getProjectInfo`, `getProjectPosts`…
- `modules/project/queries/use-projects.ts` bọc `createQuery` với `queryKey` lấy từ `QUERY_KEY`.
- `modules/project/views/projects-view.tsx` dùng `useQueryStates(listProjectParams)` để đồng bộ filter với URL, `useProjects()` để lấy dữ liệu, `DataTable` để render.

### 4.2 Quy ước đặt tên

| Loại | Quy tắc | Ví dụ |
|------|---------|-------|
| File/folder | `kebab-case` | `project-info-view.tsx`, `use-login.ts` |
| Type | `PascalCase`, không suffix `Type` | `SelectOption` |
| Props | `XxxProps`, colocate | `LoginFormProps` |
| Hook | `use-<name>.ts` | `use-permissions.ts` |
| Query key | Tập trung ở `shared/constants/react-query-key.ts` | `QUERY_KEY.PROJECT` |
| Permission key | Tập trung ở `shared/constants/permission.constant.ts` | `PROJECT_PERMIS.INDEX` |
| i18n key | `camelCase`, thêm vào `messages/en.json` | `projectList` |

---

## 5. Routing

### 5.1 Route group

| Group | Mục đích | Layout |
|-------|----------|--------|
| `(auth)` | Login, quên/đổi mật khẩu | Auth cover + form |
| `(dashboard)` | Màn hình nội bộ, sidebar + navbar | Kiểm tra session, quyền, module |
| `(public)` | Get Info và public share | Không cần đăng nhập |
| `api/auth/*` | BFF session | Chạy trên Next server |
| `auth/callback` | Nhận refresh token từ Microsoft | Exchange rồi vào app |

### 5.2 Bảng route chính

| Route | Module | Quyền trang |
|-------|--------|-------------|
| `/login`, `/forgot-password`, `/password/reset` | `auth` | Public |
| `/auth/callback` | `auth` | Public |
| `/projects` | `project` | `projects.index` |
| `/projects/[id]` | `project` | `projects.show` hoặc `projects.show-any` |
| `/projects/[id]/live-process` | `project` | Project access |
| `/customers` | `customer` | `customers.index` |
| `/posts` | `post` | `posts.index` |
| `/tasks` | `task` | Đăng nhập |
| `/task-types` | `task-type` | `task-types.index` |
| `/tasks/groups` | `group` | `groups.index` |
| `/automation-rules`, `/automation-rules/dashboard` | `automation-rule` | `automation-rules.index` |
| `/priority-reasons` | `reason-manager` | `priority-reasons.index` |
| `/canva-request` | `canva-request` | `canva-requests.index` |
| `/templates` | `template` | `templates.index` |
| `/holiday-posts`, `/holiday-posts/create` | `holiday-post` | `holiday-posts.index` |
| `/bulk-messages` | `bulk-message` | Permission tương ứng |
| `/bulk-messages/schedules` | `message-shedule` | `bulk-messages.schedules.index` |
| `/request-groups` | `request-group` | `request_group.index` |
| `/socials`, `/social-managers` | `social`, `social-manager` | `socials.index`, `social-managers.index` |
| `/users`, `/roles`, `/field-permissions` | `user`, `role`, `field-permission` | `users.index`, `roles.index`, `permissions.index` |
| `/am-dashboard` | `am-dashboard` | Đăng nhập |
| `/task-web-dashboard` | `task-web-dashboard` | Đăng nhập |
| `/feedbacks` | `bug-report` | Đăng nhập |
| `/public/get-information/[slug]` | `project` | Public |
| `/public/share/[token]` | `project` | Public |

Ghi chú: route group `(public)` không xuất hiện trên URL; path thực tế là `/public/get-information/...` và `/public/share/...`.

---

## 6. Tầng dữ liệu & BFF

### 6.1 Axios client

`src/shared/lib/axios-client.ts` tạo 2 instance:

```ts
axiosPublic  // login, forgot password, public APIs
axiosPrivate // mọi API cần đăng nhập
```

Cấu hình chung:

```ts
{
  baseURL: '/api',
  withCredentials: true,
  headers: { Accept: 'application/json' },
}
```

- Mọi request gắn header `Accept-Language` theo cookie `locale`.
- `axiosPrivate` không tự gắn Bearer; **middleware Next.js** làm việc đó từ cookie HttpOnly.
- `axiosPrivate`: response 401 → refresh token rồi retry một lần; 403 → toast lỗi quyền; 503 → maintenance.

### 6.2 Refresh token — single-flight & cross-tab

Điểm đáng chú ý trong `axios-client.ts`:

- Biến `refreshPromise` đảm bảo **một request refresh** trong một tab.
- Dùng **Web Locks API** (`navigator.locks.request('mpm-auth-refresh')`) để chỉ một tab refresh tại một thời điểm.
- `localStorage` lưu `mpm_auth_last_refresh_at`; tab khác thấy refresh gần đây (<10 giây) thì bỏ qua.
- Refresh HTTP có timeout 30 giây; lock không có timeout để tránh 2 tab dùng cùng refresh token.
- Chỉ các status `401`, `400`, `422` từ endpoint refresh mới kết thúc phiên; lỗi mạng/5xx giữ nguyên phiên.
- Khi phiên hết: xóa user, mở `SessionExpiredDialog`, gọi `/api/auth/clear-session`.

### 6.3 BFF routes

| Route | Chức năng |
|-------|-----------|
| `POST /api/auth/session` | Nhận `access_token`, set cookie HttpOnly phía FE |
| `POST /api/auth/refresh` | Gọi upstream `/auth/refresh`, chuyển tiếp `Set-Cookie`, cập nhật access cookie |
| `POST /api/auth/clear-session` | Xóa cookie access token |

`middleware.ts`:

- Với `/api/*` (trừ 3 route BFF): lấy token từ cookie, gắn `Authorization: Bearer`, xóa cookie access khỏi header rồi `NextResponse.next()`.
- Với page:
  - `/public/*` → cho qua.
  - `/login`, `/forgot-password`, `/password/*`, `/auth/callback` → nếu đã có token thì redirect `/projects`.
  - `/` → redirect `/projects` hoặc `/login`.
  - Còn lại không có token → `/login`.

`next.config.ts` rewrite:

```text
source:      /api/:path*
destination: ${NEXT_PUBLIC_API_URL}/:path*
```

Vì `NEXT_PUBLIC_API_URL` đã gồm `/api/v2`, FE gọi `/api/projects` sẽ tới upstream `/api/v2/projects`.

Ngoại lệ không đi qua rewrite:
- `fetch-public-share-link.server.ts` gọi thẳng `${NEXT_PUBLIC_API_URL}/public/share/{token}` từ Next server.
- Nút "Sign in with Microsoft" redirect trình duyệt thẳng tới `${NEXT_PUBLIC_API_URL}/auth/microsoft/redirect`.

### 6.4 React Query

`src/shared/lib/react-query.ts`:

| Option | Giá trị |
|--------|---------|
| `refetchOnWindowFocus` | `true` |
| `refetchOnMount` | `true` |
| `refetchOnReconnect` | `false` |
| `retry` | `false` (cả query và mutation) |
| `staleTime` | 5 phút (production), 15 phút (dev) |

Không retry mặc định để tránh nhân đôi mutation/refresh; retry nghiệp vụ do backend/job đảm nhiệm.

---

## 7. Auth & phiên đăng nhập

### 7.1 Hai cách đăng nhập

1. **Microsoft SSO** (production):
   - FE redirect tới `${NEXT_PUBLIC_API_URL}/auth/microsoft/redirect`.
   - Backend Socialite xử lý, redirect về `/auth/callback?refresh_token=...`.
   - `CallbackView` đổi refresh token một lần qua `/api/auth/refresh`, nhận access token + user.
2. **Email/password** (chỉ dev):
   - Form password bị ẩn nếu `NEXT_PUBLIC_ENV !== 'development'`.
   - Gọi `/api/auth/login` → lưu access token qua BFF.

### 7.2 Cookie

| Cookie | Nơi set | Mục đích | Thuộc tính |
|--------|---------|----------|------------|
| `AUTH_TOKEN_COOKIE_NAME` (mặc định `auth_token_dev`) | FE BFF | Access token cho middleware | HttpOnly, SameSite=Lax, Secure khi không phải dev; cookie 30 ngày, token TTL 15 phút (prod) |
| `mpm_auth_token` / `mpm_auth_token_dev` | API | Refresh token | HttpOnly, SameSite=None khi HTTPS, 30 ngày |
| `locale` | Server action | Ngôn ngữ | Không HttpOnly, 1 năm |
| `sidebar_state` | UI | Trạng thái sidebar | Không HttpOnly |

Access token và refresh token **không cùng tên**, tránh ghi đè khi proxy.

### 7.3 Bootstrap session

`AppProvider` → `AuthSessionBinder`:

1. Nếu route public → bỏ qua.
2. Nếu store đã có `user` và `permissions` → thôi.
3. Gọi `authService.profile()` nếu chưa có user.
4. Gọi `usePermissions()` → `GET /permissions/me`, flatten thành `string[]`, lưu **in-memory** (không persist).
5. `ModuleSessionBinder` gọi `/modules`, lưu danh sách module đang bật vào `app-store`.

`auth-store` persist user (một phần) vào `localStorage`; permission **không persist**, luôn fetch lại khi mở app.

---

## 8. Phân quyền phía FE

### 8.1 Quyền theo hành động

- Nguồn: `GET /api/v2/permissions/me` trả về nhóm permission.
- Hằng số tập trung tại `shared/constants/permission.constant.ts`:
  - `PROJECT_PERMIS`, `TASK_TYPE_PERMIS`, `CANVA_REQUEST_PERMIS`, `PACKAGE_PERMIS`…
- Guard:
  - `PermissionGuard` — ẩn/hiện component, hỗ trợ `checkAll`.
  - `PagePermissionGuard` — bọc cả page, fallback `NoPermission`.
  - `usePermissionGuard` — trả boolean cho logic.
- Sidebar lọc menu theo permission; nhưng **backend vẫn là nơi quyết định cuối cùng**.

### 8.2 Quyền theo field

- Project detail gọi `GET /projects/{id}?with_permissions=true`.
- Backend trả `extra_data.field_permissions`; FE lưu vào store của project và dùng để disable/ẩn field.
- Màn `/field-permissions` quản lý ma trận `screen_key × field_key × role/user` với 3 mức `RW / R / H`.
- FE chỉ hiển thị; mọi kiểm tra thực thi nằm ở backend (`FieldPermissionService`).

### 8.3 Module guard

- Backend trả `/modules` gồm `slug`, `name`, `enabled`.
- `ModuleGuard` + `useModuleGuard` ẩn component nếu module tắt.
- Module hiện được guard: `filemanager`, `package`.
- Modal cài đặt module cho phép bật/tắt (quyền `modules.update`), optimistic update + rollback.

---

## 9. State & form

| Loại state | Công cụ | Quy ước |
|------------|---------|---------|
| Server state | TanStack Query | Không copy vào Zustand; invalidate theo `QUERY_KEY` |
| URL state | `nuqs` | Filter, tab, modal `create`, phân trang nằm trên URL |
| Global UI state | Zustand `app-store` | loading, maintenance, session expired, command palette |
| Auth state | Zustand `auth-store` | user persist, permission in-memory |
| Form state | React Hook Form | Schema Zod, `zodResolver` |
| Form error map | `apply-server-errors.ts` | Map lỗi 422 của Laravel vào field |

Quy ước URL state rất quan trọng: filter của `DataTable`/`FilterSite` được serialize lên query string, có **saved views** lưu localStorage và soft defaults theo route.

---

## 10. UI system

### 10.1 Thành phần dùng chung

- `shared/ui/*`: shadcn-style primitives (button, dialog, sheet, table, tabs, select, calendar, chart…).
- `shared/components/data-grid/*`: lưới kiểu spreadsheet (AG Grid hoặc custom) với copy/paste, filter, sort, row height, presence.
- `shared/components/filter/*`: filter builder, operator, value input, saved views.
- `shared/components/common-ui/*`: page container, page header, empty state, no-permission, loading overlay, maintenance.
- `shared/components/app-sidebar`, `app-navbar`: app shell.

### 10.2 i18n

- `next-intl`, message file `src/messages/en.json` (~85 KB).
- Locale đọc từ cookie `locale`, mặc định `en`.
- Không có locale trong URL; đổi ngôn ngữ qua server action `setLocale`.
- Text UI mới **phải** thêm key vào `messages/en.json` (và file ngôn ngữ tương ứng nếu có).

### 10.3 Theme

- `next-themes`, class-based, mặc định `system`.
- Font Inter + Geist Mono.
- `react-photo-view` cho gallery ảnh.

### 10.4 Web & Design block (Project Info)

**Hiện tại:**

- `components/project-info/section/web-design-section.tsx` render **một card cấp project**.
- Các field: `domain_url`, `web_demo_url`, `web_live_url`, `web_layout`, `color_template`, `content`, `menu_web`, `web_page_content`, `dp_rate_*`.
- Sửa qua `EditWebDesignSheet` → `PATCH /projects/{id}`; không có CRUD website.
- `ProjectResponse.webs` đã có type nhưng block không dùng; chỉ Mac Menu tab/live process dùng.

**Mục tiêu SRS 20/10/2026:**

- Mỗi website của project là một thẻ; thẻ Main đứng đầu.
- Badge `Build / Live / Suspend / Cancel / Delete`; Exp color đỏ/vàng/đen.
- Domain/Exp/Status Live/Main lấy từ WPM; Web URL và design fields lấy từ task Done của website.
- Task có task type `[website]` phải chọn website (trừ #90 Create website).

**Đề xuất component:**

```text
components/project-info/section/
├── web-design-block.tsx      # danh sách card + empty state
├── website-card.tsx          # một thẻ
├── website-badge.tsx         # badge trạng thái
└── website-expiry.tsx        # logic màu ngày hết hạn
```

Chi tiết gap và API: [MPM Web & Design Block](./mpm_web_design_block.md).

---

## 11. Build, CI và deploy

### 11.1 Script

```bash
pnpm dev          # next dev -p 3001
pnpm build        # next build
pnpm start        # next start
pnpm lint         # eslint
pnpm typecheck    # tsc --noEmit
pnpm format:check # prettier --check .
```

### 11.2 CI

`.github/workflows/ci.yml`:

- Trigger: PR vào `develop`/`main` (bỏ qua `**/*.md`, `docs/**`).
- Node theo `.nvmrc` (24), pnpm cache.
- Chạy `pnpm typecheck` và `pnpm build` với API URL giả.
- **Không chạy test** vì repo không có test runner.

### 11.3 Deploy

`.github/workflows/deploy-vps.yml`:

- Push `develop` → deploy dev; push `main` → deploy production.
- Build trên GitHub runner, rsync source (trừ `.git`, `node_modules`) lên VPS.
- SSH: `pnpm install --prod`, `pm2 reload <app>`.
- Đường dẫn quan sát được:
  - Production: `/home/flashvps/mpm-new.macusaone.com`
  - Dev: `/home/flashvps/mpm-dev.macusaone.com`

---

## 12. Thêm một feature — checklist

1. **Xác định domain**: feature thuộc module nào; không tạo module mới nếu chỉ thêm màn hình.
2. **Type + schema**: thêm DTO vào `types/`, schema Zod vào `schemas/`.
3. **API service**: thêm method vào `api/<domain>-service.ts`; dùng `axiosPrivate`/`axiosPublic` đúng loại.
4. **Query/mutation**: bọc bằng `createQuery`/`createMutation`; dùng `QUERY_KEY` tập trung.
5. **URL state**: thêm parser `nuqs` vào `params/` nếu filter/tab cần share link.
6. **Component + view**: UI dùng `shared/ui`, không copy shadcn vào module.
7. **Page**: page trong `app/` chỉ metadata + permission guard + import view.
8. **Permission**: thêm key vào `permission.constant.ts`, guard ở page/component; backend vẫn phải kiểm tra.
9. **i18n**: thêm key vào `messages/en.json` và các locale liên quan.
10. **Sidebar**: cập nhật `shared/configs/sidebar-config.tsx` nếu có entry mới.
11. **Module guard**: nếu feature thuộc module có thể tắt, bọc bằng `ModuleGuard`.
12. **Kiểm tra**: `pnpm typecheck`, `pnpm lint`, `pnpm build`; thử luồng session hết hạn và 403.

---

## 13. Điểm cần lưu ý / nợ kỹ thuật

1. **Barrel không đồng nhất** — nhiều page deep import; nên thống nhất dần, không mass-refactor.
2. **README tham chiếu spec không tồn tại** (`docs/superpowers/specs/2026-08-06-module-architecture-design.md`).
3. **`message-shedule` typo** — nếu đổi tên phải sửa import, route, query key và có thể cả URL.
4. **Root dashboard placeholder** — `/` hiện chỉ là `<div>page</div>`.
5. **`console.log` trong BFF refresh** — gỡ trước khi audit production.
6. **Không có test frontend** — thay đổi lớn nên có kiểm tra thủ công hoặc bổ sung Playwright.
7. **Access token TTL ngắn, cookie dài** — token hết hạn sau 15 phút (prod) / 2 phút (local), nhưng cookie access và refresh cùng tồn tại 30 ngày. Cần kiểm tra kỹ luồng refresh/revoke.
8. **Nhiều dependency nặng** (AG Grid Enterprise, ECharts, TipTap, EmbedPDF) — theo dõi bundle size và lazy-load theo route.
9. **`NEXT_PUBLIC_ENV=development` quyết định hiện form password** — không được set nhầm ở production.
10. **Mọi `/api/*` đều bị rewrite** trừ 3 route BFF; thêm API route mới trong Next phải khai báo ngoại lệ trong `middleware.ts`, nếu không sẽ bị proxy sang backend.
11. **Web & Design chưa theo SRS** — block hiện tại là field cấp project, chưa render card theo từng website; cần component mới và type `webs` đầy đủ hơn. Xem [MPM Web & Design Block](./mpm_web_design_block.md).

---

## 14. Đọc tiếp

- [MPM System Overview](./mpm_system_overview.md)
- [WPM System Overview](./wpm_system_overview.md)
- [MPM Web & Design Block](./mpm_web_design_block.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
