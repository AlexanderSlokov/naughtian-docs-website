---
title: "Lapis Lazuli: Tài liệu tham chiếu Web UI"
description: Các token chuẩn, bảng màu Nord Sáng và Tối, bộ chữ IBM Plex, hệ khoảng cách Carbon, thành phần, trạng thái và quy tắc Go/templ/htmx cho Hệ thống Aurora v1 của Naughtian.
sidebar:
  label: Lapis Lazuli (v1)
  order: 1
---

Trang này là tài liệu tham chiếu chính thức cho **Hệ thống Aurora của Naughtian - Phiên bản 1: Lapis Lazuli**.
Người đóng góp và AI agent tuân thủ đặc tả này khi xây dựng giao diện web cho các công cụ Naughtian.
Trong kho mã nguồn dự án, tệp `internal/web/static/style.css` lưu giữ các token và lớp thành phần này.
Hãy sử dụng các token và lớp đã định nghĩa. Không tự thêm màu, font chữ, bước khoảng cách hay kiểu thành phần mới cho riêng một trang.

## Định hướng và công thái học

Aurora tuân theo nguyên lý **Thiết bị tĩnh (Static Instrument)** để tối ưu công thái học cho người vận hành trong ca trực dài và khi xử lý sự cố:

- **Công nghiệp và tân thô mộc tiết chế:** góc vuông sắc nét, viền ngoài `2px` và bóng đổ cứng trên các khối chính.
- **Bề mặt tĩnh:** không dùng dải chuyển màu, không dùng hiệu ứng mờ, không dùng độ trong suốt và không dùng hoạt ảnh trang trí.
- **Giới hạn sáng tối dịu mắt:** chế độ Sáng dùng `#ECEFF4` tạo cảm giác giấy mực kỹ thuật, chế độ Tối dùng `#2E3440` cho màn hình Polar Night chống chói. Không dùng `#FFFFFF` hoặc `#000000` thuần túy.
- **Dữ liệu là trọng tâm:** mỗi màn hình là công cụ làm việc hằng ngày. Loại bỏ mọi chi tiết trang trí.
- **Tham chiếu cảm hứng:** giao diện trò chơi *Arknights: Endfield*. Không sao chép logo, font chữ, biểu tượng hoặc hình ảnh của trò chơi này.

## Màu sắc và giao diện

Aurora v1 hỗ trợ hai giao diện chính từ bảng màu Nord: **Sáng (Snow Storm)** và **Tối (Polar Night)**.
Mặc định tuân theo `prefers-color-scheme`, đồng thời hỗ trợ ép chọn qua thuộc tính `data-theme="light"` hoặc `data-theme="dark"` trên thẻ `<html>`.

| Token | Sáng (Snow Storm) | Tối (Polar Night) | Vai trò |
|---|---|---|---|
| `--bg` | `#ECEFF4` (`nord6`) | `#2E3440` (`nord0`) | Nền trang và nền panel |
| `--surface` | `#E5E9F0` (`nord5`) | `#3B4252` (`nord1`) | Ô thống kê, khối mã, nền dòng khi hover, ô nhập |
| `--surface-2` | `#D8DEE9` (`nord4`) | `#434C5E` (`nord2`) | Đường kẻ bảng (`1px`), nền nút khi hover |
| `--bar-bg` | `#2E3440` (`nord0`) | `#242933` (Polar Deep) | Nền thanh tiêu đề đầu trang `.bar` |
| `--bar-text` | `#ECEFF4` (`nord6`) | `#D8DEE9` (`nord4`) | Chữ bên trong thanh tiêu đề `.bar` |
| `--line` | `#2E3440` (`nord0`) | `#7592B0` (Lapis dịu) | Viền ngoài `2px` của panel, nút, ô nhập, thông báo |
| `--shadow-color` | `#2E3440` (`nord0`) | `#1E222A` (Polar Void) | Bóng đổ cứng (`4px 4px 0`) |
| `--text` | `#2E3440` (`nord0`) | `#D8DEE9` (`nord4`) | Chữ nội dung chính |
| `--text-muted` | `#4C566A` (`nord3`) | `#A4B0C2` (Nord Slate) | Chữ phụ, nhãn, gợi ý, siêu dữ liệu |
| `--text-on-accent` | `#242933` (Polar Deep) | `#242933` (Polar Deep) | Chữ trên nút `.primary` và huy hiệu `.badge-*` |
| `--accent` | `#EBCB8B` (`nord13`) | `#DFBF80` (Vàng dịu) | Nút chính, sọc `6px` dưới header, viền focus, thanh đo |
| `--info` | `#88C0D0` (`nord8`) | `#88C0D0` (`nord8`) | Nền fill: đang hoạt động, thông tin, ghi đè, ghim |
| `--ok` | `#A3BE8C` (`nord14`) | `#A3BE8C` (`nord14`) | Nền fill: khỏe mạnh, hiển thị, cho phép, đã cache |
| `--warn` | `#D08770` (`nord12`) | `#D08770` (`nord12`) | Nền fill: cảnh báo, suy giảm, chờ xử lý, cooldown, đánh dấu GC |
| `--danger` | `#BF616A` (`nord11`) | `#BF616A` (`nord11`) | Chỉ dùng cho viền và vạch đánh dấu bên trái: chặn, xóa, lỗi |
| `--violet` | `#B48EAD` (`nord15`) | `#B48EAD` (`nord15`) | Nền fill: lưu trữ, ngừng hỗ trợ, yanked |

