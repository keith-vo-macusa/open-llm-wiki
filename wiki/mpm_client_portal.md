---
id: mpm_client_portal
title: "MPM Client Portal — Cổng khách hàng clients-macusaone"
type: concept
status: draft
tags: [mpm, client-portal, nextjs, reviews, media-upload, live-process]
last_updated: 2026-12-08
---

# MPM Client Portal — Cổng khách hàng `clients-macusaone`

> **Nguồn:** `E:\www\clients-macusaone`, snapshot 2026-12-08.
> **Trạng thái repo:** branch `feature/client-live-progress`, HEAD `7b44e10` (merge PR #29 `feature/live-process-overview`), working tree sạch.
> **Đọc kèm:** [MPM System Overview](./mpm_system_overview.md), [MPM API v2 Reference](./mpm_api_v2_reference.md).

---

## 1. Tóm tắt trong 60 giây

`clients-macusaone` là **cổng public cho khách hàng cuối** của hệ sinh thái MAC USA ONE, chạy tại `clients.macusaone.com` (dev: `dev-clients.macusaone.com`). Không có đăng nhập, không có session, không có BFF: trình duyệt gọi thẳng API Laravel bằng các **link token/slug do backend sinh ra**.

Ba bề mặt chính:

| Bề mặt | Route | Nguồn link | API |
|--------|-------|------------|-----|
| **Live Process** | `/{slug}/live-process` | Slug project, AM gửi cho khách | `GET /api/v2/client/{slug}/over-view` |
| **Review Reply** | `/reply-review/{token}` | Review ticket từ Telegram/n8n | `GET/PATCH /api/v1/public/reviews/{token}` |
| **Upload Media** | `/upload-media/{token}` | Pool Image link theo tháng | `GET/POST /api/v1/media/*` |

Điểm cần nhớ:

- Đây là **app public, bảo mật bằng token trong URL** — không có auth guard, không refresh token, không cookie phiên.
- App là **Next.js 15 App Router**, không phải Next 16 như `mpm_fe`; chỉ có 3 domain module và 1 trang chủ placeholder.
- API v1 và v2 được dùng **lẫn nhau**: live process dùng v2, review/media dùng v1.
- Snapshot hiện tại mới hoàn thiện **tab Overview** của live process; các tab Website/Marketing/SEO có UI điều hướng nhưng chưa render nội dung.
- Workflow deploy trong repo vẫn là bản **VueJS cũ** (build ra `dist`), không khớp output của Next.js — xem mục 12.

---

## 2. Vai trò trong hệ sinh thái MPM

```mermaid
flowchart LR
    C[Khách hàng] --> CP[Next.js clients-macusaone]
    CP -->|public API + token/slug| API[Laravel customer-macusa]
    API -->|"CLIENTS_URL/reply-review/{token}"| CP
    API -->|"upload-media/{token}"| CP
    API -->|"CLIENTS_URL/{slug}/live-process"| CP
```

- **Không phải portal nội bộ.** AM/Designer/Content vẫn dùng `mpm_fe`; khách chỉ thấy đúng project của mình qua link được gửi.
- **Backend là nguồn link.** `ReviewService` dựng link review từ `CLIENTS_URL`; `PoolImageService` sinh link upload theo project/tháng; live process dùng `projects.slug`.
- **Không có BFF.** Khác `mpm_fe` (cookie HttpOnly + rewrite `/api/*`), app này dùng `NEXT_PUBLIC_CRM_API_BASE_URL` và gọi thẳng API host. Vì vậy CORS của backend phải cho phép origin của portal (`CORS_ALLOWED_ORIGINS`).

---

## 3. Stack

| Nhóm | Thư viện / phiên bản |
|------|---------------------|
| Framework | Next.js `^15.5.0` (App Router), React `^19.1.0`, TypeScript `^5.8.3` |
| Styling | Tailwind CSS 4, shadcn/ui (new-york), Radix UI, `tw-animate-css` |
| Data | TanStack Query 5, `react-query-kit` 3, Axios 1.9 |
| i18n | `next-intl` 4.1, message JSON en/vi |
| UI phụ trợ | `lucide-react`, `sonner`, `nextjs-toploader` |
| Build | pnpm 9 (CI), Node 24 (CI); local có thể dùng pnpm hiện hành |
| Test | **Không có test runner**; CI không chạy typecheck/lint riêng |

Khác biệt đáng chú ý so với `mpm_fe`: không có AG Grid, ECharts, TipTap, Zustand, nuqs, React Hook Form/Zod. Đây là app nhẹ, tối ưu cho public form + dashboard đọc.

---

## 4. Cấu trúc thư mục

```text
src/
├── app/
│   ├── page.tsx                      # placeholder i18n
│   ├── layout.tsx                    # metadata, providers, top loader
│   ├── [slug]/live-process/page.tsx  # server page → LiveProcessView
│   ├── reply-review/
│   │   ├── layout.tsx                # nền warning-subtle
│   │   ├── [token]/page.tsx          # review editor
│   │   └── thank-you/page.tsx
│   └── upload-media/[token]/page.tsx # media upload
├── modules/
│   ├── live-process/                 # 12 file: api, queries, types, components, view
│   ├── media-upload/                 # 17 file: api, constants, hooks, queries, types, view
│   └── review-reply/                 # 8 file: api, queries, types, views
└── shared/
    ├── api/ + lib/                   # axios client, CRM base URL
    ├── components/                   # language switcher/dropdown
    ├── constants/                    # locale, query keys
    ├── i18n/                         # LocaleProvider + next-intl
    ├── providers/                    # QueryClient + Toaster + Locale
    ├── types/                        # ApiEnvelope, AppLocale
    ├── ui/                           # badge, button, scroll-area, tabs
    └── utils/                        # CST datetime, Google Drive image
```

Quy ước: `app` page rất mỏng, chỉ await `params` rồi render view trong `modules`; toàn bộ logic nằm trong module. Không có `middleware.ts`, không có route handler BFF.

---

## 5. Routes

| Route | Loại | Mô tả |
|-------|------|-------|
| `/` | Public | Placeholder “Mac USA One — Next.js base project is ready”; không phải dashboard |
| `/{slug}/live-process` | Public | Tiến độ project cho khách; `?tab=website|marketing|seo` được ghi vào URL |
| `/reply-review/{token}` | Public token | Đọc review, sửa nội dung phản hồi, gửi |
| `/reply-review/thank-you` | Public | Trang cảm ơn sau khi gửi hoặc khi link không còn editable |
| `/upload-media/{token}` | Public token | Xem ảnh đã có, upload ảnh mới, xoá ảnh `NEW` |

Không có route đăng nhập, quên mật khẩu hay dashboard. Lịch sử repo cho thấy app từng là Vue và từng có login; commit `chore: initialize Next.js base project and remove legacy Vue files` (2026-12-07) đã bỏ các phần đó.

---

## 6. Tầng API

### 6.1 Cấu hình

```bash
NEXT_PUBLIC_CRM_API_BASE_URL=https://dev-customer.macusaone.com
NEXT_PUBLIC_CRM_API_HEADER_NAME=          # optional
NEXT_PUBLIC_CRM_API_HEADER_VALUE=         # optional
NEXT_PUBLIC_REVIEW_THANK_YOU_URL=         # optional, mặc định /reply-review/thank-you
```

- Base URL **không có slash cuối**; `crm-client.ts` tự trim và ghép path.
- Nếu cả header name và value được set, axios/fetch gắn header đó vào **mọi request**. Vì là `NEXT_PUBLIC_*`, giá trị nằm trong bundle trình duyệt — không dùng cho secret.
- `.env` local đang trỏ `https://dev-customer.macusaone.com`.

### 6.2 Axios

`shared/lib/axios-client.ts`:

- `axiosPublic` (và alias `axiosClient`) tạo với `baseURL` + `Accept: application/json`.
- Request interceptor gắn `Accept-Language` theo locale đang lưu; tự set `Content-Type: application/json` nếu có body không phải `FormData`.
- Response interceptor chỉ xử lý **403**: toast message từ API hoặc fallback đã đăng ký qua `setForbiddenFallbackMessage`.
- Không có interceptor 401/refresh vì endpoint public; lỗi mạng/5xx chỉ reject để view hiển thị.

### 6.3 React Query

`AppProviders` tạo `QueryClient` với:

```text
staleTime: 60s
retry: 1
refetchOnWindowFocus: false
```

Các query nghiệp vụ override `retry: false`. Query key tập trung tại `shared/constants/react-query-key.ts`:

| Key | Dùng cho |
|-----|----------|
| `review-detail` | `useReviewDetail` |
| `media-upload-info` | `useMediaUploadInfo` |
| `live-process-overview` | `useLiveProcessOverview` |

### 6.4 Envelope

Tất cả service đọc `ApiEnvelope<T>`:

```json
{
  "success": true,
  "message": "…",
  "data": {},
  "extra_data": {}
}
```

Service ném `Error(payload.message)` khi `success=false` hoặc thiếu `data`; view dùng `getApiErrorMessage` để lấy message API → message Axios → fallback.

---

## 7. Live Process

### 7.1 Hợp đồng

`GET /api/v2/client/{slug}/over-view` — public, không cần Bearer; slug chỉ cho `[A-Za-z0-9-]+`.

`OverviewResponse` gồm:

| Nhóm | Trường |
|------|--------|
| Project | `id`, `name`, `full_name`, `zipcode`, `package`, `address`, `logo_url`, `status` |
| Hợp đồng | `start_date`, `end_date`, `remaining_days` |
| Dịch vụ | `services.website`, `digital`, `seo_web`, `seo_map` |
| AM | `account_manager.id`, `name` |
| Hành động | `actions[]` (`title`, `description`, `service`, `primary_label`, `link_label`…) |
| Hoạt động | `recent_activity[]` (`title`, `description`, `occurred_at`) |
| Website | `stats.website.steps` (5 bước), `current_step`, `next_step`, `state`, `webs[]` (domain, `is_main`, `is_web_live`, uptime, expiry…) |
| Digital | `stats.digital.channels` (connected/total/socials), `posting_quota`, `pool_images` (NEW/USED/UNUSABLE), `posts[]` |
| SEO | `stats.seo.seo_web` / `seo_map` (keywords, top, delta, last_check) |

Backend tương ứng: `Modules/Project/app/Http/Controllers/Api/V2/Public/PublicApiController.php` và `ClientProjectLiveProcessService`.

### 7.2 UI

- **Desktop:** header 64px, logo, tabs line, language switcher, nút Contact.
- **Mobile:** header 56px + bottom tab bar; nội dung cuộn trong `ScrollArea`.
- **Contact sheet:** bottom sheet (mobile) / modal (desktop), chỉ có nút gọi số `(888) 873-7799`; copy Telegram có trong i18n nhưng chưa có link/CTA Telegram trong component.
- **Tabs hiển thị theo dịch vụ:** Website nếu `services.website`; Marketing nếu `services.digital`; SEO nếu `seo_web || seo_map`.
- **Overview:** hero project (logo, tên, package · address), card Website (5 bước `get_info → design → quality_check → your_review → go_live`, trạng thái live, domain renew), card Digital (bài đã đăng/tháng, kênh, ảnh), card SEO (top keywords, delta), card Plan (progress theo start/end/remaining_days), card Contact.
- **Trạng thái dừng:** các set `stopped/stop/done/completed/finished` được coi là dừng; website vẫn hiển thị “Online” nếu project stopped (theo logic hiện tại).

### 7.3 Giới hạn snapshot

`live-process-view.tsx` có state `activeTab` và cập nhật `?tab=`, nhưng **luôn render `OverviewTabSection`**. Chưa có view cho Website/Marketing/SEO; các component `action-list-section` đang bị comment. Backend đã có endpoint cho các tab:

- `GET /api/v2/client/{slug}/website`
- `GET /api/v2/client/{slug}/marketing`
- `GET /api/v2/client/{slug}/marketing/post?year=&month=`
- `GET /api/v2/client/{slug}/seo`

Đây là phần đang phát triển, không phải bug dữ liệu.

---

## 8. Review Reply

### 8.1 Luồng backend

1. n8n gọi `POST /api/v1/reviews` (middleware `n8n.auth`) để tạo review.
2. `ReviewService` sinh `public_token = Str::random(48)`, `token_expires_at = now + 24h` (mặc định), status ban đầu:
   - rating < 4 → `CRISIS` → `WAITING_CLIENT`, đặt SLA 24h (`resetSlaFromNow`).
   - rating ≥ 4 → `GOOD_REVIEW`.
3. Khi status là `WAITING_CLIENT` và `CLIENTS_URL` được cấu hình, backend dựng link `CLIENTS_URL/reply-review/{public_token}`.
4. Khách mở link, sửa nội dung, submit.

### 8.2 Hợp đồng

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/api/v1/public/reviews/{token}` | Trả `can_edit`, `review` (author, content, rating, status, platform, `sla_deadline_at`, `ai_suggested_reply`), `suggested_reply`, `history` |
| PATCH | `/api/v1/public/reviews/{token}/edit` | Body `{ edited_content, client_name?, source? }`; chuyển `WAITING_CLIENT → WAITING_CONTENT`, ghi history `CLIENT_EDIT`, bắn webhook n8n GMB |

Lỗi: `404` review không tồn tại; `410` token hết hạn; `422` trạng thái không cho sửa (ví dụ đã gửi trước đó).

Sau khi lưu, backend gọi `services.n8n.gmb_bad_review_edit_webhook` (nếu cấu hình) với `review_id`, `project_id`, `action=client_noted`, `customer_name`, `client_note`, `review_text`, `rating`.

### 8.3 UI

- Nếu `can_edit=false` → redirect ngay `/reply-review/thank-you`.
- Hiển thị review gốc, rating, gợi ý AI, deadline SLA; textarea cho nội dung cuối.
- Submit rỗng → lỗi `submitRequired`; thành công → `window.alert` rồi điều hướng `NEXT_PUBLIC_REVIEW_THANK_YOU_URL` hoặc `/reply-review/thank-you`.
- Thông điệp yêu cầu khách quay lại Telegram để tiếp tục.
- Dropdown ngôn ngữ riêng cho trang public.

### 8.4 Điểm lệch cần biết

- Type `PublicReviewResponse` có `client_noted?`, và editor khởi tạo draft từ `payload.client_noted`. **API hiện không trả `client_noted`**, chỉ trả `suggested_reply`; vì vậy draft luôn rỗng và gợi ý chỉ hiển thị ở khối “Suggestion from Mac”. Nếu muốn prefill, phải đổi sang `suggested_reply` hoặc bổ sung field ở backend.
- `history` được khai báo nhưng không render.
- FE gửi `source: 'CLIENT_EDIT'`, backend validate nhưng tự set `ReviewSourceType::CLIENT_EDIT`; không phải lỗi.
- `window.alert` cho phản hồi thành công là UX tạm, không phải pattern chung của app.

---

## 9. Upload Media

### 9.1 Luồng backend

Pool Image cấp link upload theo project/tháng:

- `token = Str::random(40)`, `expired_at = endOfMonth`, `is_active = true`; mỗi project/tháng chỉ có một link active.
- Link được đưa vào template tin nhắn Telegram (`upload-media/{token}`).
- Project phải có `drive_folder_id`; ảnh lưu vào Google Drive (thư mục Pool Image của project), thumbnail lấy qua `cloudFileThumbnailUrl`.

### 9.2 Hợp đồng

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/api/v1/media/upload-info/{token}` | `name`, `full_name`, `logo_url`, `expired_at`, `existing_images` |
| POST | `/api/v1/media/upload` | Multipart `token` + `file`; trả `id`, `thumbnail_url` |
| POST | `/api/v1/media/delete` | JSON `{ id, token }`; chỉ xóa ảnh status `NEW`, kiểm tra ảnh thuộc đúng project |

Backend cũng có bản v2 tương đương (`/api/v2/media/*`), nhưng **FE đang gọi v1**. Rate limit: info 600/phút, upload 200/phút, delete 300/phút.

### 9.3 Ràng buộc file

| Quy tắc | Giá trị |
|---------|---------|
| Dung lượng | 15 MB (`MAX_UPLOAD_FILE_BYTES = 15 * 1024 * 1024`; backend `max:15360` KB) |
| Định dạng | `jpg`, `jpeg`, `png`, `heic` |
| MIME check | Có; HEIC được chấp nhận nếu browser không trả MIME |
| Số file | Không giới hạn cứng; chọn nhiều, upload **đồng thời** |

### 9.4 UI & queue

- Dropzone hỗ trợ click, kéo thả, keyboard; input `multiple`.
- Queue giữ preview blob, progress; upload chạy song song từng file, không có giới hạn concurrency.
- Progress hiển thị được làm mượt: interval 60ms tiến tới `min(realProgress, 95)`, sau đó 100% khi API trả success; thumbnail thật thay blob.
- Ảnh đã có được load một lần từ `existing_images` (hỗ trợ cả array và `{ data: [] }`), sort `id` giảm dần.
- Xoá ảnh: nếu chưa có `dbId` (mới chọn, chưa upload xong) chỉ remove khỏi queue; nếu đã có `dbId` gọi API delete. **UI hiện hiển thị nút xoá cho mọi ảnh existing**, nhưng backend chỉ cho xoá ảnh `NEW`; ảnh `USED`/`UNUSABLE` sẽ trả 403.
- Ảnh Google Drive được đổi sang `https://lh3.googleusercontent.com/d/{id}` và gắn `referrerPolicy="no-referrer"`.

---

## 10. i18n & thời gian

- `LocaleProvider` bọc `NextIntlClientProvider`, import trực tiếp `messages/en.json` và `messages/vi.json`; default **en**.
- Locale lưu ở `localStorage` key `macusaone-locale`; hỗ trợ override bằng `?lang=en|vi` và migrate legacy keys `review-editor-lang`, `upload-media-lang`.
- `document.documentElement.lang` được cập nhật; không có prefix locale trên URL.
- Timezone hiển thị cố định `America/Chicago` (CST/CDT); date-only được parse bằng UTC noon để tránh lệch ngày.
- Format ngày `MM/DD/YYYY`, giờ 12h; `formatCst*` dùng `Intl` với locale truyền vào (mặc định `en-US`).
- Bản dịch live process khá đầy đủ; một số key như `monthNovember` được reference trong code nhưng không có trong JSON (fallback `undefined`), và copy Telegram chưa có UI tương ứng.

---

## 11. UI system

- Tailwind 4 với design tokens trong `src/app/globals.css`: màu semantic (`primary` cam, `success`, `warning`, `destructive`, `info`, `special`, `brand-combination-*`), radius từ 2px đến 32px, font Inter.
- shadcn/ui cấu hình `new-york`, `rsc: true`, alias UI về `@/shared/ui`; hiện chỉ có `badge`, `button`, `scroll-area`, `tabs`.
- `Badge` có nhiều `variant`/`color` (success, warning, destructive, info, special, secondary…) dùng CSS variables; là component được chia sẻ giữa các module.
- Public pages dùng nền `warning-subtle`/gradient, card bo `2xl`, logo Mac USA One; form có trạng thái loading/error/empty riêng.
- Accessibility: `aria-label`, `aria-live`, focus ring, đóng modal bằng Escape, khóa scroll body; còn dùng `window.alert` ở vài chỗ.

---

## 12. Build, môi trường & deploy

### 12.1 Script

```bash
pnpm dev        # next dev --turbopack
pnpm build      # next build
pnpm start      # next start
pnpm lint       # eslint .
pnpm typecheck  # tsc --noEmit
```

`next.config.ts`: `images.unoptimized = true`; `output: 'standalone'` chỉ bật khi **không phải Windows**.

### 12.2 CI/CD hiện tại

`.github/workflows/deploy.yml` chạy khi push `main`/`develop`:

1. checkout, setup pnpm 9, Node 24.
2. `pnpm install --frozen-lockfile`.
3. `pnpm build`.
4. SSH xoá `assets` cũ trên server.
5. SCP `dist/*` vào:
   - `main` → `/home/flashvps/clients.macusaone.com`
   - nhánh khác → `/home/flashvps/dev-clients.macusaone.com`

**Vấn đề:** workflow vẫn tên “Deploy VueJS”, comment “build VueJS thành dist”, và copy `dist/*`; trong khi Next.js build ra `.next` (hoặc `.next/standalone`), không phải `dist`. Thư mục `dist` local là bản Vue cũ (18/11/2026). Cần xác minh cơ chế deploy thật (PM2/Node standalone hay Nginx static) trước khi tin workflow này.

### 12.3 Biến môi trường

| Biến | Bắt buộc | Ghi chú |
|------|----------|---------|
| `NEXT_PUBLIC_CRM_API_BASE_URL` | Có | Base URL API, không slash cuối |
| `NEXT_PUBLIC_CRM_API_HEADER_NAME` | Không | Header tuỳ chọn gửi mọi request |
| `NEXT_PUBLIC_CRM_API_HEADER_VALUE` | Không | Giá trị header; lộ trong bundle |
| `NEXT_PUBLIC_REVIEW_THANK_YOU_URL` | Không | URL cảm ơn ngoài; rỗng thì dùng route nội bộ |

---

## 13. Rủi ro & nợ kỹ thuật

1. **Live process public bằng slug.** Không có token; ai biết/đoán slug có thể xem tên project, địa chỉ, gói, AM, số kênh, metrics. Cần đảm bảo backend chỉ trả field được phép và slug đủ khó đoán.
2. **Token nằm trong URL.** Review/upload token xuất hiện trong lịch sử trình duyệt, log proxy, Referer. Chưa thấy cấu hình `Referrer-Policy` trong `next.config.ts`; nên bổ sung header và tránh log URL.
3. **Optional header là `NEXT_PUBLIC_*`.** Nếu dùng để giả lập API key, giá trị sẽ lộ; không phù hợp cho secret. (Backend còn hardcode default `X-API-Key` cho nhóm `public/projects`, nhưng portal hiện không dùng nhóm này.)
4. **Review prefill sai field.** `client_noted` không có trong response; draft luôn rỗng. Sửa ở FE hoặc bổ sung backend.
5. **Delete ảnh không đúng trạng thái.** UI cho xoá mọi ảnh existing; backend chỉ cho `NEW`. Nên disable nút theo `status` hoặc hiển thị lý do.
6. **Deploy workflow lệch Next.js.** Như mục 12.2; rủi ro deploy không cập nhật hoặc ghi đè nhầm.
7. **Không có test.** Không có unit/e2e; CI không chạy lint/typecheck riêng (Next build có type-check mặc định). Các luồng token/expiry/upload nên có test tay hoặc e2e.
8. **Tab live process chưa có nội dung.** Website/Marketing/SEO chỉ đổi URL và tab active; nội dung vẫn là Overview.
9. **Root `/` là placeholder.** Không có landing page thật; truy cập sai link sẽ thấy “Next.js base project is ready”.
10. **Upload đồng thời không giới hạn.** Chọn nhiều file lớn có thể tạo nhiều request song song; nên thêm concurrency limit (ví dụ 2–3) và retry.
11. **Nhánh mới chưa merge.** `origin/fix/media-upload-sync-ui` có commit `1220809` (2026-12-08) sửa lỗi concurrent delete/upload; snapshot này chưa gồm.
12. **Tài liệu backend còn gọi portal là app Vue.** `POOL_IMAGE.md`, `FILE_MANAGER.md` và `.env.example` (`CLIENTS_URL`, comment “workspace Vue”) chưa cập nhật theo bản Next.js.

---

## 14. Vị trí trong tài liệu MPM

- Tổng quan hệ thống: [MPM System Overview](./mpm_system_overview.md)
- Hợp đồng API backend: [MPM API v2 Reference](./mpm_api_v2_reference.md) — mục 5.8 có nhóm `/client/*`
- Domain review/pool image: [MPM Domain Model](./mpm_domain_model.md) — mục 11.1 và 12.2
- Quy trình phát triển backend: [MPM Development Workflow](./mpm_development_workflow.md)

Khi tài liệu này khác code trong `E:\www\clients-macusaone`, code hiện tại thắng.
