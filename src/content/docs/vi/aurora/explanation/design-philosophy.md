---
title: Triết lý thiết kế của Lapis Lazuli
description: Lý do Aurora kết hợp bảng màu Nord, hệ khoảng cách Carbon, tân thô mộc tiết chế, công thái học Thiết bị tĩnh và IBM Plex tự lưu trữ trên Go, templ và htmx.
sidebar:
  order: 1
---

Trang này giải thích các quyết định kiến trúc và công thái học đằng sau **Hệ thống Aurora của Naughtian - Phiên bản 1: Lapis Lazuli**.

## Vì sao Naughtian xây dựng hệ thống thiết kế riêng

Mỗi công cụ Naughtian phục vụ một người vận hành đơn độc khi kiểm toán, triển khai và xử lý sự cố hạ tầng dưới áp lực cao.
Nếu mỗi công cụ tự dựng một bố cục, bảng màu hay cách đặt tên nút khác nhau, người vận hành sẽ mất thêm sức tập trung mỗi khi chuyển màn hình.

Aurora cung cấp một chuẩn giao diện thống nhất cho mọi kho mã nguồn Naughtian.
AI agent lập trình và người đóng góp đọc cùng một đặc tả để tạo ra các giao diện đồng bộ như một bảng điều khiển duy nhất.

## Từ e-ink thuần túy sang Thiết bị tĩnh

Các bản nháp đầu tiên mô tả giao diện web của Naughtian theo phong cách "e-ink".
Hình ảnh đó nắm bắt đúng ba lợi ích công thái học cốt lõi:

1. **Không chuyển động nền:** không dải màu động, không hiệu ứng làm mờ và không vòng xoay tải trang gây xao nhãng khi xử lý sự cố.
2. **Giới hạn sáng tối dịu mắt:** `#ECEFF4` ở chế độ Sáng tránh độ chói của `#FFFFFF`, còn `#2E3440` ở chế độ Tối tránh hiện tượng lóa viền chữ của `#000000`.
3. **Dữ liệu lên hàng đầu:** bảng dày đặc thông tin và số liệu dễ quét luôn được ưu tiên hơn phần trang trí.

Việc bổ sung **chế độ Tối Polar Night** cùng năm màu trạng thái đưa hệ thống vượt ra ngoài giới hạn giấy mực đơn sắc.
Aurora giữ nguyên cả ba lợi ích công thái học trên dưới tên gọi rộng hơn: **Thiết bị tĩnh (Static Instrument)**.
Chế độ Sáng mang cảm giác giấy kỹ thuật; chế độ Tối mang cảm giác bảng khí cụ trực đêm.

## Tân thô mộc tiết chế và kỷ luật Carbon

Tân thô mộc không tiết chế vẽ khung đen `2px` quanh mọi ô, gây mỏi mắt khi bảng có hàng trăm dòng.
Aurora áp dụng **tân thô mộc tiết chế** trên nền thang khoảng cách `4px` / `8px` của IBM Carbon:

- **Phân cấp bên ngoài (`2px` `--line` + bóng cứng `4px`):** dành riêng cho các khối lớn (`.panel`, `.stat`, `.alert`, nút bấm, ô nhập) để tách vùng rõ ràng ngay cái nhìn đầu tiên.
- **Mật độ dữ liệu bên trong (`1px` `--surface-2`):** dùng cho đường kẻ hàng trong bảng để mắt lướt qua danh sách dài mà không bị rối lưới.

## Vì sao chế độ Tối dùng viền Lapis và chữ Polar Deep

Đưa phong cách tân thô mộc sang nền tối sẽ hỏng nếu chỉ đảo ngược trắng thành đen:

- **Viền khối (`--line: #81A1C1`):** viền tối `#4C566A` (`nord3`) trên nền `#2E3440` (`nord0`) chỉ đạt độ tương phản `1.69:1`, trượt chuẩn WCAG 1.4.11 (`>= 3:1`). Viền trắng gắt lại gây chói vào ban đêm. Sắc xanh thép Nord Frost (`#81A1C1`) đạt `4.64:1` trên `--bg` và `3.74:1` trên `--surface`, đồng thời tạo nên bản sắc công nghiệp cho **Lapis Lazuli**.
- **Bóng đổ cứng (`--shadow-color: #1E222A`):** tách màu bóng khỏi màu viền giúp khối nổi rõ trên nền Polar Night mà không tạo viền phát sáng.
- **Chữ trên nền màu nhấn (`--text-on-accent: #242933`):** màu `nord0` (`#2E3440`) trên nền `--warn` (`#D08770`) chỉ đạt `4.39:1`, thiếu một chút so với chuẩn WCAG AA (`4.5:1`). Hạ mực tối hơn xuống `#242933` giúp cả `--warn` (`5.13:1`) và `--violet` (`5.15:1`) vượt chuẩn AA, đồng thời đạt AAA (`9.34:1`) trên `--accent`.

## Vì sao chọn IBM Plex tự lưu trữ và Go + `templ` + `htmx`

Các công cụ Naughtian phải đủ gọn để kiểm toán trong một ngày và chạy ổn định trong mạng cách ly:

- **IBM Plex tự lưu trữ:** `IBM Plex Sans` và `IBM Plex Mono` có chữ số đều rộng (`tabular-nums`), phân biệt rạch ròi `0`/`O` và `1`/`l`/`I`, cùng giấy phép mở SIL OFL để nhúng vào tệp thực thi.
- **Go + `templ` + `htmx`:** HTML kết xuất từ máy chủ kèm biểu mẫu `method="post"` và chuyển hướng `303` loại bỏ lỗi trạng thái phía trình duyệt, bỏ quy trình build Node và bỏ phụ thuộc CDN. Toàn bộ giao diện nằm gọn trong một tệp thực thi tĩnh duy nhất.
