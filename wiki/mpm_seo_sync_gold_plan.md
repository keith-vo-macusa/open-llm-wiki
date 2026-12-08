---
id: mpm_seo_sync_gold_plan
title: "MPM SEO Sync — Phương án chuẩn hóa Silver/Gold và live process"
type: decision
status: draft
tags: [mpm, seo, backend, database, silver, gold, live-process, n8n, dual-owner]
last_updated: 2026-12-08
---

# MPM SEO Sync — Phương án chuẩn hóa Silver/Gold và live process

> **Trạng thái:** phương án đã chốt, chưa implement.
> **Nguồn:** `seo_sync_events` local snapshot 47.675 dòng (dừng 2026-12-04 12:13) và source `E:\www\customer-macusa`.
>
> Tài liệu liên quan: [Phân tích seo_sync_events](./mpm_seo_sync_events_analysis.md), [MPM Backend — Kiến trúc Laravel modular monolith](./mpm_backend_architecture.md), [MPM Domain Model](./mpm_domain_model.md), [MPM API v2 Reference](./mpm_api_v2_reference.md).

---

## 1. Quyết định chốt

| Hạng mục | Chốt |
|---|---|
| Kiến trúc | Bronze → parser → Silver → Gold |
| Bronze | Giữ nguyên `seo_sync_events`, append-only, không sửa |
| Trigger | Mỗi `POST /seo/sync` insert Bronze, dispatch job `afterCommit()` |
| Số bảng mới | **7 bảng** |
| Owner | **Per-channel** (`web` / `map`), không dùng `projects.seo_id` |
| Read path | Admin/client đọc Gold + một số bảng Silver (ranking items, reports) |
| API contract | **Không đổi** response shape, route, resource, FE |
| Backfill | Replay idempotent từ Bronze, chạy được nhiều lần |
| Legacy | Giữ code cũ sau feature flag để rollback |

### 1.1. Những gì không làm ở phase này

- Không tạo bảng lịch sử `seo_channel_owners`; owner hiện tại nằm trong Gold, lịch sử nằm trong Bronze.
- Không tạo `seo_project_changes`; `project` event chỉ audit trong Bronze.
- Không tạo `seo_first_top`; backend hiện tại chưa đọc standalone `first_top`.
- Không tạo `seo_report_keywords`; UI hiện tại chưa dùng.
- Không đổi payload n8n ngay. Nếu SEO team thêm `channel` vào `keyword_confirm`/`project` thì làm phase sau.
- Không đổi controller, route, resource, FE.

---

## 2. Schema

### 2.1. Sơ đồ quan hệ

```mermaid
erDiagram
    PROJECTS ||--o{ SEO_SYNC_EVENTS : "raw"
    SEO_SYNC_EVENTS ||--|| SEO_PROCESSED_EVENTS : "parse 1-1"
    SEO_PROCESSED_EVENTS ||--o{ SEO_RANKING_SNAPSHOTS : "tạo"
    SEO_RANKING_SNAPSHOTS ||--o{ SEO_RANKING_ITEMS : "chứa"
    PROJECTS ||--o{ SEO_KEYWORDS : "có"
    PROJECTS ||--o{ SEO_REPORTS : "có"
    PROJECTS ||--o{ SEO_CONFIRMATIONS : "có"
    PROJECTS ||--o{ PROJECT_SEO_CURRENT : "current"

    SEO_PROCESSED_EVENTS {
        bigint raw_event_id PK
        bigint project_id FK
        varchar action
        varchar channel
        timestamp event_at
        varchar payload_hash
        varchar data_hash
        boolean is_noop
        varchar parse_status
        text parse_error
    }

    SEO_KEYWORDS {
        bigint id PK
        bigint project_id FK
        varchar channel
        varchar keyword
        varchar keyword_normalized
        timestamp first_seen_at
        timestamp last_seen_event_at
        boolean is_active
    }

    SEO_RANKING_SNAPSHOTS {
        bigint id PK
        bigint project_id FK
        varchar channel
        date checked_date
        bigint source_event_id FK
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
        boolean channel_inferred
        varchar cycle
        varchar label
        text pdf_url
        date created_date
    }

    SEO_CONFIRMATIONS {
        bigint id PK
        bigint project_id FK
        varchar channel
        varchar status
        date sent_date
        date confirmed_date
        varchar source
    }

    PROJECT_SEO_CURRENT {
        bigint id PK
        bigint project_id FK
        varchar channel
        bigint owner_id
        int keyword_total
        timestamp keyword_created_at
        bigint keyword_created_by
        date seo_start_date
        bigint seo_start_by
        date sent_date
        bigint sent_by
        date confirmed_date
        int top3
        int top5
        int top10
        numeric avg_position
        numeric avg_rank
        numeric avg_solv
        timestamp last_event_at
    }
```

