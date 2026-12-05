---
title: "Lapis Lazuli: Web UI Reference"
description: Canonical tokens, Light and Dark Nord palettes, IBM Plex typography, Carbon spacing, components, states, and Go/templ/htmx rules for Naughtian's Aurora System v1.
sidebar:
  label: Lapis Lazuli (v1)
  order: 1
---

This page is the official reference for **Naughtian's Aurora System - Edition 1: Lapis Lazuli**.
Contributors and AI agents follow this specification when they build web UIs for Naughtian tools.
In a project repository, `internal/web/static/style.css` holds these tokens and component classes.
Use the defined tokens and classes. Do not invent a new color, font, spacing step, or component style for one page.

## Direction and ergonomics

Aurora follows the **Static Instrument** principle for maximum operator ergonomics during long shifts and incident response:

- **Industrial and restrained neo-brutalism:** sharp square corners, `2px` outer borders, and hard offset shadows on major blocks.
- **Static surfaces:** zero gradients, zero blur, zero transparency effects, and zero ambient animations.
- **Soft light and dark extremes:** Light mode uses `#ECEFF4` for an e-ink paper feel, and Dark mode uses `#2E3440` for a low-glare Polar Night instrument feel. Never use pure `#FFFFFF` or `#000000`.
- **Data first:** every screen is a tool for daily operational work. Remove all decorative elements.
- **Mood reference:** the interface of *Arknights: Endfield*. Do not copy its logos, fonts, icons, or images.

## Colors and themes

Aurora v1 supports two first-class themes built from the Nord palette: **Light (Snow Storm)** and **Dark (Polar Night)**.
Honor `prefers-color-scheme` by default, and allow an explicit `data-theme="light"` or `data-theme="dark"` attribute on `<html>`.

| Token | Light (Snow Storm) | Dark (Polar Night) | Role |
|---|---|---|---|
| `--bg` | `#ECEFF4` (`nord6`) | `#2E3440` (`nord0`) | Page and panel background |
| `--surface` | `#E5E9F0` (`nord5`) | `#3B4252` (`nord1`) | Stat tiles, code blocks, row hover, inputs |
| `--surface-2` | `#D8DEE9` (`nord4`) | `#434C5E` (`nord2`) | Subtle table dividers (`1px`), button hover |
| `--bar-bg` | `#2E3440` (`nord0`) | `#242933` (Polar Deep) | Top header bar `.bar` background |
| `--bar-text` | `#ECEFF4` (`nord6`) | `#D8DEE9` (`nord4`) | Text inside the top header bar |
| `--line` | `#2E3440` (`nord0`) | `#7592B0` (Muted Lapis) | `2px` outer borders on panels, buttons, inputs, alerts |
| `--shadow-color` | `#2E3440` (`nord0`) | `#1E222A` (Polar Void) | Hard offset shadow (`4px 4px 0`) |
| `--text` | `#2E3440` (`nord0`) | `#D8DEE9` (`nord4`) | Primary body text |
| `--text-muted` | `#4C566A` (`nord3`) | `#A4B0C2` (Nord Slate) | Secondary text, labels, hints, metadata |
| `--text-on-accent` | `#242933` (Polar Deep) | `#242933` (Polar Deep) | Text on `.primary` buttons and filled `.badge-*` |
| `--accent` | `#EBCB8B` (`nord13`) | `#DFBF80` (Muted Gold) | Primary actions, header `6px` stripe, focus outline, meters |
| `--info` | `#88C0D0` (`nord8`) | `#88C0D0` (`nord8`) | Fill: active, informational, override, pinned |
| `--ok` | `#A3BE8C` (`nord14`) | `#A3BE8C` (`nord14`) | Fill: healthy, visible, allowed, cached |
| `--warn` | `#D08770` (`nord12`) | `#D08770` (`nord12`) | Fill: warning, degraded, pending, cooldown, GC marked |
| `--danger` | `#BF616A` (`nord11`) | `#BF616A` (`nord11`) | Borders and left edge markers only: blocked, removed, errors |
| `--violet` | `#B48EAD` (`nord15`) | `#B48EAD` (`nord15`) | Fill: archived, deprecated, yanked |

### Contrast rules (WCAG 2.2 Level AA)

- Write regular text only in `--text` or `--text-muted` (and `--bar-text` inside `.bar`).
- Do not write body text in `--accent`, `--info`, `--ok`, `--warn`, `--danger`, or `--violet` on `--bg` or `--surface`.
- Write text inside filled accent or status badges in `--text-on-accent` (`#242933`). This guarantees at least `5.1:1` contrast across all five fill colors (`--accent`, `--info`, `--ok`, `--warn`, `--violet`).
- Use `--danger` (`#BF616A`) only for borders, left row markers, and alert edge bars. Write error text in `--text`.
- In Dark mode, `--line` (`#7592B0`) keeps `3.86:1` contrast on `--bg` and `3.11:1` on `--surface`, meeting WCAG 1.4.11 (`>= 3:1`) for UI boundaries without night glare.

## Typography (IBM Plex)

