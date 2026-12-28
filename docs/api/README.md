# API

## Định hướng đã chốt

Backend PHP thuần cung cấp REST API và dùng PDO + MySQL. API là ranh giới giữa
frontend React/TypeScript và backend.

## Trạng thái contract

**Contract cụ thể chưa thiết kế/chưa được duyệt.** Chưa có endpoint, method,
request/response payload, mã lỗi, authentication/session, versioning hay định
dạng OpenAPI được thống nhất. Không tự xem ví dụ hoặc đề xuất trong một task
là contract đã duyệt.

Khi triển khai API, đặc tả contract theo capability và cập nhật tài liệu này
hoặc tài liệu con phù hợp. Quy tắc nghiệp vụ liên quan nằm ở
[product/business-rules.md](../product/business-rules.md); yêu cầu dữ liệu ở
[architecture/database.md](../architecture/database.md).