### Quy tắc tương phản (WCAG 2.2 Level AA)

- Chỉ viết chữ thường bằng `--text` hoặc `--text-muted` (và `--bar-text` bên trong `.bar`).
- Không viết chữ nội dung bằng `--accent`, `--info`, `--ok`, `--warn`, `--danger` hoặc `--violet` trên nền `--bg` hay `--surface`.
- Đặt chữ bên trong nút chính hoặc huy hiệu trạng thái bằng `--text-on-accent` (`#242933`). Mức này bảo đảm độ tương phản tối thiểu `5.1:1` trên cả năm màu nền (`--accent`, `--info`, `--ok`, `--warn`, `--violet`).
- Chỉ dùng `--danger` (`#BF616A`) cho viền, vạch đánh dấu đầu dòng và thanh viền thông báo. Viết chữ báo lỗi bằng `--text`.
- Ở chế độ Tối, `--line` (`#7592B0`) đạt độ tương phản `3.86:1` trên `--bg` và `3.11:1` trên `--surface`, đáp ứng chuẩn WCAG 1.4.11 (`>= 3:1`) cho ranh giới thành phần UI mà không gây chói ban đêm.

## Kiểu chữ (IBM Plex)

Aurora v1 sử dụng họ font **IBM Plex**, tự lưu trữ và nhúng trực tiếp vào tệp thực thi Go. Không tải font từ Google Fonts hay bất kỳ CDN nào.

- `--sans`: `'IBM Plex Sans', system-ui, -apple-system, sans-serif`
- `--mono`: `'IBM Plex Mono', ui-monospace, SFMono-Regular, monospace`

| Vai trò | Font | Cỡ chữ | Chiều cao dòng | Độ đậm | Kiểu / Giãn chữ |
|---|---|---|---|---|---|
| Tiêu đề trang (`h1`) | `--mono` | `1.5rem` (`24px`) | `1.2` | `700` | Chữ hoa, `0.06em` |
| Tiêu đề mục (`h2`) | `--mono` | `1.0rem` (`16px`) | `1.25` | `700` | Chữ hoa, `0.08em` |
| Mục con (`h3`) | `--mono` | `0.875rem` (`14px`) | `1.3` | `700` | Chữ hoa, `0.06em` |
| Văn bản nội dung | `--sans` | `0.9375rem` (`15px`) | `1.5` | `400` | Bình thường |
| Ô bảng dữ liệu | `--sans` | `0.875rem` (`14px`) | `1.4` | `400` | Bình thường |
| Nhãn, tiêu đề bảng, huy hiệu, nút | `--mono` | `0.75rem` (`12px`) | `1.2` | `600` | Chữ hoa, `0.08em` |
| Giá trị thống kê (`.value`) | `--mono` | `1.75rem` (`28px`) | `1.1` | `700` | `tabular-nums` |
| Mã, ID, mã băm, nhật ký | `--mono` | `0.8125rem` (`13px`) | `1.5` | `400` | Bình thường |

Quy tắc kiểu chữ:

- Áp dụng `font-variant-numeric: tabular-nums` cho mọi giá trị thống kê, số trong bảng, dấu thời gian và bộ đếm.
- Căn phải các cột số trong bảng bằng lớp `.num`.
- Giới hạn độ dài dòng văn bản tối đa `65ch` trong các thông báo và đoạn mô tả.

