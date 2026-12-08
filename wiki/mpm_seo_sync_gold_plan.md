---
id: mpm_seo_sync_gold_plan
title: "MPM SEO Sync — Phương án chuẩn hóa Silver/Gold và live process (v2)"
type: decision
status: draft
tags: [mpm, seo, backend, database, silver, gold, live-process, n8n, dual-owner, source-audit]
last_updated: 2026-12-08
---

# MPM SEO Sync — Phương án chuẩn hóa Silver/Gold và live process (v2)

> **Trạng thái:** phương án đã review source, chưa implement.
> **Nguồn:** `seo_sync_events` local snapshot 47.675 dòng (dừng 2026-12-04 12:13) và source `customer-macusa` (đọc ngày 2026-12-08).
> **v2:** sửa theo review source — bỏ cột không có consumer, thêm envelope vào processed events, đổi guard race, sửa unique key report, chốt semantics keyword/report, thêm phụ lục audit.
>
> Tài liệu liên quan: [Phân tích seo_sync_events](./mpm_seo_sync_events_analysis.md), [MPM Backend — Kiến trúc Laravel modular monolith](./mpm_backend_architecture.md), [MPM Domain Model](./mpm_domain_model.md), [MPM API v2 Reference](./mpm_api_v2_reference.md), [MPM Development Workflow](./mpm_development_workflow.md).

---

## 0. Thay đổi so với v1

| # | v1 | v2 | Lý do |
|---|---|---|---|
| 1 | `seo_processed_events` không có `seo_id`/`seo_date` | Thêm `owner_id`, `seo_date`, `received_at` | v1 hứa "data_hash trùng nhưng owner/seo_date đổi vẫn update Gold" nhưng không có chỗ lưu |
| 2 | Guard Gold bằng `(event_at, raw_event_id)` | Guard bằng `raw_event_id` | `event_at` lấy từ `checked_date` map có thể cũ 172 ngày → event mới bị chặn |
| 3 | `payload_hash` + `is_noop` | Bỏ `payload_hash`; gộp no-op vào `parse_status` | Không consumer, không unique, trùng vai trò |
| 4 | Unique report theo `pdf_url` | Unique theo `cycle + created_date + channel` | Mỗi full_sync mirror lại PDF tạo URL mới → unique theo URL không bao giờ dedupe |
| 5 | `seo_confirmations` không unique | State table, unique theo `(project, channel, source)` | Mỗi full_sync chứa `keyword_confirm` → bảng phình như Bronze |
| 6 | `seo_keywords.is_active` + deactivate | Bỏ `is_active`; `keyword_total` lấy từ list event mới nhất | Event `keywords` cũng thay thế cả list (test hiện tại), v1 chỉ deactivate cho `full_sync` → sai số |
| 7 | Gold precompute `top3/5/10`, `avg_*`, `delta_*`, `latest_report_*` | Bỏ; chỉ giữ envelope + `latest_snapshot_id`/`previous_snapshot_id` | Builder hiện tại đã tự tính từ snapshot items; không có consumer cho cột precompute |
| 8 | Report channel bỏ qua `first_top.channel` | Giữ `first_top.channel` trong priority | Source `LiveProcessSeoReportBuilder::channelsOf()` có đọc field này |
| 9 | Report `channel = NULL` không nói read xử lý | NULL áp dụng cho cả web và map | Test hiện tại trả cùng report cho 2 channel |
| 10 | Backfill cố định `--to-id` rồi bật parser | Backfill + watermark + `seo:parse-pending` | Có khoảng trống event đến giữa backfill và switch |
| 11 | Không nhắc mirror PDF | Phase 0 prerequisite: sửa mirror + hash loại `pdf_url` | Nếu không, dedupe 34% không đạt với event có report |
| 12 | Migration không nói nơi đặt | Open decision: `mpm-db` (schema owner) vs repo này | `seo_sync_events` hiện không có migration trong `customer-macusa` |

---

## 1. Quyết định chốt

| Hạng mục | Chốt |
|---|---|
| Kiến trúc | Bronze → parser → Silver → Gold |
| Bronze | Giữ nguyên `seo_sync_events`, append-only, không sửa |
| Trigger | Mỗi `POST /seo/sync` insert Bronze, dispatch `ParseSeoSyncEvent(raw_event_id)->afterCommit()` |
| Số bảng mới | **7 bảng** |
| Thời gian | Phân biệt `received_at` (ingest), `event_at` (domain date), `checked_date` (đo ranking) |
| Owner | Attribution per-channel qua `*_by`; không có cột `owner_id` chung khi UI chưa hiển thị owner |
| Read path | Admin/client đọc Gold (envelope) + Silver (snapshots/items, reports, keywords catalog) |
| API contract | **Không đổi** shape, route, resource, FE; một số **giá trị** đổi có chủ đích (mục 8) |
| Backfill | Replay idempotent từ Bronze, chạy được nhiều lần, deterministic |
| Legacy | Giữ code cũ sau feature flag để rollback |

### 1.1. Những gì không làm ở phase này

