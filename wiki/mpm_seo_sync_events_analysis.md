---
id: mpm_seo_sync_events_analysis
title: "MPM SEO Sync Events — Phân tích dữ liệu và luồng backend"
type: research
status: verified
tags: [mpm, seo, database, backend, n8n, event-log, ranking, report]
last_updated: 2026-12-08
---

# MPM SEO Sync Events — Phân tích dữ liệu và luồng backend

> **Nguồn:** PostgreSQL local `mpm_db` (snapshot dừng ở 2026-12-04 12:13) và source `E:\www\customer-macusa`.
> Bảng `seo_sync_events` được tạo bởi migration trong `E:\www\mpm-db`; logic ghi/đọc thật nằm ở backend `customer-macusa`.
>
> Tài liệu liên quan: [MPM Backend — Kiến trúc Laravel modular monolith](./mpm_backend_architecture.md), [MPM Domain Model](./mpm_domain_model.md), [MPM API v2 Reference](./mpm_api_v2_reference.md), [MPM System Overview](./mpm_system_overview.md), [Phương án chuẩn hóa Silver/Gold](./mpm_seo_sync_gold_plan.md).

---

## 1. Tóm tắt điều hành

- `seo_sync_events` là **event log append-only** cho vòng đời SEO, không phải bảng dữ liệu chuẩn hóa. Mỗi lần SEO tool/n8n gọi API là một dòng mới; không có update, upsert hay idempotency.
- Tại thời điểm khảo sát: **47.675 dòng**, **40 MB** (33 MB là JSON `data`), **2.188 project**, **7 loại action**, ingest từ 14/10/2026 đến 04/12/2026.
- `full_sync` không phải "sync toàn bộ": mỗi event chỉ chứa **một channel** (web hoặc map), gồm 5 khối `keyword_confirm`, `keywords`, `rankings`, `reports`, `first_top`.
- Backend MPM **chỉ ghi log và đọc/tổng hợp khi gọi API**; không apply các thay đổi `project` (status, package, name, seo_owner) vào bảng `projects`.
- Có hai luồng tích hợp: SEO tool → MPM qua `POST /api/v1/external/n8n/seo/sync`; MPM → SEO tool qua command `app:sync-project-seo-webhook` chạy mỗi 5 phút ở production.
- Chất lượng dữ liệu: coverage project đang Doing tốt (1.517/1.539 project được sync trong batch gần nhất), nhưng **25,6% volume full_sync là project không còn Doing**, **34,1% payload full_sync bị trùng**, và nhiều report cycle/date format không đồng nhất.

---

## 2. Phạm vi và nguồn dữ liệu

### 2.1 Kết nối

| Hạng mục | Giá trị |
|---|---|
| Database | PostgreSQL 18.4 local, `mpm_db` |
| Host | `127.0.0.1:5432` |
| Bảng | `public.seo_sync_events` |
| Migration | `E:\www\mpm-db\database\migrations\2026_10_06_142900_create_seo_sync_events_table.php` |
| Backend xử lý | `E:\www\customer-macusa` |
| Frontend gọi API | `E:\www\mpm_fe`, `NEXT_PUBLIC_API_URL=http://customer-macusa.test/api/v2` |

`E:\www\mpm-db\.env` đang trỏ staging (`207.148.0.190/mpm_db_stagging`). Bản local dùng `.env` của `customer-macusa` trỏ `127.0.0.1/mpm_db`.

### 2.2 Caveat về snapshot

Dòng mới nhất có `created_at = 2026-12-04 12:13:39`, trong khi thời điểm kiểm tra là 08/12/2026. Batch full_sync lớn thường chạy tối thứ Sáu (17–20h), nên việc thiếu batch 04/12 nhiều khả năng do **DB local là bản restore/dump**, không phải job đang dừng. Không dùng snapshot này để kết luận freshness hiện tại của production.

### 2.3 Quy mô

