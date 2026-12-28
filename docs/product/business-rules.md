# Quy tắc nghiệp vụ

Tài liệu này ghi nhận luồng và quy tắc đã chốt. Các điều kiện được nêu là
“cần làm rõ” không được tự suy diễn khi triển khai.

## Sản phẩm và biến thể

- Một sản phẩm có thể có nhiều biến thể theo màu sắc và kích thước; mỗi biến
  thể có giá và tồn kho riêng.
- Khách chọn màu, size và số lượng trước khi thêm vào giỏ.
- Không thể đặt biến thể đã hết hàng.
- Admin có thể thêm, chỉnh sửa biến thể và cập nhật tồn kho.

## Giỏ hàng và đặt hàng

1. Khách chọn sản phẩm, màu, size và số lượng rồi thêm vào giỏ.
2. Khách kiểm tra giỏ, chọn địa chỉ nhận hàng và nhập mã giảm giá nếu có.
3. Hệ thống hiển thị tiền hàng, giảm giá, phí vận chuyển và tổng thanh toán.
4. Khách chọn COD và xác nhận đặt hàng.
5. Backend kiểm tra lại giá, tồn kho và điều kiện mã giảm giá trước khi tạo
   đơn; không tin giá hoặc tổng tiền do trình duyệt gửi lên.
6. Khách theo dõi đơn trong lịch sử mua hàng.
7. Lưu thông tin sản phẩm, biến thể, giá và phí vận chuyển tại thời điểm đặt
   hàng để bảo toàn lịch sử.

Phí vận chuyển là một mức cố định do admin cấu hình.

## Xử lý đơn và thanh toán

- Luồng trạng thái cơ bản dùng làm định hướng thiết kế:
  **Chờ xác nhận → Đang chuẩn bị → Đang giao → Giao thành công**.
- Đơn có thể được hủy theo điều kiện cho phép; điều kiện và chuyển trạng thái
  chi tiết chưa chốt.
- Admin theo dõi và cập nhật trạng thái; khách xem tiến độ trên website.
- Trạng thái giao hàng và thanh toán COD cần được theo dõi rõ ràng. Cửa hàng
  ghi nhận việc thu tiền; phiên bản đầu chưa tích hợp thanh toán trực tuyến.
- Thời điểm giữ, trừ hoặc hoàn tồn kho chưa chốt.

## Đổi hàng hoặc trả hàng/hoàn tiền

1. Khách gửi yêu cầu trong vòng 7 ngày kể từ khi đơn được đánh dấu giao thành
   công.
2. Khách chọn sản phẩm và chọn đổi hàng hoặc trả hàng/hoàn tiền, nhập lý do;
   có thể tải ảnh minh họa.
3. Admin chấp nhận hoặc từ chối và kèm ghi chú.
4. Nếu chấp nhận, cửa hàng trao đổi với khách về gửi hàng, đổi sản phẩm hoặc
   hoàn tiền; admin cập nhật kết quả để khách theo dõi.
5. Phí vận chuyển đổi trả được xử lý theo từng trường hợp.
6. Hoàn tiền phiên bản đầu thực hiện bên ngoài website; admin ghi nhận lại.

## Nguyên tắc hiệu năng và tính chính xác

- Phân trang danh sách; thiết kế truy vấn và index theo nhu cầu thực tế.
- Quan tâm kích thước và cách tải hình ảnh.
- Backend tự kiểm tra giá và tổng tiền, không tin dữ liệu từ trình duyệt.
- Thiết kế và kiểm thử tình huống nhiều khách cùng mua biến thể gần hết, bảo
  đảm tạo đơn và cập nhật tồn kho nhất quán.
- Dùng prepared statements phù hợp khi truy cập dữ liệu qua PDO.
- Đo lường trên VM thực tế trước khi tối ưu sâu hoặc thêm thành phần mới.

## Cần làm rõ khi triển khai

- Điều kiện hủy đơn và các chuyển trạng thái chi tiết.
- Thời điểm giữ/trừ/hoàn tồn kho và cách bảo đảm nhất quán khi mua đồng thời.
- Quy tắc chi tiết của mã giảm giá, đánh giá và phân quyền.
- Xử lý chi tiết đổi trả và cách tính doanh thu sau hoàn tiền.
- Tiêu chí “đã mua” để đánh giá và chính sách kiểm duyệt.

Schema và API contract không thuộc tài liệu nghiệp vụ này; xem
[Database](../architecture/database.md) và [API](../api/README.md).
