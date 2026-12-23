---
id: mpm_changelog_2026-12-11
title: "Nhật ký thay đổi MPM — 2026-12-11"
type: research
status: draft
tags: [mpm, changelog, daily, task, package, quick-login, pending-payment, 2026-12-11]
last_updated: 2026-12-23
---

# Nhật ký thay đổi MPM — 2026-12-11

> **Ký hiệu:** `main` = đã lên `origin/main`; `develop` = chỉ trên `origin/develop`; `chưa merge` = nhánh feature chưa vào mainline. Ngày này có 14 PR frontend được gộp vào main qua release #118/#122.

---

## 1. `mpm_fe` (Frontend Next.js)

| Commit | PR | Nội dung |
|--------|----|----------|
| `992fb8f` | #112 | Gán skills hàng loạt cho user qua `PUT /users/skills/bulk`, thêm `USER_PERMIS.UPDATE_SKILLS`, cột Skills dạng badge trên bảng user, `skillService.options`/`useSkillOptions`; xoá `mode-toggle.tsx`, thêm `data-grid-demo.tsx` |
| `8583f7e` | #113 `hotfix/task-pool-filter` | Tab Pool tôn trọng bộ lọc `pool_assignment` do người dùng chọn (`assigned`/`all`/`unassigned`) thay vì luôn ép `unassigned`; `buildTabCountVariables` dùng cùng giá trị nên số đếm khớp bảng |
| `a8749d1` | #114 `hotfix/auto-renew-monthly` | Hiện `MonthlyRenewalProgress` khi có `contract_months` **hoặc** `cycles`; `RenewEvidenceNotes` bật `auto_renew` cả khi có `new_packages`; sửa opacity của `InvoiceLinkField` khi disabled |
| `d5b9157` | #115 | `EditableText` dùng `textContent` thay `innerText` (tránh mất giá trị khi phần tử ẩn), thêm `syncDom`; `MenuEditorModal` chỉ mount `contentEditable` khi hiển thị để giữ nội dung qua các tab |
| `6e4f1ca` | #116 | Bỏ prop `isTextarea` và nhánh `<Input>` trong `FieldValueDisplay` của `LayoutFieldEditor`, thống nhất dùng `<Textarea>` |
| `51bfce1` | #117 | Sửa form sửa task type: `default_deadline_days` không còn ép mặc định `1` (để `''`/`undefined`), thêm placeholder i18n `"Enter default deadline"`; bỏ fallback `1` trong `toTaskTypePayload`/`mapTaskTypeDetailToFormValues` |
| `18b2956` | #118 ("Develop") | Merge develop → main (#112–#117); thêm `useSkillOptions`, hiển thị role (`display_name`) và skills bằng `OverflowList` + badge trong bảng user |
| `69f7e71` | #119 | Thay `Skeleton` bằng `Spinner` khi tải ảnh trong `PreviewImage`, ẩn `<img>` until loaded, mount `PhotoView` ngay cả khi chưa load để giữ thứ tự gallery theo cell; thêm `loadingElement` spinner cho `PostCardImageProvider` |
| `fb816db` | #120 | `WebDesignSection`: danh sách website `GET /projects/{id}/websites` + quick login `POST /websites/{id}/quick-login` trả `login_url` (mở tab mới qua `toastWaiting`), `WebsiteStatusBadge` (`up`/`down`/`off`), helper `toastWaiting.ts` |
| `a8386a2` | #121 | Bọc nút Quick Login bằng `PermissionGuard` với `WEBSITE_PERMIS.QUICK_LOGIN_WEBSITE_ADMIN` (`websites.quick-login.admin`) và `_TECH` (`websites.quick-login.tech`) |
| `4d5888a` | #123 | Đưa danh sách website lên trên lưới field info, thêm badge `Main`, đổi nhãn `"Last sync"` → `"Last update"`, xoá key i18n `"Enter default deadline"` |
| `747cf4a` | #124 `hotfix/deadline-businessday` | Thêm `addBusinessDaysInApiTimezone` (Thứ 2–6, UTC+7; rơi cuối tuần dời sang Thứ 2) cho `default_deadline_days` lúc tạo task; thêm tooltip `defaultDeadlineTooltip` |

