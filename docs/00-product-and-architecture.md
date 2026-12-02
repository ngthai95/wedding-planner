# Wedding Planner — Product & Architecture (v0.1)

> Ngày cưới: cuối 2027 (còn ~12 tháng tính từ 12/2026). Ngôn ngữ: vi/en. Ưu tiên: nhanh, nhẹ, scale được.

## 1. Nguyên tắc sản phẩm

1. **Dogfood trước**: bản dùng được cho đám cưới của chủ dự án vào ~tháng 2/2027, rồi vừa dùng vừa cải tiến.
2. **Mobile-first PWA**: 80% thao tác diễn ra trên điện thoại.
3. **Nhanh hơn Excel ngay lần đầu mở**: template có sẵn, nhập liệu tối thiểu.
4. **Multi-tenant ngay từ đầu**: 1 `wedding` = 1 workspace. Mở rộng sang planner/nhà cung cấp không phải đập đi làm lại.
5. **Đặc thù VN là điểm khác biệt**: chuỗi lễ, 2 bên gia đình, mâm quả, sổ phong bì, Zalo.

## 2. Phạm vi MVP (M1) — đủ để dùng thật

| Module | Chức năng |
|---|---|
| Auth & workspace | Đăng nhập (email/Google/Zalo sau), tạo wedding, mời thành viên theo vai trò |
| Dashboard | Đếm ngược, % checklist, ngân sách còn lại, việc quá hạn/sắp tới |
| Checklist | Template theo mốc 12/9/6/3/1 tháng + theo từng lễ; assignee, hạn, trạng thái, ghi chú |
| Ngân sách | Hạng mục, dự kiến/thực tế, các khoản thanh toán (cọc, đợt 2...), nguồn tiền, cảnh báo vượt |
| Khách mời | 2 bên (nhà trai/nhà gái), nhóm quan hệ, số người, kiêng cữ, trạng thái mời/xác nhận, import CSV |
| Nhà cung cấp | Danh bạ, báo giá, trạng thái (đang xem/đã chốt), hợp đồng/file đính kèm, lịch thanh toán |
| Chia sẻ | Vai trò: `owner`, `partner`, `family` (sửa phần được giao), `viewer` |
| i18n, PWA | vi/en, cài lên màn hình chính, dùng được khi mạng yếu (đọc) |

**Ngoài MVP**: xếp bàn, RSVP online, sổ phong bì, run-sheet ngày cưới, mâm quả, marketplace, chế độ planner.

## 3. Roadmap (12/2026 → cưới)

| Mốc | Thời gian | Kết quả |
|---|---|---|
| M0 Foundation | 12/2026 | Repo, CI, auth, multi-tenant + RLS, design system, i18n, deploy |
| M1 MVP | → 02/2027 | Checklist, ngân sách, khách mời, nhà cung cấp. Bắt đầu dùng thật |
| M2 | 03–06/2027 | Xếp bàn, RSVP link (chia sẻ Zalo), lịch ăn hỏi/mâm quả, thông báo nhắc việc |
| M3 | 07–10/2027 | Run-sheet ngày cưới, sổ phong bì, export PDF/Excel, offline, hardening |
| Cưới | cuối 2027 | Dùng làm case study |
| M4 Scale | 2028 | Chế độ planner (nhiều wedding), marketplace, trả phí, template theo vùng miền |

Quy tắc: **đóng băng tính năng mới 2 tháng trước ngày cưới**, chỉ sửa lỗi và ổn định.

## 4. Kiến trúc

### Stack (chọn: ít thành phần, vận hành nhẹ)

| Lớp | Lựa chọn | Lý do |
|---|---|---|
| Frontend | **Next.js (App Router) + TypeScript** | SSR/PWA, 1 codebase FE+BE |
| UI | Tailwind + shadcn/ui | Nhanh, tuỳ biến được, accessible |
| i18n | next-intl (vi mặc định, en) | Chuẩn cho App Router |
| DB/Auth/Storage | **Supabase** (Postgres, Auth, Storage, Realtime) | Nhẹ, RLS cho multi-tenant, có thể self-host/migrate về Postgres thường |
| ORM | Drizzle | Nhẹ, type-safe, migration rõ ràng |
| Validation | Zod (dùng chung client/server) | |
| Server state | TanStack Query | |
| Hosting | Vercel + Supabase | Gần như 0 ops giai đoạn đầu |
| Test | Vitest + Playwright (E2E luồng chính) | |
| Quan sát | Sentry + log có cấu trúc | |

