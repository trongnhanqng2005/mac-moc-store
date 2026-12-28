# Kiến trúc tổng quan

## Công nghệ đã chốt

- **Backend:** PHP thuần, REST API, PDO + MySQL; tổ chức theo module nghiệp vụ.
- **Frontend:** React + TypeScript + Vite.
- **E2E:** Playwright Test; `tests/` ở repo root dành cho test xuyên thành phần.
- **Môi trường thử nghiệm:** Ubuntu VM với Nginx, PHP-FPM và MySQL cài trực
  tiếp. Docker đã cài để dùng khi có nhu cầu.
- Ưu tiên correctness, maintainability, performance và tính đơn giản.

Không có framework, dịch vụ hoặc mô hình triển khai bổ sung nào được chốt ở
tài liệu này.

## Ranh giới thành phần

```text
Browser
  └── frontend/ (React + TypeScript + Vite)
        └── REST API qua HTTP
              └── backend/ (PHP thuần + PDO)
                    └── MySQL

tests/ (root) ── E2E xuyên thành phần trên ứng dụng chạy cục bộ
```

Backend và frontend thuộc cùng repository. REST API là ranh giới giao tiếp;
contract cụ thể chưa thiết kế và được ghi tại [API](../api/README.md).

## Định hướng source code

```text
backend/
  src/
    Modules/       # module nghiệp vụ khi có chức năng được triển khai
frontend/
  src/             # source React/TypeScript khi frontend được khởi tạo
docs/              # tài liệu sản phẩm, kiến trúc, API và vận hành
tests/             # Playwright E2E xuyên thành phần
```

- Tạo module backend theo capability nghiệp vụ thực tế; không dựng sẵn
  abstraction/layer chưa có nhu cầu.
- Tổ chức frontend theo nhu cầu của feature/component thực tế.
- `tests/` root dành cho E2E xuyên thành phần; test nội bộ, nếu được thêm sau,
  đặt cùng thành phần phù hợp.
- Cấu trúc hiện tại chỉ có hướng dẫn README, chưa có code runtime.

Yêu cầu dữ liệu và câu hỏi thiết kế nằm trong [Database](database.md).

## Môi trường triển khai đã biết

Ubuntu VM thử nghiệm dùng Nginx, PHP-FPM và MySQL cài trực tiếp. Docker là
công cụ sẵn có để dùng khi có nhu cầu, không phải yêu cầu bắt buộc. Trạng thái
cấu hình thực tế và những phần còn dự kiến nằm trong
[Hướng dẫn phát triển](../operations/development.md).