*(#122, #129, #132 là merge develop→main không có diff riêng.)*

## 2. `customer-macusa` (Backend Laravel)

- **`3c145fb97`, `8c946e845`, `548610f73` · PR #1497 · main** — Nhóm điều kiện search automation rule với filter `status` (tránh lệch precedence); đổi tên action `list` → `index` trong `AutomationRuleApiController` và route.
- **`dad2083b7`, `8b4d2da9b` · PR #1495 · main** — Tính `projects.start_date` từ **toàn bộ** lịch sử mua (không chỉ lần gần nhất); thêm command `package:sync-start-date-from-history`; cập nhật `VerifyPackageDataCommand` và `Modules/Package/docs/subscription-lifecycle.md`.
- **`d8928b7db` · PR #1493 · main** — `ProjectPackageExpiryDigestNotification` trỏ link hết hạn về frontend (`config/app.php`, `.env.example`) thay vì backend.
- **`9fc1af555` · PR #1498 · main** — Dispatch event `RenewProject` sau khi mua gói thành công (`SubscriptionPurchaseService`); sau này trên `develop` bị thay bằng `NotifyProjectChangeJob`.
- **`94d66241d` · PR #1506 · main** — **Tạm dừng** schedule `package:cancel-expired` (02:00 hằng ngày) bằng cách comment trong `PackageServiceProvider`. Đã **bật lại** ngày [12-23](./mpm_changelog_2026-12-23.md) qua #1578 và merge `0a1e142a3`; hiện bật trên cả `origin/main` lẫn `origin/develop`.
- **`4d25fe7d6` · PR #1507 · main** — Thêm `CloudStorageSyncStateStore` lưu trạng thái delta sync **ngoài cache** cho OneDrive/GoogleDrive FileManager & Pool sync; `CloudStorageSettingController` đọc/ghi qua store này.
- **`167fd6584` · PR #1499 · main** — Gỡ migration `add_state_field_to_webs_table` (được đưa lại dạng khác trên `develop` ngày 12-14).
- **`4f0137a59`, `7bfa42ec9` · PR #1505 · develop** — Thêm `SubscriptionStatus::PENDING_PAYMENT` & `ProjectStatus::PENDING_PAYMENT`; `PackageExpiryService` chuyển slot hết hạn sang `pending_payment` thay `cancelled`, `SubscriptionSyncService` dẫn xuất status/label dự án (bản tương đương lên `main` ngày 12-21 qua #1564, `dac8f8e25`).
- **`7ac9773d2` · chưa merge (`fix/task-remove-auto-default-deadline`)** — Ngừng tự điền deadline mặc định trong `TaskService::createTask`.

## 3. `mpm-db` (Schema & command)

- **`f077f73` · PR #134 (merge `49ce602`) · develop ✅, `origin/main` ✅ (qua #135)** — Thêm `webs.state` (`string`, nullable, không default/index); tên file migration trùng timestamp `2026_12_11_061716_2026_12_10_083757_add_state_field_to_webs_table.php`; không backfill.
- **`ce2fe30` · PR #135 · develop → `origin/main`** — **Lần cuối `origin/main` của `mpm-db` được cập nhật** trong khoảng này; từ 12-14 mọi migration mới chỉ nằm trên `develop`.

## 4. Điểm cần lưu ý

- Schedule `package:cancel-expired` bị tắt từ hôm nay → expired slot không tự động chuyển trạng thái theo lịch; xem chuỗi hotfix các ngày [12-21](./mpm_changelog_2026-12-21.md) và [12-22](./mpm_changelog_2026-12-22.md).
- `origin/main` của `mpm-db` dừng ở `ce2fe30`; khi setup DB mới cần chú ý thứ tự chạy migration giữa `mpm-db` và backend ([MPM Development Workflow](./mpm_development_workflow.md), mục 3.3).

---
[← 2026-12-10](./mpm_changelog_2026-12-10.md) | [Mục lục](./mpm_changelog.md) | [2026-12-12 →](./mpm_changelog_2026-12-12.md)