Vì sao không microservice/NestJS riêng: team 1 người, 1 năm. Modular monolith theo feature là đủ; ranh giới module rõ để tách sau nếu cần.

### Cấu trúc thư mục (dự kiến)

```
src/
  app/[locale]/(app)/w/[weddingId]/{dashboard,tasks,budget,guests,vendors,...}
  features/{tasks,budget,guests,vendors,...}/  # schema, service, ui, validators
  lib/{db,auth,i18n,permissions}/
  messages/{vi,en}.json
supabase/migrations/
docs/
```

### Data model (lõi)

```
user ─< member >─ wedding ─< event            (dạm ngõ, ăn hỏi, cưới, lại mặt...)
                    ├─< task (event_id?, assignee_id, due, status)
                    ├─< budget_item ─< payment (source: bride|groom|parents|gifts)
                    ├─< guest_group ─< guest (side: groom|bride, party_size, dietary, rsvp)
                    │                  └─ table_id? (M2)
                    ├─< vendor ─< quote, contract(file)
                    ├─< envelope (M3: guest_id, amount, note)
                    └─< file
member(role: owner|partner|family|viewer|planner)
```

- Mọi bảng nghiệp vụ có `wedding_id` + RLS: user chỉ thấy dữ liệu wedding mình là member.
- Tiền lưu **integer (VND, không dùng float)** + cột `currency`.
- Soft delete (`deleted_at`) + `created_by/updated_at` để có audit nhẹ khi nhiều người cùng sửa.
- ID dạng UUID v7.

### Phân quyền
`owner`/`partner`: toàn quyền. `family`: xem tất cả, sửa task/khách được giao. `viewer`: chỉ xem. `planner` (M4): nhiều wedding. Thực thi ở **RLS + kiểm tra ở service**, không chỉ ở UI.

### Phi chức năng
- **Hiệu năng**: LCP < 2.5s trên 4G; thao tác nhập liệu optimistic update.
- **Riêng tư**: dữ liệu khách mời + tài chính nhạy cảm → RLS, mã hoá at-rest (mặc định Supabase), xoá dữ liệu theo yêu cầu (Nghị định 13/2023), link RSVP dùng token ngẫu nhiên, không lộ danh sách.
- **Sao lưu**: backup DB hằng ngày + export toàn bộ wedding ra Excel/JSON (cũng là tính năng "không khoá người dùng").
- **Khả năng scale**: Postgres + index theo `wedding_id`; mọi query đều bị chặn bởi tenant nên scale ngang dễ.

## 5. Rủi ro chính & cách xử lý

| Rủi ro | Xử lý |
|---|---|
| Làm dài, không kịp dùng | M1 ở tháng 2/2027, cắt phạm vi cứng, đóng băng tính năng trước cưới |
| Người nhà không chịu dùng app | Link chia sẻ chỉ-xem, không bắt đăng ký; xuất bảng/PDF cho người lớn tuổi |
| Dữ liệu nhạy cảm | RLS ngay từ M0, test phân quyền tự động |
| Mùa vụ / retention thấp | Hướng B2B (planner) và marketplace ở M4 |
| Phụ thuộc Supabase | Chỉ dùng Postgres chuẩn + Drizzle migrations → di chuyển được |

## 6. Việc cần chốt (để vào M0)

1. Tên sản phẩm + domain.
2. Đăng nhập: email + Google trước; Zalo login để M2.
3. Brand/phong cách giao diện (tối giản sang trọng, màu chủ đạo).
4. Có thanh toán/trả phí ở M4 hay giữ miễn phí đến sau cưới.
