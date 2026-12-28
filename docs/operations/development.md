# Phát triển, kiểm thử và deploy

## Trạng thái hiện tại

Đã có cấu hình project-local cho Playwright Test. Xem
[hướng dẫn E2E](../../tests/README.md) để chuẩn bị Chromium và chạy test
khi ứng dụng và dữ liệu cục bộ sẵn sàng.

Hiện chưa có ứng dụng chạy được hoặc test nghiệp vụ. Chưa có lệnh build/dev
frontend, dependency frontend hay lệnh kiểm tra backend; bổ sung cùng đợt
thiết lập các thành phần đó. Không coi việc cài Playwright là bằng chứng app
đã sẵn sàng.

## Hướng dẫn kiểm thử

- Playwright E2E root `tests/` dành cho luồng xuyên thành phần, chạy với app
  cục bộ và dữ liệu test cô lập.
- Không chạy E2E trên production hoặc với dữ liệu thật.
- Test nội bộ backend/frontend (nếu bổ sung) đặt cùng thành phần phù hợp.
- Chỉ báo test nghiệp vụ đã chạy khi thực sự có app/test và lệnh hoàn tất.

## Kiểm tra tooling OpenCode

- **Chrome DevTools MCP:** xem `/mcps` trong session mở từ project và gọi
  `list_pages` để kiểm tra kết nối tới trình duyệt. Khi dùng CLI chẩn đoán,
  chạy từ repo root; API `/api/mcp` có thể truy vấn với
  `location[directory]` là đường dẫn project. Service mặc định và
  `--standalone` là hai instance khác nhau.
- **Context Mode:** `.opencode/plugins/context-mode.js` nạp package cục bộ
  và mặc định lưu index trong `.opencode/context-mode-data/`. Dùng
  `ctx_doctor` trong session để kiểm tra plugin đang chạy. Doctor chạy từ
  terminal kiểm kê các mục cài đặt (cấu hình và skill) nên có thể báo
  `not set up` ngay cả khi OpenCode đã nạp plugin project-local.
- Đặt log, ảnh và file kiểm tra tạm do agent tạo dưới `.artifacts/` khi công
  cụ cho phép. OpenCode vẫn quản lý session ở cấp người dùng; `npx` dùng
  cache npm, còn Chrome MCP quản lý profile trình duyệt riêng. Các cache
  đó độc lập với cache Chromium của Playwright Test.

## Môi trường và định hướng deploy

Môi trường thử nghiệm đã được xác định là Ubuntu VM với Nginx, PHP-FPM và
MySQL cài trực tiếp. Docker đã cài và có thể dùng khi có nhu cầu.

Chưa có xác nhận về trạng thái cấu hình thực tế của VM hoặc quy trình deploy.
Vhost, build artifact, secrets, migration, backup, logging, HTTPS và release
chưa được thiết kế trong nền tảng này. Không xem các mục đó là đã triển khai
hoặc quyết định kiến trúc.

## Trước khi chạy ứng dụng

1. Thiết lập tooling cần thiết cho backend và frontend trong đợt tương ứng.
2. Chốt schema và API contract trước khi triển khai persistence/endpoint.
3. Tạo dữ liệu test cô lập; sau đó mới thêm và chạy E2E nghiệp vụ.

Xem [kiến trúc tổng quan](../architecture/overview.md) về stack và ranh giới
thành phần.
