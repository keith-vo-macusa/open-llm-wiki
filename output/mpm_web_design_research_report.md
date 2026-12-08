# Báo cáo nghiên cứu: MPM Block Web & Design

**Đối chiếu SRS v1.0 (20/10/2026) với hệ thống MPM/WPM hiện tại**

| Thuộc tính | Nội dung |
|------------|----------|
| Ngày thực hiện | 2026-12-08 |
| Phạm vi | SRS Block Web & Design; `mpm_fe`, `customer-macusa`, `mpm-db`, `wpm` |
| Loại tài liệu | Research report — gap analysis & implementation readiness |
| Trạng thái | Draft — cần chốt các quyết định ở mục 6.1 |
| Tài liệu wiki liên quan | `wiki/mpm_web_design_block.md`, `wiki/wpm_system_overview.md` |

---

## 1. Kết luận điều hành

SRS Block Web & Design là khả thi về mặt kỹ thuật, nhưng **chưa sẵn sàng để implement ngay** vì còn 5 quyết định nghiệp vụ chưa chốt và 3 khoảng trống kỹ thuật P0.

**5 quyết định cần chốt trước:**

1. `New` bị bỏ hay giữ? Nếu bỏ, website chưa có task hiển thị badge gì?
2. Ai tạo bản ghi `webs` cho project mới, và khi nào? (UC_02 đã bị gạch)
3. Delete chỉ sau Cancel, hay WPM xóa bất kỳ lúc nào?
4. Template Design / Content / Web Menu lấy từ task type nào và key `extra_data` nào?
5. MPM chỉ đọc website hay được sửa? Nếu sửa, ghi vào `webs` hay bảng riêng?

**3 khoảng trống kỹ thuật P0:**

1. `tasks` chưa có `web_id` → không gắn được task với từng website.
2. API/project detail thiếu `domain`, `deleted_at` và design fields → FE không đủ dữ liệu render card.
3. Frontend chỉ có một card cấp project, không có block danh sách website.

**Quy mô ảnh hưởng (snapshot local):**

- 3.625 project có website; 4.316 web active; 589 web đã soft delete.
- 3.204 project 1 web (auto-backfill được); 260 project 2 web + 1 project 3 web (cần match URL/review).
- 7.926 task website, trong đó 7.164 đã Done.
- 2 project đang có nhiều hơn một web `is_main`.

**Khuyến nghị:** chốt SRS trước, sau đó triển khai theo thứ tự **schema + backfill → API read-model → FE block → automation/permission**. Không nên làm FE trước vì sẽ phải giả lập dữ liệu.

---

## 2. Phạm vi và phương pháp

### 2.1 Nguồn đã đọc

| Nguồn | Nội dung |
|-------|----------|
| `docs/SRS_MPM_Block WEB & DESIGN.md` | SRS v1.0, 20/10/2026; function list, UC_01–UC_06, flow state |
| `E:\www\mpm_fe` | `project` module, `WebDesignSection`, type `ProjectResponse`, permission fields |
| `E:\www\customer-macusa` | `Project`, `Web`, `Domain`, `Task` models; Project API v2; resources; automation whitelist; task type codes |
| `E:\www\mpm-db` | Migration `webs`, `domains`, `tasks`, `providers`, `vps` |
| `E:\www\wpm` | Web/domain CRUD, status enums, uptime checks, shared database evidence |

### 2.2 Phương pháp

1. Đọc SRS và giải mã ảnh flow base64 để xác định state machine thực tế.
2. Đối chiếu từng trường trên thẻ website với schema/code hiện tại.
3. Kiểm tra database local `mpm_db` để đo quy mô dữ liệu và phát hiện bất thường.
4. Đánh giá gap theo 3 lớp: SRS, backend/API, frontend/UX.
5. Đề xuất thiết kế tối thiểu và roadmap theo ưu tiên.

### 2.3 Giới hạn

- Database local có thể lệch production. Ví dụ schema `tasks` local thiếu một số cột mà model MPM/WPM đang dùng (`completed_at`, `note`, `deleted_at`).
- Chưa kiểm tra trực tiếp production; kết luận về shared database dựa trên `.env` local và comment trong `App\Models\Execution`.
- Chưa có buổi trao đổi với team web/AM để xác nhận quy trình tạo website thực tế.

---

## 3. Bối cảnh hệ thống

### 3.1 MPM và WPM dùng chung database

Đây là phát hiện quan trọng nhất về kiến trúc, ảnh hưởng trực tiếp đến thiết kế:

- WPM và MPM cùng trỏ `mpm_db`.
- WPM ghi `webs`, `domains`, `executions`; MPM đọc qua `App\Models\Web`, `App\Models\Domain`, `App\Models\Execution`.
- Migration `webs`/`domains`/`providers`/`vps` nằm trong `mpm-db`, không nằm trong backend MPM.
- `App\Models\Execution` ghi rõ: *"Batch runs written by wpm (shared database); this app only reads them."*

