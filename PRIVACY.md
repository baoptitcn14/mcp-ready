# Privacy Policy — MCP Ready

**Effective Date:** December 11, 2026

**MCP Ready** ("the Plugin") is designed with a strict **local-first** architecture. Your Figma files, designs, and intellectual property remain on your machine at all times.

## 1. Design Data Processing (100% Local)

- All design auditing, layer renaming, Variable bootstrapping, CIELAB ΔE₇₆ color matching, SVG sanitization, and Context Pack exports (`DESIGN_CONTEXT.md`, `preview.png`, `assets/`, `tokens.css`, `tailwind-theme.css`, `tokens-map.json`, and audit reports) execute **strictly locally inside the Figma plugin sandbox**.
- We do **not** collect, transmit, store, log, or train AI models on your Figma documents, layer names, text content, images, styles, variables, or exported files.
- Component mappings are stored locally inside your Figma document via Figma's native `setPluginData` API.

## 2. Network Access & License Verification

- By default, the Plugin uses no external network calls for Free features.
- When you purchase a Pro license and manually enter a license key in the **Activate Pro** dialog, the Plugin sends a single HTTPS `POST` request to Polar (`https://api.polar.sh/v1/customer-portal/license-keys/validate`) containing only:
  - Your license key
  - The public Polar Organization ID and Benefit ID
- No Figma document data, user email, or design metadata is included in that request.
- Once validated, a minimal validation receipt (organization ID, benefit ID, validation timestamp, and expiration timestamp if applicable) is cached locally in `figma.clientStorage` so Pro features remain available offline for up to 7 days.

## 3. Payments & Merchant of Record

- Pro license purchases and billing are processed securely by **Polar.sh** acting as Merchant of Record (powered by Stripe).
- We do not receive or store your credit card or payment method details. Please refer to Polar's Privacy Policy for billing data handling.

## 4. Analytics & Telemetry

- MCP Ready contains **zero third-party analytics, tracking pixels, crash reporters, or advertising SDKs**.

## 5. Contact & Support

If you have questions about this Privacy Policy, license keys, or refunds, please contact us via GitHub Issues on this repository or at the support email listed on your Polar checkout receipt.
