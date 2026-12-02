# Feature Specification: M0 Foundation — Nền tảng Wedding Planner

**Feature Branch**: `claude/gracious-planck-wr1n97` (thư mục spec: `001-m0-foundation`)

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "M0 Foundation: nền tảng cho webapp Wedding Planner (vi/en, mobile-first PWA). Đăng nhập email/Google; tạo wedding (workspace); mời thành viên với vai trò owner, partner, family, viewer; cách ly dữ liệu giữa các wedding và quyền theo vai trò kiểm chứng bằng test tự động; chuyển đổi vi/en; PWA cài được; layout mobile-first có điều hướng tới các module placeholder; CI và deploy."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Đăng nhập và tạo wedding đầu tiên (Priority: P1)

Một cô dâu/chú rể mở ứng dụng trên điện thoại, đăng nhập bằng email hoặc Google, rồi tạo "wedding" của mình với tên, ngày cưới và ngôn ngữ ưa thích. Sau đó họ thấy màn hình chính của wedding với đếm ngược ngày cưới.

**Why this priority**: Không có tài khoản và wedding thì không có module nào dùng được. Đây là lát cắt nhỏ nhất mang lại giá trị.

**Independent Test**: Người dùng mới đăng nhập, tạo wedding, thoát ra rồi đăng nhập lại và vẫn thấy đúng wedding với đúng thông tin.

**Acceptance Scenarios**:

1. **Given** người dùng chưa có tài khoản, **When** đăng nhập bằng email hoặc Google lần đầu, **Then** tài khoản được tạo và họ được dẫn tới bước tạo wedding.
2. **Given** người dùng đã đăng nhập chưa có wedding, **When** nhập tên, ngày cưới, ngôn ngữ hợp lệ và xác nhận, **Then** wedding được tạo, họ là `owner` và thấy màn hình chính với số ngày còn lại.
3. **Given** người dùng đã có wedding, **When** đăng nhập lại ở thiết bị khác, **Then** họ vào thẳng wedding của mình.
4. **Given** biểu mẫu tạo wedding, **When** để trống tên hoặc nhập ngày cưới không hợp lệ, **Then** hiện thông báo lỗi rõ ràng bằng ngôn ngữ hiện tại và không tạo wedding.

---

### User Story 2 - Cách ly dữ liệu và phân quyền theo vai trò (Priority: P1)

Dữ liệu của mỗi wedding là riêng tư. Người ngoài wedding không thấy gì. Trong wedding, mỗi vai trò (`owner`, `partner`, `family`, `viewer`) chỉ làm được đúng việc của mình, và điều này được kiểm chứng bằng test tự động.

**Why this priority**: Dữ liệu khách mời và tài chính rất nhạy cảm (Constitution II, III, IV). Phải đúng từ nền tảng, vì sửa muộn rất tốn kém.

**Independent Test**: Bộ test tự động tạo 2 wedding với đủ các vai trò và chứng minh ma trận quyền bên dưới; test này chạy trong CI.

**Acceptance Scenarios**:

1. **Given** người dùng A thuộc wedding 1 và người dùng B thuộc wedding 2, **When** A cố đọc hoặc ghi dữ liệu của wedding 2, **Then** bị từ chối và không lộ sự tồn tại của dữ liệu.
2. **Given** người dùng không đăng nhập, **When** truy cập bất kỳ dữ liệu wedding nào, **Then** bị từ chối.
3. **Given** một `viewer`, **When** cố thay đổi dữ liệu hoặc thành viên, **Then** bị từ chối.
4. **Given** `owner` hoặc `partner`, **When** thay đổi cài đặt wedding và quản lý thành viên, **Then** thành công.
5. **Given** thành viên `family`, **When** truy cập wedding, **Then** xem được nội dung chung nhưng không quản lý thành viên hay xoá wedding.

---

### User Story 3 - Mời người thân tham gia (Priority: P2)

`owner` hoặc `partner` mời vợ/chồng, bố mẹ, anh chị em vào wedding bằng link hoặc email, gán vai trò. Người được mời mở link, đăng nhập và tự động vào đúng wedding với đúng vai trò.