| Chỉ số | Giá trị |
|---|---:|
| Tổng số dòng | 47.675 |
| Kích thước bảng | 40 MB |
| Kích thước payload JSON | 33 MB |
| Kích thước index | 1,9 MB |
| Số project có event | 2.188 / 4.140 project |
| Số action | 7 |
| `updated_at` khác `created_at` | 0 dòng |

Bảng là append-only: 100% dòng có `updated_at = created_at`.

---

## 3. Kiến trúc tích hợp SEO

```text
SEO tool / n8n
  └─ POST /api/v1/external/n8n/seo/sync
       Header: x-n8n-token
       Body: { project: { mpm_id, seo_date, seo_owner: { id } }, action, data }
         └─ SyncSeoRequest → N8nSeoSyncController → SeoSyncService
              ├─ Tìm Project theo mpm_id
              ├─ Mirror PDF báo cáo lên OneDrive/<project>/SEO (nếu có report)
              └─ INSERT seo_sync_events (append-only)

MPM API
  ├─ GET /api/v2/projects/{id}/live-process        (auth:api)  → admin
  └─ GET /api/v2/client/{slug}/seo                 (public)    → client portal
  └─ GET /api/v2/client/{slug}/over-view           (public)    → client portal
       └─ Đọc event → build milestone/ranking/report on read

MPM → SEO tool
  └─ app:sync-project-seo-webhook (mỗi 5 phút, production)
       └─ POST ProjectN8nDetailResource sang https://macusa-seoteam.com/projects/webhook/data
```

Đây là tích hợp **hai chiều**: MPM là nguồn thông tin project (name, package, location, web, social); SEO tool là nguồn dữ liệu thực thi SEO (keyword, ranking, report, confirm).

---

## 4. Mô hình bảng `seo_sync_events`

### 4.1 Cấu trúc

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint | PK |
| `project_id` | bigint | FK `projects.id`, `ON DELETE CASCADE` |
| `seo_date` | date, nullable | **Ngày bắt đầu SEO**, không phải ngày event |
| `seo_id` | bigint, nullable | Owner SEO từ payload; **không FK**, có index |
| `action` | varchar(255) | 1 trong 7 enum |
| `data` | json | Payload theo action |
| `created_at` | timestamp | **Thời điểm ingest** |
| `updated_at` | timestamp | Luôn bằng `created_at` |

Index:

- `seo_sync_events_pkey` — `(id)`
- `seo_sync_events_project_id_action_index` — `(project_id, action)`
- `seo_sync_events_seo_id_index` — `(seo_id)`

Không có unique constraint, không có cột `event_at`, không có trạng thái xử lý.

### 4.2 Ý nghĩa các cột dễ nhầm

- **`created_at`** là lúc backend nhận event. Muốn biết ngày check/send/report thật phải parse JSON (`checked_date`, `sent_date`, `created_date`, `first_top.date`).
- **`seo_date`** là ngày bắt đầu SEO của project, được gửi kèm ở **mọi** action. Vì vậy có những dòng `seo_date` từ 2021 dù ingestion diễn ra 2026; đó là dữ liệu lịch sử, không phải lỗi.
- **`seo_id`** là owner bên SEO tool, không phải `projects.seo_id`. Trên thực tế `projects.seo_id` gần như không dùng: chỉ **1/4.140** project có giá trị.

### 4.3 Enum action

| Action | Ý nghĩa |
|---|---|
| `full_sync` | Snapshot đầy đủ của một channel (web hoặc map) |
| `project` | Audit thay đổi project bên SEO tool |
| `keywords` | Tạo danh sách keyword ban đầu |
| `keyword_confirm` | Gửi keyword / khách confirm |
| `ranking` | Snapshot ranking của một channel |
| `report_created` | Báo cáo mới được tạo |
| `first_top` | Lần đầu project vào top |

---

## 5. Dữ liệu hiện có

### 5.1 Phân bố action

