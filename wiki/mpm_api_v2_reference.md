---
id: mpm_api_v2_reference
title: "MPM API v2 — Hợp đồng API và danh mục endpoint"
type: research
status: draft
tags: [mpm, api, rest, passport, reference, laravel]
last_updated: 2026-12-08
---

# MPM API v2 — Hợp đồng API và danh mục endpoint

> **Nguồn:** route files trong `E:\www\customer-macusa\Modules\*\routes\V2\*` và `routes/api.php`, snapshot 2026-12-08.
>
> Đây là danh mục **rút gọn theo domain**; danh sách đầy đủ luôn đọc từ route file tương ứng. Scramble UI: `/docs/v2` (Basic Auth).

---

## 1. Cách gọi API

### 1.1 Từ frontend

Frontend dùng Axios với `baseURL: '/api'`. Ví dụ:

```text
axiosPrivate.get('/projects')
→ trình duyệt: GET /api/projects
→ Next BFF gắn Bearer
→ upstream: GET {NEXT_PUBLIC_API_URL}/projects
→ thực tế: GET /api/v2/projects
```

Vì `NEXT_PUBLIC_API_URL` đã bao gồm `/api/v2`.

### 1.2 Gọi trực tiếp backend

```text
Base URL local:  http://customer-macusa.test/api/v2
Base URL prod:   https://<api-host>/api/v2
Authorization:   Bearer <access_token>
Accept:          application/json
Accept-Language: en | vi
```

### 1.3 Auth guard

| Guard | Dùng cho |
|-------|----------|
| `auth:api` (Passport) | Hầu hết endpoint v2 |
| `web` + `auth:api,web` | File Manager (hỗ trợ cả session và token) |
| Public | Một số endpoint `/public/...` |
| `n8n.auth` | `/api/v1/external/n8n/...` |

---

## 2. Hợp đồng response

### 2.1 Thành công

```json
{
  "success": true,
  "message": "Data retrieved successfully",
  "data": {},
  "extra_data": {}
}
```

### 2.2 Phân trang

```json
{
  "success": true,
  "message": "Data retrieved successfully",
  "data": [],
  "pagination": {
    "page_size": 20,
    "page_index": 1,
    "total_page": 10,
    "total": 200
  }
}
```

### 2.3 Lỗi

| HTTP | Shape / ý nghĩa |
|------|-----------------|
| 400 | Request không hợp lệ |
| 401 | Chưa đăng nhập/token hết hạn |
| 403 | Không có quyền, user inactive |
| 404 | Không tìm thấy resource |
| 409 | Optimistic lock conflict |
| 422 | Validation: `{ success:false, message, errors }` |
| 429 | Rate limit |
| 500 | Server error (message bị ẩn ở production) |
| 503 | Maintenance |

Lỗi validation:

```json
{
  "success": false,
  "message": "The email field is required.",
  "errors": {
    "email": ["The email field is required."]
  }
}
```

---

## 3. Auth

| Method | Path | Mô tả | Auth |
|--------|------|-------|------|
| POST | `/auth/login` | Email/password → token | Public |
| POST | `/auth/refresh` | Rotate refresh token → access token | Public (cookie/body) |
| GET | `/auth/{driver}/redirect` | Bắt đầu SSO (driver `microsoft`) | Public |
| GET | `/auth/{driver}/callback` | Nhận callback SSO | Public |
| POST | `/auth/logout` | Revoke token | Bearer |
| POST | `/auth/password/forgot` | Gửi mail reset (3/phút) | Public |
| GET | `/auth/password/reset/{token}` | Redirect/form reset | Public |
| POST | `/auth/password/reset` | Đặt lại mật khẩu (5/phút) | Public |
| POST | `/auth/password/change` | Đổi mật khẩu (5/phút) | Bearer |

Ghi chú:

- Response login trả `access_token`, `refresh_token`, `user`; refresh token còn được set cookie `mpm_auth_token` / `mpm_auth_token_dev`.
- Access token TTL 15 phút (production) / 2 phút (local); refresh token 30 ngày.
- Login rate limit 10 lần/phút theo email + IP.
- Microsoft SSO giới hạn domain qua `MICROSOFT_ALLOWED_DOMAIN`.

---