- Không tạo `seo_project_channels`; tập channel của project suy từ event quan sát được, không từ package hiện tại.
- Không tạo `seo_project_changes`; `project` event chỉ audit trong Bronze + processed envelope.
- Không tạo `seo_first_top`; backend hiện tại chưa đọc standalone `first_top`.
- Không tạo `seo_report_keywords`; UI hiện tại chưa dùng.
- Không đổi payload n8n. Nếu SEO team thêm `channel` vào `keyword_confirm`/`project` thì làm phase sau.
- Không đổi controller, route, resource, FE.
- Không chuẩn hóa `cycle` (giữ `milestone:180/186/...` như hiện tại) để giữ parity estimate.

---

## 2. Schema

### 2.1. Sơ đồ quan hệ

```mermaid
erDiagram
    PROJECTS ||--o{ SEO_SYNC_EVENTS : "raw"
    SEO_SYNC_EVENTS ||--|| SEO_PROCESSED_EVENTS : "parse 1-1"
    SEO_PROCESSED_EVENTS ||--o{ SEO_RANKING_SNAPSHOTS : "tạo"
    SEO_RANKING_SNAPSHOTS ||--o{ SEO_RANKING_ITEMS : "chứa"
    PROJECTS ||--o{ SEO_KEYWORDS : "catalog"
    PROJECTS ||--o{ SEO_REPORTS : "có"
    PROJECTS ||--o{ SEO_CONFIRMATIONS : "state"
    PROJECTS ||--o{ PROJECT_SEO_CURRENT : "current"

    SEO_PROCESSED_EVENTS {
        bigint raw_event_id PK
        bigint project_id FK
        varchar action
        varchar channel
        timestamp received_at
        timestamp event_at
        bigint owner_id
        date seo_date
        char data_hash
        varchar parse_status
        text parse_error
    }

    SEO_KEYWORDS {
        bigint id PK
        bigint project_id FK
        varchar channel
        varchar keyword
        varchar keyword_normalized
        bigint first_event_id
        bigint last_event_id
        timestamp first_seen_at
    }

    SEO_RANKING_SNAPSHOTS {
        bigint id PK
        bigint project_id FK
        varchar channel
        date checked_date
        bigint source_event_id FK
        timestamp received_at
    }

    SEO_RANKING_ITEMS {
        bigint id PK
        bigint snapshot_id FK
        varchar keyword
        varchar keyword_normalized
        int position
        numeric avg_rank
        numeric solv_pct
        varchar state
    }

    SEO_REPORTS {
        bigint id PK
        bigint project_id FK
        varchar channel
        bigint source_event_id FK
        varchar cycle
        varchar label
        text pdf_url
        date created_date
    }

    SEO_CONFIRMATIONS {
        bigint id PK
        bigint project_id FK
        varchar channel
        varchar source
        date sent_date
        date confirmed_date
        bigint source_event_id FK
    }

    PROJECT_SEO_CURRENT {
        bigint id PK
        bigint project_id FK
        varchar channel
        int keyword_total
        bigint keyword_list_event_id
        timestamp keyword_created_at
        bigint keyword_created_by
        date seo_start_date
        bigint seo_start_by
        date sent_date
        bigint sent_by
        date confirmed_date
        bigint latest_snapshot_id
        bigint previous_snapshot_id
        bigint last_raw_event_id
    }
```

### 2.2. Danh sách bảng và constraint

| Bảng | Cột | Constraint / index |
|---|---|---|
| `seo_processed_events` | `raw_event_id` PK, `project_id`, `action`, `channel` (nullable), `received_at`, `event_at` (nullable), `owner_id` (nullable), `seo_date` (nullable), `data_hash` char(64), `parse_status`, `parse_error` | PK `raw_event_id`; index `(project_id, action, COALESCE(channel,'none'), raw_event_id)`; index `(project_id, action, data_hash)` cho no-op |
| `seo_keywords` | `id`, `project_id`, `channel`, `keyword`, `keyword_normalized`, `first_event_id`, `last_event_id`, `first_seen_at` | unique `(project_id, channel, keyword_normalized)`; index `(project_id, channel, last_event_id)` |
| `seo_ranking_snapshots` | `id`, `project_id`, `channel`, `checked_date` not null, `source_event_id`, `received_at` | unique `source_event_id`; index `(project_id, channel, checked_date, id)` |
| `seo_ranking_items` | `id`, `snapshot_id`, `keyword`, `keyword_normalized`, `position` (web), `avg_rank` (map), `solv_pct` (map), `state` | unique `(snapshot_id, keyword_normalized)` |
| `seo_reports` | `id`, `project_id`, `channel` (nullable), `source_event_id`, `cycle`, `label`, `pdf_url`, `created_date` (nullable) | unique expression `(project_id, COALESCE(channel,'none'), cycle, COALESCE(created_date, DATE '0001-01-01'))`; index `(project_id, COALESCE(channel,'none'), created_date)` |
| `seo_confirmations` | `id`, `project_id`, `channel` (nullable), `source`, `sent_date`, `confirmed_date`, `source_event_id` | unique expression `(project_id, COALESCE(channel,'none'), source)`; upsert guard bằng `source_event_id` |
| `project_seo_current` | `id`, `project_id`, `channel`, `keyword_total`, `keyword_list_event_id`, `keyword_created_at/by`, `seo_start_date/by`, `sent_date/by`, `confirmed_date`, `latest_snapshot_id`, `previous_snapshot_id`, `last_raw_event_id` | unique `(project_id, channel)`; `channel` not null (chỉ web/map) |

### 2.3. Quyết định cột