| Action | Số dòng | % | Số project | Vai trò |
|---|---:|---:|---:|---|
| `ranking` | 24.445 | 51,3% | 1.414 | Snapshot ranking web/map |
| `full_sync` | 18.831 | 39,5% | 2.188 | Snapshot đầy đủ của một channel |
| `keyword_confirm` | 1.843 | 3,9% | 1.646 | Gửi / khách confirm keyword |
| `project` | 1.675 | 3,5% | 1.115 | Audit thay đổi project |
| `report_created` | 443 | 0,9% | 370 | Báo cáo mới |
| `keywords` | 274 | 0,6% | 204 | Tạo danh sách keyword |
| `first_top` | 164 | 0,3% | 164 | Lần đầu vào top |

### 5.2 Coverage project

- 4.140 project tổng; **2.205 project đang có package SEO** (web hoặc map), trong đó **1.539 đang Doing**.
- **2.014 project SEO có event**; **174 project không còn SEO** nhưng vẫn còn lịch sử; **191 project SEO chưa có event** (chủ yếu cancelled/new/hold).
- Batch lớn gần nhất trong snapshot (27/11): **1.934 project**, 1.960 event `full_sync`.
  - 1.517 project Doing có SEO;
  - 297 cancelled;
  - 187 hold;
  - 8 new;
  - 3 done.
- **495/1.934 project (25,6%) không còn Doing** nhưng vẫn được full_sync.
- 20 project Doing có package SEO nhưng chưa từng có `full_sync` (trong đó có project test); 2 project Doing có event nhưng không recent.

### 5.3 Nhịp gửi dữ liệu

- **`full_sync`**: batch lớn vào **thứ Sáu, 17–20h**; đa số project nhận 1 event/tuần; một số ít nhận thêm event ad-hoc.
- **`ranking`**: gửi chủ yếu **00–02h**; web có median **3 ngày/project** (833 project), một số daily (258 project); map thưa hơn nhiều, khoảng 15 event/ngày cho 266 project.
- **`keyword_confirm`**: thường trong giờ làm việc; đặc biệt 1.419/1.843 event (77%) được insert cùng lúc **25/11 15h** — đây là một đợt backfill lịch sử.
- **`report_created`**: 9–11h.
- **`project`**: 8–11h và 14–17h, theo giờ làm việc.

---

## 6. Chi tiết payload theo action

### 6.1 `full_sync`

Mỗi event luôn có 5 key:

```json
{
  "keyword_confirm": { "status": "...", "label": "...", "sent_date": "...", "confirmed_date": "..." },
  "keywords": [],
  "rankings": [],
  "reports": [],
  "first_top": {
    "event_id": null,
    "date": null,
    "channel": null,
    "top_rule": { "code": null, "label": null },
    "keywords": []
  }
}
```

Thống kê:

- **Không chứa cả web và map trong cùng event**: web 12.958 event; map 4.899 event.
- 17.857 event có keyword (94,8%); 16.837 có ranking (89,4%); 4.215 có report (22,4%).
- **966 event rỗng hoàn toàn** (5,1%) thuộc 204 project — thường là project chưa setup xong.
- Trung bình 5,1 keyword và 4,8 dòng ranking/event.
- `keyword_confirm`:
  - 16.165 `khach_da_confirm` (85,8%);
  - 1.684 `cho_khach_confirm` (8,9%);
  - 982 `chua_gui_key` (5,2%).
- 700 event có `first_top.event_id`; phần còn lại là placeholder null.

### 6.2 `ranking`

- 24.445 event / 1.414 project; **100% event chỉ có một channel**.
- Web: 23.916 event / 1.162 project. Map: 529 event / 266 project.
- 77.853 dòng keyword ranking:
  - Web: 66.864 `co_hang`, 6.974 `khong_thay` (9,4% không thấy).
  - Map: 4.015 `co_hang`; average rank 7,1; SoLV trung bình 36,9%.
- `checked_date` có 2 format: 64.580 dòng `D/M/YYYY`, 13.273 dòng `YYYY-MM-DD`. `DateUtil::parseFlexibleDate()` parse được cả hai.

Snapshot mới nhất trong data:

| Channel | Project | Keyword | Chỉ số |
|---|---:|---:|---|
| Web | 1.157 | 3.710 | 3.012 keyword top 10; avg position 4,8 |
| Map | 257 | 2.097 | avg rank 5,64; avg SoLV 50,5%; 1.083 keyword SoLV ≥ 50 |

### 6.3 `keyword_confirm` và `keywords`

`keyword_confirm`:

- 1.843 event / 1.646 project.
- 1.613 confirmed; 223 chờ; 7 chưa gửi.
- `sent_date` có mặt ở 1.694 event; `confirmed_date` ở 1.613 event.
- 1.419 event insert ngày 25/11/2026 (77%) là backfill lịch sử, không phải gửi thật trong ngày.

`keywords`:

- 274 event / 204 project.
- Web: 871 keyword row / 151 project; map: 598 row / 56 project.
- Web thường 4 keyword (max 10); map thường 9 keyword (max 14).
- Đây là event tạo danh sách keyword ban đầu, không phải cập nhật ranking.

### 6.4 `project`

- 1.675 event / 1.115 project; 1.473 event chỉ có 1 thay đổi.
- Field bị đổi nhiều nhất:

| Field | Số lần |
|---|---:|
| `status` | 630 |
| `seo_date` | 529 |
| `seo_owner` | 316 |
| `name` | 292 |
| `package` | 178 |

- Status là status riêng của SEO tool, không phải status MPM: Going 240, Confirming 148, Cancel 115, Pending 98, Done 22, New 7.
- **Backend chỉ ghi log, không apply các thay đổi này vào `projects`.**

### 6.5 `report_created` và `first_top`

`report_created`:

- 443 event / 370 project.
- Cycle phổ biến: `milestone:185` (167), `milestone:365` (88), `adhoc` (67), `milestone:180` (17), `monthly:*`.
- 252 event mới có thêm `channel`, `seo_date`, `keywords`; 191 event cũ không có.
- Toàn bộ 443 `pdf_url` (và 4.881 report row trong `full_sync`) đang là **SharePoint**, chưa thấy URL OneDrive trong snapshot.

`first_top`:

- 164 event / 164 project, mỗi project đúng 1 lần.
- Web top 10: 109; map SoLV ≥ 50: 52; web top 3: 2; web top 5: 1.
- Standalone action này **không được backend đọc**; chỉ `first_top` lồng trong `full_sync` được dùng để suy ra channel cho report.

### 6.6 Owner SEO

- 10 giá trị `seo_id` distinct, gồm 0; 9 user thật trong bảng `users`.
- Phân bố project từng gắn với owner: Irene 343, Sony 330, Steven 321, Jane 302, Anmee 293, Eric 324, Jun 324, Dustin 189, Ella 85. Một project có thể đổi owner theo thời gian.
- 9 event của project 876 có `seo_id = 0`, do `SeoSyncService` cast `(int) null`.

---

## 7. Backend xử lý gì?

### 7.1 Luồng ghi: `POST /api/v1/external/n8n/seo/sync`

Code chính:

- `routes/api/v1/external/n8n.php`
- `app/Http/Controllers/Api/V1/External/N8nSeoSyncController.php`
- `app/Http/Requests/External/N8nSeo/SyncSeoRequest.php`
- `app/Services/Seo/SeoSyncService.php`
- `app/Enums/SeoSyncAction.php`
- `app/Models/SeoSyncEvent.php`

Xử lý:

1. Middleware `n8n.auth` kiểm tra header `x-n8n-token` với `config('services.n8n.api_token')`.
2. Validate:
   - `project.mpm_id` bắt buộc;
   - `project.seo_date` nullable, đúng `Y-m-d`;
   - `project.seo_owner.id` nullable;
   - `action` bắt buộc, thuộc enum `SeoSyncAction`;
   - `data` bắt buộc, là array.
