# Tổng quan sản phẩm

## Mục tiêu

Mac Moc Store là website thương mại điện tử bán quần áo theo mô hình
single-vendor. Mục tiêu là phát triển sản phẩm nhanh, đồng thời nâng cao kỹ
năng Backend và DevOps.

## Phạm vi chức năng đã chốt

### Khách hàng

- **Tài khoản:** đăng ký, đăng nhập, đăng xuất, quên mật khẩu và cập nhật
  thông tin cá nhân.
- **Sản phẩm:** xem danh mục, danh sách, chi tiết; tìm kiếm, lọc, sắp xếp và
  phân trang.
- **Biến thể:** xem/chọn màu sắc và kích thước; kiểm tra tình trạng còn hàng.
- **Giỏ hàng:** thêm sản phẩm, thay đổi số lượng và xóa sản phẩm.
- **Địa chỉ:** quản lý địa chỉ nhận hàng.
- **Đặt hàng:** xác nhận sản phẩm, địa chỉ, phí vận chuyển; áp dụng mã giảm
  giá nếu có; thanh toán COD.
- **Đơn hàng:** xem lịch sử, chi tiết và trạng thái; yêu cầu hủy theo điều
  kiện của cửa hàng.
- **Đánh giá:** đánh giá sản phẩm sau khi mua theo quy định của cửa hàng.
- **Đổi trả:** gửi và theo dõi yêu cầu đổi hàng hoặc trả hàng/hoàn tiền.
- **Thông tin cửa hàng:** xem liên hệ, chính sách giao hàng, đổi trả, bảo
  mật và điều khoản.

### Quản trị

- Dashboard theo dõi các chỉ số cơ bản về đơn hàng, doanh thu và sản phẩm.
- Tạo/sửa sản phẩm và danh mục; quản lý trạng thái hiển thị, hình ảnh và
  danh mục sản phẩm.
- Quản lý màu sắc, size, giá và tồn kho của từng biến thể.
- Xem/xử lý đơn hàng; cập nhật trạng thái giao hàng và thanh toán.
- Xem yêu cầu đổi trả; chấp nhận hoặc từ chối, ghi chú và cập nhật kết quả.
- Xem thông tin và lịch sử mua hàng của khách; quản lý trạng thái tài khoản
  khi cần.
- **Khuyến mãi:** quản lý mã giảm giá và điều kiện áp dụng.
- Xem, kiểm duyệt hoặc ẩn đánh giá vi phạm.
- Xem báo cáo doanh thu, số lượng đơn và sản phẩm bán chạy theo thời gian.
- Quản lý tài khoản quản trị và phân quyền theo vai trò thực tế.
- Cấu hình phí vận chuyển, thông tin liên hệ và nội dung cần thiết của cửa
  hàng.

## Ranh giới

Các quy tắc đã chốt và luồng nghiệp vụ nằm trong
[Quy tắc nghiệp vụ](business-rules.md). Chi tiết schema và API chưa được
quyết định; xem [Database](../architecture/database.md) và
[API](../api/README.md).