- `seo_keywords` là **catalog** (union keyword từng xuất hiện), không mang `is_active`. Tổng keyword của channel nằm ở `project_seo_current.keyword_total`, lấy từ **list event mới nhất** (mục 4).
- `seo_confirmations` là **state table**, không phải log. Một dòng cho mỗi `(project, channel, source)`; lần sync sau ghi đè ngày.
- `seo_reports` unique theo **danh tính báo cáo** (`cycle` + `created_date`), không theo `pdf_url`. `pdf_url` vẫn lưu nhưng có thể đổi sau mỗi lần mirror.
- `project_seo_current` chỉ giữ envelope + pointer; **không** giữ `top3/5/10`, `avg_*`, `delta_*`, `not_found`, `unchecked`, `latest_report_*`.
- `channel` của report/confirmation được phép NULL: nghĩa là "áp dụng cho cả web và map" khi đọc (parity với code hiện tại).

---

## 3. Luồng xử lý request

```text
POST /api/v1/external/n8n/seo/sync
  → rewriteReportUrls (phase 0: chỉ mirror report_created; full_sync giữ URL gốc)
  → INSERT seo_sync_events (transaction)
  → dispatch ParseSeoSyncEvent(raw_event_id)->afterCommit()

ParseSeoSyncEvent(raw_event_id)
  → load Bronze event
  → derive action / channel / received_at / event_at / owner / seo_date
  → upsert seo_processed_events (PK raw_event_id)
  → nếu data_hash trùng event trước cùng project+action+channel: parse_status = noop, dừng
  → route handler theo action
  → upsert Silver
  → rebuild project_seo_current(project_id, channel) từ Silver
```

### 3.1. Job

- Tên: `ParseSeoSyncEvent`.
- Async, `$tries = 3`, backoff `[60, 300, 900]`.
- Derive channel **trước** khi lock; lock `seo-parse:{project_id}:{channel|none}`.
- Lỗi: `parse_status = failed`, `parse_error`; Bronze vẫn còn; command `seo:reparse` theo `raw_event_id`.
- Idempotent: chạy lại cùng `raw_event_id` cho kết quả như nhau.

### 3.2. `parse_status`

| Giá trị | Nghĩa |
|---|---|
| `parsed` | Đã ghi Silver/Gold |
| `noop` | `data_hash` trùng event trước cùng project+action+channel; vẫn cập nhật envelope |
| `failed` | Parse lỗi, có `parse_error` |
| `quarantined` | Payload chứa cả web + map, hoặc shape không xác định; không ghi Silver |
| `skipped` | Action không có consumer (`project`, `first_top`) hoặc không có row hợp lệ (ranking thiếu `checked_date`) |

### 3.3. Handler map

| Action | Handler | Ghi bảng |
|---|---|---|
| `full_sync` | `FullSyncHandler` | processed, keywords catalog, ranking snapshots/items, reports, confirmations |
| `ranking` | `RankingHandler` | processed, ranking snapshots/items |
| `keywords` | `KeywordsHandler` | processed, keywords catalog |
| `keyword_confirm` | `KeywordConfirmHandler` | processed, confirmations |
| `report_created` | `ReportCreatedHandler` | processed, reports |
| `project` | `ProjectChangeHandler` | chỉ processed (envelope: owner/seo_date) |
| `first_top` | `FirstTopHandler` | chỉ processed |

---

## 4. Rule parse từng action

### 4.1. Hai đồng hồ thời gian

| Tên | Nguồn | Dùng cho |
|---|---|---|
| `received_at` | `seo_sync_events.created_at` | guard ghi đè, thứ tự xử lý, `last_raw_event_id` |
| `event_at` | Suy từ payload (bảng dưới) | chọn snapshot, milestone, sắp xếp domain |
| `checked_date` | Row ranking | recency của một lần đo |

`event_at` **không dùng** để chặn ghi đè. Một full_sync map nhận hôm nay nhưng `checked_date` 30 ngày trước vẫn là event mới (id lớn hơn).

### 4.2. `event_at` theo action

| Action | `event_at` |
|---|---|
| `ranking` | max `checked_date` của rows |
| `full_sync` | max `checked_date` của rankings; fallback `received_at` |
| `keywords` | `received_at` |
| `keyword_confirm` | `confirmed_date` → `sent_date` → `received_at` |
| `report_created` | `created_date` → `received_at` |
| `project` | `received_at` |
| `first_top` | `date` → `received_at` |

### 4.3. `full_sync`

1. **Channel**:
   - từ `keywords` trước;
   - nếu không có, từ `rankings`;
   - nếu không có, từ `first_top.channel`;
   - nếu vẫn không có → `channel = NULL` (event rỗng).
2. Payload có cả web và map → `quarantined`, không tự tách.
3. `seo_date`: lưu vào `seo_processed_events.seo_date`; **không ghi đè Gold nếu null**.
4. `owner_id`: `seo_id` > 0 mới lưu; `0`/null → `NULL` (không cast thành 0).
5. **Keywords catalog**:
   - normalize lowercase/trim/collapse spaces;
   - upsert `seo_keywords` với `first_event_id` (lần đầu) và `last_event_id` (lần này).
6. **Keyword total**:
   - nếu list của channel **non-empty** → đây là list mới nhất (guard bằng `raw_event_id` > `keyword_list_event_id`), gán `keyword_total = count(list)`;
   - list rỗng → giữ `keyword_total` cũ (parity: full_sync web-only không xóa total map).
