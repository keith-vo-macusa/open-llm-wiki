---
id: mpm_domain_model
title: "MPM Domain Model — Thực thể, quan hệ và luồng nghiệp vụ"
type: concept
status: draft
tags: [mpm, domain, data-model, erd, postgresql, business-rules]
last_updated: 2026-12-23
---

# MPM Domain Model — Thực thể, quan hệ và luồng nghiệp vụ

> **Nguồn:** migration trong `E:\www\mpm-db`, model/service trong `E:\www\customer-macusa`, và tài liệu nghiệp vụ `E:\www\customer-macusa\docs\`. Snapshot 2026-12-08; **cập nhật 12-2026** (xem [mục 16](#16-mở-rộng-schema-12-2026) và [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)).
>
> Tài liệu này mô tả **mô hình nghiệp vụ**, không liệt kê tuyệt đối mọi cột. Khi cần chi tiết migration, đọc file tương ứng.

---

## 1. Nguyên tắc mô hình

1. **Project là trung tâm.** Gần như mọi domain (post, task, package, file, Canva, pool ảnh, SEO) đều gắn `project_id`.
2. **Khách hàng và địa điểm tách khỏi project.** Một customer có thể thuộc nhiều project; một project có nhiều location, trong đó có một main location.
3. **Social là thực thể dùng chung**, gắn với location qua pivot; post gắn với social qua `post_social`.
4. **JSONB cho dữ liệu động**: `project_infos.data`, `tasks.extra_data`, `task_types.extra_fields`, `projects.settings`.
5. **Append-only cho lịch sử quan trọng**: `project_package_events`, `activity_log`, `file_audit_logs`.
6. **Soft delete** cho entity nghiệp vụ; **hard delete** chỉ khi có kiểm soát.

---

## 2. ERD tổng quan

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : "account manager"
    USERS ||--o{ TASKS : "assignee"
    CUSTOMERS }o--o{ PROJECTS : "project_customer"

    PROJECTS ||--o{ PROJECT_LOCATIONS : "has"
    PROJECT_LOCATIONS ||--o{ PROJECT_LOCATION_PHONES : "has"
    PROJECT_LOCATIONS }o--o{ SOCIALS : "project_location_socials"
    PROJECTS ||--|| PROJECT_INFOS : "get info"

    PROJECTS ||--o{ POSTS : "has"
    POSTS }o--o{ SOCIALS : "post_social"

    PROJECTS ||--o{ TASKS : "has"
    TASK_TYPES ||--o{ TASKS : "defines"
    TASKS ||--o{ TASKS : "subtask"
    TASKS }o--o{ USERS : "task_assignees"
    TASKS }o--o{ GROUPS : "task_groups"

    PROJECTS ||--o{ PROJECT_SUBSCRIPTIONS : "buys"
    PROJECT_SUBSCRIPTIONS ||--o{ PROJECT_PACKAGES : "periods"
    PACKAGES ||--o{ PROJECT_PACKAGES : "catalog"
    PROJECT_PACKAGES ||--o{ PROJECT_PACKAGE_EVENTS : "audit"

    PROJECTS ||--o{ FILE_MANAGER_ITEMS : "files"
    FILE_MANAGER_ITEMS ||--o{ FILE_MANAGER_ITEMS : "children"
    PROJECTS ||--o{ POOL_IMAGES : "pool"

    PROJECTS ||--o{ CANVA_REQUESTS : "design"
    CANVA_REQUESTS ||--o{ IMAGE_CANVA : "images"
    TEMPLATES ||--o{ CANVA_REQUESTS : "template"

    PROJECTS ||--o{ MESSAGE_SCHEDULE_PROJECTS : "bulk messages"
    MESSAGE_SCHEDULES ||--o{ MESSAGE_SCHEDULE_PROJECTS : "recipients"
```

---

## 3. Project aggregate

### 3.1 `projects`

Bảng trung tâm, có soft delete.

