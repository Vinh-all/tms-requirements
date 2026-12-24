# TMS – Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

- **NEED:** Nhu cầu, quản lý bằng milestone và nhãn NEED.
- **FEAT:** Tính năng, dùng issue gắn nhãn feature làm epic.
- **UC:** Ca sử dụng, dùng issue gắn nhãn use-case.
- **SUPL:** Yêu cầu phi chức năng, dùng nhãn non-functional.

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
- Ma trận ghi liên kết GitHub và Jira. Các đề xuất cần BA/PO xác nhận.

## Liên kết nhanh

- [Issue Templates](https://github.com/Vinh-all/tms-requirements/issues/new/choose)
- [Danh mục nhãn](docs/labels.csv)
- [Traceability Matrix](docs/requirements.md#ma-trận-truy-vết)
- [Kanban Board](https://github.com/users/Vinh-all/projects/1)
- [Jira TMS](https://ictu-team-riicr5m1.atlassian.net/jira/software/projects/TMS/boards/34)
- [GitHub Actions](https://github.com/Vinh-all/tms-requirements/actions)

## Quy trình

1. Chọn mẫu issue phù hợp để gán nhãn ban đầu. Bổ sung milestone và liên kết truy vết.
2. GitHub Actions kiểm tra nhãn và tham chiếu issue trong PR.
3. Projects tự thêm issue và PR của repository vào board, đặt mục mới ở Backlog và chuyển sang Done khi PR được merge hoặc issue được đóng.
4. Cập nhật ma trận khi thay đổi liên kết. BA/PO xác nhận các đề xuất trước khi phê duyệt.