### 2.2. Danh sách bảng và constraint

| Bảng | Field chính | Constraint / index |
|---|---|---|
| `seo_processed_events` | `raw_event_id`, `project_id`, `action`, `channel`, `event_at`, `payload_hash`, `data_hash`, `is_noop`, `parse_status`, `parse_error` | PK `raw_event_id`; index `(project_id, action, data_hash)` |
| `seo_keywords` | `project_id`, `channel`, `keyword`, `keyword_normalized`, `first_seen_at`, `last_seen_event_at`, `is_active` | unique `(project_id, channel, keyword_normalized)` |
| `seo_ranking_snapshots` | `project_id`, `channel`, `checked_date`, `source_event_id` | unique `source_event_id`; index `(project_id, channel, checked_date)` |
| `seo_ranking_items` | `snapshot_id`, `keyword`, `keyword_normalized`, `position`, `avg_rank`, `solv_pct`, `state` | unique `(snapshot_id, keyword_normalized)` |
| `seo_reports` | `project_id`, `channel`, `channel_inferred`, `cycle`, `label`, `pdf_url`, `created_date` | unique expression `(project_id, COALESCE(channel,'none'), cycle, pdf_url)` |
| `seo_confirmations` | `project_id`, `channel`, `status`, `sent_date`, `confirmed_date`, `source` | index `(project_id, channel, source, confirmed_date)` |
| `project_seo_current` | `project_id`, `channel`, `owner_id`, `keyword_total`, `keyword_created_at/by`, `seo_start_date/by`, `sent_date/by`, `confirmed_date`, ranking summary, report mới nhất, `last_event_at/id` | unique `(project_id, channel)`; dùng `id` surrogate PK để thuận Eloquent |

---

## 3. Luồng xử lý request

```text
POST /api/v1/external/n8n/seo/sync
  → INSERT seo_sync_events
  → dispatch ParseSeoSyncEvent(raw_event_id)->afterCommit()
       → derive action / channel / event_at / owner
       → upsert seo_processed_events
       → nếu data_hash không đổi: chỉ update envelope, bỏ qua Silver
       → route handler theo action
       → upsert Silver
       → refresh project_seo_current(project_id, channel)
```

### 3.1. Job

- Tên: `ParseSeoSyncEvent`.
- Async, retry 3 lần, backoff tăng dần.
- Lock theo `project_id + channel` để tránh race.
- Lỗi: lưu `parse_status = failed`, `parse_error`; Bronze vẫn còn.
- Có command retry theo `raw_event_id`.

### 3.2. Handler map

| Action | Handler | Ghi bảng |
|---|---|---|
| `full_sync` | `FullSyncHandler` | processed, keywords, ranking snapshots/items, reports, confirmations |
| `ranking` | `RankingHandler` | processed, ranking snapshots/items |
| `keywords` | `KeywordsHandler` | processed, keywords |
| `keyword_confirm` | `KeywordConfirmHandler` | processed, confirmations |
| `report_created` | `ReportCreatedHandler` | processed, reports |
| `project` | `ProjectChangeHandler` | chỉ processed; audit trong Bronze |
| `first_top` | `FirstTopHandler` | chỉ processed; chưa có UI |

---

## 4. Rule parse từng action

### 4.1. `full_sync`

1. Xác định channel:
   - từ `keywords` trước;
   - nếu không có, từ `rankings`;
   - nếu không có, từ `first_top.channel`;
   - nếu vẫn không có → `channel = NULL`, event rỗng.
2. Nếu payload có cả web và map → **quarantine**, không tự tách. Hiện data chỉ có một channel/event.
3. `seo_date`:
   - lưu vào processed event;
   - **không ghi đè Gold nếu null**.