**Why this priority**: Cưới là việc của nhiều người; chia sẻ là lý do chính để không dùng Excel cá nhân. Tuy nhiên có thể dùng một mình trước nên xếp sau P1.

**Independent Test**: Owner tạo lời mời cho vai trò `family`, người thứ hai mở link, đăng nhập và thấy wedding với quyền của `family`.

**Acceptance Scenarios**:

1. **Given** owner đang ở màn hình thành viên, **When** tạo lời mời với một vai trò, **Then** nhận được link duy nhất để chia sẻ (ví dụ qua Zalo) hoặc gửi email.
2. **Given** người nhận mở link hợp lệ, **When** đăng nhập hoặc đăng ký, **Then** họ trở thành thành viên với đúng vai trò đã mời.
3. **Given** link đã hết hạn hoặc đã bị thu hồi hoặc đã dùng, **When** mở link, **Then** hiện thông báo rõ ràng và không cấp quyền.
4. **Given** owner xem danh sách thành viên, **When** đổi vai trò hoặc gỡ một thành viên, **Then** quyền thay đổi có hiệu lực ngay ở lần truy cập kế tiếp.
5. **Given** wedding chỉ còn một `owner`, **When** cố gỡ hoặc hạ quyền owner đó, **Then** bị chặn.

---

### User Story 4 - Dùng song ngữ vi/en (Priority: P2)

Người dùng chuyển đổi giữa tiếng Việt và tiếng Anh bất cứ lúc nào; mặc định là tiếng Việt. Toàn bộ giao diện, thông báo lỗi, ngày tháng đều theo ngôn ngữ đã chọn.

**Why this priority**: Yêu cầu bắt buộc của Constitution VI và làm sau sẽ rất tốn công. Không chặn các luồng P1.

**Independent Test**: Chuyển ngôn ngữ và kiểm tra mọi màn hình M0 hiển thị đúng, không còn chuỗi của ngôn ngữ kia hoặc chuỗi thiếu.

**Acceptance Scenarios**:

1. **Given** người dùng mới, **When** mở ứng dụng, **Then** giao diện bằng tiếng Việt.
2. **Given** người dùng đổi sang tiếng Anh, **When** điều hướng qua các màn hình, **Then** mọi nội dung hiển thị tiếng Anh và lựa chọn được ghi nhớ.
3. **Given** một ngày cưới, **When** hiển thị, **Then** định dạng theo ngôn ngữ đang chọn.

---

### User Story 5 - Cài lên màn hình chính và điều hướng mobile-first (Priority: P3)

Người dùng cài ứng dụng lên màn hình chính điện thoại, mở như một app, và điều hướng bằng thanh điều hướng thân thiện với ngón tay tới 5 module (hiện là trang giữ chỗ): dashboard, checklist, ngân sách, khách mời, nhà cung cấp.

**Why this priority**: Làm khung cho M1; có thể kiểm thử độc lập nhưng giá trị trực tiếp thấp hơn các luồng trên.

**Independent Test**: Trên điện thoại, cài lên màn hình chính, mở, và chuyển qua đủ 5 mục điều hướng mà không bị cuộn ngang.

**Acceptance Scenarios**:

1. **Given** trình duyệt điện thoại hỗ trợ, **When** người dùng chọn cài đặt, **Then** ứng dụng có biểu tượng và mở ở chế độ toàn màn hình giống app.
2. **Given** màn hình nhỏ, **When** xem bất kỳ màn hình nào, **Then** nội dung vừa chiều ngang, vùng chạm đủ lớn, không cuộn ngang.
3. **Given** một module chưa phát triển, **When** người dùng mở nó, **Then** thấy trang giữ chỗ rõ ràng thay vì lỗi.
4. **Given** mất kết nối, **When** mở ứng dụng, **Then** hiện thông báo thân thiện về trạng thái ngoại tuyến thay vì trang lỗi của trình duyệt.

---

### Edge Cases

