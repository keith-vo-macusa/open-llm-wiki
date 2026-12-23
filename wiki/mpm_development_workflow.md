---
id: mpm_development_workflow
title: "MPM Development Workflow — Setup, quality gate và quy trình phát triển"
type: sop
status: draft
tags: [mpm, sop, setup, workflow, git, ci-cd, testing]
last_updated: 2026-12-23
---

# MPM Development Workflow — Setup, quality gate và quy trình phát triển

> **Mục đích:** SOP cho developer/agent làm việc với hệ thống MPM gồm `mpm_fe`, `customer-macusa` và `mpm-db`. Cập nhật 12-2026: xem [mục 11](#11-cách-follownhánh-và-release) và [Nhật ký thay đổi MPM](./mpm_changelog.md).
>
> **Nguyên tắc:** làm theo code hiện tại và `AGENTS.md` của backend; khi không chắc, đọc source trước khi chạy lệnh có thể thay đổi dữ liệu.

---

## 1. Yêu cầu môi trường

| Thành phần | Phiên bản / ghi chú |
|------------|---------------------|
| PHP | 8.3.x, extension PostgreSQL, mbstring, xml, zip |
| Composer | 2.x |
| Node.js | 24.x (theo `.nvmrc`) |
| pnpm | 11.9.x (theo `packageManager`) |
| PostgreSQL | 14+ (JSONB, trigram, partial index) |
| Git | Bản mới |
| Windows | PowerShell; có thể dùng WSL nếu cần |

---

## 2. Repository & branch

| Repo | Vai trò | Branch chính |
|------|---------|--------------|
| `mpm_fe` | Frontend Next.js | `develop`, `main` |
| `customer-macusa` | Backend Laravel | `develop`, `main` |
| `mpm-db` | Schema + data merge | `develop`, `main` |

Quy ước:

- `develop` = môi trường dev; `main` = production.
- Feature branch đặt tên theo việc: `feat/package-confirm`, `fix/task-history-timezone` (quy ước branch được ghi vào `AGENTS.md` của backend từ #1499).
- Không commit trực tiếp lên `main`; tạo PR.
- **Thực tế 12-2026:** luôn đối chiếu `origin/*` (local `main` có thể tụt hậu); `mpm_fe develop` hơn `origin/main` 13 commit và #141 chỉ có trên `origin/main`; `mpm-db origin/main` dừng ở 12-11, mọi migration mới chỉ trên `develop`. Xem [mục 11](#11-cách-follownhánh-và-release).

---

## 3. Setup lần đầu

### 3.1 Database

Tạo database PostgreSQL:

```sql
CREATE DATABASE mpm_db;
```

- Backend `.env` trỏ `DB_DATABASE=mpm_db`.
- `mpm-db` cũng nên trỏ cùng database khi dùng để sync/merge.
- Không dùng chung DB với môi trường staging/production.

### 3.2 Backend (`customer-macusa`)

```bash
cd E:\www\customer-macusa
composer install
copy .env.example .env
php artisan key:generate
```

Cấu hình tối thiểu trong `.env`:

```dotenv
APP_URL=http://customer-macusa.test
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=mpm_db
DB_USERNAME=...
DB_PASSWORD=...
QUEUE_CONNECTION=database
CACHE_STORE=database
SESSION_DRIVER=database
```

Các nhóm biến tích hợp (lấy giá trị từ team, **không commit**):

- `PASSPORT_PASSWORD_CLIENT_ID`, `PASSPORT_PASSWORD_CLIENT_SECRET`
- `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT_ID`, `MICROSOFT_ALLOWED_DOMAIN`, `MICROSOFT_FRONTEND_REDIRECT_URL`
- `GOOGLE_DRIVE_CLIENT_ID`, `GOOGLE_DRIVE_CLIENT_SECRET`
- `CANVA_CLIENT_ID`, `CANVA_CLIENT_SECRET`, `CANVA_REDIRECT_URI`
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALERT_CHAT_ID`
- `MICROSOFT_DRIVE_ID` (OneDrive/SharePoint)
- `N8N_API_TOKEN`, các webhook URL
- `SEO_TEAM_PROJECT_WEBHOOK_URL`, `SEO_TEAM_PROJECT_WEBHOOK_TOKEN`

Khởi tạo auth/storage:

```bash
php artisan storage:link
php artisan passport:keys
php artisan passport:client --password   # lấy client id/secret, ghi vào .env
```

> Nếu repo đã có `storage/oauth-private.key` và `oauth-public.key`, có thể bỏ qua `passport:keys`; vẫn phải đảm bảo client id/secret khớp DB.

### 3.3 Schema

Repo `mpm-db` giữ **lịch sử schema đầy đủ**; backend giữ migration gốc một phần + migration delta của module.

Thứ tự khuyến nghị cho DB mới:

```bash
cd E:\www\mpm-db
# cấu hình .env trỏ cùng mpm_db
php artisan migrate --force

cd E:\www\customer-macusa
php artisan migrate --force
```

Lý do: các migration trùng tên đã được ghi vào bảng `migrations` bởi `mpm-db`; backend sẽ bỏ qua và chỉ chạy phần delta.

**Bắt buộc kiểm tra:**

```bash
php artisan migrate:status
```

- Nếu thấy migration backend cố tạo bảng đã tồn tại → **dừng**, kiểm tra lại nguồn schema.
- Không chạy `migrate:fresh` trên DB có dữ liệu.
- Không sửa migration đã chạy production.

### 3.4 Seed quyền

```bash
php artisan db:seed --class=PermissionSeeder
php artisan db:seed --class=RoleSeeder
php artisan db:seed --class=FieldPermissionSeeder
```

> **Cảnh báo:** `RoleSeeder` gọi `Role::truncate()`. Không chạy seed này trên production. Deploy workflow chỉ chạy `PermissionSeeder`.

Sau khi seed:

```bash
php artisan permission:cache-reset
php artisan optimize:clear
```

Tạo user đầu tiên (tùy môi trường):

```bash
php artisan tinker
# User::factory()->create([...]) hoặc dùng UserSeeder nếu chấp nhận dữ liệu mẫu
```

Gán role Super Admin cho user cần thiết.

### 3.5 Frontend (`mpm_fe`)

```bash
cd E:\www\mpm_fe
pnpm install
copy env.example .env
```

`.env` mẫu:

```dotenv
NEXT_PUBLIC_API_URL=http://customer-macusa.test/api/v2
NEXT_PUBLIC_ENV=development
AUTH_TOKEN_COOKIE_NAME=mpm_fe_session_dev
MAIN_DOMAIN=localhost
```

> **Lưu ý cookie:** phải đặt `AUTH_TOKEN_COOKIE_NAME` **khác** tên cookie refresh của API (`mpm_auth_token` / `mpm_auth_token_dev`). `.env` thực tế đang dùng `mpm_fe_session_dev`; `env.example` cũ vẫn để `mpm_auth_token_dev` và có thể gây ghi đè cookie.

Chạy:

```bash
pnpm dev
# http://localhost:3001
```

Backend chạy song song:

```bash
cd E:\www\customer-macusa
php artisan serve
# thường http://localhost:8000
```

Queue (nếu test job):

```bash
php artisan queue:listen --tries=1
```

### 3.6 `mpm-db` (khi cần schema/merge)

```bash
cd E:\www\mpm-db
composer install
copy .env.example .env
php artisan key:generate
```

Cấu hình thêm nếu merge dữ liệu:

```dotenv
WPM_DB_HOST=...
WPM_DB_DATABASE=wpm
CUSTOMER_DB_HOST=...
CUSTOMER_DB_DATABASE=customer_macusa
```

Chạy command merge **luôn dry-run trước**:

```bash
php artisan db:merge-wpm-data --dry-run
php artisan db:merge-customer-data --dry-run
```

---

## 4. Chạy hằng ngày

### 4.1 Backend

```bash
php artisan serve
php artisan queue:listen --tries=1
npm run dev        # chỉ khi sửa Blade/Vite admin cũ
```

Hoặc:

```bash
composer run dev
```

### 4.2 Frontend

```bash
pnpm dev
```

### 4.3 Kiểm tra nhanh

| Việc | Lệnh |
|------|------|
| Clear cache | `php artisan optimize:clear` |
| Reset permission cache | `php artisan permission:cache-reset` |
| Xem route | `php artisan route:list --path=api/v2` |
| Xem log | `php artisan pail` hoặc `storage/logs/laravel.log` |
| Build FE | `pnpm build` |
| Typecheck FE | `pnpm typecheck` |

---

## 5. Thay đổi schema

### 5.1 Quyết định đặt migration ở đâu

| Loại thay đổi | Nơi đặt |
|---------------|---------|
| Bảng/cột thuộc domain lớn, dùng chung | `mpm-db/database/migrations` |
| Delta gắn chặt với module mới | `customer-macusa/Modules/<Module>/database/migrations` |
| Sửa lỗi migration cũ | **Không sửa**; tạo migration mới |

### 5.2 Quy tắc

1. Không sửa migration đã chạy production.
2. Migration phải **reversible** nếu có thể; ghi rõ rollback.
3. Với PostgreSQL:
   - JSONB: `$table->jsonb('data')`.
   - Partial unique index: dùng `DB::statement` và kiểm tra tồn tại.
   - Trigram: `CREATE INDEX ... USING gin (... gin_trgm_ops)`.
4. Khi sửa cột, khai báo lại **đầy đủ thuộc tính cũ** (nullable, default, comment) để không mất.
5. Migration đi cùng code sử dụng nó trong cùng PR.
6. Test trên DB có dữ liệu giả lập, không chỉ DB rỗng.
7. Backup trước khi chạy production.

### 5.3 Quy trình

```text
1. Viết migration + model/cast/relation
2. Chạy migrate trên DB local
3. Viết test feature cho hành vi mới
4. Kiểm tra rollback: php artisan migrate:rollback --step=1
5. Chạy lại migrate
6. Cập nhật docs/domain nếu schema thay đổi lớn
```

---

## 6. Quy trình thêm feature end-to-end

Ví dụ: thêm màn hình "Priority Reason" (đã có trong hệ thống).

### Bước 1 — Backend

1. Xác định module sở hữu (`Modules/Task`).
2. Tạo migration (nếu cần) + model/cast.
3. Tạo FormRequest, Service, Repository (nếu query phức tạp), Resource.
4. Tạo Controller V2 + route trong `Modules/<Module>/routes/V2/...`.
5. Thêm permission vào `PermissionSeeder`/`App\Constants\Permission`.
6. Thêm policy/field permission nếu có.
7. Viết feature test: happy path, 403, 422.
8. Chạy Pint + test.

### Bước 2 — Frontend

1. Tạo/ bổ sung module: `types`, `schemas`, `api`, `queries`, `params`.
2. Tạo view + component; dùng `shared/ui`.
3. Page mỏng trong `app/(dashboard)/...`, bọc `PagePermissionGuard`.
4. Thêm permission key vào `permission.constant.ts`.
5. Thêm i18n key.
6. Thêm sidebar entry nếu cần.
7. Chạy typecheck/lint/build.

### Bước 3 — Tích hợp

1. Kiểm tra CORS/cookie/BFF rewrite.
2. Kiểm tra 401 refresh, 403, 422.
3. Kiểm tra field permission nếu màn hình có field nhạy cảm.
4. Kiểm tra module guard nếu feature có thể tắt.
5. Cập nhật tài liệu wiki/API nếu hợp đồng thay đổi.

---

## 7. Quality gate

### 7.1 Frontend

```bash
pnpm typecheck
pnpm lint
pnpm build
```

- Không có test runner; với thay đổi lớn nên test thủ công các luồng:
  - Login/SSO, refresh khi token hết hạn.
  - Permission ẩn/hiện.
  - Filter + URL state + refresh trang.
  - Upload file lớn (giới hạn proxy 100MB).
- Kiểm tra bundle nếu thêm thư viện nặng.

### 7.2 Backend

```bash
./vendor/bin/pint --dirty
php artisan test --compact
php artisan test --compact --filter=TenTest
./vendor/bin/phpstan analyse
```

- Test theo module:
  ```bash
  php artisan test --compact Modules/Project/tests
  ```
- Không xóa test nếu chưa được duyệt.
- Test DB dùng SQLite; lưu ý hành vi PostgreSQL-specific (partial index, JSONB) có thể không được test đầy đủ — cần test tay trên PostgreSQL khi liên quan.

### 7.3 Tài liệu

Nếu sửa wiki trong repo này:

```bash
python scripts/check_docs.py
```

Yêu cầu: 0 error; cảnh báo orphan nên xử lý bằng cách link trong `wiki/README.md`.

---

## 8. Git, commit, PR

### 8.1 Conventional Commits

```text
<type>(<scope>): <subject>

<body: why>
<footer: refs/breaking>
```

| Type | Dùng cho |
|------|----------|
| `feat` | Tính năng mới |
| `fix` | Sửa bug (kèm regression test) |
| `refactor` | Không đổi behavior |
| `perf` | Tối ưu, behavior giữ nguyên |
| `test` | Chỉ test |
| `docs` | Tài liệu |
| `style` | Format, không logic |
| `chore` | Config/tooling |
| `build` | Dependency/lockfile |
| `ci` | Pipeline |
| `revert` | Revert |

Quy tắc:

- Title ≤72 ký tự, imperative, không dấu chấm cuối.
- Scope = module slug (`project`, `task`, `package`, `onedrive`…).
- Không commit `.env`, secret, `dd()`, code comment-out.
- Không thêm trailer AI/Cursor.
- Không trộn `style` với logic.

### 8.2 PR

- Mục tiêu < ~400 dòng thay đổi (trừ lockfile/fixture).
- Một PR một loại thay đổi.
- Template:
  - Summary
  - What changed
  - What did NOT change
  - Assumptions & risks
  - How to test
  - Screenshots/payloads
- Checklist:
  - Pint đã chạy.
  - Test liên quan pass.
  - Migration reversible.
  - Không N+1, không query thiếu scope.
  - Permission/field permission đã wire.
  - Không log PII/secret.
  - Docs cập nhật nếu cần.

### 8.3 Review

- Đọc diff theo layer: route → request → service → repository → resource → test.
- Kiểm tra tenant/project scope.
- Kiểm tra side effect ngoài transaction.
- Kiểm tra response shape có bị double `data`.
- Kiểm tra backward compatibility của API.

---

## 9. Deploy

### 9.1 Frontend

- Push `develop` → deploy dev; `main` → production.
- Workflow build + rsync + `pm2 reload`.
- Sau deploy kiểm tra:
  - `/login`, `/projects`.
  - Cookie/refresh hoạt động.
  - Static assets mới.

### 9.2 Backend

- Workflow `php artisan down` → pull → composer → optimize → queue restart → up.
- Migration **không tự chạy**. Nếu có migration:
  1. Backup DB.
  2. Chạy migration thủ công.
  3. Kiểm tra app.
- Kiểm tra:
  - `/up` health check.
  - Login API.
  - Queue worker mới.
  - Log 5xx.

### 9.3 Rollback

| Lớp | Cách làm |
|-----|----------|
| Frontend | Revert commit → redeploy; PM2 reload |
| Backend | `git checkout <tag/commit cũ>` → composer install → optimize → queue restart |
| Database | Restore backup; tránh `migrate:rollback` production nếu có mất dữ liệu |
| Feature flag | Tắt module qua `/modules` hoặc `modules_statuses.json` nếu có ModuleGuard |

---

## 10. Troubleshooting

| Triệu chứng | Nguyên nhân thường gặp | Xử lý |
|-------------|------------------------|-------|
| `ViteException: Unable to locate file in Vite manifest` | Chưa build asset admin | `npm run build` hoặc `npm run dev` |
| FE gọi API 404 | Sai `NEXT_PUBLIC_API_URL` hoặc service path không khớp route upstream | Kiểm tra rewrite, path service và route `php artisan route:list` |
| 401 lặp vô hạn | Refresh cookie không gửi/không đúng domain | Kiểm tra `SameSite`, `Secure`, domain, tên cookie |
| 403 dù đã login | Thiếu permission/field permission | Seed lại permission, `permission:cache-reset`, kiểm tra guard `web` |
| Module biến mất | `modules_statuses.json` tắt hoặc cache | Bật lại qua UI/API, `php artisan optimize:clear` |
| 422 nhưng không rõ field | Response `errors` bị bỏ qua | Dùng `apply-server-errors.ts`; xem payload mạng |
| 500 khi upload lớn | Proxy/body limit | Kiểm tra `proxyClientMaxBodySize` (100MB), PHP `upload_max_filesize`, Nginx |
| OneDrive lỗi 401/403 | Token/Drive ID/quyền service account | Kiểm tra Graph credential, `MICROSOFT_DRIVE_ID`, quyền folder |
| Canva job treo | OAuth token hết hạn/rate limit | Kiểm tra token, `canva-api-limiter` (5/phút), job log |
| Queue không chạy | Worker cũ/restart | `php artisan queue:restart`, kiểm tra bảng `jobs` |
| Schema lệch | Chạy migration sai nguồn | `migrate:status`, đối chiếu `mpm-db` và backend |
| Trang public Get Info 404 | Slug sai/đã approve | Kiểm tra `project_infos.slug`, trạng thái |
| Public share hết hạn | TTL 7/14/30 ngày | Tạo link mới |

---

## 11. Cách follow nhánh và release

| Repo | Nguồn chuẩn | Ghi chú 12-2026 |
|------|-------------|-----------------|
| `mpm_fe` | `origin/main` (prod), `origin/develop` (dev) | `develop` hơn `origin/main` 13 commit; #141 chỉ trên `origin/main` |
| `customer-macusa` | `origin/main` (hotfix), `origin/develop` (feature) | Hotfix `pending_payment` vào `main` trước rồi merge ngược |
| `mpm-db` | `origin/develop` | `origin/main` dừng ở 12-11; migration mới chỉ trên `develop` |

Quy trình follow: `git fetch --prune` → đọc `git log origin/main origin/develop --date=short --since=<ngày cuối>` → `git show --stat` + diff thực tế (subject có thể sai) → phân loại `main` / `develop` / `chưa merge` → ghi vào [Nhật ký thay đổi MPM](./mpm_changelog.md) và [Nghiệp vụ & thay đổi chi tiết](./mpm_business_changes_2026_12.md).

**Cảnh báo quality gate 12-2026:** PR #133 đã xoá `.github/workflows/ci.yml` trên `develop` của `mpm_fe` → không còn `pnpm typecheck`/`pnpm build` tự động trên PR. Phải chạy thủ công cả 3 lệnh trước khi merge/deploy:

```bash
pnpm typecheck
pnpm lint
pnpm build
```

**Command ghi/xoá dữ liệu cần `--dry-run` + backup:** `package:delete-project-packages`, `tasks:update-deadline`, `task:backfill-deadline-change-reason`, `package:sync-start-date-from-history`, `seo:backfill-project-seo-id`, `activity-log:clean-noise`, `onedrive:convert-posted-shares-to-existing-access`, `task:auto-assign`, `project:export-overview`.

---

## 12. Bảo trì tài liệu

- Code thay đổi hợp đồng API → cập nhật [MPM API v2 Reference](./mpm_api_v2_reference.md).
- Schema/domain thay đổi → cập nhật [MPM Domain Model](./mpm_domain_model.md).
- Quy ước frontend/backend thay đổi → cập nhật doc kiến trúc tương ứng.
- Luôn cập nhật `last_updated` và chạy `python scripts/check_docs.py`.
- Không tạo file tạm trong root; đưa artifact vào `output/`.

---

## 13. Đọc tiếp

- [Nhật ký thay đổi MPM](./mpm_changelog.md)
- [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)
- [MPM System Overview](./mpm_system_overview.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