## Bố cục, khoảng cách và lưới

Aurora kế thừa thang khoảng cách `4px` / `8px` chặt chẽ của IBM Carbon để mọi ứng dụng Naughtian có cùng nhịp điệu hiển thị.

| Token | Giá trị | Công dụng |
|---|---|---|
| `--space-1` | `4px` | Khoảng cách siêu nhỏ (đệm trong huy hiệu, khoảng cách biểu tượng và nhãn) |
| `--space-2` | `8px` | Khoảng cách hẹp (các nút trong biểu mẫu một dòng, đệm dọc ô bảng) |
| `--space-3` | `12px` | Đệm tiêu chuẩn của điều khiển (ô nhập, nút, đệm ngang ô bảng) |
| `--space-4` | `16px` | Khoảng cách mặc định giữa các ô thống kê, dòng biểu mẫu và phần tử xếp dọc |
| `--space-5` | `24px` | Đệm trong của panel (`--panel-pad`) và khoảng cách dọc giữa các mục |
| `--space-6` | `32px` | Khoảng cách tách các khối lớn trên trang |
| `--space-7` | `48px` | Khoảng trống đáy trang |

Lưới và điểm ngắt màn hình:

- **Khung chứa chính:** `max-width: 1280px`, căn giữa, lề ngang `16px` trên màn hình hẹp và `24px` trên màn hình `>= 768px`.
- **Khung điều hướng 3 cột:** tách thanh sidebar chính bằng viền `2px solid var(--line)`. Tách cột mục lục phụ (`On this page`) bằng đường kẻ mảnh `1px solid var(--surface-2)` và đánh dấu mục đang đọc bằng vạch trái `3px solid var(--accent)`.
- **Lưới thống kê (`.stats`):** CSS Grid với `grid-template-columns: repeat(auto-fit, minmax(200px, 1fr))` và `gap: var(--space-4)`.
- **Điểm ngắt:** `640px` (di động nhỏ), `768px` (máy tính bảng), `1024px` (màn hình vận hành).
- **Bảng rộng:** bọc mọi thẻ `<table>` trong `.table-wrap` (`overflow-x: auto`) để bảng nhiều cột cuộn ngang gọn gàng mà không làm vỡ khung trang.

## Hình khối, độ nổi và chuyển động

- **Góc khối:** `border-radius: 0` ở mọi nơi. Không bo tròn góc.
- **Viền ngoài (`--border`):** `2px solid var(--line)` trên `.panel`, `.stat`, `.alert`, nút bấm và ô nhập liệu.
- **Viền trong (`--border-subtle`):** `1px solid var(--surface-2)` giữa các hàng bảng và danh sách phụ. Cách này tránh gây rối mắt khi người vận hành quét bảng dài.
- **Bóng đổ cứng (`--shadow`):** `4px 4px 0 var(--shadow-color)` trên `.panel`, nút bấm và `.alert`. Không dùng độ mờ bóng.
- **Chuyển động:** không dùng CSS transition hoặc keyframe animation.
  Chuyển động duy nhất được phép là khi nhấn nút (`button:active`): `transform: translate(2px, 2px)` và `box-shadow: none`.
- **Trạng thái đang tải (`htmx`):** hiển thị chữ tĩnh `[LOADING]` hoặc `[WORKING]` cùng `.htmx-indicator`. Không dùng vòng xoay hoặc khung xương nhấp nháy.

## Thành phần giao diện