3. `SeoSyncService::sync()` tìm `Project` theo `mpm_id`; không thấy → 404.
4. Nếu payload có report PDF:
   - Bắt buộc project có `project_folder_id`, nếu không → 400 `Project root folder not found.`
   - Tạo/tìm folder con **`SEO`** trong OneDrive của project.
   - Download PDF (timeout 60s), upload lên OneDrive với tên `slug(label).pdf`.
   - Ghi đè `pdf_url` bằng URL OneDrive.
5. Insert một dòng `seo_sync_events` trong transaction.

**Không có** update, upsert, dedupe, queue hay idempotency. Mỗi lần gọi là một dòng mới.

### 7.2 Luồng đọc: admin live process

Endpoint: `GET /api/v2/projects/{id}/live-process` — middleware `auth:api`.

Code:

- `Modules/Project/app/Services/Project/LiveProcess/ProjectLiveProcessService.php`
- `Modules/Project/app/Repositories/Eloquent/ProjectLiveProcessRepository.php`
- `Modules/Project/app/Services/Project/LiveProcess/SeoLiveProcessData.php`
- `LiveProcessSeoStatsBuilder.php`
- `LiveProcessSeoRankingBuilder.php`
- `LiveProcessSeoReportBuilder.php`

Cách đọc:

- `getSeoMilestoneEvents()`: chỉ lấy `project`, `keywords`, `keyword_confirm`; chỉ select các JSON key cần dùng (`data->sent_date`, `data->confirmed_date`, `data->keywords`) để tránh load cả blob.
- `getSeoLiveProcessSupplementalEvents()`:
  - 20 `full_sync` mới nhất;
  - **toàn bộ** `ranking` của project;
  - `report_created` sau `full_sync` cũ nhất trong 20 cái đó.
- `LiveProcessSeoStatsBuilder` dựng 4 nhóm milestone:
  - `create_keyword`: từ event `keywords` đầu tiên của channel;
  - `client_confirm`: `sent_date` / `confirmed_date`, ưu tiên event `keyword_confirm`, fallback `full_sync.keyword_confirm`;
  - `seo_start`: từ event `project` đầu tiên có `seo_date`, fallback `full_sync.seo_date`;
  - `ranking`: so sánh snapshot `ranking` mới nhất với `full_sync` theo `checked_date`; web tính top 3/5/10 + delta; map tính avg rank / SoLV + delta.
- Report builder lấy report từ `full_sync` mới nhất của từng channel, cộng các `report_created` sau đó, rồi tự tính **estimate milestone kế tiếp** (mặc định 185 ngày).

### 7.3 Luồng đọc: client portal

Endpoint:

- `GET /api/v2/client/{slug}/seo`
- `GET /api/v2/client/{slug}/over-view`

Public theo `slug`, không dùng `auth:api`. Code:

- `Modules/Project/app/Services/Project/LiveProcess/Client/ClientProjectLiveProcessService.php`
- `Modules/Project/app/Repositories/Eloquent/ClientProjectLiveProcessRepository.php`

Trả về:

- `keywords_total` theo channel;
- các stage `create_keyword`, `client_confirm`, `seo_start` dưới dạng `completed: true/false`;
- ranking block: top N theo package, `keywords_top_total`, `delta`, `last_check`;
- report rows + estimate.

### 7.4 Luồng ngược: MPM → SEO tool

- Command: `app:sync-project-seo-webhook`
- Chạy mỗi 5 phút, chỉ production, `withoutOverlapping`.
- Phát hiện project/web/location/phone/social thay đổi từ watermark.
- POST `ProjectN8nDetailResource` sang `services.seo_team.project_webhook_url` với header `X-Webhook-Token`.

Đây là nửa còn lại của tích hợp: MPM đẩy thông tin project sang SEO tool; SEO tool đẩy kết quả thực thi về `seo_sync_events`.

### 7.5 Command cleanup

`seo:delete-mirrored-report-pdfs` (one-off) đọc `pdf_url` từ `report_created` và `full_sync.reports`, xóa PDF đã mirror trên OneDrive; có `--dry-run`, `--project`, `--orphans`. Command này xác nhận rằng sau mirroring, URL trong event được kỳ vọng là URL OneDrive.