## 4. System

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/modules` | Danh sách module + trạng thái bật/tắt |
| PATCH | `/modules/{module}` | Bật/tắt module (`enabled: bool`) |

Quyền: `modules.viewAny`, `modules.update`. Toggle ghi `modules_statuses.json`, cache 120 giây.

---

## 5. Project

### 5.1 Project

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/projects` | Danh sách + filter + phân trang |
| POST | `/projects` | Tạo project |
| GET | `/projects/options` | Option cho select |
| GET | `/projects/option-images` | Option ảnh |
| GET | `/projects/options/holiday-post` | Project đủ điều kiện holiday |
| GET | `/projects/search` | Tìm kiếm command palette |
| POST | `/projects/resolve-folder-id` | Resolve folder cloud |
| GET | `/projects/{id}` | Chi tiết (`?with_permissions=true`) |
| GET | `/projects/{id}/live-process` | Dữ liệu live process |
| PATCH | `/projects/{id}` | Cập nhật (optimistic lock) |
| POST | `/projects/{id}/create-folder` | Tạo folder project |
| POST | `/projects/{id}/renew` | Gia hạn project/package |
| GET | `/projects/{id}/history` | Lịch sử thay đổi |
| GET | `/projects/{id}/history/changed-by-options` | Filter người thay đổi |

### 5.2 Location & phone & social

| Method | Path | Mô tả |
|--------|------|-------|
| POST | `/projects/{projectId}/locations` | Tạo location |
| PATCH | `/locations/{location}` | Sửa location |
| DELETE | `/locations/{location}` | Xóa location |
| POST | `/locations/{location}/phones` | Thêm phone |
| PATCH | `/locations/{location}/phones/{phone}` | Sửa phone |
| DELETE | `/locations/{location}/phones/{phone}` | Xóa phone |
| POST | `/locations/{location}/socials` | Gắn social |
| DELETE | `/locations/{location}/socials/{social}` | Bỏ social |

Quy ước: nested create, flat mutate.

### 5.3 Project customer

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/projects/{projectId}/customers/options` | Option customer |
| POST | `/projects/{projectId}/customers` | Gắn customer |
| DELETE | `/projects/{projectId}/customers/{customer}` | Bỏ customer |

### 5.4 Project info / Get Info

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/project-infos` | Danh sách |
| POST | `/project-infos` | Tạo |
| GET | `/project-infos/{id}` | Chi tiết |
| PATCH | `/project-infos/{id}` | Cập nhật |
| DELETE | `/project-infos/{id}` | Xóa |
| PUT | `/project-infos/{projectInfo}/approval` | Approve |
| GET | `/project-infos/{id}/pdf` | Tải PDF |
| GET | `/projects/{id}/project-info` | Get Info theo project |

Public:

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/public/project-infos/{slug}` | Form công khai |
| PATCH | `/public/project-infos/{slug}` | Khách submit (log activity as customer) |

### 5.5 Settings

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/projects/{id}/settings` | Đọc settings JSON |
| PATCH | `/projects/{id}/settings` | Cập nhật settings |

### 5.6 Mac Menu

| Method | Path | Mô tả |
|--------|------|-------|
| PATCH | `/projects/{id}/mac-menu-content` | Cập nhật nội dung menu |
| POST | `/projects/{id}/mac-menu/export-csv` | Export CSV |
| POST | `/projects/{id}/mac-menu/sync-to-web` | Đẩy lên website |
| POST | `/projects/{id}/mac-menu/sync-from-web` | Kéo từ website |
| GET | `/projects/{id}/mac-menu/history` | Lịch sử |
| POST | `/projects/{id}/mac-menu/history/{activity}/restore` | Khôi phục |
| GET | `/projects/{id}/mac-menu/webs` | Danh sách web |

### 5.7 Dashboard

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/projects/dashboard/account-manager/overview/kpi` | KPI tổng quan AM |
| GET | `/projects/dashboard/account-manager/expiring` | Project sắp hết hạn |
| GET | `/projects/dashboard/account-manager/expired-in-progress` | Hết hạn nhưng còn doing |

### 5.8 Public / client

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/public/projects` | Danh sách public |
| GET | `/public/projects/{id}` | Chi tiết public |
| POST | `/public/projects/{id}/event-media` | Upload media sự kiện |
| POST | `/public/projects/{id}/event-media/confirm` | Xác nhận upload |
| GET | `/client/{slug}/over-view` | Live process cho khách |
| GET | `/client/{slug}/website` | Website status |
| GET | `/client/{slug}/marketing` | Marketing |
| GET | `/client/{slug}/marketing/post` | Bài marketing |
| GET | `/client/{slug}/seo` | SEO |

Các endpoint `/client/...` được dùng bởi [MPM Client Portal](./mpm_client_portal.md).

---

## 6. Task