7. **Rankings**:
   - bỏ row không parse được `checked_date`;
   - nếu còn row: tạo snapshot, `checked_date = max` của rows;
   - tạo items; `position` chỉ web, `avg_rank`/`solv_pct` chỉ map.
8. **Reports**:
   - upsert theo identity `cycle + created_date + channel`;
   - channel lấy theo rule 4.6.
9. **Confirmations**:
   - upsert `source = full_sync`, channel = channel của event;
   - payload có `keyword_confirm` null → bỏ qua.

### 4.4. `ranking`

1. Channel lấy từ rows; có cả web/map → `quarantined`.
2. Bỏ row không có `checked_date`; nếu không còn row → `skipped`, không tạo snapshot.
3. Tạo snapshot + items.
4. `event_at = max(checked_date)`.
5. `owner_id` > 0 → lưu processed envelope (không tạo bảng owner riêng).

### 4.5. `keywords`

1. Channel lấy từ rows.
2. Upsert catalog, cập nhật `last_event_id`.
3. **Thay thế keyword total** của channel nếu list non-empty (giống `full_sync`).
4. `owner_id` > 0 → lưu envelope.
5. Đây là milestone "create keyword": giữ `keyword_created_at/by` là event `keywords` **đầu tiên** của channel (parity với code hiện tại).

### 4.6. `report_created` và channel của report

Priority:

1. `data.channel` top-level (bug hiện tại bỏ qua field này — v2 đọc);
2. channel có trong `keywords` / `rankings` / `first_top` của cùng payload;
3. channel của `full_sync` gần nhất same project, so theo `(event_at, raw_event_id)`;
4. nếu vẫn không có → `NULL` (áp dụng cả 2 channel khi đọc).

`pdf_url` lưu bản cuối cùng; không dùng làm identity.

### 4.7. `keyword_confirm`, `project`, `first_top`

- `keyword_confirm`: channel chỉ có nếu payload gửi; hiện tại đa số không gửi → `NULL`. Upsert confirmation `source = keyword_confirm`.
- `project`: chỉ ghi processed envelope (`owner_id`, `seo_date`). Không ghi Silver.
- `first_top`: chỉ ghi processed. Không có UI consumer.

---

## 5. Hash, dedupe, idempotency

### 5.1. Canonical JSON và `pdf_url`

```text
data_hash = sha256(canonical_json(data_sau_chuẩn_hóa))
```

- Sort key, bỏ whitespace, encode UTF-8.
- **Loại `pdf_url` khỏi hash**, thay bằng token `'{cycle}|{created_date}|{label}'` cho mỗi report.
- Lý do: `SeoSyncService` mirror PDF trước khi insert; OneDrive upload với filename cố định dùng `conflictBehavior='rename'` → URL đổi mỗi lần sync. Nếu hash cả URL, các full_sync có report sẽ **không bao giờ** trùng.

### 5.2. No-op

- `data_hash` trùng event trước cùng `project_id + action + channel` (so `channel IS NOT DISTINCT FROM`) → `parse_status = noop`.
- Vẫn cập nhật envelope (`owner_id`, `seo_date`) vào `seo_processed_events`.
- Không ghi lại Silver.
- Lưu ý: đổi owner/seo_date không kéo theo ghi lại ranking/report.

### 5.3. Index chống trùng

- `seo_processed_events`: index `(project_id, action, data_hash)`.
- `seo_keywords`: unique `(project_id, channel, keyword_normalized)`.
- `seo_ranking_snapshots`: unique `source_event_id`.
- `seo_ranking_items`: unique `(snapshot_id, keyword_normalized)`.
- `seo_reports`: unique expression với `COALESCE(channel,'none')` + `COALESCE(created_date, DATE '0001-01-01')`.
- `seo_confirmations`: unique expression `(project_id, COALESCE(channel,'none'), source)`.
- `project_seo_current`: unique `(project_id, channel)`.

### 5.4. Prerequisite: sửa mirror PDF

Trước khi bật parser, sửa `SeoSyncService::rewriteReportUrls()`:

- **Chỉ mirror khi `action = report_created`**. `full_sync` giữ `pdf_url` gốc từ SEO tool.
- Hoặc bỏ qua report đã mirror, ghép theo `cycle + created_date`.

Không sửa bước này thì:

- mỗi tuần vẫn upload lại toàn bộ PDF (bug 2.399 upload / 498 report);
- hash vẫn phải loại URL, nhưng Silver sẽ liên tục ghi đè `pdf_url` vô ích;
- dedupe storage không đạt mục tiêu.

---

## 6. Rule build Gold

Projection chạy lại toàn bộ row `project_id + channel` từ Silver. Guard ghi đè bằng `last_raw_event_id`.