**Hệ quả:**

- Không thể coi `webs`/`domains` là domain riêng của MPM.
- Thay đổi schema phải phối hợp WPM.
- MPM có thể đọc web soft-deleted nếu dùng `withTrashed()`.
- Trạng thái uptime `up/down/off` là dữ liệu WPM, không phải MPM tự tính.

### 3.2 Mô hình dữ liệu website

```text
projects
  └── webs (project_id, domain_id, vps_id, full_url, is_main,
            is_web_live, status, web_type, deleted_at)
        └── domains (domain_name, expiry_date, status, project_id)
```

| Trường | Ý nghĩa | Nguồn |
|--------|---------|-------|
| `webs.is_main` | Website chính | WPM |
| `webs.status` | Uptime `up / down / off` | WPM |
| `webs.is_web_live` | Đã live hay chưa | WPM |
| `webs.deleted_at` | Soft delete | WPM |
| `domains.domain_name` | Tên domain | WPM |
| `domains.expiry_date` | Ngày hết hạn | WPM |
| `domains.status` | `waiting / delegate_access / transferred` | WPM |

### 3.3 Snapshot dữ liệu local

| Chỉ số | Giá trị |
|--------|--------:|
| Projects | 4.140 |
| Projects có website (kể cả web đã xóa) | 3.625 |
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

---

## 4. Tóm tắt SRS

### 4.1 Yêu cầu chính

| Mã | Yêu cầu | Trạng thái |
|----|---------|------------|
| F1 | Mỗi website là một thẻ, nhận diện bằng ID website; Main đứng đầu | Còn hiệu lực |
| F2 | Tự tạo thẻ khi task Get Info - Website Package tạo | UC_02 bị gạch |
| F3 | Badge trạng thái theo task: Build / Live / Suspend / Cancel / Delete | Còn hiệu lực; `New` bị gạch |
| F4 | Web URL tự đổi theo state/task | Còn hiệu lực |
| F5 | Task `[website]` phải gắn một website, trừ #90 | Còn hiệu lực |
| F6 | Project cũ hiển thị thẻ từ Domain/Web Demo/Web Live URL | Còn hiệu lực |

### 4.2 State machine

Sơ đồ trong SRS (đã giải mã từ ảnh base64):

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Build: Task [Customer] Get Info - Website Package Create
    New --> Cancel
    Build --> Live: Build Website Demo -> Action Design Create
    Build --> Cancel
    Live --> Suspend: Task #82 Suspend Website Done
    Suspend --> Live: Task #88 Live web Done / #93 Reactivate Website Done
    Live --> Cancel: Task #81 Cancel Website Done
    Suspend --> Cancel: Task #81 Cancel Website Done
    Cancel --> Delete: WPM đồng bộ sang
