# Tài liệu Mac Moc Store

Đây là baseline sản phẩm và kỹ thuật, không thay thế đặc tả chi tiết của từng
đợt build. Nội dung được đánh dấu **đã chốt** phản ánh yêu cầu hiện tại;
**cần làm rõ** không được xem là quyết định đã duyệt.

| Tài liệu | Nội dung | Đọc khi |
| --- | --- | --- |
| [Tổng quan sản phẩm](product/overview.md) | Mục tiêu, phạm vi khách hàng và quản trị | Bắt đầu một task sản phẩm hoặc cần xác định scope |
| [Quy tắc nghiệp vụ](product/business-rules.md) | Luồng mua hàng, đơn COD, hủy và đổi trả; các quy tắc chưa chốt | Thay đổi luồng hoặc logic nghiệp vụ |
| [Kiến trúc tổng quan](architecture/overview.md) | Stack, ranh giới hệ thống và tổ chức source | Thêm hoặc sửa thành phần/module |
| [Database](architecture/database.md) | Yêu cầu dữ liệu, tính nhất quán và câu hỏi thiết kế | Làm persistence, tồn kho hoặc thiết kế schema |
| [API](api/README.md) | Định hướng REST API và trạng thái contract | Thiết kế hoặc triển khai API |
| [Phát triển](operations/development.md) | Tooling hiện có, kiểm thử và deploy | Chạy project, kiểm thử hoặc chuẩn bị môi trường |

## Hướng dẫn nhanh cho agent

- Product/luồng người dùng: đọc tài liệu trong `product/` phù hợp với task.
- Backend, frontend hoặc ranh giới hệ thống: đọc
  `architecture/overview.md`; nếu có dữ liệu, đọc thêm
  `architecture/database.md`; nếu có giao tiếp HTTP, đọc `api/README.md`.
- Test/deploy: đọc `operations/development.md`.
- Không cần nạp toàn bộ `docs/` cho một task đơn lẻ. Mỗi quyết định có một
  tài liệu chính; các tài liệu khác chỉ liên kết khi cần.
