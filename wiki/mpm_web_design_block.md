---
id: mpm_web_design_block
title: "MPM Web & Design Block — SRS, hiện trạng và khoảng trống"
type: research
status: draft
tags: [mpm, wpm, web-design, srs, website, task, gap-analysis]
last_updated: 2026-12-08
---

# MPM Web & Design Block — SRS, hiện trạng và khoảng trống

> **Nguồn SRS:** `docs/SRS_MPM_Block WEB & DESIGN.md`, phiên bản 1.0 ngày 20/10/2026 (file untracked tại thời điểm phân tích).
>
> **Nguồn code:** `E:\www\customer-macusa`, `E:\www\mpm_fe`, `E:\www\mpm-db`, `E:\www\wpm`; snapshot 2026-12-08.
>
> Đây là ghi chú phân tích và kế hoạch thay đổi, **không thay thế SRS gốc**. Khi SRS và code khác nhau, ghi rõ trong từng mục.
>
> **Báo cáo research đầy đủ:** [mpm_web_design_research_report.md](../output/mpm_web_design_research_report.md) — executive summary, phương pháp, phát hiện, roadmap và acceptance criteria.

---

## 1. Tóm tắt

SRS mô tả việc thay đổi block **Web & Design** trong tab Project Info: từ một khối field cấp project thành **danh sách thẻ website**, mỗi website của project là một thẻ, có badge trạng thái và dữ liệu domain lấy từ WPM.

Trạng thái mục tiêu: `Build → Live ↔ Suspend`, có nhánh `Cancel` và `Delete`; trạng thái `New` bị gạch bỏ trong text nhưng vẫn còn trong sơ đồ flow và một số use case.

Hiện trạng code **chưa đáp ứng SRS**:

- Frontend chỉ có một `WebDesignSection` cấp project, không render danh sách website.
- Backend trả `webs` trong project detail nhưng thiếu domain, `deleted_at` và các field dẫn xuất từ task.
- `tasks` chưa có `web_id`, nên không thể gắn task với website để cập nhật badge/URL theo từng thẻ.
- Automation hiện cập nhật field cấp project, không cập nhật field cấp website.

---

## 2. Yêu cầu chức năng theo SRS

### 2.1 Function list

| # | Chức năng | Loại | Trạng thái trong SRS |
|---|-----------|------|----------------------|
| 1 | Hiển thị block Web & Design, mỗi website một thẻ theo ID website | CHANGE | Còn hiệu lực |
| 2 | Tạo thẻ website khi task Get Info - Website Package được tạo | ADD | **UC_02 bị gạch bỏ**, nhưng function list chưa gạch |
| 3 | Cập nhật badge trạng thái theo task | ADD | Còn hiệu lực; `New` bị gạch |
| 4 | Web URL tự đổi theo state; `Waiting Information` khi chưa có URL | ADD | Còn hiệu lực; phần `New` bị gạch |
| 5 | Task có task type `[website]` phải gắn một website | ADD | Còn hiệu lực; trừ task Create website |
| 6 | Project cũ có Domain/Web Demo/Web Live URL hiển thị thành thẻ website | ADD | Còn hiệu lực; dùng badge `New` trong alternative flow |

### 2.2 Use case

| UC | Nội dung | Ghi chú |
|----|----------|---------|
| UC_01 | Hiển thị block, thẻ Main đầu tiên, badge, domain, Exp, Status Live, các field thiết kế | Nguồn chính của UI |
| UC_02 | Tạo thẻ khi task Get Info - Website Package tạo | **Bị gạch bỏ toàn bộ** |
| UC_03 | Cập nhật badge theo task | Có bảng trigger |
| UC_04 | Cập nhật Web URL theo state/task | Có bảng quy tắc |
| UC_05 | Chọn website trong task | Task `[website]` phải gắn website, trừ #90 |
| UC_06 | Hiển thị dữ liệu project cũ | Ưu tiên Live > Demo > Domain URL |

### 2.3 Trạng thái website

