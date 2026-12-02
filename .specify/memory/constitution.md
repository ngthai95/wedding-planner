# Wedding Planner Constitution

## Core Principles

### I. Chất lượng code & type-safety
Toàn bộ code MUST viết bằng TypeScript ở chế độ `strict`; cấm `any` ngầm định và cấm
`@ts-ignore` không kèm lý do. Dữ liệu vào/ra ranh giới hệ thống (form, API, DB, webhook)
MUST được validate bằng Zod, dùng chung schema giữa client và server. Lint, format và
type-check MUST qua trước khi merge.
Lý do: dự án do ít người làm trong ~12 tháng; type-safety là tuyến phòng thủ rẻ nhất chống lỗi.

### II. Test bắt buộc cho phân quyền, RLS và luồng chính (NON-NEGOTIABLE)
Mọi chính sách RLS và quy tắc phân quyền (`owner`, `partner`, `family`, `viewer`, `planner`)
MUST có test tự động chứng minh: user ngoài wedding không đọc/ghi được dữ liệu, và mỗi vai trò
chỉ làm được đúng quyền của mình. Các luồng chính (đăng nhập, tạo wedding, checklist, ngân
sách/thanh toán, khách mời, RSVP) MUST có E2E hoặc integration test. Lỗi phân quyền được xem
là lỗi chặn phát hành.
Lý do: dữ liệu khách mời và tài chính rất nhạy cảm; rò rỉ giữa các wedding là rủi ro lớn nhất.

### III. Riêng tư & bảo vệ dữ liệu cá nhân
Dự án MUST tuân thủ Nghị định 13/2023/NĐ-CP. Chỉ thu thập dữ liệu cần thiết; dữ liệu khách
mời và tài chính MUST chỉ truy cập được qua RLS theo `wedding_id`. Link RSVP/chia sẻ MUST dùng
token ngẫu nhiên không đoán được và có thể thu hồi. Hệ thống MUST hỗ trợ xuất và xoá toàn bộ
dữ liệu của một wedding theo yêu cầu. Secret không bao giờ commit vào repo; log không chứa
dữ liệu cá nhân (tên, số điện thoại, số tiền gắn với danh tính).

### IV. Multi-tenant theo wedding
Mọi bảng nghiệp vụ MUST có `wedding_id` và RLS bật. Mọi truy vấn MUST bị chặn bởi tenant;
không có đường truy cập dữ liệu chéo wedding trừ vai trò `planner` được cấp rõ ràng. Bản ghi
dùng UUID và soft delete (`deleted_at`) cùng `created_by`/`updated_at` để truy vết khi nhiều
người cùng sửa.

### V. Tiền tệ là số nguyên
Mọi số tiền MUST lưu dạng số nguyên (đơn vị nhỏ nhất của tiền tệ; VND mặc định) kèm cột
`currency`. Cấm dùng số thực (float/double) cho tiền ở bất kỳ tầng nào (DB, API, UI tính
toán). Định dạng hiển thị MUST đi qua một tiện ích chung theo locale.

### VI. i18n vi/en từ đầu
Mọi chuỗi hiển thị cho người dùng MUST nằm trong file messages (`vi`, `en`); cấm hardcode
chuỗi trong component. Tiếng Việt là locale mặc định. Ngày, số, tiền MUST định dạng theo
locale. Tính năng mới không được merge nếu thiếu bản dịch của một trong hai ngôn ngữ.

### VII. Mobile-first, hiệu năng & accessibility
Giao diện MUST thiết kế cho điện thoại trước, là PWA cài được lên màn hình chính. Trang chính
MUST đạt LCP < 2.5s trên mạng 4G mô phỏng; thao tác nhập liệu MUST dùng optimistic update.
Giao diện MUST đạt chuẩn accessibility tối thiểu WCAG 2.1 AA: tương phản màu, điều hướng bàn
phím, nhãn form, kích thước vùng chạm phù hợp cho người lớn tuổi trong gia đình.

### VIII. Đơn giản trước (YAGNI)
Kiến trúc là modular monolith chia theo feature; MUST NOT tách microservice hay thêm hạ tầng
mới khi chưa có nhu cầu đo được. Mỗi thành phần mới (thư viện, dịch vụ, tầng trừu tượng) MUST
được biện minh bằng vấn đề cụ thể. Chọn giải pháp có ít bộ phận chuyển động nhất đáp ứng được
yêu cầu.

## Ràng buộc kỹ thuật & tuân thủ

- Stack chuẩn: Next.js (App Router) + TypeScript, Supabase (Postgres, Auth, Storage), Drizzle,
  Tailwind + shadcn/ui, next-intl, TanStack Query, Vitest + Playwright. Thay đổi stack MUST đi
  qua quy trình sửa đổi Constitution.
- Chỉ dùng Postgres chuẩn và migration do Drizzle quản lý để không bị khoá nhà cung cấp.
- Phải có sao lưu DB hằng ngày và tính năng export toàn bộ wedding (Excel/JSON).
- Giấy phép bên thứ ba MUST được kiểm tra trước khi đưa vào sản phẩm thương mại (ví dụ tài
  nguyên giấy phép phi thương mại không được phân phối kèm sản phẩm).
- Quan sát: lỗi gửi về Sentry; log có cấu trúc, không chứa dữ liệu cá nhân.

## Quy trình phát triển & cổng chất lượng

- Quy trình theo Spec Kit: mỗi tính năng đi qua `specify → (clarify) → plan → tasks →
  implement`; spec là nguồn sự thật cho phạm vi.
- Cổng merge: lint, type-check, test (gồm test phân quyền/RLS), và kiểm tra i18n phải xanh.
- Lộ trình: M0 nền tảng (12/2026) → M1 MVP (02/2027) → M2 → M3 → M4 (2028). Phạm vi MVP bị cắt
  cứng; tính năng ngoài mốc hiện hành MUST đẩy sang mốc sau.
- **Đóng băng tính năng mới**: 2 tháng trước ngày cưới (cuối 2027) MUST NOT thêm tính năng
  mới; chỉ sửa lỗi, ổn định và hiệu năng.
- Thay đổi schema DB MUST kèm migration có thể rollback và cập nhật test RLS tương ứng.

## Governance

Constitution này ưu tiên hơn mọi thực hành khác của dự án. Sửa đổi MUST được ghi lại bằng văn
bản (lý do, tác động, kế hoạch migrate nếu có) và cập nhật phiên bản theo semantic versioning:
MAJOR cho thay đổi/loại bỏ nguyên tắc không tương thích ngược, MINOR cho thêm nguyên tắc hoặc
mở rộng đáng kể, PATCH cho làm rõ câu chữ. Mọi PR/review MUST kiểm tra tuân thủ; mọi ngoại lệ
(ví dụ thêm hạ tầng phức tạp) MUST có biện minh bằng văn bản trong spec hoặc plan. Rà soát
tuân thủ Constitution ở cuối mỗi mốc M0–M4. Hướng dẫn vận hành chi tiết nằm ở
`docs/00-product-and-architecture.md` và `docs/HANDOFF.md`.

**Version**: 1.0.0 | **Ratified**: 2026-12-02 | **Last Amended**: 2026-12-02