| Lớp / Thẻ | Công dụng |
|---|---|
| `.bar` | Thanh đầu trang: nền `--bar-bg`, chữ `--bar-text`, sọc đáy `6px` màu `--accent`. |
| `.panel` đi kèm `@section` | Một khối nội dung độc lập. Viền ngoài `2px` và bóng `--shadow`. Tiêu đề bắt đầu bằng thẻ mã số monospace đóng khung (`01`, `02`, `03`). |
| Tiêu đề mục `h2` | Mọi tiêu đề mục lớn tự động gắn mã chỉ mục hai chữ số (`01`, `02`, ...) dùng nền `--surface` và viền `1px solid var(--line)`. |
| `.stats`, `.stat` | Ô chỉ số tóm tắt gồm `.label`, `.value`, `.hint` và thanh đo `.meter` tùy chọn. |
| `.table-wrap`, `table` | Bảng dữ liệu có đường kẻ dòng `1px` màu `--surface-2`. Dùng `.status-*` trên `<tr>` để đặt vạch màu `4px` ở cạnh trái. |
| `.badge`, `.badge-*` | Nhãn trạng thái nội tuyến cách nhau `8px` (`--space-2`). Ánh xạ màu thống nhất: `--info` (thử nghiệm, thông tin), `--ok` (ổn định, khỏe mạnh), `--warn` (alpha, suy giảm), `--violet` (prototype, lưu trữ), `--danger` chỉ viền (chặn, lỗi). |
| `.alert`, `.alert-danger`, `.alert-accent` | Biểu ngữ hệ thống. Dùng `.alert-danger` cho lỗi (vạch trái `4px` màu `--danger`). Dùng `.alert-accent` cho bí mật hiện một lần như robot token. |
| `button`, `button.primary` | Nút hành động. Dùng tối đa một nút `.primary` trong mỗi biểu mẫu. |
| `button.small` | Nút hành động gọn đặt bên trong ô bảng. |
| `button.danger` | Hành động xóa dữ liệu: viền `2px solid var(--danger)` và chữ `--text`. Luôn đi kèm `hx-confirm`. |
| `.stack`, `.inline-form` | Bố cục biểu mẫu: xếp dọc (`gap: var(--space-4)`), hoặc một hàng tự xuống dòng (`gap: var(--space-2)`). |
| `input`, `select`, `textarea` | Ô nhập liệu: nền `--surface`, viền `2px solid var(--line)`, `min-height: 40px`, dùng font `--sans` (hoặc `--mono` cho token/ID). |
| `.code-block` | Khối monospace (nền `--surface`, viền `1px solid var(--line)`, cuộn ngang) cho YAML, JSON, nhật ký hoặc lệnh CLI. |
| `.empty-state` | Khung viền nét đứt `2px` màu `--surface-2` kèm hướng dẫn màu `--text-muted` khi danh sách không có dòng nào. |

### Trạng thái tương tác và khả năng tiếp cận

- **Di chuột (Hover):** dòng bảng và nút phụ đổi nền sang `--surface` hoặc `--surface-2`.
- **Tiêu điểm bàn phím (`:focus-visible`):** `outline: 3px solid var(--accent)` và `outline-offset: 2px` trên mọi điều khiển, liên kết và nút bấm. Không tắt `outline: none` nếu chưa có thay thế này.
- **Vô hiệu hóa (`:disabled`):** `opacity: 0.55`, `cursor: not-allowed`, `box-shadow: none`.
- **Dữ liệu sai (`[aria-invalid="true"]`):** `border-color: var(--danger)` và đặt thông báo `.field-error` ngay bên dưới ô nhập.
- **HTML ngữ nghĩa:** dùng `<header>`, `<nav>`, `<main>`, `<th scope="col">`, `<label for="...">` và `role="status"` hoặc `role="alert"` trên khung `.alert`.

## Bộ token CSS chuẩn

Sao chép nguyên khối `:root` sau vào `internal/web/static/style.css` và giữ nguyên tên biến:

```css
:root {
  /* Fonts (self-hosted IBM Plex) */
  --sans: 'IBM Plex Sans', system-ui, -apple-system, sans-serif;
  --mono: 'IBM Plex Mono', ui-monospace, SFMono-Regular, monospace;

  /* Spacing scale (Carbon 4px / 8px rhythm) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;

  /* Light theme - Nord Snow Storm */
  --bg: #ECEFF4;
  --surface: #E5E9F0;
  --surface-2: #D8DEE9;
  --bar-bg: #2E3440;
  --bar-text: #ECEFF4;
  --line: #2E3440;
  --shadow-color: #2E3440;
  --text: #2E3440;
  --text-muted: #4C566A;
  --text-on-accent: #242933;

  /* Semantic accents - Nord Frost & Aurora */
  --accent: #EBCB8B;
  --info: #88C0D0;
  --ok: #A3BE8C;
  --warn: #D08770;
  --danger: #BF616A;
  --violet: #B48EAD;

  /* Structural primitives */
  --border: 2px solid var(--line);
  --border-subtle: 1px solid var(--surface-2);
  --shadow: 4px 4px 0 var(--shadow-color);
  --radius: 0;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #2E3440;
    --surface: #3B4252;
    --surface-2: #434C5E;
    --bar-bg: #242933;
    --bar-text: #D8DEE9;
    --line: #7592B0;
    --shadow-color: #1E222A;
    --text: #D8DEE9;
    --text-muted: #A4B0C2;
    --accent: #DFBF80;
  }
}

:root[data-theme="dark"] {
  --bg: #2E3440;
  --surface: #3B4252;
  --surface-2: #434C5E;
  --bar-bg: #242933;
  --bar-text: #D8DEE9;
  --line: #7592B0;
  --shadow-color: #1E222A;
  --text: #D8DEE9;
  --text-muted: #A4B0C2;
  --accent: #DFBF80;
}
```