| Field Gold | Nguồn | Rule |
|---|---|---|
| `keyword_total` | `seo_processed_events` + payload | count của list event (`keywords`/`full_sync`) mới nhất **theo `raw_event_id`** của channel |
| `keyword_list_event_id` | processed | `raw_event_id` của list event đã dùng |
| `keyword_created_at/by` | event `keywords` đầu tiên của channel | theo `raw_event_id`; `by` = `owner_id` của event |
| `seo_start_date/by` | `full_sync` channel-scoped | **max non-null `seo_date`**; nếu channel chưa có full_sync mang `seo_date` → fallback max `seo_date` từ `project` event (áp dụng cả 2 channel) |
| `sent_date/by` | `seo_confirmations` | ưu tiên row cùng channel + `source = full_sync`; fallback row `channel = NULL` (cùng source ưu tiên); `by` = owner của `source_event_id` |
| `confirmed_date` | `seo_confirmations` | tương tự `sent_date`; lấy `confirmed_date` non-null mới nhất |
| `latest_snapshot_id` | `seo_ranking_snapshots` | `checked_date` max, tie-break `id` max |
| `previous_snapshot_id` | `seo_ranking_snapshots` | `checked_date` **strictly less** than latest, tie-break `id` max |
| `last_raw_event_id` | processed | event vừa xử lý |

`confirmed_by` giữ `null` như code hiện tại; không thêm cột.

### 6.1. Chống race condition

```sql
INSERT INTO project_seo_current (...)
VALUES (...)
ON CONFLICT (project_id, channel)
DO UPDATE SET ...
WHERE project_seo_current.last_raw_event_id < EXCLUDED.last_raw_event_id;
```

- So sánh `raw_event_id` (arrival order) là đủ: id serial tăng theo thứ tự insert.
- Không dùng `event_at` để chặn: event mới có thể mang `checked_date` cũ (map trễ 172 ngày) và vẫn phải ghi.
- Backfill replay event cũ luôn có id nhỏ hơn → tự động bị chặn.

### 6.2. Thứ tự xử lý

- Event mới: xử lý ngay khi nhận.
- Backfill: đọc theo `id` tăng dần; kết quả cuối cùng của `rebuild-gold` phải giống nhau ở lần chạy thứ 2 (deterministic).
- Job lock theo `project_id + channel`; web/map chạy song song được.

### 6.3. Tập channel của project

- Suy từ event đã quan sát trong Silver (`SELECT DISTINCT channel`), **không** từ `projects.package` hiện tại.
- Lý do: package đổi theo thời gian; dùng config hiện tại làm `rebuild-gold` không deterministic.
- Project chỉ có confirmation `channel = NULL` → áp dụng cho mọi channel đã quan sát.

---

## 7. Live process admin và client

### 7.1. Tầng dùng chung

| File / class | Việc cần làm |
|---|---|
| `LiveProcessSeoStatsBuilder` | Nhận `SeoChannelState` cho web/map; bỏ `SeoLiveProcessData` và `json_decode` |
| `LiveProcessSeoRankingBuilder` | Nhận snapshot items từ Silver; giữ logic `change`, top 3/5/10, delta, `not_found`, `unchecked` |
| `LiveProcessSeoReportBuilder` | Nhận `seo_reports` đã chuẩn hóa; bỏ merge full_sync/report_created và suy channel runtime |
| `SeoLiveProcessData` | Bỏ sau khi switch xong, hoặc giữ cho legacy flag |
| `ClientSeoChannels` | Thay `SeoLiveProcessData` bằng `SeoChannelState` |

Read service dùng chung:

```text
SeoLiveProcessReader
  getChannelStates(projectId): array{web, map}
  getLatestSnapshotItems(projectId, channel): Collection
  getPreviousSnapshotItems(projectId, channel): Collection
  getReports(projectId, channel): Collection
  getKeywordTotal(projectId, channel): int
```

### 7.2. Admin — `ProjectLiveProcessService`

Hiện tại:

```php
$seoEvents = $repo->getSeoMilestoneEvents($project->id);
$seoData = SeoLiveProcessData::fromSupplementalEvents(
    $repo->getSeoLiveProcessSupplementalEvents($project->id)
);
$usersById = $repo->getUsersKeyedById([...seoEvents->pluck('seo_id'), $seoData->latestFullSync?->seo_id]);
```

Sau khi switch:

```php
$seoState = $this->seoLiveProcessReader->getChannelStates($project->id);
$usersById = $repo->getUsersKeyedById([
    ...$seoState->completedByIds(),
    $liveTask?->completed_by_user_id,
]);
```

Sau đó truyền `$seoState` vào `LiveProcessSeoStatsBuilder`.

### 7.3. Client — `ClientProjectLiveProcessService`

- `buildClientSeoChannels()`: bỏ 3 query event thô; dùng `SeoLiveProcessReader`.
- `clientSeoStats()`: giữ shape, đổi nguồn.
- `clientSeoChannel()`: stage completed lấy từ `SeoChannelState`.
- `clientSeoOverviewChannel()`: `top`/`delta`/`last_check` tính từ 2 snapshot items (giữ `buildTopCount`).
- `ClientSeoChannels` DTO: bỏ `SeoLiveProcessData`, thay bằng state.

### 7.4. Report read semantics

- `getReports(projectId, channel)` trả report có `channel = channel` **hoặc** `channel IS NULL`.
- Thứ tự: `created_date` asc, sort ổn định theo `id`.
- Estimate milestone giữ nguyên logic hiện tại: `SEO_REPORT_MILESTONE_DAYS = [185, 365, 450]`, interval 185 ngày, max delivered `milestone:N`.
- Report list là **union lịch sử**, không phải window "full_sync mới nhất + event sau". Đây là behavior change có chủ đích (mục 8).

### 7.5. Repository / contract

`ProjectLiveProcessRepository` thêm:

```php
getSeoChannelStates(int $projectId): array
getLatestSeoSnapshotItems(int $projectId, string $channel): Collection
getPreviousSeoSnapshotItems(int $projectId, string $channel): Collection
getSeoReports(int $projectId, string $channel): Collection
```

Xoá ngay (không có call site):

- `getLatestSeoFullSync`
- `getLatestSeoRankingEvents`
- `getLatestSeoFullSyncRankings`

Xoá sau khi switch:

- `getSeoMilestoneEvents`
- `getSeoKeywordListEvents`
- `getSeoLiveProcessSupplementalEvents`

`ClientProjectLiveProcessRepository` đang kế thừa admin repository, nên dùng lại method mới; interface client bỏ 3 method raw event.

### 7.6. Field Gold cần để giữ response

| Field Gold | Dùng cho |
|---|---|
| `keyword_total` | `keywords_total` (admin/client) |
| `keyword_created_at` | milestone `create_keyword` |
| `keyword_created_by` | `completed_by` của `create_keyword` |
| `seo_start_date` | milestone `seo_start` |
| `seo_start_by` | `completed_by` của `seo_start` |
| `sent_date` | milestone `send_to_customer` |
| `sent_by` | `completed_by` của `send_to_customer` |
| `confirmed_date` | milestone `keyword_confirmed` |
| `latest_snapshot_id` / `previous_snapshot_id` | ranking summary, top N, delta, per-keyword `change` |

---

## 8. Behavior sẽ thay đổi

| Behavior | Hiện tại | Sau khi dùng Gold | Ảnh hưởng |
|---|---|---|---|
| `seo_start` | Event `project` **đầu tiên** có `seo_date`; fallback full_sync mới nhất toàn project | Max non-null `seo_date` của **full_sync channel-scoped**; fallback project event | 370 project có >1 `seo_date` có thể đổi |
| `sent/confirmed` | First `keyword_confirm` toàn project; fallback full_sync mới nhất | Ưu tiên confirmation **channel-scoped** từ `full_sync`; fallback row `channel = NULL` | 165 project nhiều `keyword_confirm` có thể đổi |
| `keyword_total` | Latest non-empty list **theo id** (cả `keywords` lẫn `full_sync`) | Giữ semantics, nhưng đọc từ list event id trong Silver | Phải giữ đúng thứ tự id, không dùng `event_at` |
| Report channel | `channelsOf()` bỏ qua `data.channel` top-level; có `first_top` | Đọc thêm `data.channel`; vẫn có `first_top` | Vài report đổi channel |
| Report list | Newest full_sync per channel + report_created sau nó | Union toàn bộ report của channel + report `NULL` | Báo cáo cũ bị tool bỏ khỏi snapshot vẫn hiện |
| Ranking delta | So latest ranking event với full_sync; same `checked_date` có thể so 2 lần đo cùng ngày | Previous = snapshot có `checked_date` strictly less | Delta cùng ngày không còn nhiễu |
| `seo_id = 0` | Hiện owner null | Chuẩn hóa `0 → null` từ parser | Không đổi UI |

Đây là **behavior change có chủ đích**, không phải bug. Phải có test và thông báo nếu client đang thấy số cũ.

### 8.1. Test hiện tại sẽ flip expectation

- `it_keeps_the_project_event_seo_start_over_the_latest_full_sync` (full_sync giờ thắng project event).
- `it_keeps_the_keyword_confirm_event_dates_over_the_latest_full_sync` (full_sync channel-scoped thắng).

Các test còn lại giữ nguyên expectation:

- `it_reads_the_seo_start_from_the_latest_full_sync_without_a_project_event`
- `it_reads_the_client_confirm_dates_from_the_latest_full_sync_without_a_keyword_confirm_event`
- `it_returns_report_created_events_when_no_full_sync_exists`
- `it_returns_the_same_seo_reports_on_each_channel_ranking_block`
- `it_puts_a_seo_report_on_the_channel_of_the_sync_that_carried_it`
- `it_keeps_separate_report_pdfs_per_seo_channel_on_admin_and_client`
- `it_counts_the_client_seo_keywords_from_a_keyword_event_newer_than_the_full_sync`
- `it_keeps_a_channel_keyword_total_when_a_newer_full_sync_only_has_the_other_channel`
- `it_keeps_each_channel_keyword_total_from_its_own_latest_full_sync`

---

## 9. Backfill và verify

### 9.1. Command

```bash
php artisan seo:rebuild-silver --chunk=500
php artisan seo:rebuild-silver --from-id=1 --to-id=47675 --chunk=500
php artisan seo:rebuild-gold
php artisan seo:rebuild-gold --project=2355
php artisan seo:parse-pending --limit=1000
php artisan seo:reparse --raw-event-id=123
php artisan seo:compare-live-process --projects=20-50
```

### 9.2. Thứ tự

1. Chạy `rebuild-silver` đến hết backlog.
2. Chạy `rebuild-gold`.
3. Bật parser live với watermark = max `raw_event_id` đã parse.
4. `seo:parse-pending` định kỳ để bắt event đến trong lúc shadow.

Không dùng `--to-id` cố định làm bước cuối: event đến sau snapshot sẽ bị bỏ.

### 9.3. Verify

Không dùng số tuyệt đối làm pass/fail; dùng invariant:

