---
title: Áp dụng Lapis Lazuli trong dịch vụ Go
description: Thiết lập Aurora v1 (Lapis Lazuli) với font IBM Plex nhúng cục bộ, token Nord Sáng và Tối, giao diện templ và htmx lưu cục bộ.
sidebar:
  order: 1
---

Hướng dẫn này chỉ ra các bước tích hợp **Hệ thống Aurora của Naughtian (Lapis Lazuli)** vào một dịch vụ web Go dùng `templ` và `htmx`.

## Điều kiện tiên quyết

- Go 1.24 trở lên đã cấu hình `templ` làm Go tool (`go tool templ`).
- Mở sẵn [Tài liệu tham chiếu Lapis Lazuli](/vi/aurora/references/lapis-lazuli/) để tra cứu token và thành phần.

## 1. Tạo cấu trúc tệp tĩnh

Đặt toàn bộ tài nguyên tĩnh dưới `internal/web/static/` để tệp thực thi Go nhúng trực tiếp mà không gọi CDN ngoài:

```text
internal/web/
├── embed.go
├── views.templ
├── views_templ.go
├── vendor.txt
└── static/
    ├── style.css
    ├── htmx-<version>.min.js
    └── fonts/
        ├── ibm-plex-sans-latin-400.woff2
        ├── ibm-plex-sans-latin-600.woff2
        ├── ibm-plex-mono-latin-400.woff2
        ├── ibm-plex-mono-latin-600.woff2
        └── ibm-plex-mono-latin-700.woff2
```

Nhúng thư mục này trong `internal/web/embed.go`:

```go
package web

import "embed"

//go:embed static/* static/fonts/*
var StaticFS embed.FS
```

## 2. Khai báo font IBM Plex và bộ token

Ở đầu tệp `internal/web/static/style.css`, khai báo các quy tắc `@font-face` với `font-display: swap`, sau đó dán khối `:root` chuẩn cho giao diện Sáng và Tối từ [Tài liệu tham chiếu Lapis Lazuli](/vi/aurora/references/lapis-lazuli/#bộ-token-css-chuẩn).

```css
@font-face {
  font-family: 'IBM Plex Sans';
  src: url('/static/fonts/ibm-plex-sans-latin-400.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'IBM Plex Mono';
  src: url('/static/fonts/ibm-plex-mono-latin-600.woff2') format('woff2');
  font-weight: 600;
  font-style: normal;
  font-display: swap;
}
```

Thêm khối `@font-face` tương ứng cho từng độ đậm font mà bạn nhúng.

## 3. Xây dựng layout `templ` gốc

Đặt `hx-boost="true"` trên `<body>`, nạp `style.css` cùng `htmx` nhúng cục bộ, và dựng thanh tiêu đề `.bar` với các thẻ ngữ nghĩa:

```go
package web

templ Layout(title string) {
	<!DOCTYPE html>
	<html lang="en">
		<head>
			<meta charset="utf-8"/>
			<meta name="viewport" content="width=device-width, initial-scale=1"/>
			<title>{ title }</title>
			<link rel="stylesheet" href="/static/style.css"/>
			<script src="/static/htmx-2.0.4.min.js" defer></script>
		</head>
		<body hx-boost="true">
			<header class="bar">
				<div class="container bar-inner">
					<span class="brand">{ title }</span>
					<nav aria-label="Primary">
						<a href="/">Overview</a>
					</nav>
				</div>
			</header>
			<main class="container">
				{ children... }
			</main>
		</body>
	</html>
}
```

## 4. Tổ chức panel, bảng và biểu mẫu

Dùng `@section` bên trong `.panel` cho mọi khối lớn, bọc mọi bảng trong `.table-wrap`, và dùng biểu mẫu `method="post"` kèm chuyển hướng HTTP `303 See Other`:

```go
templ Section(code string, heading string) {
	<section class="panel">
		<h2><span class="code-tag">{ code }</span> { heading }</h2>
		{ children... }
	</section>
}

templ DeleteButton(action string, targetName string) {
	<form method="post" action={ templ.SafeURL(action) } class="inline-form">
		<button
			type="submit"
			class="small danger"
			hx-confirm={ "Delete " + targetName + "? This action cannot be undone." }
		>
			Delete
		</button>
	</form>
}
```

Chạy `go tool templ generate` sau mỗi lần sửa tệp `.templ` và commit các tệp `*_templ.go` được sinh ra.

## 5. Lưu và cập nhật `htmx` an toàn

Ghi phiên bản `htmx`, mã băm SHA-256 và URL nguồn trong `internal/web/vendor.txt`.
Khi nâng cấp `htmx`:

1. Đọc changelog của phiên bản mới trước. Mở một ADR nếu tăng phiên bản chính.
2. Chạy lệnh `scripts/update-htmx.sh <version>`.
3. Kiểm tra lại `vendor.txt`, thẻ `<script>` và các tệp `*_templ.go` trong git diff.

## 6. Trỏ `AGENTS.md` về Aurora

Thêm đoạn sau vào tệp `AGENTS.md` của kho mã nguồn để các AI agent tự động tuân theo Aurora:

```markdown
## Web UI

Follow Naughtian's Aurora System (Edition 1: Lapis Lazuli):
- Specification: https://<docs-domain>/aurora/references/lapis-lazuli/
- Adoption guide: https://<docs-domain>/aurora/how-to/adopt-lapis-lazuli/
```