---

## 8. Đánh giá và rủi ro

### 8.1 Điểm tốt

- Event log bao phủ đủ 7 nghiệp vụ SEO quan trọng.
- Project đang Doing có coverage tốt: 1.517/1.539 project được full_sync trong batch gần nhất.
- Ranking web gần như luôn fresh tại thời điểm gửi (99,9% event có `checked_date` cùng ngày).
- Backend đọc có chọn lọc JSON key, không load toàn bộ blob cho milestone.

### 8.2 Vấn đề chính

| Mức | Vấn đề | Bằng chứng | Ảnh hưởng |
|---|---|---|---|
| Cao | Không idempotent, full_sync trùng | 6.423 dòng (34,1%) trùng exact; 38,2% cặp liên tiếp giống nhau; 5,1 MB payload dư | Tốn storage, khó phân biệt sync thật và retry |
| Cao | Project không còn Doing vẫn sync | 495/1.934 project trong batch 27/11 là cancelled/hold/new/done | Tốn crawl/volume, dữ liệu nhiễu |
| Trung bình | `sent_date` thiếu | 13.811/16.165 dòng confirmed không có `sent_date` | Milestone "Sent to customer" thường null |
| Trung bình | Report cycle không chuẩn | `milestone:180/186/270/396/952/915`, `adhoc`, `monthly:*` | Logic estimate milestone có thể không chạy hoặc sai |
| Trung bình | `seo_date` bị đổi nhưng lấy event đầu | 370 project có >1 `seo_date`; builder dùng event `project` đầu tiên | UI có thể hiển thị ngày SEO start cũ |
| Thấp | `seo_id = 0` | 9 event của project 876 | Owner hiển thị null |
| Thấp | `first_top` standalone không được đọc | Không có query nào dùng `SeoSyncAction::FIRST_TOP` | Dữ liệu first-top không lên UI |
| Thấp | `report_created.channel` bị bỏ qua | `channelsOf()` không đọc field `channel` top-level; fallback full_sync gần nhất; 2 case lệch | Có thể gán report sai channel |
| Thấp | Không có `event_at` | `created_at` là thời điểm ingest | Phân tích theo ngày thực phải parse JSON |
| Thấp | PDF toàn SharePoint | 443/443 `report_created`, 4.881/4.881 report rows | Chưa thấy mirror OneDrive trong snapshot |

### 8.3 Chi tiết đáng chú ý

1. **`full_sync` trùng nội dung**
   - 6.423 dòng trùng `project_id + action + payload`.
   - 143 project có **toàn bộ** full_sync giống nhau.
   - 1 project có 18 bản full_sync giống hệt.
   - Nếu event log chỉ để audit thì trùng là bình thường; nhưng consumer luôn lấy bản mới nhất, nên các bản cũ không tạo giá trị.

2. **Project cancelled vẫn được sync**
   - Ví dụ project 876 (`D'Lux Hair & Nails`) hiện cancelled nhưng vẫn nhận 8 full_sync đến 27/11.
   - 297 cancelled + 187 hold + 8 new + 3 done trong batch 27/11.

3. **Report cycle lạ**
   - `milestone:952`, `milestone:915`, `milestone:639` không nằm trong danh sách 185/365/450.
   - `resolveNextMilestoneEstimate()` lấy max của tất cả `milestone:N`; nếu max > 450 thì không còn estimate.

4. **`seo_date` first-vs-latest**
   - `LiveProcessSeoStatsBuilder` dùng `$seoEvents->first(...)` với event `project` có `seo_date`.
   - 370 project có nhiều `seo_date` (2–4 giá trị), nên nếu SEO restart, milestone vẫn có thể là ngày đầu.

5. **`seo_id` không có FK**
   - Giá trị 0 không join được với `users`.
   - `projects.seo_id` chỉ 1 project có giá trị; owner thực tế nằm trong event.

