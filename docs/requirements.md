# Danh mục yêu cầu khởi tạo

Các mã và mô tả dưới đây dùng để chuẩn bị issue. Cần bổ sung số issue sau khi tạo trên GitHub. Những mục ghi “đề xuất” cần được BA/PO xác nhận.

## NEED

| Mã | Nhu cầu |
|---|---|
| NEED-01 | Tự động hóa đăng ký môn học, giảm thời gian từ 5 ngày xuống dưới 1 ngày. |
| NEED-02 | Minh bạch thông tin đào tạo. |
| NEED-03 | Cảnh báo học vụ sớm. |

## FEAT

### FEAT-01 – Đăng ký môn học trực tuyến

- NEED: NEED-01
- Mô tả: Sinh viên chọn môn từ danh sách được mở. Hệ thống kiểm tra tiên quyết, sĩ số và lịch trùng trước khi xác nhận.
- Stakeholder: Sinh viên, Phòng Đào tạo.
- UC: UC-DK-01, UC-DK-02, UC-DK-03.
- Kano: Performance.
- Phụ thuộc: FEAT-04 (Quản lý danh mục môn học), FEAT-00 (Đăng nhập và xác thực).

### FEAT-04 – Quản lý danh mục môn học

- Mô tả: Cung cấp danh mục môn được mở cho đăng ký.
- NEED: NEED-01 (đề xuất).

### FEAT-00 – Đăng nhập và xác thực

- Mô tả: Cho phép người dùng đăng nhập trước khi đăng ký.
- NEED: NEED-01 (đề xuất).

## UC

### UC-DK-01 – Đăng ký môn học

- FEAT: FEAT-01
- User story: Là sinh viên, tôi muốn chọn môn từ danh sách đang mở và đăng ký để hoàn thành đăng ký học kỳ mà không cần đến phòng đào tạo.
- Tiền điều kiện: Sinh viên đã đăng nhập.
- Luồng chính đề xuất: Xem danh sách môn mở; chọn môn; hệ thống kiểm tra tiên quyết, sĩ số và lịch; sinh viên xác nhận; hệ thống lưu đăng ký.
- Ngoại lệ đề xuất: Thông báo khi thiếu tiên quyết, hết chỗ hoặc trùng lịch.
- Tiêu chí chấp nhận đề xuất
  - [ ] Sinh viên đã đăng nhập xem được danh sách môn đang mở.
  - [ ] Hệ thống kiểm tra tiên quyết, sĩ số và lịch trước khi xác nhận.
  - [ ] Đăng ký hợp lệ được lưu và hiển thị cho sinh viên.
- Hậu điều kiện: Đăng ký hợp lệ được ghi nhận.

### UC-DK-02 – Hủy đăng ký môn học

- FEAT: FEAT-01
- Mô tả chi tiết và tiêu chí chấp nhận cần BA bổ sung.

### UC-DK-03 – Xem lịch sử đăng ký

- FEAT: FEAT-01
- Mô tả chi tiết và tiêu chí chấp nhận cần BA bổ sung.

## SUPL

Tài liệu được gửi chưa cung cấp yêu cầu SUPL cụ thể. BA cần xác định chỉ tiêu đo được và liên kết UC trước khi phê duyệt.

## Ma trận truy vết

| NEED | FEAT | UC | SUPL |
|---|---|---|---|
| NEED-01 | FEAT-01 | UC-DK-01, UC-DK-02, UC-DK-03 | Chưa xác định |
| NEED-01 (đề xuất) | FEAT-04, FEAT-00 | Chưa xác định | Chưa xác định |
| NEED-02 | Chưa xác định | Chưa xác định | Chưa xác định |
| NEED-03 | Chưa xác định | Chưa xác định | Chưa xác định |