4. `seo_id`:
   - nếu > 0, cập nhật owner channel;
   - nếu 0/null, giữ owner cũ.
5. Keywords:
   - normalize lowercase/trim/collapse spaces;
   - upsert;
   - **chỉ deactivate** keyword không còn trong list khi:
     - event là `full_sync`;
     - channel xác định;
     - list keyword **non-empty**;
     - `last_seen_event_at` của keyword cũ <= `event_at` của full_sync mới.
   - full_sync rỗng → không đụng `is_active`.
6. Rankings:
   - tạo snapshot;
   - `checked_date = max(checked_date)` của các item;
   - tạo items.
7. Reports:
   - upsert report;
   - channel lấy từ event;
   - nếu thiếu, đánh `channel_inferred`.
8. Confirmations:
   - upsert với `source = full_sync`, channel = channel của event.

### 4.2. `ranking`

1. Channel lấy từ rows; nếu có cả web/map → quarantine.
2. Tạo snapshot + items.
3. `event_at = max(checked_date)`, fallback `received_at`.
4. Cập nhật owner channel nếu `seo_id > 0`.

### 4.3. `keywords`

1. Channel lấy từ rows.
2. Upsert keyword, `is_active = true`.
3. **Không** deactivate keyword khác.
4. Cập nhật owner channel nếu `seo_id > 0`.

### 4.4. `keyword_confirm`

1. Channel:
   - nếu payload có `channel` → dùng;
   - nếu không → `NULL`.
2. Lưu `source = keyword_confirm`.
3. Không tự gán channel null cho cả web/map.

### 4.5. `report_created`

1. Channel ưu tiên:
   - `data.channel`;
   - channel trong `keywords`/`rankings` nếu có;
   - full_sync gần nhất cùng project;
   - nếu vẫn không có → `NULL`, `channel_inferred = true`.
2. Lưu `pdf_url` cuối cùng.
3. Unique: `(project_id, COALESCE(channel,'none'), cycle, pdf_url)`.

### 4.6. `project` / `first_top`

- Chỉ ghi `seo_processed_events`.
- Không cập nhật owner/seo_start từ `project` event vì payload không có channel.
- Nếu sau này cần UI first-top, thêm bảng riêng.

### 4.7. Quy tắc `event_at`

| Action | `event_at` |
|---|---|
| `ranking` | max `checked_date` |
| `full_sync` | max `checked_date` của rankings; fallback `received_at` |
| `keywords` | `received_at` |
| `keyword_confirm` | `confirmed_date` → `sent_date` → `received_at` |
| `report_created` | `created_date` |
| `project` | `received_at` |
| `first_top` | `date` |

---

## 5. Hash, dedupe, idempotency

### 5.1. Hash

```text
payload_hash = sha256(project_id + action + seo_date + seo_id + canonical_json(data))
data_hash    = sha256(canonical_json(data))
```

- `payload_hash`: chống trùng toàn event.
- `data_hash`: biết phần SEO data có thay đổi không.
- Nếu `data_hash` giống nhưng `seo_id`/`seo_date` đổi:
  - **vẫn update owner/seo_start trong Gold**;
  - **bỏ qua ghi lại keyword/ranking/report**.

Đây là điểm quan trọng cho dual-owner: đổi owner không kéo theo đổi payload SEO.

### 5.2. `is_noop`

- `is_noop = true` khi `data_hash` trùng với event trước đó cùng `project_id + action + channel`.
- Vẫn cập nhật envelope (`owner_id`, `seo_start_date`) nếu `seo_id`/`seo_date` đổi.
- Không ghi lại Silver.

### 5.3. Canonical JSON

- Sort key, bỏ whitespace, encode UTF-8 nhất quán.
- Nếu không canonical hóa, cùng dữ liệu nhưng key order khác sẽ tạo hash khác.

### 5.4. Index chống trùng

- `seo_processed_events`: index `(project_id, action, data_hash)`.
- `seo_keywords`: unique `(project_id, channel, keyword_normalized)`.
- `seo_ranking_items`: unique `(snapshot_id, keyword_normalized)`.
- `seo_reports`: unique expression với `COALESCE(channel,'none')`.
- `project_seo_current`: unique `(project_id, channel)`.