| Nhóm cột | Cột tiêu biểu | Ghi chú |
|----------|---------------|---------|
| Định danh | `name`, `zipcode`, `package`, `slug` | `full_name = zipcode + package + name` |
| Trạng thái | `status` | `new / doing / hold / done / cancelled` |
| Thời gian | `start_date`, `end_date` | |
| Đội ngũ | `account_manager_id`, `sales_id`, `assignee_id` (web), `seo_id` | FK `users` |
| Liên hệ | `telegram_group_id`, `website`, `domain_url` | |
| Thiết kế | `drive_folder_id`, `logo_url`, `logo_folder_id`, `menu_folder_id`, `project_folder_id` | Folder trên cloud |
| Web/Menu | `web_layout`, `content_or_menu`, `content`, `menu_web`, `web_page_content`, `mac_menu_content`, `menu_url` | JSONB cho nội dung |
| SEO | `keyword_seo`, `web_demo_url`, `web_live_url`, `crm_url`, `old_sheet_url` | |
| Tài chính | `dp_rate_unit`, `dp_rate_amount`, `dp_show_web`, `dp_reason` | Deposit rate |
| Cấu hình | `settings` (JSONB), `option_image`, `color_template` | |
| Audit | `created_by`, `updated_by`, timestamps, `deleted_at` | |

Quan hệ:

- `locations()` — 1-n, sắp theo id.
- `customers()` — n-n qua `project_customer`, pivot `is_auto_tagged`.
- `accountManager()`, `sales()`, `web()`, `seo()` — belongsTo `users`.
- `projectInfo()` — 1-1.
- `posts()`, `tasks()`, `projectPackages()`, `canvaRequests()`, `poolImages()`, `fileManagerItems()`, `webs()`, `designImages()`.

### 3.2 Mã package

`package` là chuỗi 3 ký tự chuẩn hóa:

| Ký tự | Ý nghĩa | Giá trị |
|-------|---------|---------|
| 1 | Web service | `0` = không có |
| 2 | Digital/social | `0` = không có; `F/E/C/S` = hệ số bài/tháng |
| 3 | SEO service | `0` = không có |

Hệ số digital:

| Mã | Bài/tháng/kênh |
|----|----------------|
| `F` | 1 |
| `E` | 8 |
| `C` | 12 |
| `S` | 15 |

`required_posts_count` = hệ số × số social active của main location. Đây là quy tắc chi phối Canva Request, Post calendar và Holiday Post.

### 3.3 Trạng thái project

```text
new → doing → hold → doing → done
                 └→ cancelled
```

- Chỉ `cancelled` mới được xóa (theo nghiệp vụ).
- Đổi `name`, `zipcode`, `package`, `status` bắt buộc nhập **change reason**; activity log ghi lại.
- **Cập nhật 12-2026:** bổ sung `pending_payment` (chờ thanh toán sau khi slot hết hạn, thay vì huỷ ngay); `projects` thêm `request_group_id` (liên kết request group, không FK/index); FE hiển thị badge `pending_payment`. Xem [mục 4](./mpm_business_changes_2026_12.md).

---

## 4. Customer & Get Info

### 4.1 `customers`

| Cột | Ghi chú |
|-----|---------|
| `first_name`, `last_name`, `email`, `phone`, `address` | |
| `role` | `owner / manager` |
| `gender`, `salutation`, `language` | Enum |
| `telegram_username`, `telegram_id`, `telegram_name`, `telegram_group_ids` | JSONB cho group ids |
| `note`, audit columns | |

Quan hệ n-n với project qua `project_customer` (`is_auto_tagged`).

`full_name` hiển thị kèm phone: `First Last (phone)`.

### 4.2 `project_infos` — Get Info

Quan hệ **1-1** với project. Dữ liệu form nằm trong `data` (JSONB), key dạng `field_*`.

| Cột | Ghi chú |
|-----|---------|
| `project_id` | Unique |
| `slug` | Link public |
| `status` | `pending / submitted / approved` |
| `data` | Toàn bộ câu trả lời khảo sát |
| `submitted_at`, `approved_at`, `approve_by` | Audit |

Luồng:

```text
ProjectCreated
  → tạo ProjectInfo (pending, slug)
Khách submit
  → status = submitted
AM approve
  → status = approved
  → sync main location + zipcode
  → khóa link public
  → phát event/automation (PDF Telegram, task…)
```

