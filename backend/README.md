# Backend

Backend là PHP thuần, cung cấp REST API, dùng PDO + MySQL và được tổ chức
theo module nghiệp vụ.

- Source sẽ bắt đầu trong `src/Modules/`; chỉ thêm module/layer khi có chức
  năng thực tế cần triển khai.
- Chưa có runtime code, Composer setup, schema hay endpoint trong nền tảng này.
- Trước database/API work, đọc `docs/data-and-api.md`; trước khi làm luồng
  nghiệp vụ, đọc `docs/business-flows.md`.