---

## 6. Rule build Gold

Projection chạy lại toàn bộ row `project_id + channel` từ Silver, không cập nhật kiểu suy diễn rời rạc.

| Field Gold | Nguồn | Rule |
|---|---|---|
| `owner_id` | event channel-scoped gần nhất | `full_sync` / `ranking` / `keywords`, `seo_id > 0`, order by `event_at`, `raw_event_id` |
| `keyword_total` | `seo_keywords` | count `is_active = true` |
| `keyword_created_at/by` | event `keywords` đầu tiên của channel | dùng cho milestone `create_keyword` |
| `seo_start_date/by` | `full_sync` | latest **non-null** `seo_date` của channel; owner tương ứng |
| `latest_snapshot_id` | `seo_ranking_snapshots` | max `checked_date`, tie-break id |
| `top3/5/10`, `not_found` | `seo_ranking_items` | web: state `co_hang`, position <= N |
| `avg_position` | web items | avg position của `co_hang` |
| `avg_rank`, `avg_solv` | map items | avg của `co_hang` |
| `delta_*` | 2 snapshot mới nhất | current - previous |
| `confirmation_*` | `seo_confirmations` | ưu tiên `source = full_sync` cùng channel; fallback `keyword_confirm` nếu channel khớp hoặc project chỉ có 1 channel |
| `sent_by` | event tạo confirmation | `seo_id` của event |
| `latest_report_*` | `seo_reports` | max `created_date`, ưu tiên channel khớp |
| `last_event_at/id` | event vừa xử lý | guard chống ghi đè |

### 6.1. Chống race condition

```sql
INSERT INTO project_seo_current (...)
VALUES (...)
ON CONFLICT (project_id, channel)
DO UPDATE SET ...
WHERE project_seo_current.last_event_at <= EXCLUDED.last_event_at
  AND project_seo_current.last_event_id < EXCLUDED.last_event_id;
```

- So sánh `event_at` trước, `raw_event_id` sau.
- Không dùng `created_at` để so, vì backfill có thể đến sau nhưng event cũ.

### 6.2. Thứ tự xử lý

- Event mới: xử lý ngay khi nhận.
- Backfill: đọc theo `id` để parse, nhưng mọi update Silver/Gold phải guard bằng `event_at`.
- Job lock theo `project_id + channel`; hai channel web/map có thể chạy song song.

---

## 7. Cập nhật live process admin và client

### 7.1. Tầng dùng chung

| File / class | Việc cần làm |
|---|---|
| `LiveProcessSeoStatsBuilder` | Nhận `SeoChannelState` cho web/map; bỏ `SeoLiveProcessData` và `json_decode` |
| `LiveProcessSeoRankingBuilder` | Nhận snapshot items từ Silver; giữ logic `change`, top 3/5/10, delta |
| `LiveProcessSeoReportBuilder` | Nhận `seo_reports` đã chuẩn hóa; bỏ merge full_sync/report_created và suy channel runtime |
| `SeoLiveProcessData` | Bỏ sau khi switch xong, hoặc giữ cho legacy flag |
| `ClientSeoChannels` | Thay `SeoLiveProcessData` bằng `SeoChannelState` / `SeoLiveProcessView` |

Thêm read service dùng chung:

```text
SeoLiveProcessReader
  getChannelStates(projectId): array{web, map}
  getLatestSnapshotItems(projectId, channel): Collection
  getPreviousSnapshotItems(projectId, channel): Collection
  getReports(projectId, channel): Collection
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

Cần đổi thành:

```php
$seoState = $this->seoLiveProcessReader->getChannelStates($project->id);
$usersById = $repo->getUsersKeyedById([
    ...$seoState->ownerIds(),
    ...$seoState->completedByIds(),
    $liveTask?->completed_by_user_id,
]);
```

Sau đó truyền `$seoState` vào `LiveProcessSeoStatsBuilder`.

### 7.3. Client — `ClientProjectLiveProcessService`

Hiện tại `buildClientSeoChannels()` dùng:

- `getSeoMilestoneEvents`
- `getSeoLiveProcessSupplementalEvents`
- `getSeoKeywordListEvents`

Cần đổi thành:

```php
$seoState = $this->seoLiveProcessReader->getChannelStates($project->id);
$keywordTotals = [
    'web' => $seoState->web->keywordTotal,
    'map' => $seoState->map->keywordTotal,
];
```

Các method phải sửa:

| Method | Thay đổi |
|---|---|
| `buildClientSeoChannels()` | Bỏ 3 query event thô; dùng `SeoLiveProcessReader` |
| `clientSeoStats()` | Giữ shape response, chỉ đổi nguồn |
| `clientSeoChannel()` | Stage completed lấy từ `SeoChannelState` |
| `clientSeoOverviewChannel()` | `top`/`delta`/`last_check` lấy từ Gold, không gọi `buildTopCount` trên raw event |
| `ClientSeoChannels` DTO | Bỏ `SeoLiveProcessData`, thay bằng state hiện tại |

### 7.4. Repository / contract

`ProjectLiveProcessRepository` cần thêm:

```php
getSeoChannelStates(int $projectId): array
getLatestSeoSnapshotItems(int $projectId, string $channel): Collection
getPreviousSeoSnapshotItems(int $projectId, string $channel): Collection
getSeoReports(int $projectId, string $channel): Collection
```

Các method cũ deprecate dần:

- `getSeoMilestoneEvents`
- `getSeoKeywordListEvents`
- `getLatestSeoFullSync`
- `getSeoLiveProcessSupplementalEvents`
- `getLatestSeoRankingEvents`
- `getLatestSeoFullSyncRankings`

`ClientProjectLiveProcessRepository` đang kế thừa admin repository, nên dùng lại method mới. Interface client cần bỏ 3 method raw event.

### 7.5. Gold cần field gì để giữ response hiện tại

Live process không chỉ hiển thị owner hiện tại, mà còn hiển thị **ai đã làm milestone**:

| Field Gold | Dùng cho |
|---|---|
| `keyword_created_at` | milestone `create_keyword` |
| `keyword_created_by` | `completed_by` của `create_keyword` |
| `seo_start_date` | milestone `seo_start` |
| `seo_start_by` | `completed_by` của `seo_start` |
| `sent_date` | milestone `send_to_customer` |
| `sent_by` | `completed_by` của `send_to_customer` |
| `confirmed_date` | milestone `keyword_confirmed` |

`confirmed_by` hiện code set `null`, nên không cần.

### 7.6. Behavior sẽ thay đổi

| Behavior | Hiện tại | Sau khi dùng Gold |
|---|---|---|
| `seo_start` | Event `project` đầu tiên có `seo_date` | Latest non-null `full_sync.seo_date` của từng channel |
| `completed_by` | Có thể lấy owner của full_sync mới nhất toàn project | Owner đúng channel web/map |
| `sent/confirmed` | First event `keyword_confirm` toàn project | Ưu tiên confirmation channel-scoped từ `full_sync` |
| `keyword_total` | Scan tất cả event keywords/full_sync | Count `seo_keywords.is_active` |
| Report | Merge full_sync + report_created, suy channel runtime | `seo_reports` đã có channel/inferred |
| Ranking | Merge ranking event + full_sync theo checked_date | Snapshot Silver đã hợp nhất |

Các nhóm bị ảnh hưởng trực tiếp:

- 370 project có nhiều `seo_date` → `seo_start` có thể đổi.
- 9 project dual-owner hiện tại → owner web/map sẽ đổi đúng.
- 165 project có nhiều `keyword_confirm` → sent/confirmed có thể đổi.
- Project có report thiếu channel → report có thể chuyển channel.

Đây là **behavior change có chủ đích**, không phải bug, nhưng phải có test và thông báo nếu client đang thấy số cũ.

### 7.7. Không cần sửa

- `ProjectApiController::liveProcess`
- `PublicApiController::clientSeo`, `liveProcessOverView`
- Routes `api/v2/projects/{id}/live-process`, `api/v2/client/{slug}/seo`, `over-view`
- Response resources, shape JSON
- FE `mpm_fe`
- `servicesBlock`, website stats, digital stats
- Logic `website_live` task

---

## 8. Backfill và verify

### 8.1. Command

```bash
php artisan seo:rebuild-silver --from-id=1 --to-id=47675 --chunk=500
php artisan seo:rebuild-gold
php artisan seo:rebuild-gold --project=2355
```

### 8.2. Thứ tự

- Chạy backfill **trước khi bật parser live** để tránh tranh chấp.
- `rebuild-silver`: đọc raw event theo `id` tăng dần; mọi update phải guard bằng `event_at`.
- `rebuild-gold`: duyệt toàn bộ `project_id + channel`, tính lại từ Silver.
- Có `--dry-run` và `--chunk`.

### 8.3. Verify sau backfill

| Kiểm tra | Kỳ vọng |
|---|---|
| `seo_processed_events` | 47.675 dòng, 1-1 với raw event |
| `seo_ranking_snapshots` | ~41.282 snapshot raw (24.445 ranking + 16.837 full_sync có ranking); ít hơn sau no-op |
| `seo_ranking_items` | ~168.711 row raw (77.853 ranking + 90.858 full_sync); ít hơn sau no-op |
| `seo_reports` | ~4.881 report từ full_sync + report_created unique |
| `seo_keywords` | ~11.518 cặp project/channel/keyword |
| `project_seo_current` | đủ row cho project/channel có SEO data |
| Duplicate Silver | 0 theo unique key |
| Parse failed | 0 hoặc có danh sách rõ |

---

## 9. Rollout

| Phase | Việc | Điều kiện qua phase |
|---|---|---|
| 0 | Migrations + models + DTO | Validator pass, migrate rollback được |
| 1 | Parser job + handlers | Test payload thật pass |
| 2 | Backfill 47.675 event | Count/verify pass |
| 3 | Shadow read admin/client | Diff < 1% trên 20–50 project mẫu |
| 4 | Switch admin | Admin live-process ổn định |
| 5 | Switch client | Client SEO/overview ổn định |
| 6 | Cleanup legacy | Xóa `SeoLiveProcessData`, method raw event |

Feature flag:

```text
SEO_LIVE_PROCESS_SOURCE=legacy|gold
```

- Admin switch trước, client sau.
- Rollback bằng flag, không cần revert code.
- Giữ legacy 1–2 sprint.

---

## 10. Test bắt buộc

- [ ] Project 2355: web owner 49, map owner 54 → Gold có 2 row đúng owner.
- [ ] Full_sync giống hệt nhưng đổi `seo_id` → owner đổi, không tạo duplicate ranking.
- [ ] Full_sync rỗng → không deactivate keyword.
- [ ] Full_sync chỉ có web → không đụng keyword map.
- [ ] Keyword `"Nail spa near me"` và `"nail spa near me"` → cùng normalized key.
- [ ] Report cùng PDF cho web và map → tạo 2 row, không conflict unique.
- [ ] `keyword_confirm` channel NULL không ghi đè confirmation channel-scoped.
- [ ] `seo_date` null ở full_sync mới nhất → Gold giữ ngày cũ.
- [ ] Backfill event cũ sau event mới → không ghi đè Gold.
- [ ] 2 job chạy song song cùng project/channel → không race.
- [ ] Existing `ProjectLiveProcessApiV2Test` vẫn pass sau khi update expectation.

---

## 11. Definition of Done

- [ ] Event mới được parse trong vòng 1 phút.
- [ ] Parse failure < 1%, có retry và log.
- [ ] Không còn `json_decode(data)` trong read path của live-process/client.
- [ ] Gold phục vụ đủ 2 channel, owner riêng biệt.
- [ ] Backfill 47.675 event chạy lại được nhiều lần, không duplicate.
- [ ] Admin/client response khớp legacy trên tập mẫu trước khi switch.
- [ ] Có command/dashboard kiểm tra: event chưa parse, parse fail, Gold lag.

---

## 12. Cần chốt với SEO team

1. Có thể thêm `channel` vào payload `keyword_confirm` và `project` không?
   - Nếu có, bỏ được phần lớn logic suy luận channel.
2. `report_created` có luôn gửi `channel` không?
3. Khi một project có 2 owner, `keyword_confirm` là mỗi người gửi riêng hay một người gửi cho cả 2 channel?
4. Có cần giữ lịch sử owner channel trên UI không, hay chỉ cần owner hiện tại?

Nếu chốt được 4 điểm này, plan có thể giảm thêm vài field/bảng mà vẫn đúng.
