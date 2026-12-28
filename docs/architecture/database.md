# Database và yêu cầu dữ liệu

## Đã chốt

- Dùng MySQL; backend truy cập qua PDO.
- Một sản phẩm có thể có nhiều biến thể màu sắc/kích thước.
- Giá và tồn kho được quản lý theo từng biến thể.
- Backend kiểm tra lại giá, tồn kho và điều kiện mã giảm giá trước khi tạo
  đơn; tổng tiền do backend xác định.
- Lưu thông tin sản phẩm, biến thể, giá và phí vận chuyển tại thời điểm đặt
  hàng để giữ lịch sử đơn.
- Phí vận chuyển là một mức cố định do admin cấu hình.
- Thiết kế và kiểm thử việc tạo đơn/cập nhật tồn kho nhất quán khi nhiều
  khách cùng mua biến thể gần hết.
- Phân trang danh sách; truy vấn và index được thiết kế theo nhu cầu thực tế.
- Dùng prepared statements phù hợp khi truy cập dữ liệu qua PDO.
- Quan tâm kích thước và cách tải hình ảnh; đo trên VM thực tế trước khi tối
  ưu sâu hoặc thêm thành phần mới.

## Chưa thiết kế hoặc cần làm rõ

- Schema, ERD, tên bảng/cột, kiểu dữ liệu, khóa, quan hệ, index và migration.
- Cách biểu diễn snapshot, lịch sử trạng thái và dữ liệu đơn sau khi sản phẩm
  hoặc biến thể được sửa/ẩn.
- Thời điểm giữ, trừ và hoàn tồn kho; cách xử lý cạnh tranh, lỗi và hủy đơn.
- Điều kiện hủy đơn và chuyển trạng thái chi tiết.
- Quy tắc mã giảm giá, đánh giá, phân quyền và xử lý đổi trả.
- Cách tính doanh thu sau hoàn tiền.
- Transaction boundary, idempotency, retry, audit/history nếu cần.

Danh sách này là câu hỏi cần được chốt khi thiết kế, không phải chỉ định
schema hoặc quyết định rằng một cơ chế cụ thể đã được duyệt. Contract HTTP
được quản lý riêng trong [tài liệu API](../api/README.md).