| Kiểm tra | Kỳ vọng |
|---|---|
| `seo_processed_events` | 1-1 với `seo_sync_events` (trừ event mới chưa kịp parse) |
| `seo_ranking_snapshots` | Không có 2 snapshot cùng `source_event_id`; snapshot có `checked_date` not null |
| `seo_ranking_items` | Không có duplicate `(snapshot_id, keyword_normalized)` |
| `seo_reports` | Không có duplicate theo identity `(project, channel, cycle, created_date)` |
| `seo_confirmations` | 1 row / `(project, channel, source)` |
| `project_seo_current` | 1 row / `(project_id, channel)`; `latest_snapshot_id` null hoặc tồn tại |
| `parse_status` | `failed` + `quarantined` phải có danh sách và lý do |
| Rebuild lần 2 | Cùng kết quả (deterministic) |

Số tham khảo từ snapshot cũ (chỉ để ước lượng dung lượng): ~41.282 snapshot thô (24.445 `ranking` + 16.837 `full_sync` có rankings), ~168.711 item thô, ~4.881 report row trong `full_sync` + 443 `report_created`, ~11.518 cặp keyword. Con số thực tế sau dedupe sẽ thấp hơn.

---

## 10. Rollout

| Phase | Việc | Điều kiện qua phase |
|---|---|---|
| -1 | Sửa mirror PDF + hash loại `pdf_url` | Test: full_sync có report trùng → cùng `data_hash`; không còn upload lại PDF cũ |
| 0 | Migrations + models + DTO | Validator pass; migrate rollback được |
| 1 | Parser job + handlers | Test payload thật pass; malformed payload fail mềm |
| 2 | Backfill toàn bộ Bronze | Invariant mục 9.3 pass; rebuild lần 2 giống lần 1 |
| 3 | Shadow read admin/client | `unexpected diff = 0`; expected diff nằm trong allowlist |
| 4 | Switch admin | Admin live-process ổn định |
| 5 | Switch client | Client SEO/overview ổn định |
| 6 | Cleanup legacy | Xoá `SeoLiveProcessData`, method raw event |

Feature flag:

```text
SEO_LIVE_PROCESS_SOURCE=legacy|gold
```

- Admin switch trước, client sau.
- Rollback bằng flag, không revert code.
- Giữ legacy 1–2 sprint.

Shadow diff:

- Expected diff: danh sách project đổi `seo_start` (370), dual-owner (9), nhiều `keyword_confirm` (165), report đổi channel.
- Unexpected diff: mọi field khác phải bằng 0.
- Không dùng ngưỡng "< 1%" chung vì thay đổi chủ đích lớn hơn 1%.

---

## 11. Test bắt buộc

### 11.1. Parser / Silver

- [ ] `full_sync` giống hệt nhưng đổi `seo_id` → envelope đổi, không tạo duplicate ranking.
- [ ] `full_sync` có report, `pdf_url` đổi nhưng `cycle`/`created_date` giữ → `data_hash` giống, `parse_status = noop`.
- [ ] `full_sync` rỗng (5 key, không keyword/ranking) → không đổi `keyword_total`.
- [ ] `full_sync` chỉ có web → không đụng `keyword_total` map.
- [ ] `keywords` event mới rút gọn list → `keyword_total` giảm đúng (parity test 2756).
- [ ] Keyword `"Nail spa near me"` và `"nail spa near me"` → cùng normalized key.
- [ ] `ranking` rows thiếu `checked_date` → không tạo snapshot; không làm live process 500.
- [ ] `full_sync` chứa cả web và map → `quarantined`, không ghi Silver.
- [ ] `keyword_confirm` channel NULL không ghi đè confirmation channel-scoped.
- [ ] `seo_date` null ở full_sync mới nhất → Gold giữ ngày cũ.
- [ ] Backfill event cũ sau event mới → không ghi đè Gold (guard `raw_event_id`).
- [ ] `rebuild-gold` chạy 2 lần → cùng kết quả (kể cả khi package project đổi).

### 11.2. Gold / read

- [ ] Project 2355: web owner 49, map owner 54 → `sent_by`/`seo_start_by` đúng channel.
- [ ] Report cùng PDF cho web và map → 2 row, không conflict unique.
- [ ] Report `channel = NULL` → hiện ở cả `seo_web` và `seo_map`.
- [ ] Report có `data.channel` top-level → đúng channel (bug cũ đã sửa).
- [ ] Report có `first_top.channel` → đúng channel.
- [ ] Same `checked_date` ở `ranking` và `full_sync` → `previous_snapshot` là ngày trước đó, delta không nhiễu.
- [ ] `sent_date` null nhưng `confirmed_date` có → milestone sent null, confirmed có (parity).

### 11.3. Regression

- [ ] 2 job chạy song song cùng project/channel → không race.
- [ ] Malformed `full_sync` thiếu `rankings` → `failed`, live process vẫn trả data cũ.
- [ ] `ProjectLiveProcessApiV2Test` pass sau khi update 2 expectation ở mục 8.1.

---

## 12. Phụ lục — Source audit (2026-12-08)