Aurora v1 uses the **IBM Plex** font family, self-hosted and embedded inside the Go binary. Do not load fonts from Google Fonts or any CDN.

- `--sans`: `'IBM Plex Sans', system-ui, -apple-system, sans-serif`
- `--mono`: `'IBM Plex Mono', ui-monospace, SFMono-Regular, monospace`

| Role | Font | Size | Line height | Weight | Transform / Tracking |
|---|---|---|---|---|---|
| Page title (`h1`) | `--mono` | `1.5rem` (`24px`) | `1.2` | `700` | Uppercase, `0.06em` |
| Section heading (`h2`) | `--mono` | `1.0rem` (`16px`) | `1.25` | `700` | Uppercase, `0.08em` |
| Subsection (`h3`) | `--mono` | `0.875rem` (`14px`) | `1.3` | `700` | Uppercase, `0.06em` |
| Body text | `--sans` | `0.9375rem` (`15px`) | `1.5` | `400` | Normal |
| Table cells | `--sans` | `0.875rem` (`14px`) | `1.4` | `400` | Normal |
| Labels, table headers, badges, buttons | `--mono` | `0.75rem` (`12px`) | `1.2` | `600` | Uppercase, `0.08em` |
| Stat `.value` | `--mono` | `1.75rem` (`28px`) | `1.1` | `700` | `tabular-nums` |
| Code, IDs, digests, logs | `--mono` | `0.8125rem` (`13px`) | `1.5` | `400` | Normal |

Typography rules:

- Apply `font-variant-numeric: tabular-nums` to all stat values, table numbers, timestamps, and counters.
- Align numeric table columns right with `.num`.
- Keep prose line length to `65ch` maximum inside alerts and descriptions.

## Layout, spacing, and grid

Aurora borrows IBM Carbon's strict `4px` / `8px` spacing scale so every Naughtian app shares identical rhythm.

| Token | Value | Use |
|---|---|---|
| `--space-1` | `4px` | Micro gaps (badge padding, icon-to-label gap) |
| `--space-2` | `8px` | Tight gaps (inline form controls, table cell vertical padding) |
| `--space-3` | `12px` | Standard control padding (inputs, buttons, table cell horizontal padding) |
| `--space-4` | `16px` | Default gap between stat tiles, form rows, and stack items |
| `--space-5` | `24px` | Panel inner padding (`--panel-pad`) and section vertical gap |
| `--space-6` | `32px` | Major page section separation |
| `--space-7` | `48px` | Page bottom breathing room |

Grid and breakpoints:

- **Container:** `max-width: 1280px`, centered, horizontal page gutter `16px` on narrow screens and `24px` on screens `>= 768px`.
- **Navigation framing:** separate the primary sidebar with a `2px solid var(--line)` border. Separate a secondary table of contents (`On this page`) with a `1px solid var(--surface-2)` divider and mark the active item with a `3px solid var(--accent)` left rail.
- **Stat grid (`.stats`):** CSS Grid with `grid-template-columns: repeat(auto-fit, minmax(200px, 1fr))` and `gap: var(--space-4)`.
- **Breakpoints:** `640px` (compact mobile), `768px` (tablet), `1024px` (operator desktop).
- **Wide tables:** wrap every `<table>` in `.table-wrap` (`overflow-x: auto`) so wide operational tables scroll cleanly without breaking the page width.

## Shape, elevation, and motion

- **Corners:** `border-radius: 0` everywhere. Never round corners.
- **Outer borders (`--border`):** `2px solid var(--line)` on `.panel`, `.stat`, `.alert`, buttons, and form controls.
- **Inner borders (`--border-subtle`):** `1px solid var(--surface-2)` between table rows and minor list items. This prevents grid fatigue when operators scan long tables.
- **Hard offset shadow (`--shadow`):** `4px 4px 0 var(--shadow-color)` on `.panel`, buttons, and `.alert`. Never use blur radius.
- **Motion:** zero CSS transitions or keyframe animations.
  The single allowed movement is button press (`button:active`): `transform: translate(2px, 2px)` and `box-shadow: none`.
- **Loading state (`htmx`):** show a static `[LOADING]` or `[WORKING]` text indicator with `.htmx-indicator`. Do not use spinning icons or pulsing skeletons.

## Components

