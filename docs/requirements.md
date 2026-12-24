# Danh mục yêu cầu khởi tạo

Các mục ghi “đề xuất” cần BA/PO xác nhận. Liên kết GitHub và Jira được ghi trong ma trận bên dưới.

## NEED

- NEED-01: Tự động hóa đăng ký môn học, giảm thời gian từ 5 ngày xuống dưới 1 ngày.
- NEED-02: Minh bạch thông tin đào tạo.
- NEED-03: Cảnh báo học vụ sớm.

## FEAT

### FEAT-01 – Đăng ký môn học trực tuyến

Sinh viên chọn môn từ danh sách được mở. Hệ thống kiểm tra tiên quyết, sĩ số và lịch trùng trước khi xác nhận.

- NEED: NEED-01
- Stakeholder: Sinh viên, Phòng Đào tạo.
- UC: UC-DK-01, UC-DK-02, UC-DK-03.
- Kano: Performance.
- Phụ thuộc: FEAT-04 và FEAT-00.

### FEAT-04 – Quản lý danh mục môn học

Cung cấp danh mục môn được mở cho đăng ký. Liên kết NEED-01 là đề xuất.

### FEAT-00 – Đăng nhập và xác thực

Cho phép người dùng đăng nhập trước khi đăng ký. Liên kết NEED-01 là đề xuất.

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

- FEAT: FEAT-01. Chi tiết trong issue #5, cần BA xác nhận.

### UC-DK-03 – Xem lịch sử đăng ký

- FEAT: FEAT-01. Chi tiết trong issue #6, cần BA xác nhận.

## SUPL

SUPL-01 là đề xuất về hiệu năng đăng ký môn, theo dõi tại #10. Chỉ tiêu cần BA/PO xác nhận trước khi phê duyệt.

## Ma trận truy vết

| NEED | FEAT | UC | SUPL | Jira |
|---|---|---|---|---|
| [NEED-01](https://github.com/Vinh-all/tms-requirements/issues/7) | [FEAT-01](https://github.com/Vinh-all/tms-requirements/issues/1) | [UC-DK-01](https://github.com/Vinh-all/tms-requirements/issues/4), [UC-DK-02](https://github.com/Vinh-all/tms-requirements/issues/5), [UC-DK-03](https://github.com/Vinh-all/tms-requirements/issues/6) | [SUPL-01](https://github.com/Vinh-all/tms-requirements/issues/10) (đề xuất) | [TMS-1](https://ictu-team-riicr5m1.atlassian.net/browse/TMS-1), [TMS-4](https://ictu-team-riicr5m1.atlassian.net/browse/TMS-4), TMS-7–9, TMS-10 |
| NEED-01 (đề xuất) | [FEAT-04](https://github.com/Vinh-all/tms-requirements/issues/2), [FEAT-00](https://github.com/Vinh-all/tms-requirements/issues/3) | Chưa xác định | Chưa xác định | TMS-5, TMS-6 |
| [NEED-02](https://github.com/Vinh-all/tms-requirements/issues/8) | Chưa xác định | Chưa xác định | Chưa xác định | TMS-2 |
| [NEED-03](https://github.com/Vinh-all/tms-requirements/issues/9) | Chưa xác định | Chưa xác định | Chưa xác định | TMS-3 |