### 6.1 Task

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/tasks` | Danh sách/filter |
| GET | `/tasks/counts` | Đếm theo tab |
| GET | `/tasks/calendar` | Task calendar |
| POST | `/tasks` | Tạo task |
| GET | `/tasks/{id}` | Chi tiết |
| PATCH | `/tasks/{id}` | Cập nhật |
| DELETE | `/tasks/{id}` | Xóa |
| GET | `/tasks/{id}/history` | Lịch sử |
| GET | `/tasks/{id}/subtasks` | Subtask |
| POST | `/tasks/{id}/subtasks` | Tạo subtask |
| GET | `/tasks/assignees/options` | Option assignee |
| GET | `/tasks/groups/{groupId}/members` | Member của group |
| GET | `/tasks/reassign-peers` | Peer có thể reassign |
| POST | `/tasks/bulk-reassign` | Reassign hàng loạt |
| POST | `/tasks/{id}/assignees` | Thêm assignee |
| DELETE | `/tasks/{taskId}/assignees/{assigneeId}` | Bỏ assignee |
| POST | `/tasks/attachments` | Upload file |
| DELETE | `/tasks/attachments/{mediaId}` | Xóa file |
| GET | `/tasks/projects/{projectId}/template` | Template task |
| GET | `/tasks/projects/{projectId}/template-variables` | Biến template |
| GET | `/tasks/projects/{projectId}/get-page` | Get page |
| GET | `/tasks/elementor/page-content` | Nội dung Elementor |
| POST | `/tasks/mac-menu/jobs` | Tạo job Mac Menu |
| GET | `/tasks/mac-menu/jobs/{job}` | Trạng thái job |

### 6.2 Task type

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/task-types` | Danh sách |
| GET | `/task-types/options` | Option |
| POST | `/task-types` | Tạo |
| GET | `/task-types/{id}` | Chi tiết |
| PUT/PATCH | `/task-types/{id}` | Cập nhật |
| DELETE | `/task-types/{id}` | Xóa |
| GET | `/task-types/{id}/form-config` | Cấu hình form động |
| GET | `/task-types/assignees/users` | User assignee |
| GET | `/task-types/assignees/groups` | Group assignee |