```

### 4.3 Task trigger

| Task type | ID | Tác động |
|-----------|----|----------|
| `[Website] Action Design` | 77 | Tạo badge Build; output `web_demo_url` |
| `[Website] Build Website Demo` | 8 | SRS nói Done → `web_demo_url`, nhưng task type không có output này |
| `[Website] QC Website Demo` | 80 | Output `web_demo_url_out` |
| `[Website] Live Website` | 88 | Done → badge Live; output `web_live_url` |
| `[Website] Suspend Website` | 82 | Done → Suspend |
| `[Website] Cancel Website` | 81 | Done → Cancel |
| `[Website] Reactivate Website` | 93 | Done → Live, giữ URL |
| `[Website] Create Website` | 90 | Done → điền `domain_url` vào web đầu tiên trống URL |

---

## 5. Phát hiện

### 5.1 SRS chưa nhất quán

| # | Vấn đề | Mức độ | Đề xuất |
|---|--------|--------|---------|
| 1 | `New` bị gạch trong text nhưng còn trong flow và UC_06 | Cao | Chốt bỏ/giữ; nếu bỏ, định nghĩa badge fallback |
| 2 | UC_02 bị gạch nhưng function list #2 chưa gạch | Cao | Chốt ai tạo `webs`; cập nhật function list |
| 3 | UC_04 #8 không có output `web_demo_url` | Cao | Sửa SRS sang #77/#80 hoặc bổ sung output #8 |
| 4 | Match task type theo tên `[website]` | Cao | Dùng `task_types.code LIKE 'website_%'` |
| 5 | Delete flow mâu thuẫn (Cancel→Delete vs WPM xóa bất kỳ lúc nào) | Cao | Chốt một luồng |
| 6 | Không có badge cho web chưa có task | Cao | Định nghĩa `New` hoặc badge neutral |
| 7 | Không định nghĩa rollback khi task Done mở lại | Trung bình | Định nghĩa state recalculation |
| 8 | Mapping Template Design/Content/Web Menu chưa rõ | Trung bình | Liệt kê task type + key + precedence |
| 9 | UC_06 ưu tiên legacy vs UC_04 task-derived | Trung bình | Định nghĩa precedence |
| 10 | Expired 0 ngày chồng lấn đỏ/vàng | Thấp | `< today` đỏ; `0..45` vàng |
| 11 | Thiếu mục 3, UC_06 không phải heading | Thấp | Sửa format |
| 12 | Ảnh flow base64 không đọc được | Thấp | Thay ảnh thật/Mermaid |
| 13 | Không định nghĩa tie-break thứ tự web | Thấp | `is_main DESC, id DESC` (theo code hiện tại) |
| 14 | Không định nghĩa permission/audit | Trung bình | Thêm field permission + activity log |
| 15 | Không định nghĩa API/DB change | Thấp | Bổ sung tài liệu kỹ thuật |

### 5.2 Khoảng trống code/DB

| # | Khoảng trống | Hiện trạng | Ảnh hưởng | Ưu tiên |
|---|--------------|------------|-----------|---------|
| 1 | `tasks.web_id` | Không có cột/relation | Không gắn task với website | P0 |
| 2 | `WebResource` | Thiếu `domain`, `deleted_at`, design fields | FE không render đủ card | P0 |
| 3 | Project detail eager load | Chỉ load cột `webs` cơ bản | Thiếu expiry/status domain | P0 |
| 4 | Web soft delete | `Project::webs()` ẩn web đã xóa | Không hiện badge Delete | P0 |
| 5 | Card service | Chưa có | Không tính được badge/URL theo web | P0 |
| 6 | FE block | `WebDesignSection` cấp project | Không render nhiều website | P1 |
| 7 | Task `web_id` API | Chưa có validate/request | Không chọn web khi tạo task | P1 |
| 8 | Automation cấp web | Chỉ update field project | Badge/URL không cập nhật đúng web | P1 |
| 9 | Field permission | Chỉ key cấp project | Không kiểm soát field web | P1 |
| 10 | Backfill | Chưa có | 7.926 task chưa có web_id | P0 |
| 11 | Test | Chưa có test state web | Rủi ro regression | P1 |
| 12 | Data quality | 2 project multi-main, nhiều status null | UI sai/hiển thị lỗi | P2 |

### 5.3 Rủi ro

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|--------|----------|----------|------------|
| Backfill gán sai web cho project nhiều website | Cao | Badge/URL sai | Dry-run + match URL + review tay |
| Task Done mở lại làm badge sai | Trung bình | Dữ liệu sai | Recalculate on transition |
| WPM xóa web cứng | Thấp | Mất card | Chỉ cho soft delete hoặc snapshot |
| Schema lệch giữa WPM/MPM | Trung bình | Lỗi runtime | Migration tập trung ở `mpm-db` |
| N+1 khi tính card | Cao | Chậm tab Project Info | Query aggregate theo project |
| Field permission thiếu | Trung bình | Lộ dữ liệu | Thêm key + backend strip |

---

## 6. Khuyến nghị

### 6.1 Quyết định cần chốt

1. `New`: bỏ hẳn hay giữ? Badge fallback cho web chưa có task?
2. Card creation: WPM tạo web khi nào? MPM có tự tạo không?
3. Delete: chỉ sau Cancel hay bất kỳ trạng thái?
4. Mapping design fields: task type + key + precedence.
5. Write path: MPM read-only hay edit? Nếu edit, ghi vào đâu?
6. Main web: có bắt buộc unique không? Xử lý 2 project vi phạm?
7. Task domain-only (#7/#83/#100) có bắt buộc `web_id` không?
8. Audit/history cho badge/URL?

### 6.2 Thiết kế đề xuất

**Database tối thiểu:**

```text
tasks
  + web_id BIGINT NULL REFERENCES webs(id) ON DELETE SET NULL
  + index (project_id, web_id)
