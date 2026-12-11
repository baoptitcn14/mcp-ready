# MCP Ready — Figma to AI Context Pack & Design Tokens

**MCP Ready** is a 100% local-first Figma plugin (supporting both **Design Mode** and **Dev Mode**) that audits Figma designs for AI handoff readiness, bootstraps clean Figma Variables, and exports a deterministic **Context Pack** for AI coding tools like Cursor, Claude Code, Codex, Windsurf, and Antigravity.

- **Figma Community:** https://www.figma.com/community/plugin/1713074440594277912/mcp-ready-ai-context-pack-design-tokens
- **Product Page:** https://baoptitcn14.github.io/mcp-ready/
- **Pro License Checkout:** https://buy.polar.sh/polar_cl_uyaVBsTiDhfctrveR6prEQl06YQKLr7qxBABx3oiQmx
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md) (https://baoptitcn14.github.io/mcp-ready/#privacy)

![MCP Ready Demo — 511-layer Figma file to 96% visual fidelity in one pass](./assets/mcp-ready-demo.gif)

---

## Why MCP Ready?

When handing off real-world Figma files (especially client files or Community UI kits without clean Auto Layout or Variables) to AI coding agents, models often guess layouts, lose inline gradient/accent text spans, miss Google Fonts, or burn asset limits on duplicate icons.

MCP Ready fixes this in one click inside Figma's sandbox—with **no external MCP server setup** and **no Figma Enterprise seat** required.

## What Gets Exported

- **`DESIGN_CONTEXT.md`** — Visual reading order with `@x,y` coordinates, Variables + modes, gradients, shadows, blurs, inline mixed-color/gradient text `spans`, untruncated copy, and an auto-generated **Google Fonts `<link>`**.
- **`preview.png` + `assets/`** — Full frame preview alongside **SHA-256 deduplicated, contextually named** PNG cutouts and sanitized SVGs.
- **`tokens.css` & `tailwind-theme.css`** — Clean CSS custom properties and Tailwind v4 `@theme inline` tokens with `tokens-map.json`.
- **`.cursorrules` & `CLAUDE.md`** — Pre-configured agent handoff instructions with prompt-injection framing for untrusted layer metadata.
- **`audit-report.md` / `.json`** — 0–100 **MCP Readiness Score** across 6 deterministic rule groups.

## Core Features

1. **AI Handoff Audit (0–100 Score)** — Evaluates Token/Variable coverage (CIELAB ΔE₇₆ color matching), Auto Layout & responsiveness, semantic layer naming, Component/Variant integrity, MCP payload budget, and security/handoff hygiene.
2. **One-Click Safe Fixes & Undo** — Preview diffs before applying auto-renames, Variable bindings, hidden-layer cleanup, and wrapper unwrapping in a single `Cmd/Ctrl+Z` undo step.
3. **Bootstrap Variables (Design Mode)** — Generate clean `color/`, `spacing/`, and `radius/` Variables into a `MCP Ready Tokens` collection (filtering out decorative blur blobs and sub-pixel noise) and bind layers automatically.
4. **Lite Component Map** — Map Figma components directly to React, Tailwind, Shadcn, Vue, or Flutter `importPath`, `propsHint`, and Storybook URLs.

## Free vs. Pro

| Feature | Free | Pro (One-Time License) |
| --- | :---: | :---: |
| Selection Audit (0–100 Score) & Zoom-to-Layer | ✅ | ✅ |
| Semantic Layer Auto-Rename | ✅ | ✅ |
| Markdown Context Pack + Preview & Assets | Up to 250 layers | Unlimited + Full-Page |
| Lite Component Map | Up to 3 / page | Unlimited + JSON Import/Export |
| ZIP Download + `tokens.css` / `tailwind-theme.css` | — | ✅ |
| Bootstrap Variables & Selective Bulk Fixes | — | ✅ |
| Custom CIELAB ΔE₇₆ Threshold Slider | — | ✅ |

## Privacy & Security

All auditing, variable bootstrapping, SVG sanitization, and Context Pack exports run **100% locally** inside Figma's plugin sandbox. Your design files never leave your machine. See [PRIVACY.md](./PRIVACY.md) for full details.