## Câu chữ trên giao diện (ASD-STE100)

- Viết toàn bộ chữ giao diện theo [ASD-STE100](https://en.wikipedia.org/wiki/ASD-STE100): câu ngắn, thể chủ động, mỗi câu một chỉ dẫn.
- Trạng thái rỗng phải chỉ cho người vận hành bước tiếp theo. Ví dụ: `"No packages yet. A package appears here after the first request."`
- Thông báo lỗi phải nêu rõ nguyên nhân và quyền hoặc giá trị cần thiết. Ví dụ: `"Cannot delete token. You need the admin role."`
- Hộp thoại xác nhận `hx-confirm` cho hành động xóa phải nêu rõ tên đối tượng và hệ quả. Ví dụ: `"Delete token ci-deploy? Requests with this token will fail immediately."`

## Công nghệ (Go + `templ` + `htmx`)

- Viết các trang dưới dạng thành phần `templ` trong `internal/web/views.templ` (hoặc tách theo miền nghiệp vụ trong `internal/web/`).
- Sau khi sửa bất kỳ tệp `.templ` nào, chạy `go tool templ generate`. Commit cả các tệp `*_templ.go` được sinh ra.
- Dùng biểu mẫu HTML thuần với `method="post"` và trả về mã HTTP `303 See Other` sau mỗi thao tác thay đổi dữ liệu.
- Đặt `hx-boost="true"` lên thẻ `<body>` để chuyển trang nhanh. Chỉ thêm các thuộc tính `htmx` khác khi biểu mẫu thuần không xử lý được.
- Đặt `hx-confirm` cho mọi hành động xóa hoặc dọn sạch dữ liệu.
- Nhúng toàn bộ tệp CSS, `htmx` và font `.woff2` của IBM Plex vào tệp thực thi Go bằng `//go:embed`. Không tải tài nguyên từ CDN.
- Lưu tệp `htmx` tại `internal/web/static/htmx-<version>.min.js` và ghi lại phiên bản, mã băm SHA-256 cùng URL nguồn trong `internal/web/vendor.txt`.
- Không tự sửa hoặc tải thủ công tệp `htmx`. Chạy `scripts/update-htmx.sh <version>` để kiểm tra mã toàn vẹn npm, thay tệp, cập nhật `vendor.txt` cùng thẻ `<script>`, và chạy `templ generate`.
- Đọc changelog của `htmx` trước khi nâng cấp. Phiên bản chính mới (ví dụ `4.x`) cần một ADR riêng.

## Danh sách kiểm tra trước khi commit

Trước khi hoàn tất thay đổi Web UI, kiểm tra đủ các mục sau:

1. Cả giao diện Sáng (`Snow Storm`) và Tối (`Polar Night`) hiển thị đúng, không có mã màu hex viết cứng ngoài `:root`.
2. Không có `border-radius`, không có độ mờ `box-shadow`, không có dải chuyển màu và không có hoạt ảnh trang trí trong CSS.
3. Toàn bộ chữ nội dung dùng `--text` hoặc `--text-muted`, mọi nền huy hiệu và nút chính dùng `--text-on-accent`, và `--danger` chỉ xuất hiện trên viền hoặc vạch đánh dấu.
4. Mọi phần tử tương tác hiện viền focus `3px solid var(--accent)` khi điều hướng bằng bàn phím.
5. Mọi bảng đều nằm trong `.table-wrap`, dùng đường kẻ dòng `1px` và căn phải cột số với `.num` và `tabular-nums`.
6. Mọi biểu mẫu dùng `method="post"` kèm chuyển hướng `303`, và mọi nút xóa dữ liệu đều có `hx-confirm`.
7. Không có liên kết CDN ngoài trong HTML hoặc CSS (font IBM Plex và `htmx` được nhúng cục bộ).
8. Mọi nhãn UI, trạng thái rỗng và thông báo lỗi tuân thủ ASD-STE100.
9. Lệnh `go tool templ generate` chạy sạch và các tệp `*_templ.go` đã được cập nhật.