Các nhóm câu hỏi: thông tin doanh nghiệp, địa chỉ/giờ mở cửa, social/domain, marketing/khách hàng mục tiêu, yêu cầu thiết kế.

---

## 5. Location, phone, social

### 5.1 `project_locations`

| Cột | Ghi chú |
|-----|---------|
| `project_id` | FK cascade |
| `business_name`, `business_address` | |
| `email`, `booking_link`, `website`, `business_hours` | |
| `is_main` | Một main location/project (theo nghiệp vụ) |

### 5.2 `project_location_phones`

| Cột | Ghi chú |
|-----|---------|
| `project_location_id` | |
| `phone` | |
| `type` | `business / cell` |
| `additional_text` | Nhãn phụ |

### 5.3 `socials` và `social_managers`

`social_managers`:

- `name`, `manager_id`, `webhook_url` (unique, soft delete).
- Đại diện một nhà cung cấp/automation đăng bài.

`socials`:

- `name`, `link`, `social_id`, `type` (`facebook / instagram / gmb / yelp`), `social_manager_id`, `status` (`active / inactive`), `note`.
- Soft delete.

`project_location_socials`:

- Pivot `project_location_id` + `social_record_id` (FK `socials`).
- Một social có thể gắn nhiều location; nghiệp vụ giới hạn "exclusive assignment" ở service.

---

## 6. Post & lịch đăng

### 6.1 `posts`

| Cột | Ghi chú |
|-----|---------|
| `project_id` | Cascade |
| `type` | `daily / holiday` |
| `image` | URL ảnh (chuẩn hóa, bỏ query string) |
| `content`, `content_fb`, `content_ig`, `content_gmb` | Nội dung theo nền tảng |
| `scheduled_time` | Thời điểm đăng |
| `status` | `progress / approved / cancelled / posted` |
| `posted_at`, `created_by`, `updated_by` | |

### 6.2 `post_social`

| Cột | Ghi chú |
|-----|---------|
| `post_id`, `social_id` | Unique cặp |
| `status` | `pending / processing / success / failed` |
| `posted_id` | ID bài phía nền tảng (nếu có) |
| `superseded_by_post_id` | Đánh dấu bài bị thay thế khi repost |

Luồng:

```text
progress → approved → posted
     └→ cancelled
```

- `post_social` xử lý độc lập từng kênh; một post có thể thành công FB nhưng fail IG.
- `SocialPostHandler` build payload theo `SocialType`, gửi tới `webhook_url` của social manager (thường qua Pabbly).
- `app:social-post-watchdog` phát hiện bài treo; `SocialPostNowService` đăng ngay.

---

## 7. Task & Automation

### 7.1 `tasks`

| Nhóm cột | Cột |
|----------|-----|
| Định danh | `id`, `project_id`, `task_type_id`, `parent_task_id`, `triggered_by_task_id` |
| Nội dung | `title`, `description`, `note` |
| Trạng thái | `status`, `priority`, `priority_reason_id`, `reason_urgent_type`, `cancel_reason` |
| Thời gian | `start_date`, `deadline`, `completed_at` |
| Động | `extra_data` (JSONB) |
| Audit | `created_by`, `updated_by`, `deleted_by`, `done_person_id` |
| Nested set | `_lft`, `_rgt`, `depth` (subtask) |

Trạng thái và transition:

```text
pending     → to_do | in_progress | cancelled
to_do       → in_progress | pending | cancelled
in_progress → done | to_do | pending | cancelled
done        → in_progress (mở lại)
cancelled   → (terminal)
```

### 7.2 `task_types`