> **Payload V1/V2 (`develop`, #1587/#1595):** `POST`/`PUT`/`PATCH` `/task-types` chấp nhận **`show_website`** (`nullable|boolean`, mặc định `false`; **đã thay `hide_website` với giá trị đảo** qua #1595) và `extra_fields.*.width` (`nullable|integer|min:0`); `TaskTypeResource` V1/V2 + `/task-types/{id}/form-config` trả `show_website`. DB: `mpm-db` #148 thêm `hide_website`, #150 rename đảo sang `show_website`. FE #157 gửi `show_website`, `extra_fields[].width` (1–4, mặc định 4) và `show_process` cho `MAC_MENU`.

### 6.3 Dashboard

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/tasks/dashboard/account-manager/overview` | Task overview AM |
| GET | `/tasks/dashboard/web/overview/kpi` | KPI web team |
| GET | `/tasks/dashboard/web/overview/monthly-trends` | Xu hướng tháng |
| GET | `/tasks/dashboard/web/overview/allocation` | Phân bổ |
| GET | `/tasks/dashboard/web/overview/action-design` | Action design |
| GET | `/tasks/dashboard/web/members` | Thành viên |
| GET | `/tasks/dashboard/web/critical-tasks` | Task critical |
| GET | `/tasks/dashboard/web/urgent-tasks` | Task urgent |
| GET | `/tasks/dashboard/web/redesign` | Redesign |

### 6.4 Priority reason & task point

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/priority-reasons` | Danh sách/tạo |
| GET | `/priority-reasons/options` | Option |
| GET | `/priority-reasons/{id}` | Chi tiết |
| PUT/PATCH | `/priority-reasons/{id}` | Sửa |
| DELETE | `/priority-reasons/{id}` | Xóa |
| GET/POST | `/task-points` | Danh sách/tạo |
| DELETE | `/task-points/{id}` | Xóa |

### 6.5 Automation

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/automation/metadata` | Metadata trigger/action/field |
| GET | `/automation/flow` | Dashboard flow |
| GET | `/automation/rules` | Danh sách rule |
| POST | `/automation/rules` | Tạo rule |
| GET | `/automation/rules/{id}` | Chi tiết |
| PUT/PATCH | `/automation/rules/{id}` | Sửa |
| POST | `/automation/rules/{id}/toggle` | Bật/tắt |
| DELETE | `/automation/rules/{id}` | Xóa |
| GET | `/automation/rules/{id}/logs` | Log chạy |
| GET | `/automation/rules/{id}/logs/stats` | Thống kê log |

---

## 7. Post

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/posts/calendar` | Lịch post toàn hệ thống |
| GET | `/posts/folder-images` | Ảnh từ folder |
| GET | `/posts/counts` | Đếm |
| POST | `/posts` | Tạo post |
| POST | `/posts/bulk` | Tạo hàng loạt |
| PUT | `/posts/bulk` | Sửa hàng loạt |
| PATCH | `/posts/bulk/approval` | Duyệt hàng loạt |
| PATCH | `/posts/bulk/progress` | Chuyển progress |
| DELETE | `/posts/bulk` | Xóa hàng loạt |
| GET | `/posts/{id}` | Chi tiết |
| PUT | `/posts/{id}` | Cập nhật |
| DELETE | `/posts/{id}` | Xóa |
| PATCH | `/posts/{id}/status` | Đổi trạng thái |
| PATCH | `/posts/{id}/approval` | Duyệt |
| POST | `/posts/{id}/reposts` | Repost |
| POST | `/posts/{id}/publish` | Đăng ngay |
| GET | `/projects/{projectId}/posts` | Post theo project |
| GET | `/projects/{projectId}/posts/context` | Caption/logo context |
| GET | `/projects/{projectId}/socials` | Social của main location |

### 7.1 Manual Post V2 (`develop`, #1626)

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/projects/{projectId}/manual-posts` | Danh sách manual post theo project, lọc `month`/`year`; trả thêm `manual_counts: {posted, scheduled}` |
| POST | `/projects/{projectId}/manual-posts` | Tạo từ `rows[]` (`post_dates[]`, **`platforms[]`** #1629, `content`, `evidences[]`, `link`/`links[platform]`) |
| GET | `/manual-posts/{id}` | Chi tiết (`ManualPostResource`) |
| POST | `/manual-posts/{id}` | Cập nhật (`post_date`, **`platforms`**, `content`, `evidences` thay toàn bộ nếu có) |
| DELETE | `/manual-posts/{id}` | Xoá |

> `PostType::Manual`, `status=posted`, `post_social.status=success` → không vào auto-post/post-now; evidence ≤5 file ≤5MB (`jpg/jpeg/png/webp`) lưu `/Report/Digital` qua `post_evidences` (**không có cột `url`/`sequence`**; #1630 `evidences[].url` là **SharePoint organization view link** sinh batch runtime từ `storage_id`, không lưu DB). `platforms` map sang social duy nhất ở main location, trùng → 422. Migration `post_evidences` + `post_social.posted_link` đã bổ sung ở `mpm-db` #156 (`develop`).

---

## 8. Canva

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/canva-request` | Danh sách/tạo |
| GET | `/canva-request/{id}` | Chi tiết |
| PUT/PATCH | `/canva-request/{id}` | Sửa |
| DELETE | `/canva-request/{id}` | Xóa |
| POST | `/canva-request/upload-images` | Upload ảnh |
| POST | `/canva-request/{id}/designs` | Tạo design |
| GET | `/canva-request/projects/options` | Project option |
| GET | `/templates` | Danh sách template |
| GET | `/templates/options` | Option |
| POST | `/templates` | Tạo |
| GET | `/templates/{id}` | Chi tiết |
| PUT | `/templates/{id}` | Sửa |
| DELETE | `/templates/{id}` | Xóa |
| GET | `/templates/thumbnail/{canvaTemplateId}` | Thumbnail |
| PATCH | `/image-canvas/status` | Đổi trạng thái hàng loạt |
| POST | `/image-canvas/downloads` | Tải lại ảnh |
| GET | `/image-canvas/available-for-post` | Ảnh dùng được cho post |

---

## 9. Pool Image

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/projects/{project}/pool-images/counts` | Đếm |
| GET | `/projects/{project}/pool-images` | Danh sách |
| GET | `/projects/{project}/pool-images/upload-link` | Link upload đang active |
| POST | `/pool-images/sync/{project}` | Đồng bộ Drive |
| GET | `/media/upload-link` | Tạo link upload |
| PATCH | `/media/{poolImage}/move` | Di chuyển ảnh |
| GET | `/media/upload-info/{token}` | Thông tin link public (600/phút) |
| POST | `/media/upload` | Upload public (200/phút) |
| POST | `/media/delete` | Xóa public (300/phút) |

---

## 10. Package

| Method | Path | Mô tả |
|--------|------|-------|
| POST | `/package-categories` | Tạo category |
| GET | `/package-categories/options` | Option |
| GET | `/package-categories/{id}` | Chi tiết |
| PUT | `/package-categories/{id}` | Sửa |
| DELETE | `/package-categories/{id}` | Xóa |
| POST | `/packages` | Tạo gói |
| GET | `/packages/stats` | Thống kê |
| GET | `/packages/options` | Option |
| GET | `/packages/{id}` | Chi tiết |
| PUT | `/packages/{id}` | Sửa |
| DELETE | `/packages/{id}` | Xóa |
| GET | `/projects/{project}/packages` | Gói của project |
| GET | `/projects/{project}/packages/overview` | Tổng quan |
| GET | `/projects/{project}/packages/history` | Lịch sử |
| GET | `/projects/{project}/packages/invoice` | Tra hóa đơn |
| GET | `/projects/{project}/packages/iris-invoices` | Danh sách hoá đơn IRIS theo `crm_url` (portal lead link), qua n8n (#1649/#1653, `develop`; V1 tương tự) |
| POST | `/projects/{project}/packages/iris-invoice-details` | Chi tiết hoá đơn IRIS theo `crm_url` + `document_ids[]` (#1651/#1653) |
| GET | `/packages/invoices/{leadId}_{documentId}` | PDF hoá đơn IRIS **inline**, stream từ upstream (chuyển từ route web, `auth:api`, #1661/#1663) |
| GET | `/packages/invoices/{leadId}_{documentId}/download` | Tải PDF hoá đơn IRIS (`Content-Disposition: attachment`, #1663) |

> **Invoice link (#1654/#1665/#1666):** `invoice_link` chấp nhận URL `http(s)` hợp lệ hoặc path tương đối `/packages/invoices/{leadId}_{docId}` (`Support\InvoiceLink`, `Rules\ValidInvoiceLink`); FE #172/#173 dùng `/packages/invoices/{id}` (tải PDF qua `auth:api`) và `/projects/invoices/[id]` (trang public xem qua iframe). Khi xác nhận/sửa hoá đơn, `document_id` được lưu vào `lead_project` (#1667/#1669).
| GET | `/projects/{project}/packages/purchase-status` | Trạng thái mua |
| GET | `/projects/{project}/packages/resolve-label` | Resolve label |
| POST | `/projects/{project}/packages/purchase` | Mua |
| POST | `/projects/{project}/packages/renew` | Gia hạn/đổi gói |
| POST | `/projects/{project}/packages/confirm-all-invoices` | Xác nhận hàng loạt |
| GET | `/project-packages/{projectPackage}/history` | Lịch sử kỳ |
| POST | `/project-packages/{projectPackage}/confirm-invoice` | Xác nhận hóa đơn |
| PATCH | `/project-package-events` | Cập nhật **nhóm event** (`event_ids[]` cùng renewal group, `auto_renew`, `contract_months`, ngày/hoá đơn...) qua `applyMany()` (#1648; thay `POST /project-package-events/{event}`) |
| DELETE | `/project-package-events/{event}/rollback` | **Rollback giao dịch cuối** trên slot: xoá event/period/slot hoặc khôi phục trạng thái trước, cần permission `project_packages.rollback` (#1607, `develop`; route V1 tương tự) |
| PATCH | `/project-packages/{projectPackage}` | **Adjust period** (`start_date`, `to_expired_at`, `duration_value/unit`, `amount`, `bonus_*`, `cycle_number`, `contract_months`, `auto_renew`, hoá đơn); ghi event `adjusted`, đồng bộ scheduled cycles + project (#1642, `develop`) |

> **Renew invariants (`develop`, #1605/#1606):** `buildCyclesSummary()` anchor từ period hiện theo `id` giảm dần (sửa backdated); cấm `keepExpiredAt` khi `autoRenew = true`, cấm start date trước `started_at` hiện tại; thông báo lỗi validation chi tiết hơn.

---

## 11. Customer, Social, Group

### 11.1 Customer

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/customers` | Danh sách/tạo |
| GET | `/customers/{customer}` | Chi tiết |
| PUT/PATCH | `/customers/{customer}` | Sửa |
| DELETE | `/customers/{customer}` | Xóa |

### 11.2 Social & manager

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/socials` | Danh sách/tạo |
| GET | `/socials/options` | Option |
| GET | `/socials/lookup` | Tìm social theo link |
| GET | `/socials/{social}` | Chi tiết |
| PUT/PATCH | `/socials/{social}` | Sửa |
| DELETE | `/socials/{social}` | Xóa |
| GET/POST | `/social-managers` | Danh sách/tạo |
| GET | `/social-managers/options` | Option |
| GET | `/social-managers/{id}` | Chi tiết |
| PUT/PATCH | `/social-managers/{id}` | Sửa |
| DELETE | `/social-managers/{id}` | Xóa |

### 11.3 Group nội bộ

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/groups` | Danh sách/tạo |
| GET | `/groups/users` | User picker |
| GET | `/groups/members/options` | Option member |
| GET | `/groups/{id}` | Chi tiết |
| PUT/PATCH | `/groups/{id}` | Sửa |
| DELETE | `/groups/{id}` | Xóa |
| POST | `/groups/{id}/members` | Thêm member |
| DELETE | `/groups/{id}/members/{userId}` | Bỏ member |

### 11.4 Request Group

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/request-groups` | Danh sách |
| GET | `/request-groups/members` | Member picker |
| POST | `/request-groups` | Tạo |
| GET | `/request-groups/{id}` | Chi tiết |
| PUT | `/request-groups/{id}` | Sửa |
| DELETE | `/request-groups/{id}` | Xóa |
| POST | `/request-groups/{id}/members/preview` | Preview member |
| POST | `/request-groups/{id}/approve` | Duyệt |

---

## 12. Holiday

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/holiday-posts` | Danh sách/tạo campaign |
| GET | `/holiday-posts/latest-excluded-projects` | Project bị loại gần nhất |
| GET | `/holiday-posts/{id}` | Chi tiết |
| PUT | `/holiday-posts/{id}` | Sửa |
| DELETE | `/holiday-posts/{id}` | Xóa |
| GET | `/holiday-posts/{id}/excluded-projects` | Project loại trừ |
| POST | `/holiday-posts/{id}/generate` | Sinh bài |
| POST | `/holiday-posts/{id}/resync` | Đồng bộ lại |
| GET | `/holiday-posts/{id}/rescan` | Quét lại |
| GET | `/holiday-posts/{id}/posts` | Bài đã sinh |
| PATCH | `/holiday-posts/{id}/posts/approve` | Duyệt bài |
| PATCH | `/holiday-posts/{id}/posts/{postId}` | Sửa bài |
| PATCH | `/holiday-posts/{id}/posts/{postId}/exclude` | Loại bài |
| PATCH | `/holiday-posts/{id}/posts/{postId}/restore` | Khôi phục |

---

## 13. User, Role, Permission

### 13.1 User

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/user/profile` | Profile hiện tại |
| PUT | `/user/profile` | Cập nhật profile |
| GET/POST | `/users` | Danh sách/tạo |
| GET | `/users/options` | Option |
| GET | `/users/{user}` | Chi tiết |
| PUT/PATCH | `/users/{user}` | Sửa |
| DELETE | `/users/{user}` | Xóa |
| PATCH | `/users/{user}/status` | Đổi trạng thái |
| POST | `/users/{user}/impersonate` | Impersonate |
| POST | `/users/impersonation/leave` | Thoát impersonate |

### 13.2 Role & permission

| Method | Path | Mô tả |
|--------|------|-------|
| GET/POST | `/roles` | Danh sách/tạo |
| GET | `/roles/options` | Option |
| GET | `/roles/{role}` | Chi tiết |
| PUT/PATCH | `/roles/{role}` | Sửa |
| DELETE | `/roles/{role}` | Xóa |

> **`develop`, #1592:** tên role được chuẩn hoá `UPPER_SNAKE_CASE` khi tạo/sửa; unique kiểm tra theo dạng chuẩn (bắt trùng cả seed có dấu cách như `MEDIA MANAGER`); role seed `UserRole::SUPER_ADMIN` bị chặn xem/sửa/xoá qua `findById()` (403). `GET /users/options` hỗ trợ `group` (FE #158 dùng `group=PERFORMANCE&roles[]=PERFORMANCE`).

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/permissions` | Toàn bộ permission |
| GET | `/permissions/me` | Permission của user hiện tại |

### 13.3 Field permission

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/field-permissions/matrix` | Ma trận |
| PUT | `/field-permissions/matrix` | Cập nhật ma trận |
| POST | `/field-permissions/screens` | Tạo screen |
| PUT | `/field-permissions/screens/{screenKey}` | Sửa screen |
| DELETE | `/field-permissions/screens/{screenKey}` | Xóa screen |
| POST | `/field-permissions/fields` | Tạo field |
| PUT | `/field-permissions/screens/{screenKey}/fields/{fieldKey}` | Sửa field |
| DELETE | `/field-permissions/screens/{screenKey}/fields/{fieldKey}` | Xóa field |

---

## 14. File Manager

Tất cả route dưới `/projects/{projectId}/file-manager`, middleware `web` + `auth:api,web`.

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/items` | Danh sách file/folder |
| GET | `/tree` | Cây thư mục |
| POST | `/folders` | Tạo folder |
| POST | `/upload` | Upload nhỏ |
| POST | `/upload-session` | Tạo session upload lớn |
| POST | `/confirm-upload` | Xác nhận upload |
| PATCH | `/items/{id}/rename` | Đổi tên |
| POST | `/items/move` | Di chuyển |
| POST | `/items/approve` | Duyệt pool image |
| POST | `/items/reject` | Từ chối pool image |
| GET | `/items/{id}/download` | Tải file |
| GET | `/items/{id}/stream-zip` | ZIP stream |
| GET | `/items/{id}/content` | Nội dung file |
| GET | `/items/{id}/thumbnail` | Thumbnail |
| GET | `/items/{id}/share-internal` | Share nội bộ |
| POST | `/items/share-internal` | Share nội bộ hàng loạt |
| GET | `/items/{id}/audit-logs` | Audit log |
| POST | `/items/{id}/share` | Tạo public share link |
| GET | `/backup`, `/backup/stream` | Backup |
| POST | `/zip` | Tải ZIP hàng loạt |
| GET | `/exports/{exportId}` | Trạng thái export |
| GET | `/exports/{exportId}/download` | Tải export |
| GET | `/jobs/{jobId}` | Trạng thái job |
| GET | `/trash` | Thùng rác |
| DELETE | `/items` | Xóa mềm |
| POST | `/trash/restore` | Khôi phục |
| DELETE | `/trash/permanent` | Xóa vĩnh viễn |

Public:

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/public/share/{token}` | Xem share link |
| GET | `/public/share/{token}/download` | Tải |
| POST | `/public/pool-image/{token}` | Upload pool ảnh (200/phút) |
| POST | `/file-manager/webhooks/onedrive` | Webhook OneDrive (120/phút) |

---

## 15. Bulk Message

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/bulk-messages/schedules` | Danh sách lịch |
| POST | `/bulk-messages/schedules` | Tạo lịch |
| GET | `/bulk-messages/schedules/recipients` | Recipient |
| GET | `/bulk-messages/schedules/recipient-ids` | Recipient ids |
| GET | `/bulk-messages/schedules/{id}` | Chi tiết |
| PATCH | `/bulk-messages/schedules/{id}` | Sửa |
| POST | `/bulk-messages/schedules/{id}/cancel` | Hủy |
| GET | `/bulk-messages/schedules/{id}/preview` | Preview nội dung |
| GET | `/bulk-messages/schedules/{id}/projects` | Project nhận |
| POST | `/bulk-messages/schedules/{id}/projects/retry` | Retry |
| DELETE | `/bulk-messages/schedules/{id}/projects` | Xóa project khỏi lịch |
| GET | `/bulk-messages/templates` | Danh sách template |
| POST | `/bulk-messages/templates` | Tạo |
| GET | `/bulk-messages/templates/options` | Option |
| GET | `/bulk-messages/templates/{id}` | Chi tiết |
| PATCH | `/bulk-messages/templates/{id}` | Sửa |
| GET | `/bulk-messages/templates/{id}/preview` | Preview |
| GET | `/bulk-messages/telegram-sent-messages` | Lịch sử gửi |
| GET | `/bulk-messages/telegram-sent-messages/{id}` | Chi tiết |
| DELETE | `/bulk-messages/telegram-sent-messages/{id}` | Xóa log |

---

## 16. External & webhook (v1)

Các endpoint phục vụ automation cũ, không thuộc MPM FE:

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/api/v1/external/n8n/projects/by-full-name` | Tìm project theo full name |
| GET | `/api/v1/external/n8n/projects/{id}/get-info/url` | Lấy link Get Info |
| PUT | `/api/v1/external/n8n/projects/{id}/telegram-group-id` | Cập nhật group id |
| POST | `/api/v1/external/n8n/projects` | Tạo project |
| POST | `/api/v1/external/n8n/capture/customers` | Capture customer |
| POST | `/api/v1/external/n8n/customers` | Tạo customer |
| GET | `/api/v1/external/n8n/projects/{id}/customers` | Customer của project |
| POST | `/api/v1/external/n8n/projects/{id}/upload-image` | Upload ảnh |
| POST | `/api/v1/external/n8n/seo/sync` | Đồng bộ SEO |
| GET | `/api/v1/external/n8n/projects/{id}` | Thông tin project |
| POST | `/hooks/mac-auto-post-social` | Callback auto-post |

Auth n8n: middleware `n8n.auth` (token cấu hình trong `config/services.php`).

---

## 17. Bổ sung API 12-2026

> **Cập nhật 12-2026:** các nhóm endpoint mới phát sinh sau snapshot 12-08. Trạng thái `main`/`develop` và nghiệp vụ xem [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md).

| Nhóm | Method / Path | Mô tả | Trạng thái |
|------|---------------|-------|------------|
| Auth | `POST /api/v2/auth/refresh` | Nhận `refresh_token` **trong body**; backend **không còn set refresh cookie** (#1484) | `main` |
| Skills | `/api/v2/skills` CRUD, `/skills/options`, `PUT /users/{id}/skills`, `PUT /users/skills/bulk` | Quản lý kỹ năng và gán hàng loạt (#1470/#1480–#1492) | `main` |
| Auto-assign | `/api/v2/task-auto-assign-settings` CRUD | Cấu hình tự gán task theo nhóm/skill (#1470/#1533) | `main` |
| Website | `GET /projects/{id}/websites`, `GET /websites/{id}`, **`PATCH /websites/{id}`**, `POST /websites/{id}/quick-login` | Quick login qua WPM, `can_quick_login` + log txt (#1499–#1504); `PATCH` cập nhật web design (`color_template`, `web_layout`, `menu_web`, `content`, `web_page_content`, **`dp_show_web`, `dp_reason`** #1608) theo field permission **`projects.info.edit`** trên `main` (#1646 đảo lại từ `projects.info.website.edit` của #1602; `develop` vẫn dùng `projects.info.website.edit` → lệch nhánh) + `ActivityLogTrait`/`SUBJECT_WEB`; 5 field design đã bị xoá khỏi `UpdateProjectRequest` V2/legacy (#1586, #1591, `mpm-db` #149, #1602) | `main` / `develop` (`PATCH` chỉ `develop`) |
| Request Group | `GET /request-groups/{id}/meta` | Meta packages/addons/invoice_link/auto_renew/crm_url (#1479) | `main` |
| System Settings | `/api/v2/system-settings` (index/store/show/update/destroy) | Cấu hình hệ thống (#1527) | `main` |
| Reasons | `/api/v2/task-reasons` (thay `/priority-reasons`), `/task-deadline-reasons`, `DELETE /task-reasons/{id}` bỏ param `type` | Gom priority/deadline; `deadline_reason_id` trên task (#1540/#1550), `mpm-db` #145 gộp bảng | `develop` |
| Activity | `GET/POST /projects/{projectId}/activities`, `POST /projects/{projectId}/activities/files`, `GET/PATCH /activities/{activityId}`, `POST /activities/{activityId}/customer-recap/send` | Call Summary; #1582 chuyển file sang Spatie Media Library (`ActivityMediaResource`, `media_ids`) + permissions `activities.*`; **FE #155** gửi JSON `recording_media_ids`/`transcript_media_ids`, upload riêng multipart `kind` + `file` lên `.../activities/files`, edit dùng `PATCH` JSON (bỏ multipart `_method: PATCH`), đọc `recordings`/`transcripts` mảng `FileResponse`; **#1588 bỏ giới hạn 500 MB/extension/MIME**, collection tạm `activity_pending_attachments`; **#1590 gỡ file chuyển sang collection `detached` thay vì xoá, có thể gắn lại cùng `media.id`**; **#1598 OneDrive path `Call/Record/` / `Call/Transcript/` theo `activity_file_kind` (cùng tên ghi đè)** (#1513/#1560/#1565/#151–#153/#1582/#155/#1588/#1590/#1598) | `develop` |
| Ads | `/api/v2/ads-management` (index/store/show/update, `/dashboard`, `/dashboard/block-reasons`, `/package-distribution`, `/setup-staff`, `/account-manager-progress`, **`/package-warnings`**, `/skip-reasons`, `/assign-performance`, `/export`, `/import`) | Gói ads theo `running_month`; create tự resolve `package_id` từ `digitalPackageLetter()` khớp catalog MAIN/DIGITAL active (#1534/#148/#1575/#1589); job `project:generate-monthly-ads-packages` (#1576/#1589, gồm `DOING` + `PENDING_PAYMENT`, tối đa 1 gói/project/tháng) | `develop` |
| Login PIN | `GET/POST /projects/{id}/login-pin`, `POST .../reset`, `POST /public/{slug}/verify-pin` | PIN 6 số lưu hash, khoá sau sai nhiều lần (401) (#1526/#1535); FE #145 reset PIN + OTP | `develop` |
| Task website | `web_id` trên task create/update/detail | Chọn website theo project (#146/#149); `mpm-db` #136 | `develop` |
| Client portal | `/api/v2/client/...` qua `ClientPortalApiController` + scoped Bearer token | Thay `PublicApiController` (#1526, **breaking**) | `develop` |

---

## 18. Rate limit & bảo mật

| Nhóm | Giới hạn |
|------|----------|
| Login | 10/phút theo email + IP |
| Forgot password | 3/phút |
| Reset/change password | 5/phút |
| Public pool upload | 200/phút |
| Public upload info | 600/phút |
| Public media delete | 300/phút |
| OneDrive webhook | 120/phút |

Nguyên tắc:

- Không tin input; validate bằng FormRequest.
- Authorization bằng Policy + field permission.
- Không trả stack trace ở production.
- Token/secret không xuất hiện trong response/log.
- Public token có TTL, không đoán được.

---

## 19. Đọc tiếp

- [MPM — Nghiệp vụ & thay đổi chi tiết tháng 12/2026](./mpm_business_changes_2026_12.md)
- [MPM Backend Architecture](./mpm_backend_architecture.md)
- [MPM Domain Model](./mpm_domain_model.md)
- [MPM Frontend Architecture](./mpm_frontend_architecture.md)
- [MPM Development Workflow](./mpm_development_workflow.md)