| Class / Element | Use |
|---|---|
| `.bar` | Top header bar: `--bar-bg` background, `--bar-text` text, `6px` `--accent` stripe at the bottom. |
| `.panel` with `@section` | One logical content block. Outer `2px` border and `--shadow`. Title starts with a boxed mono section code tag (`01`, `02`, `03`). |
| `h2` section headings | Major page headings carry an automatic leading-zero mono code tag (`01`, `02`, ...) styled with `--surface` fill and a `1px solid var(--line)` border. |
| `.stats`, `.stat` | Summary metric tiles with `.label`, `.value`, `.hint`, and an optional `.meter` bar. |
| `.table-wrap`, `table` | Data lists with `1px` `--surface-2` row lines. Use `.status-*` on `<tr>` for a `4px` colored marker on the left edge. |
| `.badge`, `.badge-*` | Inline status labels with `8px` (`--space-2`) spacing between adjacent badges. Map maturity and status consistently: `--info` (experimental, info), `--ok` (stable, healthy), `--warn` (alpha, degraded), `--violet` (prototype, archived), `--danger` border only (blocked, error). |
| `.alert`, `.alert-danger`, `.alert-accent` | System banners. Use `.alert-danger` for errors (`4px` `--danger` left bar). Use `.alert-accent` for one-time secrets such as a robot token. |
| `button`, `button.primary` | Actions. Use at most one `.primary` button in each form. |
| `button.small` | Compact row actions inside a table cell. |
| `button.danger` | Destructive actions: `2px solid var(--danger)` border and `--text` label. Always pair with `hx-confirm`. |
| `.stack`, `.inline-form` | Form layouts: vertical stack (`gap: var(--space-4)`), or a single wrapped row (`gap: var(--space-2)`). |
| `input`, `select`, `textarea` | Form controls: `--surface` fill, `2px solid var(--line)` border, `min-height: 40px`, `--sans` body font (or `--mono` for tokens/IDs). |
| `.code-block` | Monospace block (`--surface` background, `1px solid var(--line)` border, horizontal scroll) for YAML, JSON, logs, or CLI commands. |
| `.empty-state` | Dashed `2px` `--surface-2` box with `--text-muted` guidance when a list has zero rows. |

### Interactive states and accessibility

- **Hover:** rows and secondary buttons shift background to `--surface` or `--surface-2`.
- **Focus (`:focus-visible`):** `outline: 3px solid var(--accent)` and `outline-offset: 2px` on every interactive control, link, and button. Never set `outline: none` without this replacement.
- **Disabled (`:disabled`):** `opacity: 0.55`, `cursor: not-allowed`, `box-shadow: none`.
- **Invalid (`[aria-invalid="true"]`):** `border-color: var(--danger)` and a visible `.field-error` message directly below the control.
- **Semantic HTML:** use `<header>`, `<nav>`, `<main>`, `<th scope="col">`, `<label for="...">`, and `role="status"` or `role="alert"` on `.alert` containers.

## Canonical CSS tokens

Copy this `:root` block into `internal/web/static/style.css` without renaming variables:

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

## Text in the UI (ASD-STE100)

- Write all UI text in [ASD-STE100](https://en.wikipedia.org/wiki/ASD-STE100): short sentences, active voice, and one instruction in each sentence.
- Write an empty state that tells the operator what to do next. Example: `"No packages yet. A package appears here after the first request."`
- Write an error message that states the cause and the required role or value. Example: `"Cannot delete token. You need the admin role."`
- Write destructive `hx-confirm` prompts with the exact target name and consequence. Example: `"Delete token ci-deploy? Requests with this token will fail immediately."`

## Technology (Go + `templ` + `htmx`)

- Write pages as `templ` components in `internal/web/views.templ` (or split per domain inside `internal/web/`).
- After you change any `.templ` file, run `go tool templ generate`. Commit the generated `*_templ.go` files.
- Use plain HTML forms with `method="post"` and return HTTP `303 See Other` after every mutation.
- Put `hx-boost="true"` on `<body>` for fast page navigation. Add other `htmx` attributes only when a plain form cannot perform the task.
- Put `hx-confirm` on every action that removes or purges data.
- Embed all CSS, `htmx`, and IBM Plex `.woff2` font files into the Go binary with `//go:embed`. Never load assets from a CDN.
- Vendor `htmx` at `internal/web/static/htmx-<version>.min.js` and record its version, SHA-256 hash, and source URL in `internal/web/vendor.txt`.
- Do not edit or download the `htmx` file by hand. Run `scripts/update-htmx.sh <version>` to verify the npm integrity hash, replace the file, update `vendor.txt` and the `<script>` tag, and run `templ generate`.
- Read the `htmx` changelog before an update. A new major version (for example, `4.x`) requires an ADR.

## Agent pre-commit checklist

Before you finish a Web UI change, verify every item:

1. Both Light (`Snow Storm`) and Dark (`Polar Night`) themes render with zero hardcoded hex colors outside `:root`.
2. Zero `border-radius`, zero `box-shadow` blur, zero gradients, and zero ambient animations exist in CSS.
3. All body text uses `--text` or `--text-muted`, all badge/primary fills use `--text-on-accent`, and `--danger` appears only on borders or markers.
4. Every interactive element shows the `3px solid var(--accent)` focus outline on keyboard navigation.
5. Every table sits inside `.table-wrap`, uses `1px` row dividers, and right-aligns numbers with `.num` and `tabular-nums`.
6. Every form uses `method="post"` with a `303` redirect, and every destructive button carries `hx-confirm`.
7. Zero external CDN links exist in HTML or CSS (IBM Plex fonts and `htmx` are embedded locally).
8. All UI labels, empty states, and error messages follow ASD-STE100.
9. `go tool templ generate` ran cleanly and `*_templ.go` files are up to date.
