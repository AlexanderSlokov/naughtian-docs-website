---
title: Design philosophy behind Lapis Lazuli
description: Why Aurora combines the Nord palette, Carbon spacing, restrained neo-brutalism, Static Instrument ergonomics, and self-hosted IBM Plex on Go, templ, and htmx.
sidebar:
  order: 1
---

This page explains the architectural and ergonomic decisions behind **Naughtian's Aurora System - Edition 1: Lapis Lazuli**.

## Why Naughtian builds its own design system

Every Naughtian tool targets a single operator who audits, deploys, and debugs infrastructure under pressure.
When each tool invents a different UI layout, color scheme, or button vocabulary, the operator pays a mental tax every time they switch screens.

Aurora gives every Naughtian repository one shared visual contract.
AI coding agents and human contributors read the same specification and produce interfaces that feel like one instrument panel.

## From strict e-ink to Static Instrument

Early drafts of Naughtian's web UI rules described the look as "e-ink".
That metaphor captured three strong ergonomic properties:

1. **Zero ambient motion:** no animated gradients, no glass blur, and no spinning loaders that distract an operator during an incident.
2. **Soft luminance extremes:** `#ECEFF4` in Light mode avoids the glare of pure `#FFFFFF`, and `#2E3440` in Dark mode avoids the text halation of pure `#000000`.
3. **Data first:** dense, scannable tables and numeric readouts take priority over decorative chrome.

Adding **Polar Night Dark mode** and five semantic status colors extends the system beyond literal monochrome paper.
Aurora keeps all three e-ink ergonomics under a broader name: **Static Instrument**.
Light mode feels like technical paper; Dark mode feels like a night-shift control panel.

## Restrained neo-brutalism and Carbon discipline

Unrestrained neo-brutalism puts heavy `2px` black boxes around every cell, which creates visual fatigue on tables with hundreds of rows.
Aurora applies **restrained neo-brutalism** on top of IBM Carbon's `4px` / `8px` spacing scale:

- **Outer hierarchy (`2px` `--line` + `4px` hard shadow):** reserved for major containers (`.panel`, `.stat`, `.alert`, buttons, form fields) so regions separate clearly at a glance.
- **Inner data density (`1px` `--surface-2`):** used for table row dividers so operators scan long lists without grid clutter.

## Why Dark mode uses Lapis borders and Polar Deep ink

Translating neo-brutalism to Dark mode breaks if you simply invert black and white:

- **Borders (`--line: #81A1C1`):** dark `#4C566A` (`nord3`) borders on `#2E3440` (`nord0`) yield only `1.69:1` contrast, failing WCAG 1.4.11 (`>= 3:1`). Bright white borders cause eye strain at night. Nord Frost steel blue (`#81A1C1`) delivers `4.64:1` on `--bg` and `3.74:1` on `--surface` while giving **Lapis Lazuli** its signature industrial tone.
- **Hard shadows (`--shadow-color: #1E222A`):** separating shadow color from border color creates crisp physical depth on Polar Night without glowing edges.
- **Text on accent fills (`--text-on-accent: #242933`):** `nord0` (`#2E3440`) on `--warn` (`#D08770`) measures `4.39:1`, just short of WCAG AA (`4.5:1`). Darkening the ink slightly to `#242933` pushes both `--warn` (`5.13:1`) and `--violet` (`5.15:1`) safely past AA while reaching AAA (`9.34:1`) on `--accent`.

## Why self-hosted IBM Plex and Go + `templ` + `htmx`

Naughtian tools must remain auditable in a day and work cleanly in air-gapped networks:

- **Self-hosted IBM Plex:** `IBM Plex Sans` and `IBM Plex Mono` provide sharp tabular numerals, clear distinction between `0`/`O` and `1`/`l`/`I`, and open SIL OFL licensing for binary embedding.
- **Go + `templ` + `htmx`:** server-rendered HTML with `method="post"` and `303` redirects eliminates client-side state bugs, Node build pipelines, and CDN dependencies. The entire UI ships inside one static binary.