```

**Không thêm cột design vào `webs` ngay.** Card là read-model tính từ:
- `webs` + `domains` (WPM)
- task Done mới nhất của web (badge/URL/design)
- project legacy fields (fallback)

**API:**

```text
GET /api/v2/projects/{id}/web-design
```

**Response mỗi card:**

```json
{
  "web_id": 123,
  "is_main": true,
  "badge": "live",
  "web_url": "https://example.com",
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

**Frontend:**

- Component mới `web-design-block.tsx` + `website-card.tsx` + `website-badge.tsx`.
- Expiry color: `< today` đỏ đậm; `0..45` vàng đậm; còn lại đen.
- Badge mapping: `build/live/suspend/cancel/delete`.
- Field permission theo `webs.*`.

### 6.3 Roadmap

| Phase | Việc | Kết quả |
|-------|------|---------|
| P0.1 | Chốt 8 quyết định SRS | SRS v1.1 rõ ràng |
| P0.2 | Migration `tasks.web_id` + index | Schema sẵn sàng |
| P0.3 | Backfill dry-run + báo cáo unmatched | Biết chính xác cần review bao nhiêu |
| P0.4 | Card service + API read-model + test | API trả đủ dữ liệu |
| P1.1 | FE block + badge + expiry color | UI theo SRS |
| P1.2 | Task `web_id` + auto-inherit + validate | Gắn task đúng web |
| P1.3 | Automation cấp web + audit | Badge/URL tự cập nhật |
| P1.4 | Field permission + test | Kiểm soát quyền |
| P2 | Chuẩn hóa multi-main/status null + tài liệu | Dữ liệu sạch |

### 6.4 Acceptance criteria

- Project nhiều web: mỗi task Done cập nhật đúng card theo `web_id`.
- Project 1 web: backfill 100% task website (trừ #90).
- Web soft-deleted: card vẫn hiển thị badge `Delete`, URL giữ nguyên.
- Task Done mở lại: badge/URL trả về trạng thái trước đó.
- Legacy project: fallback Live > Demo > Domain đúng.
- Expiry: hôm nay = vàng, hôm qua = đỏ, 46 ngày = đen.
- Không N+1: tab Project Info chỉ tăng query theo số web, không theo số task.

---

## 7. Phụ lục

### 7.1 Task type mapping hiện tại

| Task type | ID | Output liên quan |
|-----------|----|------------------|
| `[Website] Buy Domain` | 7 | `domain_url_out` |
| `[Website] Build Website Demo` | 8 | Không có output URL |
| `[Website] Action Design` | 77 | `web_demo_url` |
| `[Website] QC Website Demo` | 80 | `web_demo_url_out` |
| `[Website] Live Website` | 88 | `web_live_url` |
| `[Website] Create Website` | 90 | `domain_url` (input) |
| `[Content] Prepare Website Content` | 12 | `Content Web`, `mac_content_web` |
| `[Content] Prepare Website Menu` | 13 | `website_menu`, `menu_content` |

### 7.2 File tham chiếu

| File | Nội dung |
|------|----------|
| `docs/SRS_MPM_Block WEB & DESIGN.md` | SRS gốc |
| `wiki/mpm_web_design_block.md` | Phân tích gap chi tiết |
| `wiki/wpm_system_overview.md` | Tổng quan WPM |
| `wiki/mpm_domain_model.md` | Domain model MPM |
| `wiki/mpm_api_v2_reference.md` | API reference |
| `wiki/mpm_development_workflow.md` | Quy trình dev/migration |

### 7.3 Code tham chiếu

| Khu vực | File |
|---------|------|
| FE block hiện tại | `mpm_fe/src/modules/project/components/project-info/section/web-design-section.tsx` |
| FE type | `mpm_fe/src/modules/project/types/project.ts` |
| Project relation | `customer-macusa/app/Models/Project.php` (`webs()`) |
| Web model | `customer-macusa/app/Models/Web.php` |
| Domain model | `customer-macusa/app/Models/Domain.php` |
| Project API | `customer-macusa/Modules/Project/app/Http/Controllers/Api/V2/ProjectApiController.php` (`show`) |
| Web resource | `customer-macusa/Modules/Project/app/Http/Resources/Web/WebResource.php` |
| Task type codes | `customer-macusa/Modules/Task/app/Constants/TaskTypeCode.php` |
| Automation whitelist | `customer-macusa/Modules/Task/app/Constants/AutomationUpdateWhitelist.php` |
| Schema webs | `mpm-db/database/migrations/2026_02_26_043505_create_webs_table.php` |
| Schema domains | `mpm-db/database/migrations/2026_02_26_043310_create_domains_table.php` |
| WPM web model | `wpm/app/Models/Web.php` |
| WPM domain model | `wpm/app/Models/Domain.php` |

---

## 8. Kết luận

SRS đã xác định đúng hướng nghiệp vụ: chuyển Web & Design từ field cấp project sang card theo từng website, lấy domain/uptime từ WPM và cập nhật badge/URL theo task. Tuy nhiên, tài liệu còn mâu thuẫn ở các điểm `New`, card creation, Delete flow và mapping field; code hiện tại thiếu `tasks.web_id`, thiếu dữ liệu domain/deleted trong API và chưa có FE block.

Nếu chốt được 5 quyết định nghiệp vụ và triển khai đúng thứ tự schema → API → FE, tính năng có thể hoàn thành trong 2–3 sprint mà không phải đổi kiến trúc lớn. Rủi ro chính nằm ở backfill cho 260 project nhiều website và việc đồng bộ schema với WPM.