| Cột | Ghi chú |
|-----|---------|
| `name`, `code`, `color`, `sort_order`, `status` | |
| `max_users`, `allow_user_create` | Giới hạn assignee |
| `extra_fields` | JSONB định nghĩa form động |
| `subtask_templates` | JSONB mẫu subtask tự sinh |
| `default_title`, `default_deadline_days`, `default_assignees`, `default_assigning_group_id`, `hidden_fields`, `auto_complete_parent` | Rule mặc định |
| `show_website` | `boolean default(false)`, sau `hide_attachment`; **hiện field website trên form task** — thay `hide_website` bằng đảo giá trị `NOT hide_website` (`mpm-db` #150, BE #1595, `develop`) |

Bảng `lead_project` (`mpm-db` #155/#160, BE #1647/#1667/#1669): `id` PK, `lead_id` (bigint, không FK), `document_id` (string nullable — mã document hoá đơn IRIS), `project_id` (FK `projects` cascade), `timestamps`, unique `(lead_id, project_id)`; model `App\Models\LeadProject`, `Project::leadProjects()`, `LeadProjectService::link($leadId, $projectId, $documentId)` cập nhật `document_id` khi xác nhận/sửa hoá đơn.

Task type của Daily Post không phải cột `task_types`; cấu hình qua `config/task.php` (env `TASK_DAILY_POST_TASK_TYPE_ID`, mặc định 80).

Kiểu extra field: `text`, `number`, `date`, `select`, `select_multiple`, `checkbox`, `radio`, `textarea`, `social`, `canva_request`. Mỗi field có `input_output`, `required`, `required_for_done`, `show_when`, `default`, `width` (`integer >= 0` từ BE #1587, API V1/V2).

### 7.3 Assignee & group

- `task_assignees`: n-n task ↔ user, unique cặp.
- `task_groups`: n-n task ↔ group (thay cho cột `assigning_group_id` cũ).
- Pool: task gán group, member nhận việc; auto-assign qua `TaskAutoAssignService`, `TaskRoundRobin`.
- `groups` + `group_members`: nhóm nội bộ, có manager và `is_manager`.

### 7.4 Automation

| Bảng | Vai trò |
|------|---------|
| `automation_rules` | `trigger_type`, `conditions` (JSON), `actions` (JSON), `priority`, `is_active`, `template_key` |
| `automation_rule_runs` | Một lần chạy: `trigger_type`, `trigger_id`, `context`, `status` |
| `automation_action_executions` | Từng action: `dedupe_key` unique, `status`, `result`, `error_message` |
| `automation_rule_trigger_claims` | Chống chạy trùng trigger |

Trigger tiêu biểu: task created/updated/completed, project info submitted/approved, project created, request group created. Action: `create_task`, `update_project_field`, `update_main_location_field`, `attach_social_to_main_location`, `send_telegram`, `send_pdf_and_pin_telegram`.

---

## 8. Canva & media

### 8.1 `templates`

Template Canva: tên, thumbnail, design id, metadata. Dùng cho `CanvaRequest`.

### 8.2 `canva_requests`

| Cột | Ghi chú |
|-----|---------|
| `project_id`, `applies_to_month` | Không còn unique sau migration 2026-03-11 |
| `template_id` | Nullable |
| `canva_design_id`, `canva_design_edit_url` | |
| `current_step` | Bước pipeline hiện tại |
| `status` | `pending / processing / waiting_approval / exporting / approved / failed` |
| `error_note` | Ghi chú lỗi |
| `mode` | Tool / manual |
| `required_posts_count` | Số ảnh tối thiểu theo package |

### 8.3 `image_canva`

Mỗi ảnh là một bản ghi:

| Cột | Ghi chú |
|-----|---------|
| `project_id`, `template_id`, `applies_to_month` | |
| `status` | `progress / approved / downloading / uploaded / failed` |
| `image_raw_url`, `image_drive_url` | |
| `canva_job_id`, `canva_asset_id`, `canva_design_id`, `canva_design_edit_url` | |

Trạng thái dùng cho Post: chỉ ảnh `uploaded` (hoặc legacy `approved` + có `image_drive_url`).

### 8.4 `pool_images`

Ảnh dự trữ của project: `drive_file_id`, `file_name`, `mime_type`, `status` (`NEW / USED / UNUSABLE`), `uploaded_by`, `drive_url` (bổ sung sau). Unique index `(project_id, drive_file_id)`. Link upload công khai nằm ở `pool_image_links` (`token`, `expired_at`, `is_active`).

---

## 9. Package & subscription

### 9.1 Catalog

```text
package_categories (cây parent_id)
  └── packages (main / addon)
        ├── pricing_mode: fixed / per_unit
        ├── base_price
        ├── default_duration_months
        ├── default_quantity
        ├── allow_standalone / is_one_time / is_active
        └── rank (main)
```

### 9.2 Slot và kỳ hợp đồng

```text
ProjectSubscription  (slot dịch vụ: WEB, SEO, DIGITAL…)
  └── ProjectPackage (một kỳ thanh toán)
        └── ProjectPackageEvent (append-only)
```

`project_subscriptions`:

- `project_id`, `parent_subscription_id`, `type` (main/addon), `category_code`, `category_name`, `status`, `started_at`, `ended_at`, `close_reason`.
- Partial unique index: một main slot live trên `(project_id, category_code)`.

`project_packages`:

- Snapshot catalog: `package_code`, `package_name`, `package_type`, `category_code/name`, `rank`.
- Thời hạn: `duration_days`, `bonus_duration_days`, `duration_value/unit`, `bonus_*`.
- Giá: `purchase_price`, `quantity`, `bonus_quantity`.
- Trạng thái: `pending_activation / active / superseded / cancelled / expired / suspended / done`.
- `origin`: `manual / renew / upgrade / downgrade / migration / api / system`.
- `auto_renew`, `contract_months`, `cycle_number`, `is_invoice_confirmed`, `invoice_url`.
- `subscription_id` liên kết slot; partial unique index `project_packages_live_period_unique` (`WHERE status NOT IN ('superseded','pending_activation')`, `mpm-db` #152) đảm bảo **một kỳ live/slot nhưng nhiều kỳ tương lai `pending_activation`** cho hợp đồng auto-renew đã tạo sẵn.
- `held_at` (`datetime nullable`, `mpm-db` #154): thời điểm bắt đầu hold, backfill từ event `suspended`; `resume()` tính số ngày hold từ cột này.
- Manual Post (BE #1626/#1630/#1656, `mpm-db` #156): bảng `post_evidences` (`post_id` FK cascade, `file_manager_item_id` nullable, timestamps; **không có cột `url` hay `sequence`**, URL là SharePoint organization view link sinh runtime); `post_social.posted_link` (string 1000 nullable); `posts.type = 'manual'`.
- `webs.duplicate_from_web_id` (`bigInteger nullable`, `mpm-db` #157/#159): lưu nguồn web khi duplicate; `WebObserver` trên `customer-macusa` (#1658) tự tạo `CheckWise` khi tạo `Web`.

`project_package_events`:

- `event_type`: `created / renewed / upgraded / downgraded / cancelled / expired / suspended / resumed / price_changed`.
- `from_status`, `to_status`, `from/to_expired_at`, `amount`, `meta`, `acted_by`, `occurred_at`.
- Chỉ append, không update.

### 9.3 Luồng

```text
Mua gói        → tạo/ mở subscription → ProjectPackage(active) → event created
Gia hạn        → kỳ mới, kỳ cũ superseded/expired → event renewed
Nâng/hạ cấp    → thay package, tính chênh lệch → event upgraded/downgraded
Tạm dừng       → suspended, đóng băng thời gian
Hủy            → cancelled + close_reason
Hết hạn        → expired (job/command)
Xác nhận hóa đơn tháng → is_invoice_confirmed + event
```

---

## 10. File Manager & Pool

### 10.1 `file_manager_items` (virtual file system)

| Cột | Ghi chú |
|-----|---------|
| `project_id` | |
| `storage_driver` | `onedrive` (mở rộng `s3`, `r2`) |
| `storage_id` | Item id/object key |
| `parent_id` | Cây thư mục ảo |
| `name`, `relative_path`, `path` | |
| `mime_type`, `size_bytes`, `is_folder` | |
| `is_system` | Thư mục hệ thống, không cho đổi tên/xóa |
| `is_primary` | Logo chính |
| `thumbnail_path` | Cache WebP trên VPS |
| `deleted_at`, `deleted_by` | Thùng rác 30 ngày |

### 10.2 `file_share_links`

- `token` unique, `ttl_days` (7/14/30), `expires_at`, `item_type`, `snapshot_path`.
- Public share không cần đăng nhập; snapshot/ZIP tự xóa khi hết hạn.

### 10.3 `file_audit_logs`

- `action`, `file_item_id`, `target_name`, `ip_address`, `details`.
- Truy vết upload/download/rename/move/delete/share.

### 10.4 Pool image link

- `pool_images` + `pool_image_links` (token, project, expiry).
- Khách upload qua `/api/v2/public/pool-image/{token}` (throttle 200/phút).
- Ảnh được đưa vào Drive project và đồng bộ metadata.

---

## 11. Messaging, group, holiday

### 11.1 Bulk message

```text
message_templates (name, message_type, valid_from/to, content, image)
message_schedules (message_type, template, content_snapshot, scheduled_at, status)
message_schedule_projects (project, telegram_group_id, result_status, retry_count, error)
telegram_sent_messages (log gửi thực tế)
```

- `message_type`: `holiday / promotion / image_request / other`.
- `status`: `pending / sending / done / failed / cancelled`.
- Gửi qua Telegram bot; deferred message cho quiet hours.

### 11.2 Request Group

```text
request_groups
  ├── name, zipcode, package, sales_id, created_by, note
  ├── status: pending / approved / rejected
  ├── group_id, invite_link (sau khi n8n tạo group)
  └── customer_info (JSONB)
request_group_members (user_id, is_admin)
```

- Approve → gọi webhook n8n → n8n tạo Telegram group → callback ghi `group_id`/`invite_link`.
- Không có FK trực tiếp tới project; liên kết nghiệp vụ qua zipcode/package/name.

### 11.3 Holiday Post

```text
holidays
  ├── name, post_date
  ├── hashtags
  ├── post_info (JSONB pool nội dung)
  ├── post_cate (JSONB)
  ├── status: draft / generated / archived
  └── generated_at
```

- Chọn project đủ điều kiện (doing + digital + main location có social active).
- Thuật toán phân phối bài từ pool, tạo `posts` type `holiday`.
- Có thể approve/exclude/restore từng post; hashtag/signature áp dụng khi đăng.

### 11.4 Group nội bộ

- `groups` (name, manager_id, description) + `group_members`.
- Dùng cho task pool, assignee group, phân quyền theo nhóm.

---

## 12. Web, verification, review, feedback

### 12.1 Web/domain/VPS

```text
providers ─┬─ domains (domain_name, expiry_date, status, project_id)
           └─ vps (name, username, note)
webs (project_id, domain_id, vps_id, full_url, is_main, status,
      is_hacked, is_updated_form, web_type, mac_menu_license_*)
```

- Phục vụ kiểm tra website, license MAC Menu, cảnh báo domain/hack.
- `ProjectVerification` chạy job theo chunk, lưu `project_verification_results`.

### 12.2 Review

- `reviews` (project_id, review_id, platform, rating, content, status, group_id, SLA, reply fields).
- `review_reply_histories`: lịch sử trả lời (source, editor, content).
- Webhook n8n/Google có thể đẩy review mới; SLA auto-publish.

### 12.3 Feedback bug

- `feedback_bugs` (module, type, severity, status, title, description, device, problem, các trường tái hiện, assignee_id, audit columns).
- `checkwise_bug_lists` cho import bug từ CheckWise.
- Job `NotifyFeedbackBugResolvedJob` gửi thông báo khi xử lý xong.

---

## 13. State machine tóm tắt

| Entity | Trạng thái | Ghi chú |
|--------|------------|---------|
| Project | `new → doing → hold/done/cancelled` | Chỉ cancelled được xóa |
| ProjectInfo | `pending → submitted → approved` | Approve khóa link |
| Post | `progress → approved → posted` | `cancelled` nhánh phụ |
| PostSocial | `pending → processing → success/failed` | Độc lập từng kênh |
| Task | `pending/to_do → in_progress → done` | Done mở lại được |
| CanvaRequest | `pending → processing → waiting_approval → exporting → approved` | `failed` nhánh lỗi |
| ImageCanva | `progress → approved → downloading → uploaded` | Uploaded mới dùng được |
| ProjectPackage | `pending_activation → active → expired/superseded/cancelled/suspended` | `done` khi kết thúc |
| Subscription | `active ↔ suspended → cancelled/done/pending_payment` | **Cập nhật 12-2026:** thêm `pending_payment`; resume từ hold xuất phát `EXPIRED` giữ package `EXPIRED` + subscription `PENDING_PAYMENT`, `SUSPENDED → PENDING_PAYMENT` |
| RequestGroup | `pending → approved/rejected` | Approve qua n8n |
| Holiday | `draft → generated → archived` | Generate tạo posts |
| MessageSchedule | `pending → sending → done/failed/cancelled` | Chỉ pending sửa được |
| FileManager | active ↔ trash (soft delete) | 30 ngày trước hard delete |
| AutomationRun | `skipped / success / failed` | Action execution riêng |

---

## 14. Invariant & quy tắc chéo domain

1. **Project `full_name`** là duy nhất về nghiệp vụ theo `(name, zipcode, package)` khi import/n8n.
2. **Package code** điều khiển digital/web/SEO; feature phải kiểm tra trước khi cho tạo post/Canva/holiday.
3. **Main location** là nguồn social cho post; gắn social phải đảm bảo không trùng exclusive.
4. **Một project có tối đa một main location** (service kiểm tra, DB không unique toàn phần).
5. **Một slot subscription chỉ có một kỳ live, nhưng có thể có nhiều kỳ tương lai `pending_activation`** — partial unique index `project_packages_live_period_unique` (`mpm-db` #152).
6. **CanvaRequest tối đa 8 ảnh/đơn** (theo tài liệu nghiệp vụ hiện tại).
7. **Ảnh dùng để đăng** phải ở trạng thái `uploaded`/có Drive URL.
8. **Task done** yêu cầu output field bắt buộc và subtask hoàn tất (theo task type).
9. **Automation action** phải idempotent; `dedupe_key` chống chạy trùng.
10. **Field permission** áp dụng trước khi persist; không chỉ ẩn UI.
11. **Multi-tenant/project scope**: query phải scope theo project/AM; thiếu scope là lỗi rò rỉ dữ liệu.
12. **Xóa project** chỉ khi `cancelled`; các bảng con cascade hoặc soft delete theo thiết kế.

---

## 15. Schema ownership & migration

Hiện trạng có **hai nguồn migration**:

| Nguồn | Nội dung | Vai trò |
|-------|----------|---------|
| `mpm-db/database/migrations` | Toàn bộ schema lịch sử + bảng mới | Nguồn schema dùng chung, dùng cho sync/merge |
| `customer-macusa/database/migrations` | Bản sao lịch sử một phần | Phục vụ app cũ/test |
| `customer-macusa/Modules/*/database/migrations` | Delta do module sở hữu | Ví dụ package, dashboard snapshot |

Quy ước thực tế:

- Bảng mới thuộc domain lớn → thêm migration vào `mpm-db`.
- Delta gắn trực tiếp với code module → có thể đặt trong module (ví dụ `project_subscriptions`).
- Không sửa migration đã chạy production; luôn thêm migration mới.
- PostgreSQL-specific (partial index, JSONB, `ILIKE`, trigram) được dùng có chủ đích; test SQLite có thể bỏ qua khác biệt.

Chi tiết quy trình: [MPM Development Workflow](./mpm_development_workflow.md).

---

## 16. Mở rộng schema 12-2026

> Các bảng/cột mới từ 2026-12-09 → 12-23 (nguồn `mpm-db` `develop`, HEAD `8d6f8ee`; `origin/main` vẫn `ce2fe30` ngày 12-11). Chi tiết nghiệp vụ: [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md).

| Bảng / cột | Vai trò nghiệp vụ | PR / trạng thái |
|------------|-------------------|-----------------|
| `skills`, `skill_user`, `task_auto_assignments`, `task_type_auto_assign_settings` | Kỹ năng nhân sự + lịch sử gán + cấu hình tự gán theo task type | `mpm-db` #131 (`origin/main`) |
| `task_auto_assign_settings`, `group_id`, `task_auto_assign_setting_id` | Tái cấu trúc auto-assign thành quan hệ cha-con theo group; **chặn chạy nếu bảng con đã có dòng** | `mpm-db` #140–#142 (`develop`, `140948` xung đột unique) |
| `projects.request_group_id`, `webs.state` | Liên kết Request Group, trạng thái web | `mpm-db` #132/#134 (`origin/main`) |
| `webs.web_layout`, `color_template`, `content`, `menu_web`, `dp_show_web`, `dp_reason`; `webs.full_url`/`domain_id` nullable | Cột thiết kế web + dual pricing (rate giữ ở `projects`), hỗ trợ website nháp; **không có index trên `state`** dù tên file nhắc vậy | `mpm-db` #139 (`7ee6bcb`, `1aebf6c`, `e013872`, `develop`) |
| `tasks.web_id`, `tasks.automation_rule_id` (index + FK nullOnDelete) | Gắn task với website và lưu rule automation nguồn phát sinh task | `mpm-db` #136 (`364533a`, `1aebf6c`, `develop`) |
| `activities`, `activity_services`, `activities.transcript_text` (`longText nullable`) | Nhật ký cuộc gọi/Activity/Call Summary theo project, dịch vụ, recap, callback, ghi âm/transcript dạng text | `mpm-db` #137/#147 (`develop`) |
| `task_reasons` + pivot `task_reason_task_type` (`type`, `requires_note`, unique `(name, type)`), `tasks.deadline_reason_id`, `tasks.deadline_change_reason` | Gộp `priority_reasons` và `task_deadline_reasons` thành 1 bảng lý do; **drop 2 bảng cũ**, remap FK `tasks.deadline_reason_id` | `mpm-db` #138/#145 (`develop`, chuỗi rename liên tục) |
| `posts.media_type` (`string nullable`) | Phân loại media cho bài ADS/daily | `mpm-db` #146 (`develop`) |
| `project_login_pins` (hash, `status`, `failed_attempts`, `locked_at`), `project_client_tokens` (hash, `expires_at`, `revoked_at`, IP/UA) | PIN đăng nhập project + scoped Bearer token cho client portal | `mpm-db` #143 (`develop`) |
| `project_ads_packages` (`running_month`, `link_set_ads`, `status`, `skip_reason`, `skip_source`, unique `(project_id, package_id, running_month)`) | Gói quảng cáo theo tháng, gán Performance, lý do skip | `mpm-db` #144 (`develop`) |
| `system_settings` | Cấu hình hệ thống qua `/api/v2/system-settings` | BE #1527 (`main`) |

**Cập nhật trạng thái:** `ProjectStatus` và `SubscriptionStatus` thêm `pending_payment`; `ProjectPackage` giữ `EXPIRED` khi resume từ hold xuất phát từ `EXPIRED`, subscription chuyển `PENDING_PAYMENT`; `AdsPackageStatus` = `new/doing/done/skip`; `PostType::ADS` + `media_type`; trigger automation thêm `task.created`.

---

## 17. Nguồn tài liệu nghiệp vụ chi tiết

Đọc trực tiếp trong `E:\www\customer-macusa\docs\`:

| File | Nội dung |
|------|----------|
| `PROJECT.md` | Project, package code, location, renew/merge, field permission |
| `GET_INFO.md` | Form khảo sát, approve, đồng bộ |
| `DAILY_POSTS.md` | Lịch đăng, trạng thái, pipeline |
| `TASK_MODULE.md` | Task, task type, assignee, subtask |
| `TASK_BOARD.md` | UI board, filter, view |
| `TASK_AUTOMATION.md` | Rule, trigger, action, audit |
| `CANVA_REQUEST.md` | Tool/manual mode, trạng thái ảnh |
| `POOL_IMAGE.md` | Kho ảnh, upload link, Drive sync |
| `FILE_MANAGER.md` | VFS, share link, audit, S3/R2 roadmap |
| `HOLIDAY_POST.md` | Chiến dịch, phân phối bài |
| `GROUP_MODULE.md` | Nhóm nội bộ |
| `GROUP_REQUEST.md` | Yêu cầu nhóm Telegram qua n8n |
| `PERMISSION_ARCHITECTURE.md` | RBAC + policy + field permission |
| `SEO_SYNC_EVENTS.md` | Đồng bộ SEO |

---

## 18. Đọc tiếp

- [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)
- [MPM System Overview](./mpm_system_overview.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM API v2 Reference](./mpm_api_v2_reference.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