- Người dùng đăng nhập cùng một email bằng cả email lẫn Google: hệ thống phải gộp thành một tài khoản hoặc báo lỗi rõ ràng, không tạo tài khoản trùng.
- Một người thuộc nhiều wedding (ví dụ là khách của wedding bạn bè): có cách chọn/chuyển wedding đang làm việc.
- Người được mời đã là thành viên của wedding: không tạo thành viên trùng.
- Lời mời bị mở bởi người không đúng người dự định (với lời mời gắn email): xử lý theo quy tắc ở Assumptions.
- Ngày cưới ở quá khứ hoặc rất xa: kiểm tra hợp lệ và hiển thị đếm ngược phù hợp (đã qua/đếm ngược).
- Phiên đăng nhập hết hạn giữa chừng: yêu cầu đăng nhập lại và giữ người dùng ở nơi họ đang đứng.
- Chuyển ngôn ngữ khi đang nhập biểu mẫu: không mất dữ liệu đã nhập.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Hệ thống MUST cho phép người dùng đăng ký và đăng nhập bằng email hoặc tài khoản Google, và đăng xuất.
- **FR-002**: Hệ thống MUST cho phép người dùng đã đăng nhập tạo một wedding với tên, ngày cưới và ngôn ngữ; người tạo MUST trở thành `owner`.
- **FR-003**: Hệ thống MUST validate dữ liệu đầu vào ở mọi biểu mẫu và hiển thị lỗi dễ hiểu theo ngôn ngữ hiện tại.
- **FR-004**: Hệ thống MUST cách ly hoàn toàn dữ liệu giữa các wedding: người dùng chỉ truy cập được dữ liệu của wedding mình là thành viên.
- **FR-005**: Hệ thống MUST hỗ trợ bốn vai trò `owner`, `partner`, `family`, `viewer` và áp dụng ma trận quyền nhất quán: `owner`/`partner` toàn quyền quản lý wedding và thành viên; `family` xem và sửa phần được cho phép, không quản lý thành viên; `viewer` chỉ xem.
- **FR-006**: Quyền MUST được thực thi ở phía máy chủ/dữ liệu, không chỉ ẩn nút ở giao diện.
- **FR-007**: Bộ test tự động MUST chứng minh cách ly giữa các wedding và ma trận quyền theo vai trò, và MUST chạy trong CI; thất bại chặn merge.
- **FR-008**: `owner`/`partner` MUST tạo được lời mời bằng link duy nhất (và gửi qua email) kèm vai trò; lời mời MUST có hạn dùng và thu hồi được.
- **FR-009**: Người nhận lời mời hợp lệ MUST trở thành thành viên với đúng vai trò sau khi đăng nhập; lời mời hết hạn, bị thu hồi hoặc đã dùng MUST không cấp quyền.
- **FR-010**: Hệ thống MUST cho phép xem danh sách thành viên, đổi vai trò, gỡ thành viên, và MUST chặn việc gỡ/hạ quyền `owner` cuối cùng.
- **FR-011**: Người dùng thuộc nhiều wedding MUST chọn/chuyển được wedding đang làm việc.
- **FR-012**: Hệ thống MUST hỗ trợ tiếng Việt (mặc định) và tiếng Anh cho toàn bộ giao diện, thông báo và định dạng ngày; lựa chọn MUST được ghi nhớ.
- **FR-013**: Ứng dụng MUST cài được lên màn hình chính điện thoại và mở ở chế độ giống ứng dụng, có biểu tượng và tên.
- **FR-014**: Giao diện MUST thiết kế mobile-first, dùng được bằng một tay, không cuộn ngang, vùng chạm đủ lớn, và đáp ứng accessibility tối thiểu theo Constitution VII.
- **FR-015**: Ứng dụng MUST có điều hướng tới 5 module: dashboard, checklist, ngân sách, khách mời, nhà cung cấp; module chưa phát triển hiện trang giữ chỗ.
- **FR-016**: Dashboard MUST hiển thị tên wedding và số ngày đến ngày cưới.
- **FR-017**: Khi ngoại tuyến, ứng dụng MUST hiển thị thông báo thân thiện thay vì lỗi trình duyệt.
- **FR-018**: Mỗi thay đổi lên hệ thống MUST được kiểm tra tự động (lint, kiểm tra kiểu, test) trước khi được chấp nhận, và phiên bản hợp lệ MUST được triển khai tự động lên môi trường chạy thật.
- **FR-019**: Hệ thống MUST không ghi dữ liệu cá nhân vào log và MUST không chứa bí mật trong mã nguồn (Constitution III).