| File / dòng | Bằng chứng | Hệ quả cho plan |
|---|---|---|
| `app/Services/Seo/SeoSyncService.php:42` | Mirror PDF chạy **trước** insert | Bronze không đảm bảo đủ khi mirror lỗi; hash phải loại `pdf_url` |
| `SeoSyncService.php:47-48` | `seo_date` truy cập trực tiếp; `seo_id = (int) null` → `0` | Parser normalize `0 → null`; chịu được key vắng |
| `SeoSyncService.php:67-69` | Thiếu `project_folder_id` → 400, không lưu event | Bronze không phải audit log đầy đủ |
| `app/Services/OneDrive/OneDriveDriveOperations.php:866-870` | Filename cố định → `conflictBehavior='rename'` | Upload lại tạo `... 1.pdf`, URL mới mỗi lần |
| `app/Utils/DateUtil.php:31-54` | Parse được `d/m/Y` và ISO | Silver có thể normalize date an toàn |
| `Modules/Project/app/Repositories/Eloquent/ProjectLiveProcessRepository.php:263-285` | Milestone select `data->sent_date`, `data->confirmed_date`, `data->keywords` | Gold phải thay 3 nguồn này |
| `...ProjectLiveProcessRepository.php:310, 388, 405` | 3 method SEO **không có call site** | Xoá ở phase 0 |
| `Modules/Project/app/Services/Project/LiveProcess/LiveProcessSeoStatsBuilder.php:34-58` | `keywords` + `full_sync` đều thay total; order by id | `seo_keywords.is_active` không đủ; phải lưu `keyword_total` từ list event |
| `LiveProcessSeoStatsBuilder.php:91-115` | `seo_start`/`sent`/`confirmed` dùng `first()` toàn project + `latestFullSync` | Chuyển per-channel là behavior change, không phải bug fix |
| `LiveProcessSeoStatsBuilder.php:126-133` | `create_keyword` = event `keywords` đầu tiên theo channel | Gold `keyword_created_at/by` giữ rule này |
| `Modules/Project/app/Services/Project/LiveProcess/LiveProcessSeoReportBuilder.php:37-74` | Report = newest full_sync per channel + report_created sau id | Silver union sẽ đổi semantics |
| `LiveProcessSeoReportBuilder.php:99-122` | `channelsOf()` đọc keywords/rankings/**first_top** | Plan v1 thiếu `first_top` |
| `LiveProcessSeoReportBuilder.php:158-187` | Estimate cần **toàn bộ** cycle report | Gold `latest_report_*` không đủ để tính estimate |
| `Modules/Project/app/Services/Project/LiveProcess/Client/ClientProjectLiveProcessService.php:659-694` | Client gọi 3 query thô + `keywordTotals` | Thay bằng reader |
| `...ClientProjectLiveProcessService.php:738-754` | Overview chỉ cần top count + delta + last_check | Không cần precompute toàn bộ metric |
| `Modules/Project/app/Services/Project/LiveProcess/ProjectLiveProcessService.php:56-59` | Milestone `[185,365,450]`, interval 185 | Giữ nguyên; không đổi estimate |
| `Modules/Project/tests/Feature/Http/ProjectLiveProcessApiV2Test.php:2756` | `keywords` event mới thay total | Parity rule mục 4.5 |
| `...ProjectLiveProcessApiV2Test.php:1383` | `project` event thắng full_sync cho `seo_start` | Test sẽ flip |
| `...ProjectLiveProcessApiV2Test.php:1397, 1423` | Report không channel hiện ở cả 2 channel | Reader phải expand NULL |
| `Modules/Project/app/Http/Resources/Project/ProjectN8nDetailResource.php` + `ProjectInfoResource` | MPM đẩy 1 `seo` owner sang SEO tool | Event là source of truth cho owner per-channel |

---

## 13. Open questions

### 13.1. Với SEO team

1. Có thể thêm `channel` vào `keyword_confirm` và `project` không? Nếu có, bỏ được phần lớn logic suy luận.
2. `report_created` có luôn gửi `channel` top-level không?
3. Khi project có 2 owner, `keyword_confirm` là mỗi người gửi riêng hay một người gửi cho cả 2 channel?
4. Có cần giữ lịch sử owner channel trên UI không, hay chỉ owner hiện tại?
5. `full_sync` có thể bỏ report khỏi snapshot không? (quyết định union vs window ở mục 7.4)

### 13.2. Nội bộ

1. Migration đặt ở `mpm-db` (schema owner) hay `customer-macusa/database/migrations`? Cần chốt trước phase 0.
2. Ai sở hữu fix mirror PDF (mục 5.4)? Nên là PR `fix` riêng trước khi merge Gold.
3. Chấp nhận report list union (mục 7.4) hay giữ window parity? Nếu giữ window, Silver cần thêm `source_sync_event_id` cho report.
4. Chấp nhận `previous_snapshot` strictly-less-date (mục 6) hay muốn so cả 2 lần đo cùng ngày?

---

## 14. Definition of Done

- [ ] Event mới được parse trong vòng 1 phút.
- [ ] `parse_status = failed` < 1%, có retry, `parse_error` và command `seo:reparse`.
- [ ] Không còn `json_decode(data)` trong read path live-process/client.
- [ ] Gold phục vụ đủ 2 channel, `*_by` đúng channel.
- [ ] Backfill 47.675 event chạy lại được nhiều lần, deterministic, không duplicate.
- [ ] `data_hash` dedupe được cả event có report (sau khi loại `pdf_url`).
- [ ] Admin/client response khớp legacy trên mọi field ngoài allowlist expected diff.
- [ ] Có command/dashboard: event chưa parse, parse fail, quarantine, Gold lag.
- [ ] Feature flag rollback được không cần revert code.
