---
id: laravel_rust_guide
title: Laravel Rust — Hướng dẫn tổng quan và bắt đầu
type: research
status: draft
tags: [laravel, rust, framework, web-development, guide]
last_updated: 2026-12-08
---

# Laravel Rust — Hướng dẫn tổng quan và bắt đầu

> **Trạng thái:** public beta (0.x), snapshot ngày 2026-12-08. API và config có thể thay đổi theo hướng breaking trước khi đạt 1.0.
>
> **Phạm vi:** "Laravel Rust" trong tài liệu này là framework chính thức của Laravel viết cho Rust (ra mắt 2026-12-01), **không phải** kỹ thuật gọi thư viện Rust từ Laravel PHP. Phần 10 bàn riêng về tích hợp Rust vào app Laravel PHP hiện có.

---

## 1. Tóm tắt trong 60 giây

Laravel Rust là bản "Laravel reimagined in idiomatic Rust": giữ nguyên triết lý batteries-included và convention-over-configuration của Laravel, nhưng chạy trên **Axum + Tokio + SQLx** thay vì PHP-FPM.

- Cùng một codebase phục vụ routing, middleware, session, auth, ORM, migration, queue, mail, broadcasting, workflow, testing.
- Compile ra **một binary duy nhất** — không cần cài PHP, Composer hay `vendor/` trên server.
- Kiểm tra compile-time cho tên cột, kiểu dữ liệu, route, input authorization và secret.
- Ra mắt kèm **agent skills** tích hợp trong mỗi app (`.agents/skills/`, `AGENTS.md`, `CLAUDE.md`), thiết kế cho workflow AI-assisted.
- Giấy phép MIT, mã nguồn tại [github.com/laravel/rust](https://github.com/laravel/rust).

Điểm cần nhớ: đây là **rewrite**, không phải upgrade. Code PHP không chuyển thẳng sang Rust được; mọi controller, model, form request, job và test phải viết lại.

---

## 2. Vì sao đáng chú ý

### 2.1 Kiến trúc async toàn stack

Toàn bộ HTTP handler, middleware, truy vấn database, Redis, queue, S3, SQS và WebSocket đều non-blocking. Việc blocking như bcrypt hay disk I/O được đẩy sang blocking thread pool của Tokio.

Hệ quả thực tế: khi một request chờ database chậm, webhook bên thứ ba, hay LLM API trả lời 4 giây, các thread còn lại vẫn phục vụ hàng nghìn request khác. Đây là khác biệt căn bản so với mô hình process-per-request của PHP.

### 2.2 Benchmark chính thức

Số liệu từ benchmark nội bộ của Laravel (cùng app, cùng instance Pro 4 GiB trên Laravel Cloud, tải tăng từ 1 lên 2.000 RPS bằng k6):

| Chỉ số | Laravel PHP | Laravel Rust |
| :--- | ---: | ---: |
| Peak RPS (0 lỗi) | 97 | **1.774** (~18x) |
| p50 / p99 tại peak | 1.995 / 2.707 ms | **65 / 137 ms** |
| CPU tại 50 RPS | 52,4% | **4,2%** |
| RAM tại 50 RPS | 134 MB | **16 MB** |
| Thức dậy từ scale-to-zero (median) | 712 ms | **154 ms** |
| Cold build trên Cloud (median) | **27 giây** | 3 phút 1 giây |
| Incremental rebuild (M4 Pro) | — | ~1,1 giây |

Đọc bảng này cần tỉnh táo:

- Đây là benchmark do Laravel tự công bố, không phải kiểm thử độc lập; cấu hình PHP (FPM hay Octane) không được nêu rõ.
- Lợi thế lớn nhất là throughput, RAM và tail latency.
- Cái giá rõ ràng nhất là **cold build chậm khoảng 3 phút**. Incremental build trong dev thì nhanh bất ngờ (~1 giây).
- Phần lớn app Laravel PHP chậm vì N+1 query, thiếu index và logic nặng trong request — sửa những thứ đó rẻ hơn nhiều so với rewrite.

### 2.3 Vì sao vẫn cần framework khi AI viết code

Khi agent viết phần lớn code, cái cần không phải là ít boilerplate hơn, mà là **guardrail mạnh hơn**: compiler bắt lỗi trước khi build, convention cố định để agent không tự phát minh cấu trúc, và các primitive bảo mật (auth, CSRF, session, password hashing, queue retry) đã được kiểm chứng thay vì để agent dựng lại từ đầu mỗi project.

---

## 3. Yêu cầu hệ thống

| Thành phần | Yêu cầu |
| :--- | :--- |
| Rust | 1.99+ (cài bằng [rustup](https://rustup.rs), chạy `rustup update` nếu đã có) |
| Node.js | 22.18+ hoặc 24.11+ |
| Git | Bản mới nhất |
| Database | PostgreSQL (mặc định), MySQL, MariaDB hoặc SQLite |
| OS | macOS, Linux, Windows |

Frontend mặc định của app mới: **Inertia v3 + React 19 + TypeScript + Tailwind CSS v4 + Vite Plus**.

---

## 4. Cài đặt và tạo project

### 4.1 Cài Laravel CLI

CLI hợp nhất này tạo cả app PHP và app Rust, đồng thời thay thế `php artisan` cho app Rust.

macOS / Linux:

```shell
curl -fsSL https://laravel.com/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

Installer đặt binary vào `~/.laravel/bin` và thêm vào `PATH`. Mở terminal mới rồi kiểm tra:

```shell
laravel --version
```

Kết quả phải bắt đầu bằng `Laravel CLI`. Nếu bạn đã cài Laravel Herd hoặc Composer installer cũ, kiểm tra thứ tự binary:

```powershell
Get-Command laravel -All
```

Trên Windows, đưa `%USERPROFILE%\.laravel\bin` lên trước thư mục của Herd/Composer trong biến `Path`.

### 4.2 Tạo app

```shell
laravel new example-app --rust
cd example-app
```

Bỏ `--rust` thì CLI sẽ hỏi chọn ngôn ngữ. CLI sẽ:

1. Tải skeleton từ `laravel/rust`.
2. Tạo `.env` và sinh `APP_KEY` (dùng mã hóa cookie/session — không commit file này).
3. Cài frontend dependencies.
4. Compile lần đầu để các lệnh chạy được ngay.

Tên library của app **luôn là `app`** bất kể tên project, nên import bắt đầu bằng `app::`. Muốn đổi tên project thì sửa `name` trong `[package]` của `Cargo.toml`.

### 4.3 Database và migration

App mới mặc định dùng PostgreSQL:

```ini
DB_CONNECTION=postgres
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

Chạy migration:

```shell
laravel migrate
```

Nếu database chưa tồn tại, lệnh sẽ hỏi tạo. Muốn dùng SQLite, đổi Cargo feature `database-postgres` thành `database-sqlite` trong `Cargo.toml`, rồi sửa `.env`:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

`?mode=rwc` cho phép SQLite tự tạo file ở lần kết nối đầu tiên.

**Lưu ý:** migration trong Laravel Rust là file Rust, được compile thẳng vào binary và **forward-only** — không có `down()` hay rollback. Muốn hoàn tác trên production thì viết migration mới. Trên PostgreSQL và SQLite, mỗi migration chạy trong transaction nên lỗi giữa chừng sẽ rollback sạch.

### 4.4 Chạy dev

```shell
laravel dev
```

Lệnh này khởi động đồng thời:

- Rust server với auto-rebuild khi sửa code hoặc `.env`.
- Queue worker.
- Vite Plus với hot reload cho frontend.

Mở `http://127.0.0.1:8000`. Ngoài ra:

```shell
laravel route:list   # xem toàn bộ route
laravel list         # xem toàn bộ command của app
```

---

## 5. Cấu trúc project

```text
example-app/
├── .agents/skills/          # Agent skills tích hợp cho coding agent
├── AGENTS.md                # Convention của project cho AI
├── CLAUDE.md                # Trỏ Claude Code về AGENTS.md
├── Cargo.toml               # Dependencies + Cargo features (database, reverb...)
├── build.rs                 # Rebuild khi thêm migration
├── database/
│   ├── migrations/          # Migration bằng Rust, compile vào binary
│   └── seeders/
├── resources/
│   ├── css/app.css          # Tailwind CSS v4 entry
│   ├── js/pages/            # Inertia + React + TypeScript pages
│   └── views/app.html       # Root HTML document
├── src/
│   ├── app.rs               # Application::configure()
│   ├── main.rs              # Chạy web server hoặc console command
│   ├── lib.rs               # Khai báo module (bắt buộc với Rust)
│   ├── config/
│   ├── console/             # Command + scheduler
│   ├── events/
│   ├── http/handlers/       # Thay cho controller
│   ├── http/middleware/
│   ├── jobs/
│   ├── listeners/
│   ├── models/              # Model + factory + policy cùng file
│   ├── routes/              # web.rs, api.rs, channels.rs
│   └── workflows/
└── tests/                   # Integration test với #[laravel::test]
```

Hai điểm khác PHP cần nhớ:

1. Rust chỉ compile module được khai báo trong `src/lib.rs` hoặc `mod.rs` của từng thư mục.
2. Sau khi module được khai báo, Laravel tự discover command, job, workflow, listener, config section và schedule qua attribute — không cần đăng ký trong `src/app.rs`.

---

## 6. Các khái niệm cốt lõi

### 6.1 Application configuration

`src/app.rs` là nơi nối migration, auth, route và middleware trong một chain duy nhất:

```rust
pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .with_migrations(laravel::db::migrations!("database/migrations"))
        .with_schema(laravel::db::schema!("database/schema"))
        .with_auth(|auth, _| {
            auth.session::<model::Users<User>>();
        })
        .with_routing(|routing, _| {
            routing
                .web(routes::web::routes)
                .api(routes::api::routes)
                .health("/up");
        })
}
```

`with_migrations` và `with_schema` là thay đổi của v0.2.0 — app tạo trước phiên bản này cần cập nhật theo hướng dẫn upgrade.

Binary boot một lần trước request đầu tiên: đọc `.env`, chạy config, kiểm tra route trùng và biến môi trường không hợp lệ, rồi chia sẻ service giữa các request.

### 6.2 Routing và handler

Route nằm trong `src/routes/web.rs` (có session, CSRF, Inertia middleware) và `src/routes/api.rs` (stateless, tự prefix `/api`):

```rust
// src/routes/web.rs
use laravel::prelude::*;
use crate::http::handlers::{monitors, welcome};

pub fn routes(route: &mut Router) {
    route.get("/", welcome::show);
    route.get("/monitors", monitors::index);
    route.post("/monitors", monitors::store_web);

    route.fallback(async || laravel::abort(404));
}
```

Các điểm đáng chú ý:

- **Route model binding tự động.** Handler nhận `monitor: Monitor` thì Laravel load row theo primary key (hoặc cột custom như `{monitor:slug}`), trả `404` nếu không tồn tại.
- **URL check tại compile time.** Dùng `route!(monitors::show, &monitor)` và `redirect!(monitors::show, &monitor)` thay vì string route name. Đổi tên handler là build fail ngay.
- **Health check có sẵn.** `.health("/up")` trả `200` khi app sẵn sàng nhận traffic — dùng cho load balancer/uptime monitor.

### 6.3 Typed validation và input structs

Đây là phần khác biệt lớn nhất so với Laravel PHP. Input là Rust struct có attribute validate, và **bắt buộc khai báo ai được phép submit**, nếu không code không compile:

```rust
#[laravel::input(fills = Monitor)]
#[validate(anyone)]
pub struct StoreMonitor {
    #[validate(required, max_length(120))]
    pub name: String,
    #[validate(required, url, unique(Monitor::url))]
    pub url: String,
    #[validate(min_value(10), max_value(3600))]
    pub interval_seconds: Sometimes<i64>,
}
```

Lợi ích:

- **Không còn mass-assignment bug.** `create!(Monitor { ..input })` chỉ ghi các field khai báo trên struct; field lạ do client gửi bị bỏ qua.
- **Validation chạy trước handler.** Dữ liệu sai thì handler không được gọi; web form nhận redirect kèm lỗi, API nhận `422` JSON.
- **`Sometimes<T>` cho PATCH.** Phân biệt field bị bỏ qua (`Missing`) với field gửi `null` có chủ đích (`Present`). Dùng `Sometimes<Option<T>>` khi client được phép xóa giá trị nullable.
- **Secret an toàn theo kiểu.** `Password` và `PasswordHash` không serialize được ra JSON/Inertia, nên không thể vô tình leak hash ra response.

### 6.4 Models, quan hệ và eager loading

Model là Rust struct gắn `#[model]`, mỗi field map với một cột:

```rust
#[model]
pub struct Monitor {
    pub id: i64,
    pub name: String,
    pub url: String,
    #[default]
    pub status: MonitorStatus,
    pub last_latency_ms: Option<i64>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,

    #[has_many]
    pub checks: HasMany<Check>,
}
```

Đặc điểm:

- **Column name và type được compiler kiểm tra.** Viết `Monitor::status.eq(MonitorStatus::Down) & Monitor::interval_seconds.lte(60)` thay vì string column; sai tên cột hay so sánh sai kiểu là không compile.
- **Không lazy-load ngầm.** Quan hệ phải load tường minh bằng `.with(Monitor::checks)`, nhờ vậy N+1 query bị chặn ngay từ thiết kế.
- **Kiểu cột phong phú:** `Decimal`, `Uuid` v7, `Ulid`, `IpAddr`, `db::Json`, `db::Enum`, `Encrypted<T>`, `Vector` cho embedding, `PasswordHash`, `RememberToken`.
- **Raw SQL an toàn:** `db::query!("... WHERE status = {status} AND id IN {...ids}")` trông như string interpolation nhưng macro compile mọi capture thành bound parameter, chống SQL injection.

### 6.5 Migration và schema builder

```rust
pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("monitors", |table| {
            table.id();
            table.string("name").length(120);
            table.string("url").unique();
            table.integer("interval_seconds").default(60);
            table.timestamps();
        })
        .await
}
```

Với bảng do framework quản lý (queue, cache, session, feature flag, workflow), một macro là đủ:

```rust
laravel::workflow::tables!();
```

### 6.6 Queue và job

```rust
#[derive(Queueable)]
pub struct RunCheck {
    pub monitor: Monitor,
}

#[job]
impl RunCheck {
    async fn handle(mut self) -> laravel::Result<()> {
        // ... gọi HTTP, ghi Check, cập nhật Monitor ...
        Ok(())
    }
}
```

Dispatch:

```rust
RunCheck { monitor: monitor.clone() }.dispatch().await?;
```

- Job được **auto-discover**, không cần đăng ký.
- Khi dispatch, Laravel chỉ serialize primary key của model và reload record mới trước khi `handle` chạy (tương đương `SerializesModels` của PHP).
- Một API queue thống nhất cho database, Redis, SQS và managed queue của Laravel Cloud; hỗ trợ `Inject<T>`, retry, middleware, chain và batch.

### 6.7 Durable workflows

Workflow là tính năng mới, giải quyết các flow kéo dài nhiều ngày/tuần mà không cần Temporal hay orchestration service riêng:

```rust
#[derive(Queueable)]
pub struct EscalateOutage {
    pub monitor_id: i64,
}

#[workflow(name = "monitors.escalate_outage")]
impl EscalateOutage {
    async fn handle(self, run: &Run) -> laravel::Result<String> {
        run.step("send initial alert", async {
            // gửi cảnh báo
            Ok::<_, laravel::Error>(())
        })
        .await?;

        run.sleep(5.minutes()).await?;

        // kiểm tra lại, escalate nếu vẫn down
        Ok("escalated".into())
    }
}
```

- Mỗi step chạy đúng một lần, kết quả được lưu lại.
- Workflow đang sleep không chiếm worker resource và sống sót qua deploy/restart.
- Chạy trên queue worker hiện có, không cần hạ tầng thêm.
- Hỗ trợ `run.wait_for(token)` cho webhook và signed resume URL cho approval của con người.
- Nên đặt `name = "..."` cố định để đổi tên struct không làm orphan các run đang sleep.

### 6.8 Broadcasting và WebSockets

```rust
#[derive(Event)]
#[event(broadcast(private = "monitors.{monitor_id}"))]
pub struct MonitorStatusChanged {
    pub monitor_id: i64,
    pub name: String,
    pub status: MonitorStatus,
}
```

- Chỉ field `pub` được serialize lên wire; `pub(crate)` và private không bị leak.
- Authorize channel trong `src/routes/channels.rs`, dùng chung extractor và route model binding với HTTP handler.
- Framework kèm **Reverb server viết bằng Rust** sau Cargo feature `reverb`; chạy `laravel reverb:start` khi dev, dùng managed Reverb khi deploy Laravel Cloud.

### 6.9 Testing

```rust
#[laravel::test]
async fn it_creates_a_monitor() {
    // boot app in-memory, gọi full HTTP stack
}
```

Mỗi test boot một app, cache và clock cô lập trong bộ nhớ — test full-stack HTTP + database + workflow mà không cần chạy server. Hỗ trợ fakes, time travel và parallel tests.

### 6.10 Các tính năng production khác

- **OpenTelemetry tự động:** request, query, cache, HTTP client, job và command đều phát span; trỏ `.env` vào OTLP endpoint là trace chảy về Sentry/Grafana/Jaeger.
- **Social login:** Google, GitHub, Microsoft.
- **Feature flags:** persistent, phục vụ gradual rollout.
- **Head metadata:** server-rendered `<head>` cho cả view và Inertia.
- **Inertia v3:** deferred props, live props (tự refresh khi có broadcast), prefetch, polling, history encryption, SSR.
- **Server-rendered views:** layout, component, Vite asset integration (không phải Blade).
- **Agent skills:** app mới có sẵn skill hướng dẫn coding agent viết/test idiomatic Laravel Rust.

---

## 7. CLI thường dùng

| Lệnh | Tác dụng |
| :--- | :--- |
| `laravel new <name> --rust` | Tạo app Rust mới |
| `laravel dev` | Chạy server + queue worker + Vite Plus |
| `laravel migrate` | Chạy migration |
| `laravel make:migration <name>` | Tạo migration |
| `laravel route:list` | Liệt kê route |
| `laravel list` | Liệt kê toàn bộ command |
| `laravel queue:work` | Chạy queue worker |
| `laravel schedule:run` | Chạy scheduler (một dòng cron trên server) |
| `laravel reverb:start` | Chạy WebSocket server |
| `laravel workflow:list` | Liệt kê workflow run |
| `laravel workflow:show` | Xem chi tiết một run |
| `laravel workflow:retry` | Retry run lỗi |
| `laravel workflow:cancel` | Hủy run |
| `laravel <custom:command>` | Chạy command tự định nghĩa |

Command tự định nghĩa dùng attribute:

```rust
#[command("monitors:summary")]
async fn monitors_summary(console: &mut Console) -> laravel::Result<()> {
    // ...
    Ok(())
}
```

---

## 8. Build và deploy production

### 8.1 Build

```shell
npm run build
cargo run --release
```

Nếu dùng Inertia SSR:

```shell
npm run build:ssr
node bootstrap/ssr/app.js
```

Trước khi deploy, đảm bảo:

```ini
APP_ENV=production
APP_DEBUG=false
```

Debug mode bật sẽ render trang lỗi kèm nguyên nhân, route và request cho bất kỳ ai truy cập.

### 8.2 Chạy trên server

App là **một binary duy nhất** chứa web server, queue worker, scheduler, console command và migration. Trên server chỉ cần:

```shell
./example-app migrate --force
./example-app serve
```

Không cần PHP, Composer hay source code. Health check mặc định ở `/up`.

### 8.3 Laravel Cloud

Cloud tự nhận diện Laravel Rust và cung cấp managed PostgreSQL/MySQL, Valkey cache, scale-to-zero compute, managed queue, Reverb WebSocket, object storage và preview environment cho mỗi PR.

---

## 9. Nên và không nên dùng

### 9.1 Phù hợp

- **SaaS/API mới**, đặc biệt nếu frontend dùng Inertia (React/Vue/Svelte).
- **Backend throughput cao:** webhook receiver, API proxy, monitoring, dịch vụ giữ nhiều WebSocket.
- **Business flow dài:** onboarding nhiều ngày, payment retry, approval gate, pipeline AI — durable workflow giúp bỏ chuỗi delayed job thủ công.
- **Offload dần từ app Laravel PHP:** giữ app cũ, viết service Rust song song trỏ cùng database, chuyển từng route/webhook nặng sang.
- **Team muốn compile-time guarantee** cho query, route, input và secret.

### 9.2 Chưa phù hợp (tính đến 2026-12-08)

- **Production mission-critical trong vài tuần tới.** Đang là `0.x` beta; API/config có thể breaking (v0.2.0 đã đổi cấu hình `app.rs`). Laravel dự kiến stable sau khoảng 6–8 tuần feedback.
- **Phụ thuộc package PHP:** Livewire, Filament, Nova, Cashier, Scout, Statamic chưa có tương đương Rust. Livewire chắc chắn không chạy trên Laravel Rust; Inertia thay thế vai trò UI tương tác.
- **Hệ sinh thái package:** Laravel PHP có 15 năm package cộng đồng; Laravel Rust mới ở mức core framework.
- **Quy trình deploy nhạy cảm với build time:** cold build ~3 phút so với ~27 giây của PHP.
- **Static site hoặc edge micro-worker:** Astro/Cloudflare Workers vẫn hợp hơn.
- **Vấn đề performance thực ra do N+1, thiếu index, logic nặng trong request:** sửa trực tiếp trên PHP rẻ hơn rewrite.

---

## 10. Nếu bạn đang có app Laravel PHP

Trước hết, phân biệt hai hướng:

### 10.1 Dùng Rust từ Laravel PHP (không rewrite)

Ba cách phổ biến:

| Cách | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| **HTTP service** (Rust/Axum service riêng) | Cô lập tốt, scale độc lập, dễ rollback | Thêm network hop, cần vận hành service thứ hai |
| **CLI process** (PHP gọi binary Rust qua `proc_open`) | Đơn giản, không cần FFI | Overhead khởi process và serialize dữ liệu |
| **PHP FFI** (load `.so`/`.dll`) | Gọi hàm gần như native, latency thấp | ABI dễ vỡ, khó debug; **mặc định bị chặn trong web request** bởi `ffi.enable`, thường chỉ bật cho CLI/preload |

Khuyến nghị thực tế: bắt đầu bằng **HTTP service** cho phần nặng (xử lý ảnh, tính toán, webhook throughput cao), giữ Laravel PHP làm nơi orchestrate.

### 10.2 Port sang Laravel Rust

Đây là rewrite, không phải nâng cấp. Kế hoạch an toàn:

1. **Inventory:** liệt kê toàn bộ route, model, job, schedule, event, notification và package; đánh dấu cái nào có sẵn trong Laravel Rust, cái nào cần port, cái nào mất.
2. **Test là spec:** viết feature test cho app PHP trước khi port. Không có test thì không ai chứng minh được hành vi của bản Rust là tương đương.
3. **Tách business logic** khỏi controller, observer và view — đây là phần khó port nhất.
4. **Strangler pattern:** chạy Laravel Rust song song app PHP, trỏ cùng database, chuyển từng route group/API/queue worker một. Không big-bang rewrite.
5. **Tách database migration thành dự án riêng** nếu đổi MySQL → PostgreSQL; đừng gộp vào port framework.
6. **Chuẩn bị build/deploy mới:** binary thay vì PHP file, CI lâu hơn, debug production khác đi; bật OpenTelemetry trước khi chuyển slice đầu tiên.

Tính đến thời điểm này, Laravel **chưa công bố migration guide hay porting tool** chính thức cho app PHP.

---

## 11. Lộ trình học gợi ý

1. **Rust căn bản** nếu chưa biết: ownership, borrowing, trait, error handling, async, Tokio, Axum.
2. **Đọc docs theo thứ tự:** Installation → Directory structure → Request lifecycle → Routing → Validation → Models → Database → Testing.
3. **Build một CRUD nhỏ:** migration + model + input struct + handler + test.
4. **Thêm queue:** một job gọi HTTP và ghi kết quả; chạy `laravel queue:work`.
5. **Thêm workflow** cho một flow có `sleep` hoặc chờ approval.
6. **Thêm broadcasting + Reverb**, nối với Inertia live props.
7. **Build release và deploy thử** lên server hoặc Laravel Cloud; đo build time, RAM, latency thực tế.

---

## 12. Nguồn tham khảo

- [Introducing Laravel Rust — Laravel Blog](https://laravel.com/blog/introducing-laravel-for-rust) (2026-12-01)
- [Laravel Rust Documentation](https://laravel.com/rust/docs)
- [laravel/rust trên GitHub](https://github.com/laravel/rust)
- [Laravel Rust benchmark](https://laravel.com/blog/laravel-rust-benchmark)
- [The complete guide to Laravel Rust — Flavio Copes](https://flaviocopes.com/laravel-rust/) (2026-12-04)
- [Porting a Laravel App to Laravel Rust — Ravenna Interactive](https://ravennainteractive.com/our-thinking/porting-a-laravel-app-to-laravel-rust-what-to-know-before-you-start)
- [Use Rust from Laravel: FFI vs Process vs HTTP](https://www.rakibulinux.com/blogs/laravel-rust-ffi-process-speed-up)
- [laravel-rust trên docs.rs](https://docs.rs/laravel-rust/latest/laravel/)
