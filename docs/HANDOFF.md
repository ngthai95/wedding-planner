# Handoff — trạng thái dự án (02/12/2026)

## Bối cảnh
Chủ dự án (Leader tại Zalo, 32 tuổi) làm webapp wedding planner cho đám cưới của chính mình (**cuối 2027**), sau đó nhân rộng. Ưu tiên: nhanh, nhẹ, scale được. Ngôn ngữ vi/en. Trả lời bằng tiếng Việt, phân tích kỹ nhưng gọn.

## Đã quyết định
- Stack: Next.js (App Router) + TypeScript, Supabase (Postgres/Auth/Storage), Drizzle, Tailwind + shadcn/ui, next-intl, PWA, Vercel.
- Modular monolith; multi-tenant (`wedding` = workspace) + RLS ngay từ M0.
- Tiền lưu integer VND + cột `currency`.
- Lộ trình: M0 (12/2026) → M1 MVP (02/2027, bắt đầu dùng thật) → M2 (03–06) → M3 (07–10) → đóng băng tính năng 2 tháng trước cưới → M4 scale (2028).
- Chi tiết: `docs/00-product-and-architecture.md`.

## Đã làm
- Viết tài liệu product + architecture (đã push).
- Cài Spec Kit (`.specify/`, skill `speckit-*`) và UI/UX Pro Max (`.claude/skills/ui-ux-pro-max`) (đã push).
- Branch: `claude/gracious-planck-wr1n97`. Chưa tạo PR.

## Lưu ý
- Cần restart phiên Claude Code để các skill mới nạp.
- UI/UX Pro Max có giấy phép CC-BY-NC-4.0 (phi thương mại, theo npm) → kiểm tra trước khi giữ trong repo thương mại (M4).

## Còn chờ chủ dự án chốt
1. Tên sản phẩm + domain (tạm: `wedding-planner`).
2. Đăng nhập: đề xuất email + Google trước, Zalo login ở M2.
3. Phong cách giao diện + màu chủ đạo.
4. Có thu phí ở M4 hay miễn phí đến sau cưới.

## Bước tiếp theo
Chạy theo thứ tự: `/speckit-constitution` → `/speckit-specify` (M0/M1) → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`. Dùng `docs/00-product-and-architecture.md` làm đầu vào.