### Key Entities

- **User (Người dùng)**: một người đăng nhập; có email, tên hiển thị, ngôn ngữ ưa thích; có thể thuộc nhiều wedding.
- **Wedding (Workspace)**: một đám cưới; có tên, ngày cưới, ngôn ngữ mặc định; là ranh giới cách ly dữ liệu.
- **Member (Thành viên)**: liên kết giữa User và Wedding, kèm vai trò (`owner`, `partner`, `family`, `viewer`).
- **Invitation (Lời mời)**: lời mời vào một Wedding với vai trò định sẵn; có mã duy nhất, hạn dùng, trạng thái (đang hiệu lực/đã dùng/đã thu hồi/hết hạn), người tạo.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Người dùng mới hoàn thành đăng nhập và tạo wedding trong dưới 2 phút, ít nhất 90% người thử làm được ngay lần đầu mà không cần hướng dẫn.
- **SC-002**: 100% các trường hợp thử truy cập dữ liệu chéo wedding hoặc vượt quyền trong bộ test tự động đều bị từ chối.
- **SC-003**: Người được mời vào đúng wedding trong dưới 1 phút kể từ khi mở link (đã có tài khoản) và với đúng vai trò trong 100% trường hợp.
- **SC-004**: Toàn bộ chuỗi giao diện của M0 có đủ cả tiếng Việt và tiếng Anh; không còn chuỗi thiếu hoặc lẫn ngôn ngữ ở bất kỳ màn hình nào.
- **SC-005**: Màn hình chính tải xong và dùng được trong dưới 2,5 giây trên mạng di động 4G mô phỏng.
- **SC-006**: Ứng dụng cài được lên màn hình chính và dùng được trên điện thoại màn hình nhỏ (chiều rộng 360px trở lên) mà không cuộn ngang ở cả 5 module.
- **SC-007**: Mỗi thay đổi đều qua kiểm tra tự động trong dưới 10 phút, và một thay đổi bị lỗi kiểm tra không thể được merge.

## Assumptions

- Người dùng chủ yếu dùng điện thoại với mạng 4G trở lên; máy tính là phụ.
- Đăng nhập chỉ gồm email và Google ở M0; Zalo login để M2. Email có thể dùng liên kết đăng nhập hoặc mật khẩu; chọn cách cụ thể ở bước lập kế hoạch kỹ thuật.
- Một wedding có thể có nhiều `owner`; `partner` có quyền ngang `owner` trong M0 (hai người trong cặp đôi), chỉ `owner` được xoá wedding.
- Vai trò `family` ở M0 chỉ có quyền xem nội dung chung và chưa có thao tác sửa vì chưa có module nghiệp vụ; quyền sửa theo việc được giao sẽ được chi tiết ở M1.
- Lời mời gắn email chỉ chấp nhận được khi đăng nhập bằng đúng email đó; lời mời dạng link chung dùng được bởi bất kỳ ai có link cho tới khi hết hạn hoặc bị thu hồi. Hạn mặc định 7 ngày.
- Vai trò `planner` (một người quản lý nhiều wedding) nằm ngoài phạm vi, để M4.
- Ngoài phạm vi M0: các module nghiệp vụ (M1), Zalo login, xếp bàn, RSVP, thanh toán/trả phí, thông báo đẩy, chế độ ngoại tuyến đầy đủ (chỉ có thông báo ngoại tuyến).
- Phụ thuộc: dịch vụ đăng nhập bên thứ ba (Google) và dịch vụ gửi email; tên sản phẩm/domain chưa chốt (tên tạm "Wedding Planner").