Sơ đồ trong SRS (đã giải mã từ ảnh base64) có các chuyển tiếp:

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Build: Task [Customer] Get Info - Website Package Create
    New --> Cancel: (nhánh từ New)
    Build --> Live: Build Website Demo -> Action Design Create
    Build --> Cancel: (nhánh từ Build)
    Live --> Suspend: Task #82 Suspend Website Done
    Suspend --> Live: Task #88 Live web Done / #93 Reactivate Website Done
    Live --> Cancel: Task #81 Cancel Website Done
    Suspend --> Cancel: Task #81 Cancel Website Done
    Cancel --> Delete: WPM đồng bộ sang
```

Bảng trigger theo text SRS:

| Trạng thái | Thời điểm đặt | Ghi chú |
|------------|---------------|---------|
| ~~New~~ | ~~Task Get Info - Website Package được tạo~~ | Bị gạch trong bảng; flow vẫn còn `New` |
| Build | Task Action Design (trong chuỗi Build Website Demo → Action Design) được tạo | Text nói "được tạo", không phải Done |
| Live | Task #88 Live Website Done, hoặc #93 Reactivate Website Done | — |
| Suspend | Task #82 Suspend Website Done | — |
| Cancel | Task #81 Cancel Website Done | — |
| Delete | WPM chuyển website sang Deleted | Không do task quyết định |

**Xung đột cần chốt:** text nói `New` bị bỏ, nhưng sơ đồ vẫn có `New`; flow chỉ cho `Cancel → Delete`, còn text nói WPM có thể xóa bất kỳ lúc nào.

### 2.4 Quy tắc Web URL

| Trạng thái | Web URL hiển thị |
|------------|------------------|
| ~~New~~ | ~~Chưa có URL thì `Waiting Information`; có URL thì hiện URL~~ |
| Build | Khi task #8 Build Website Demo Done: đổi thành `web_demo_url`; trước đó giữ URL hiện tại |
| Live | Khi task #88 Live Website Done: đổi thành `web_live_url` |
| Suspend / Cancel / Delete / #93 Reactivate Done | Giữ nguyên URL đang hiển thị |
| Mọi trạng thái, task #90 Create Website Done | Lấy `domain_url` của task, điền vào website đầu tiên (theo thứ tự hiển thị) đang có Web URL trống; không ghi đè URL đã có |

**Vấn đề:** task type #8 hiện **không có output `web_demo_url`**; output này nằm ở #77 Action Design (`web_demo_url`) và #80 QC (`web_demo_url_out`). Xem mục 4.1.

### 2.5 Nguồn dữ liệu trên thẻ

| Trường trên thẻ | Nguồn |
|-----------------|-------|
| Web URL | UC_04 |
| Tick Main | WPM (`webs.is_main`) |
| Badge trạng thái | UC_03; badge Delete từ WPM |
| Tên domain | WPM (`domains.domain_name`) |
| Ngày Exp | WPM (`domains.expiry_date`) |
| Status domain | WPM (`domains.status`) |
| Status Live (up/down/off) | WPM (`webs.status`) — độc lập với badge |
| Web Demo URL, Web Live URL, Template Design, Color Template, Content, Web Menu | Task Done của website (theo quy tắc hiện tại) |

---

## 3. Hiện trạng code

### 3.1 Frontend (`mpm_fe`)

- `src/modules/project/components/project-info/section/web-design-section.tsx` render **một card cấp project** với các field:
  `domain_url`, `web_demo_url`, `web_live_url`, `web_layout`, `color_template`, `content`, `menu_web`, `web_page_content`, `dp_rate_*`.
- `EditWebDesignSheet` sửa các field trên qua `PATCH /projects/{id}`; không có CRUD website.
- `ProjectResponse` đã có `webs?: ListProjectWebsResponse[]`, nhưng block Web & Design **không dùng**; chỉ Mac Menu tab và live process dùng `webs`.
- `ListProjectWebsResponse` chỉ có các field cơ bản (`id`, `full_url`, `is_main`, `status`, `is_web_live`…), không có domain/expiry/deleted.
- Chưa có component badge, expiry color, hay website selector trong form task.

### 3.2 Backend (`customer-macusa`)

- `App\Models\Project` có `webs(): HasMany` sắp xếp `is_main DESC, id DESC`; quan hệ mặc định **ẩn web soft-deleted**.
- `App\Models\Web` và `App\Models\Domain` trỏ bảng dùng chung với WPM; `Web` dùng `SoftDeletes`.
- `GET /api/v2/projects/{id}` eager load `webs` với các cột:
  `id, project_id, full_url, status, web_type, is_main, vps_id, is_web_live, note, created_at, updated_at`.
  Không load `domain`, không load `deleted_at`, không có field thiết kế.
- `WebResource` trả các field cơ bản; không có domain, `deleted_at`, hay design fields.
- `tasks` **chưa có `web_id`**; `Task` model không có quan hệ `web()`.
- Task type có `code` ổn định (`website_*`), nhưng SRS lại match theo tên `[website]` — tên có thể đổi.
- Automation hiện có `AutomationUpdateWhitelist::PROJECT_UPDATE_WHITELIST` cho field cấp project (`web_demo_url`, `web_live_url`, `domain_url`, `web_layout`, `color_template`, `content`, `menu_web`…), **không có target cấp web**.
- Field permission hiện có key cấp project (`domain_url`, `web_demo_url`, `web_live_url`…), chưa có key `webs.*`.

### 3.3 Database (`mpm-db`) và WPM

- `webs`/`domains`/`providers`/`vps` được tạo trong `mpm-db` (2026-02-26), dùng chung với WPM.
- `webs` có `deleted_at`; snapshot local có **589 web đã soft delete**.
- `webs.status` là `up/down/off`; `webs.is_web_live` là boolean live/none.
- `domains.status` là `waiting/delegate_access/transferred`; nhiều bản ghi `null`.
- WPM vẫn là UI chính để tạo/sửa web/domain; MPM hiện chỉ đọc.

### 3.4 Snapshot dữ liệu local

| Chỉ số | Giá trị |
|--------|--------:|
| Projects | 4.140 |
| Projects có web (kể cả web đã xóa) | 3.625 |
| Projects có ít nhất 1 web active | 3.465 |
| Webs active | 4.316 |
| Webs soft-deleted | 589 |
| Projects có 1 web | 3.204 |
| Projects có 2 web | 260 |
| Projects có 3 web | 1 |
| Projects có >1 web `is_main` | 2 |
| Website tasks | 7.926 |
| Website tasks done | 7.164 |
| Projects có website task | 1.644 |

> Snapshot local có thể lệch production; dùng để ước lượng backfill, không dùng làm số liệu chính thức.

---

## 4. Khoảng trống và việc cần sửa

### 4.1 SRS cần chốt hoặc sửa

1. **Đánh số mục:** thiếu mục 3; UC_06 đang là text thường `6. UC_06` thay vì heading `## 4.6`.
2. **Ảnh flow là base64 trong Markdown**, không đọc được bằng công cụ thường và bị cắt khi render. Nên thay bằng file ảnh thật hoặc sơ đồ Mermaid; nếu giữ, cần text hóa toàn bộ transition.
3. **`New` bị bỏ nhưng vẫn còn trong flow và UC_06.** Cần chốt: bỏ hẳn `New` (thay bằng badge gì cho web chưa có task?) hay giữ `New`.
4. **UC_02 bị gạch nhưng function list #2 chưa gạch.** Nếu bỏ UC_02, phải định nghĩa **ai tạo bản ghi `webs`** và khi nào. Nếu WPM tạo, cần ghi rõ trigger.
5. **UC_04 #8 không khớp dữ liệu task type.** #8 Build Website Demo không có output `web_demo_url`; output nằm ở #77 Action Design và #80 QC. Sửa SRS hoặc bổ sung output cho #8.
6. **UC_05 match theo tên `[website]`** không ổn định. Nên dùng `task_types.code LIKE 'website_%'`; nêu rõ danh sách ngoại lệ (#90 và các task domain-only nếu có).
7. **UC_06 ưu tiên Live > Demo > Domain URL** có thể xung đột với UC_04 (URL theo state). Cần định nghĩa precedence: task-derived trước hay legacy field trước.
8. **Quy tắc Expired chồng lấn tại 0 ngày:** "nhỏ hơn hôm nay" và "0–45 ngày" cùng đúng khi expiry = hôm nay. Chốt `< today` là đỏ, `0 <= days <= 45` là vàng.
9. **Delete chỉ sau Cancel trong flow**, nhưng text nói WPM xóa bất kỳ lúc nào. Chốt một luồng.
10. **Không định nghĩa badge cho web chưa có task** (project legacy hoặc web mới tạo ở WPM). UC_06 nói `New`, UC_01 lại loại `New`.
11. **Không định nghĩa khi task Done bị mở lại** (done → in_progress) hoặc task bị cancel/xóa: badge/URL có rollback không?
12. **Không định nghĩa mapping chính xác** cho Template Design / Content / Web Menu: task type nào, key `extra_data` nào, lấy bản ghi Done mới nhất hay ưu tiên task gần nhất.
13. **Không định nghĩa thứ tự tie-break** sau Main (id tăng/giảm?) và xử lý project có nhiều Main.
14. **Không định nghĩa quyền/field permission** cho các field mới, audit/history khi sửa.
15. **Không định nghĩa API/DB change** (bình thường với SRS, nhưng cần bổ sung ở tài liệu kỹ thuật).

### 4.2 Code/DB cần sửa

| # | Việc | Chi tiết | Ưu tiên |
|---|------|----------|---------|
| 1 | Thêm `tasks.web_id` | Migration trong `mpm-db`; nullable FK `webs`, index; model `Task` thêm `web()`, fillable; API request validate `web_id` thuộc project | P0 |
| 2 | Backfill `tasks.web_id` | 3.204 project 1 web → gán tự động; 260 project 2 web + 1 project 3 web → match URL trong `extra_data` với `webs.full_url`/`domains.domain_name`; 160 project chỉ còn web đã xóa → review riêng; phần không match đưa vào queue review tay | P0 |
| 3 | Mở rộng `WebResource`/project detail | Thêm `domain` (`domain_name`, `expiry_date`, `status`), `deleted_at`; load `domain`, `withTrashed()` khi cần badge Delete | P0 |
| 4 | API card Web & Design | Thêm `GET /projects/{id}/web-design` (hoặc mở rộng project detail) trả danh sách card đã tính sẵn: badge, web_url, expiry, domain status, design fields | P0 |
| 5 | Service tính card | Derive badge/URL/design fields từ task Done mới nhất + WPM; xử lý legacy fallback; tránh N+1 | P0 |
| 6 | Task create/update nhận `web_id` | Auto-inherit từ parent/previous task; manual mặc định Main; exception #90; validate project scope | P1 |
| 7 | Automation cấp web | Thêm action/target `update_web_field` hoặc hook service khi task done/reopen; không chỉ update project field | P1 |
| 8 | Frontend block mới | Danh sách card, Main đầu tiên, badge, Exp color (đỏ/vàng/đen), domain line, Web URL, Status Live, design fields; i18n; empty state | P1 |
| 9 | Field permission | Thêm screen/field key cho `webs.*`; seed role; backend strip field trước persist | P1 |
| 10 | Test | State transition, URL rules, legacy, trashed, multi-web, task inherit, 403/422 | P1 |
| 11 | Chuẩn hóa dữ liệu | Xử lý 2 project nhiều Main; fallback status null; quy ước domain status | P2 |
| 12 | Tài liệu | Cập nhật API reference, domain model, SRS; link trang này | P2 |

### 4.3 Thứ tự triển khai đề xuất

1. **P0 — Chốt SRS:** `New`, card creation, task type matching, Delete flow, mapping field.
2. **P0 — Schema + backfill:** `tasks.web_id`, index, script dry-run, báo cáo số task không match.
3. **P0 — API read model:** card DTO + resource + test.
4. **P1 — FE block:** render card, badge, expiry color, permission.
5. **P1 — Ghi dữ liệu:** task `web_id` + automation cấp web + audit.
6. **P2 — Dọn dữ liệu và tài liệu.**

---

## 5. Thiết kế đề xuất

### 5.1 Database

Tối thiểu:

```text
tasks
  + web_id BIGINT NULL REFERENCES webs(id) ON DELETE SET NULL
  + index (project_id, web_id)
```

Không cần thêm cột design vào `webs` ngay. Card có thể là **read model** tính từ:
- `webs` + `domains` (WPM-owned fields)
- task Done mới nhất của web (badge, URL, design fields)
- project legacy fields (fallback)

Nếu sau này cần audit/performance, có thể thêm bảng snapshot `web_design_cards` hoặc cột cache trên `webs`; chỉ làm khi read model không đủ nhanh.

### 5.2 API

Đề xuất:

```text
GET /api/v2/projects/{id}/web-design
```

Response mỗi card:

```json
{
  "web_id": 123,
  "is_main": true,
  "badge": "live",
  "web_url": "https://example.com",
  "web_url_state": "live",
  "domain": {
    "name": "example.com",
    "expiry_date": "2027-01-01",
    "status": "waiting"
  },
  "status_live": "up",
  "is_web_live": true,
  "deleted_at": null,
  "design": {
    "template_design": "...",
    "color_template": "...",
    "content": "...",
    "web_menu": "...",
    "web_demo_url": "...",
    "web_live_url": "..."
  }
}
```

Task request thêm `web_id` (nullable, required theo task type):

```text
POST /api/v2/tasks
PATCH /api/v2/tasks/{id}
```

### 5.3 Frontend

- Tách component mới, không nhồi thêm vào `WebDesignSection` hiện tại:
  `components/project-info/section/web-design-block.tsx` + `website-card.tsx` + `website-badge.tsx`.
- Giữ `EditWebDesignSheet` cho field cấp project (legacy) hoặc thay bằng edit theo web nếu SRS yêu cầu.
- Expiry color: `< today` đỏ đậm; `0..45` vàng đậm; còn lại đen.
- Badge mapping: `build/live/suspend/cancel/delete`; label i18n.
- Field permission: ẩn field theo `field_permissions`; không chỉ disable UI.

### 5.4 Backfill

```text
1. Dry-run: đếm task website theo project và số web/project.
2. Project 1 web: gán web_id cho tất cả task `website_*` (trừ #90).
3. Project nhiều web: match URL trong extra_data với webs.full_url/domain_name.
4. Project chỉ còn web đã xóa: không auto-assign; xuất riêng để review.
5. Không match: xuất CSV (project_id, task_id, task_type, URL) cho team web review.
6. Chạy lại dry-run; chỉ apply khi số unmatched đã được xử lý.
```

### 5.5 Permission & test

- Thêm field key dạng `webs.*.template_design`, `webs.*.color_template`, `webs.*.content`, `webs.*.web_menu`, `webs.*.web_demo_url`, `webs.*.web_live_url`.
- Test backend:
  - Task #88 done → badge Live, URL = `web_live_url`.
  - Task #82 done → Suspend, URL giữ nguyên.
  - Task #93 done → Live, URL giữ nguyên.
  - Task #90 done → điền domain_url vào web đầu tiên trống URL.
  - Web soft-deleted → badge Delete, vẫn hiển thị card.
  - Legacy project → fallback Live > Demo > Domain.
  - Multi-web → đúng web theo `web_id`, không lẫn.
  - Done → reopen → badge/URL rollback đúng.
- Frontend: chưa có test runner; checklist thủ công + typecheck/build.

---

## 6. Câu hỏi mở cần chốt với team

1. `New` có bị bỏ hẳn không? Nếu có, web chưa có task hiển thị badge gì?
2. Ai tạo bản ghi `webs` cho project mới, và khi nào? (WPM tạo tay, WPM import, hay MPM tự tạo?)
3. Delete có chỉ xảy ra sau Cancel, hay bất kỳ trạng thái nào khi WPM xóa?
4. Template Design / Content / Web Menu lấy từ task type nào và key nào?
5. MPM có được sửa field website không, hay chỉ đọc từ WPM? Nếu sửa, ghi vào `webs` hay bảng riêng?
6. Một project có bắt buộc tối đa một Main web không? Xử lý 2 project đang có 2 Main thế nào?
7. Task domain-only (#7 Buy Domain, #83/#100 Transfer Domain) có bắt buộc `web_id` không?
8. Có cần audit/history riêng cho thay đổi badge/URL không?

---

## 7. Đọc tiếp

- [WPM System Overview](./wpm_system_overview.md)
- [MPM System Overview](./mpm_system_overview.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
