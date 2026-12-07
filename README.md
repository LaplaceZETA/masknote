# MaskNote

A zero-dependency, single-file, 100% offline HTML tool that anonymizes sensitive text before you paste it into cloud AI chat interfaces—and restores the original values locally in one click after you receive the AI's reply.

[日本語README (README.ja.md)](./README.ja.md)

## Why MaskNote?

When working with cloud LLMs (ChatGPT, Claude, Gemini, etc.), pasting raw emails, contracts, customer names, phone numbers, URLs, or internal IDs carries privacy risks. MaskNote solves this without servers, accounts, or browser extensions:

- **100% Local Processing**: Everything runs inside a single `index.html` file in your browser. Zero network requests, zero telemetry, zero external CDN dependencies.
- **Reversible Token Mapping**: Automatically detects and replaces PII/secrets with consistent placeholders (e.g., `[メールA]`, `[電話A]`, or `<EMAIL_1>`, `<PHONE_1>` in English ID mode) and keeps the mapping table only in local memory.
- **One-Click Restore**: Paste the AI's response back into MaskNote to restore every placeholder to its original text instantly.
- **Custom Dictionary**: Add project names, client names, or internal codenames for deterministic masking.

## Quick Start

1. Download `index.html`.
2. Double-click `index.html` to open it in any modern browser (works completely offline).
3. Paste your text into the input pane → click **Mask** → copy the masked text to your AI tool.
4. Paste the AI's answer into the restore pane → click **Restore**.

## Privacy & Security Architecture

- No backend server, no analytics, no cookies, no third-party scripts.
- Verify network activity in Browser DevTools (Network tab): 0 external requests.

## License

MIT License — LaplaceZETA.
