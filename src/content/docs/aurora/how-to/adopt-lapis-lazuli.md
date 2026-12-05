---
title: Adopt Lapis Lazuli in a Go service
description: Set up Aurora v1 (Lapis Lazuli) with embedded IBM Plex fonts, Light and Dark Nord tokens, templ views, and vendored htmx.
sidebar:
  order: 1
---

This guide shows how to add **Naughtian's Aurora System (Lapis Lazuli)** to a Go web service with `templ` and `htmx`.

## Prerequisites

- Go 1.24 or newer with `templ` configured as a Go tool (`go tool templ`).
- The [Lapis Lazuli reference](/aurora/references/lapis-lazuli/) open for token and component lookups.

## 1. Create the static asset layout

Place all static assets under `internal/web/static/` so the Go binary embeds them without external CDN requests:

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

Embed the folder in `internal/web/embed.go`:

```go
package web

import "embed"

//go:embed static/* static/fonts/*
var StaticFS embed.FS
```

## 2. Declare self-hosted IBM Plex fonts and tokens

At the top of `internal/web/static/style.css`, declare `@font-face` rules with `font-display: swap`, then paste the canonical `:root` Light and Dark token block from the [Lapis Lazuli reference](/aurora/references/lapis-lazuli/#canonical-css-tokens).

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

Add matching `@font-face` blocks for each font weight you embed.

## 3. Build the base `templ` layout

Put `hx-boost="true"` on `<body>`, load your embedded `style.css` and vendored `htmx`, and render the `.bar` header with semantic landmarks:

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

## 4. Compose panels, tables, and forms

Use `@section` inside `.panel` for every major block, wrap every table in `.table-wrap`, and use plain `method="post"` forms with HTTP `303 See Other` redirects:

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

Run `go tool templ generate` after every `.templ` edit and commit the generated `*_templ.go` files.

## 5. Vendor and update `htmx` safely

Record the `htmx` version, SHA-256 digest, and upstream URL in `internal/web/vendor.txt`.
When you upgrade `htmx`:

1. Read the upstream changelog first. Open an ADR before a major version bump.
2. Run `scripts/update-htmx.sh <version>`.
3. Verify that `vendor.txt`, the `<script>` tag, and generated `*_templ.go` files match in git diff.

## 6. Link Aurora from `AGENTS.md`

Add this block to the repository's `AGENTS.md` so AI coding agents follow Aurora automatically:

```markdown
## Web UI

Follow Naughtian's Aurora System (Edition 1: Lapis Lazuli):
- Specification: https://<docs-domain>/aurora/references/lapis-lazuli/
- Adoption guide: https://<docs-domain>/aurora/how-to/adopt-lapis-lazuli/
```
