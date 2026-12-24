---
id: mpm_changelog_2026-12-24
title: "Nhật ký thay đổi MPM — 2026-12-24"
type: research
status: draft
tags: [mpm, changelog, daily, activity, ads, project, 2026-12-24]
last_updated: 2026-12-24
---

# Nhật ký thay đổi MPM — 2026-12-24

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`. Đợt cập nhật này ghi nhận commit mới duy nhất trên `mpm_fe origin/develop` (`3e24401` → `3d91ba6`, PR #155, 24/12); 4 repo còn lại không đổi `main`/`develop`. Mọi nhận định dựa trên `git diff` thực tế, không dựa vào subject commit.

---

## 1. `mpm_fe` (Frontend Next.js)

### `3d91ba6` · PR #155 (`Chore/sundry`) · `origin/develop`

PR gộp nhiều chỉnh sửa (67 file, +1588/−1045), trọng tâm là **đổi hợp đồng Activity theo BE #1582**, **đồng bộ Ads theo BE #1575**, **chuyển Dual Price Rate sang Core Info** và **sửa upload/filter/task**.

#### 1.1 Activity / Call Summary — khớp Spatie Media Library (BE #1582)

- `activityService.createActivity` bỏ `multipart/form-data`, gửi thẳng JSON `CreateActivityRequest`; `editActivity` đổi từ `POST` multipart `_method: PATCH` sang **`PATCH` JSON** (`/projects/{projectId}/activities/{activityId}`).
- Thêm `activityService.uploadActivityMedia(projectId, { kind: 'recording' | 'transcript', file })` → `POST /projects/{projectId}/activities/files` (multipart `kind` + `file`, có `onUploadProgress`), trả `FileResponse`; kèm 2 hook `useUploadActivityMedia` và `useUploadActivityMediaFile`.
- Payload tạo/sửa Activity thay `recording`/`transcript` (`File`) bằng `recording_media_ids`/`transcript_media_ids` (`number[]`); chi tiết thay `recording_item_id`/`transcript_item_id` và `recording`/`transcript` đơn lẻ bằng `recordings`/`transcripts` (`FileResponse[]`). `mapActivityDetailToFormValues`, `buildCreateActivityRequest`, `map-activity-server-field`, `resetFieldsHiddenByCallStatus` cập nhật theo.
- `FormRecordSection` thay preview đơn file bằng `ActivityMediaUploadField`: **chọn nhiều file, tự upload ngay** khi chọn, theo dõi tiến độ, **retry khi lỗi**, xoá file mới hoặc file cũ (`hiddenExistingIds`); render `ActivityMediaUploadRow` + `ExistingFileAttachmentRow` trong `activity-media-attachment.tsx`. Yêu cầu `project_id` hợp lệ trước khi upload.
- Validation `createActivityFormSchema`: thêm `variant: 'create' | 'schedule'` (chỉ `action: 'save', variant: 'create'` bắt buộc `services` + `call_result`; `ScheduleSheet` dùng `variant: 'schedule'` nên không bắt buộc 2 field này); `ScheduleServiceSection` gọi `clearErrors('services')` khi xoá row.
- `buildActivityName` đổi nhãn call type từ `label` → `code`, bỏ dấu phẩy trước phần zipcode/project; `EditActivityPage` hiển thị tiêu đề `Call Summary #<activityId>` (trước bỏ qua `activityId`); sau khi sửa Activity gọi `handleRefresh()` thay vì `goToActivityList()`.
- **`FormCallDetailSection`**: ô customer dùng `ComboboxCreateEmpty` → mở `NewCustomerModal` khi gõ tên chưa có, tự thêm option mới và `setValue('customer_id', ...)` sau khi tạo — tạo customer ngay trong form Activity.

#### 1.2 Ads Management — khớp BE #1575

- `CreateAdsPackageForm`/`schema`/`types`/`sheet`: **bỏ `package_id`** khỏi form, payload và schema (không còn dropdown gói DIGITAL); backend tự resolve MAIN/DIGITAL package.
- `EditAdsPackageForm`/`edit-ads-package-schema`: `status = DONE` bắt buộc `link_set_ads` là URL hợp lệ (`linkRequired`/`linkInvalid`); `skip_reason` chỉ hiển thị và bắt buộc khi `status = SKIP`, tự xoá giá trị/lỗi khi đổi sang trạng thái khác.
- `ListAdsView`: **bỏ filter `project_id`**, đổi nhãn filter `Performance` → `PM Set`.

#### 1.3 Project Info — chuyển Dual Price Rate sang Core Info

- `dp_rate_amount`/`dp_rate_unit` dời từ `WEB_DESIGN_FIELDS` + `UpdateWebDesignRequest`/`EditWebDesignSheet` sang **`CORE_INFO_FIELDS` + `UpdateCoreInfoRequest` + `EditCoreInfoSheet`** (nhập số + toggle `%`/`$`), thêm vào `createUpdateCoreInfoSchema` và `mapProjectToCoreInfoFormValues`.
- `WebDesignSection`: chỉ render `InfoCard` "Web & Design" khi có website, thêm mô tả card, icon `GlobeIcon`, gộp header thành `CollapsibleTrigger`; `WebsiteItem` thêm nút copy URL, nút `Edit` (chưa gắn handler), bỏ `FieldValue copyable` và badge `live` trùng; `WebsiteStateBadge` đổi màu/variant (`build` → `revert`, `suspended` → `secondary` + `outline`); `InfoCard` nhận `icon`, bo góc `rounded-3xl`; thêm 3 key mô tả card trong `en.json`.

