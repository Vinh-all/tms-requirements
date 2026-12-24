# TMS – Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

- **NEED:** Nhu cầu, quản lý bằng milestone hoặc nhãn NEED.
- **FEAT:** Tính năng, dùng issue gắn nhãn `feature` làm epic.
- **UC:** Ca sử dụng, dùng issue gắn nhãn `use-case`.
- **SUPL:** Yêu cầu phi chức năng, dùng nhãn `non-functional`.

## Trạng thái yêu cầu

| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có tiêu chí chấp nhận |
| In Development | Developer đang phát triển |
| In Review | QA đang kiểm thử |
| Done | Đã hoàn thành và merge |

## Truy vết

- Mỗi UC liên kết đến FEAT và NEED tương ứng.
- Mỗi FEAT liệt kê UC con bằng task list.
- Mỗi PR phải nhắc đến ít nhất một issue.
- Các mã yêu cầu là mã nghiệp vụ. Sau khi tạo issue, bổ sung liên kết `#số-issue` thực tế.

## Liên kết nhanh

- [Issue Templates](.github/ISSUE_TEMPLATE/)
- [Danh mục nhãn](docs/labels.csv)
- [Các yêu cầu khởi tạo](docs/requirements.md)
- Kanban Board và Traceability Matrix sẽ được liên kết sau khi tạo trên GitHub.

## Thiết lập trên GitHub

1. Tạo repository `tms-requirements`, đưa các tệp này lên nhánh mặc định.
2. Tạo nhãn theo `docs/labels.csv` trước khi dùng mẫu issue.
3. Tạo các milestone NEED và board với các trạng thái ở trên.
4. Tạo issue từ danh mục yêu cầu, cập nhật liên kết hai chiều giữa NEED, FEAT và UC.
5. Thay `OWNER` trong `.github/ISSUE_TEMPLATE/config.yml` bằng tài khoản hoặc tổ chức sở hữu repo và cập nhật liên kết Projects thực tế. Bật Discussions nếu sử dụng liên kết đó.