6. **Date format không đồng nhất**
   - `checked_date`: 64.580 `D/M/YYYY`, 13.273 `YYYY-MM-DD`.
   - `sent_date`: 1.460 ISO, 234 `D/M/Y`.
   - `DateUtil::parseFlexibleDate()` xử lý được, nhưng nên chuẩn hóa ở nguồn.

7. **Keyword ID không đồng nhất**
   - Web có `keyword_id` (43.545/53.074 row); map không có `keyword_id`.
   - Không ảnh hưởng consumer hiện tại (chủ yếu so theo `keyword` + `channel`), nhưng khó trace.

---

## 9. Đề xuất

### P0 — nên xử lý sớm

1. **Thêm idempotency**: tính `payload_hash` (ví dụ SHA-256 của `project_id + action + data`) và unique constraint, hoặc bỏ qua `full_sync` nếu payload không đổi so với bản gần nhất.
2. **Lọc project không còn Doing** trước khi cho SEO tool full_sync, hoặc xác nhận với business rằng vẫn muốn theo dõi lịch sử cancelled/hold. Nếu giữ, tách metric "active" và "historical".

### P1 — nên xử lý trong sprint

3. **Chuẩn hóa report cycle** về tập 185/365/450 + `adhoc`/`monthly`; validate trước khi insert.
4. **Backfill/derive `sent_date`** cho các dòng confirmed nhưng thiếu ngày gửi, để milestone "Sent to customer" không null.
5. **Chốt semantics `seo_date`**: ngày bắt đầu SEO gốc hay ngày restart gần nhất. Nếu restart quan trọng, đổi builder sang event `project` mới nhất.

### P2 — cải thiện dài hạn

6. **Thêm `event_at`** (hoặc cột generated từ JSON) để query theo ngày thực, kèm retention/partition theo tháng. Hiện payload tăng ~4 MB/tuần, ~200 MB/năm.
7. **Sửa `channelsOf()`** đọc `data.channel` top-level cho `report_created`.
8. **Validate `seo_owner.id`**; không cast null thành 0.
9. **Quyết định consumer cho `first_top` standalone** hoặc bỏ khỏi payload để giảm nhiễu.
10. **Không fail toàn bộ event** khi thiếu `project_folder_id`; có thể lưu report với URL gốc và log warning, thay vì trả 400.

---

## 10. Phụ lục — Query kiểm tra nhanh

Phân bố action:

```sql
SELECT action, count(*) AS n, count(DISTINCT project_id) AS projects
FROM seo_sync_events
GROUP BY action
ORDER BY n DESC;
```

Tỷ lệ full_sync trùng payload:

```sql
WITH x AS (
  SELECT project_id, action, md5(data::text) AS h, count(*) AS n
  FROM seo_sync_events
  WHERE action = 'full_sync'
  GROUP BY 1, 2, 3
  HAVING count(*) > 1
)
SELECT count(*) AS dup_groups, sum(n) AS rows, sum(n - 1) AS redundant
FROM x;
```

Project không còn Doing nhưng vẫn sync trong batch gần nhất:

```sql
WITH last AS (
  SELECT project_id, max(created_at) AS last_fs
  FROM seo_sync_events
  WHERE action = 'full_sync'
  GROUP BY 1
)
SELECT p.status, count(*) AS projects
FROM projects p
JOIN last l ON l.project_id = p.id
WHERE l.last_fs >= '2026-11-27'
GROUP BY p.status
ORDER BY projects DESC;
```

Top ranking mới nhất theo channel:

```sql
WITH latest AS (
  SELECT DISTINCT ON (project_id) project_id, data::jsonb AS d
  FROM seo_sync_events
  WHERE action = 'ranking'
  ORDER BY project_id, id DESC
)
SELECT j->>'channel' AS channel,
       count(*) AS keywords,
       count(*) FILTER (WHERE j->>'state' = 'co_hang') AS ranked
FROM latest
CROSS JOIN LATERAL jsonb_array_elements(d->'rankings') j
GROUP BY 1;
```
