# Zacor Workplace — Nền bảo mật (security baseline)

Nhánh `zacor/main` là nền phát triển của Zacor Workplace, tạo từ commit upstream
`4d6730fa4f8732339c8ab58d4824174a4a90a128` (`opf/openproject`, nhánh `dev`, ngày 20/12/2026).
Từ thời điểm này **không tự động đồng bộ `dev` của upstream**. Mỗi lần lấy thay đổi từ upstream
phải chọn mốc cụ thể và quét lại trước khi merge.

## Quyết định đã chốt (20/12/2026)

- Nền: đóng băng commit `4d6730f` thay vì bản phát hành `v18.0.2`, vì `v18.0.2` có nhiều cảnh báo hơn (Ruby 31 so với 8; npm 27 so với 18).
- Nơi lưu: nhánh `zacor/main` trên fork public `hocvien84/zacor-workplace`. Không đụng nhánh `dev`.
- Repo đang **public**: không commit dữ liệu khách hàng, cấu hình production, thông tin hạ tầng, secret hay báo cáo bảo mật chi tiết.

## Đã xử lý trên nhánh này

| Mã | Vấn đề | Cách xử lý |
|---|---|---|
| F01 | Vite 8.1.5 (GHSA-p4f5-76q4-ffq7, Critical, RCE khi dev server mở ra mạng) và các advisory Vite/launch-editor cùng dải | `frontend/package.json` ghim Vite lên `8.1.7` qua `overrides["@angular/build"]`; lockfile chỉ đổi Vite và rolldown đi kèm. npm audit frontend: hết Critical. |
| F05 | Docker dev publish cổng backend/frontend ra mọi giao diện mạng | `docker-compose.yml` ràng cổng về `127.0.0.1`; muốn mở cho máy khác phải đặt `DEV_BIND_HOST` có chủ đích. |
| F03 | Workflow quét bảo mật của upstream bị bỏ qua trên fork | Thêm `.github/workflows/zacor-security.yml` (bundler-audit + npm audit), chỉ chạy trên repo này, quyền `contents: read`, action ghim theo commit SHA. |
| N2 | `sanitize` 7.0.3 (GHSA-gvjx-gg7f-4rjq, GHSA-v33q-c83g-g2f2), `crass` 1.0.9, `omniauth` 2.4.2, `action_text-trix` 2.1.19 | Nâng lên `sanitize` 7.0.4 (Gemfile `~> 7.0.4`), `crass` 1.0.10, `omniauth` 2.4.3, `action_text-trix` 2.1.20. Chỉ đổi 4 gem này; phụ thuộc không đổi; checksum sha256 tính từ gói tải từ rubygems.org. Còn lại 2 advisory `image_processing` đã được upstream miễn trừ trong `.bundler-audit.yml`. |
| F02 | 6 mục High trong frontend (`@xeokit/*`, `@loaders.gl/*`, `image-size`, `texture-compressor`) đến từ module BIM | **Gỡ module BIM** (quyết định 20/12/2026: Zacor không dùng BIM): xóa `modules/bim`, `frontend/src/app/features/bim`, controller Stimulus và style BIM; bỏ `@xeokit/xeokit-bim-viewer` (kéo theo 46 gói con). Core từng preload `:bcf_comment` do BIM định nghĩa, đã bỏ ở 3 chỗ (activities fetcher, API activities, MCP comments). npm audit frontend: 0 Critical, 0 High; CI giờ chặn từ mức High cho mọi lockfile. |

## Còn mở

| Mã | Việc | Ghi chú |
|---|---|---|
| F04 | Bảo vệ nhánh `zacor/main` | Làm trong GitHub Settings → Rules: chặn force-push và xóa nhánh, yêu cầu check `zacor-security` trước khi merge. |
| N4 | Dependabot alerts đang tắt | GitHub Settings → Advanced Security → bật Dependabot alerts. Chưa bật security updates tự động. |
| Actions | Actions chưa kích hoạt trên fork | Khi bật Actions, các workflow upstream không có điều kiện `opf/openproject` cũng có thể chạy. Rà danh sách workflow và tắt những cái không dùng trước khi bật. |

## Nguyên tắc triển khai (bắt buộc trước khi có dữ liệu thật)

0. **Không đặt `OPENPROJECT_EDITION=bim`.** Module BIM đã bị gỡ; bản BIM sẽ lỗi (theme, seed data). Chỉ dùng bản `standard`.

1. Không dùng `docker-compose.yml` ở thư mục gốc cho production: đây là stack dev (tắt SSRF protection, tắt kiểm tra TLS của Node, `RAILS_ENV=development`, secret mẫu).
2. **Mỗi khách hàng một instance riêng**: database, file storage, secret, tên miền con và backup riêng. Không gộp nhiều chuỗi bán lẻ vào chung một instance.
3. Production: HTTPS, secret sinh ngẫu nhiên, DB/cache không mở ra Internet, backup ngoài máy chủ và đã thử restore.
4. Trước mỗi lần phát hành: job `zacor-security` xanh, kiểm thử phân quyền theo vai trò (admin, quản lý, nhân viên), kiểm tra xuất CSV và việc tài khoản bị gỡ quyền mất truy cập.
5. Theo dõi https://github.com/opf/openproject/security/advisories và nâng bản vá định kỳ hằng tháng.