#### 1.4 Task, Combobox & Upload chung

- `TaskAttachment`: nút Remove trước đây **không có onClick** giờ xoá attachment khỏi state và `media_ids`; bỏ `media_id` trùng, dùng `file.id` làm `media_ids` (khớp `TaskMediaFile`).
- `tasks-status-quick-bar.tsx` thêm `resolveTabOwnedFilters(query)` dùng chung cho `TaskTableView` và tab count: giá trị URL thắng,otherwise lấy filter cấu trúc của tab (`statuses`, `pool_assignment`, `task_type`) ngay từ lần fetch đầu; bỏ `useEffect` đồng bộ trễ sang URL trong `TasksView`.
- `ComboboxSelect`/`ComboboxMultiSelect` hỗ trợ slot `empty`/`footer` nhận `{ keyword }`, trích `ComboboxCreateEmpty` và `resolveComboboxSlot`; `ProjectSelect` refactor dùng `useInfiniteSelectOptions`.
- `useUploadProgress` viết lại theo `requestAnimationFrame`: 1→50 theo axios, 50→90 chờ server, `complete()` animate 90→100 (~3s) rồi giữ 1s mới resolve; `useUploadPendingMediaFiles` và `useCreateFeedback` `await complete()` thay vì `wait(350)`.
- Sửa layout grid `minmax(0,1fr)` trong `LayoutFieldEditor`/`LayoutPageTab`; export `BadgeVariant`/`BadgeColor`.

#### 1.5 Code đang dở (không coi là tính năng phát hành)

- `src/app/(dashboard)/call-summary/page.tsx` mới nhưng chỉ render chữ `test` (`ListActivityView` bị comment), link sidebar `/call-summary` cũng bị comment.
- `src/modules/activity/views/list.txt` (207 dòng) là bản copy danh sách Activity chưa hoàn thiện (thiếu `projectId`, `filterSiteValues`...).

**Trạng thái nhánh:** `mpm_fe origin/main` = `f9fa23f` (23/12, #154); `origin/develop` = `3d91ba6` (24/12, #155). #155 **chỉ có trên `develop`**.

## 2. Các repo còn lại

`customer-macusa` (`0e8eaa36b` / `0a1e142a3`), `mpm-db` (`ce2fe30` / `8d6f8ee`), `wpm` (`4699b6a2` / `13c85312`), `clients-macusaone` (`b3a3f28` / `827df9a`): **không có commit mới** trên `main`/`develop`.

## 3. Trạng thái nhánh tại thời điểm ghi

| Repo | `origin/main` | `origin/develop` | Độ lệch |
|------|---------------|------------------|---------|
| `mpm_fe` | `f9fa23f` (23/12, #154) | `3d91ba6` (24/12, #155) | #155 (Activity media, Ads, Dual Price Rate, task/upload) chỉ trên `develop` |
| `customer-macusa` | `0e8eaa36b` (23/12, #1581) | `0a1e142a3` (23/12, merge `main`) | Đã đồng bộ #1578–#1581; `develop` mang thêm #1575/#1576/#1582–#1585 |
| `mpm-db` | `ce2fe30` (11/12, #135) | `8d6f8ee` (22/12, #147) | `main` tụt 15 commit migration |
| `wpm` | `4699b6a2` (23/12, #623) | `13c85312` (21/12, #620) | `main` hơn #622/#623 |
| `clients-macusaone` | `b3a3f28` (28/05) | `827df9a` (18/11) | Không đổi |

## 4. Việc tồn đọng

1. **Đối chiếu hợp đồng Activity FE #155 ↔ BE #1582:** FE giờ gửi JSON `recording_media_ids`/`transcript_media_ids`, `PATCH` JSON khi edit, upload riêng qua `POST .../activities/files` (`kind` + `file`) — bỏ hẳn multipart `_method: PATCH`; kiểm tra backend chấp nhận `PATCH` và trả `recordings`/`transcripts` mảng `FileResponse`.
2. **Ads FE #155 ↔ BE #1575:** form create không còn gửi `package_id`; form edit chặn `DONE` thiếu `link_set_ads` URL hợp lệ — khớp rule `url` của backend.
3. **Dual Price Rate:** trên `develop`, `dp_rate_amount`/`dp_rate_unit` chỉ còn sửa được ở Core Info sheet; verify field permission `canViewField`/`canEditField` cho 2 field này và payload `UpdateCoreInfoRequest` ở backend.
4. Xem lại #155 các đoạn WIP (`/call-summary` render `test`, `list.txt`, nút `Edit` trên `WebsiteItem` chưa gắn handler) trước khi merge `develop` → `main`; khôi phục CI frontend (#133).
5. `mpm-db` `origin/main` vẫn dừng 12-11; migration `2026_12_16_140948` xung đột unique auto-assign chưa xử lý.

---
[← 2026-12-23](./mpm_changelog_2026-12-23.md) | [Mục lục](./mpm_changelog.md) | [Change Log](./mpm_change_log.md)
