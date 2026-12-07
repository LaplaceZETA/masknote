# MaskNote v1.1

A zero-dependency, single-file, 100% offline HTML tool that anonymizes sensitive text before you paste it into cloud AI chat interfaces—and restores the original values locally in one click after you receive the AI's reply.

[日本語README (README.ja.md)](./README.ja.md)

## Why MaskNote?

When working with cloud LLMs (ChatGPT, Claude, Gemini, etc.), pasting raw emails, contracts, customer names, phone numbers, SSNs/IBANs, API keys, or internal paths carries privacy risks. MaskNote solves this without servers, accounts, or browser extensions:

- **100% Local Processing (Strict CSP)**: Everything runs inside a single `index.html` file in your browser. Enforces `Content-Security-Policy: default-src 'none'` — zero network requests, zero telemetry, zero external CDN dependencies.
- **Bilingual UI (EN / JA)**: Auto-detects browser language (`EN` / `日本語`) with a one-click language toggle in the header.
- **Broad Pattern Detection (v1.1)**: Automatically masks emails, US/international/Japanese phone numbers, API keys & Bearer/`.env` secrets (OpenAI, Anthropic, Google, GitHub, Hugging Face, AWS, Stripe, JWT), OS user paths, US SSNs, IBANs, credit card/account numbers, IPv4 addresses, EN/JP addresses & ZIP codes, and company names (`Inc.`, `LLC`, `Corp.`, `Ltd.`, `GmbH`, `株式会社`, etc.).
- **Reversible Token Mapping**: Replaces PII/secrets with consistent placeholders (`<EMAIL_1>`, `<SECRET_1>`, `<SSN_1>`, or Japanese `[メールA]` labels) and keeps the mapping table only in tab RAM (wiped automatically on tab close unless manually exported).
- **One-Click Restore**: Paste the AI's response back into MaskNote to restore every placeholder to its original text in a single pass.
- **Custom Dictionary**: Add project names, client names, or internal codenames (`original => <ALIAS>`) for deterministic masking.

## Quick Start

1. Download `index.html`.
2. Double-click `index.html` to open it in any modern browser (works completely offline).
3. Paste your text into the input pane (or click **Load Sample**) → click **Mask** → copy the masked text to your AI tool.
4. Paste the AI's answer into the **2. Restore** tab → click **Restore**.

## Privacy & Security Architecture

- No backend server, no analytics, no cookies, no third-party scripts.
- Strict `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline';">` blocks outbound network calls at the browser level.
- Verify in Browser DevTools (Network tab): `0 requests`.

## License

MIT License — LaplaceZETA.
