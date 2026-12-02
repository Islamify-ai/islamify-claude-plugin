# Islamify.ai Plugin for Claude

The official **Islamify.ai** plugin bundle for **Claude**, **Claude Cowork**, and **Claude Code**, maintained by non-profit **EMAD gUG (haftungsbeschränkt)** in Munich, Germany.

It pairs the remote **Islamify.ai MCP server** (`https://mcp.islamify.ai/mcp`) with the `islamify-platform` skill so Claude can retrieve verified original Arabic Qur'an verses, exact 604-page Medina Mushaf page splits, Hifz (Mutashabihat) twin-verse comparisons, 10 classical Hadith collections, quote verification checks, and over 5,100 classical and written-licensed Islamic scholarly works directly inside your workspace. With the optional `keys:manage` scope, it can also list, create, update, and permanently revoke your Islamify.ai REST API keys (with explicit two-step confirmation) and set their spending caps.

## Capabilities & Remote MCP Tools

When connected to `https://mcp.islamify.ai/mcp` via OAuth 2.1 + PKCE (`S256`), the plugin exposes 13 structured tools returning unaltered right-to-left Arabic primary texts alongside multilingual translations directly in Claude's native chat format:

- **Qur'an & Medina Mushaf:** `islamify_quran_lookup` (verses with translations in 10 languages: `de`, `en`, `ar`, `tr`, `bs`, `id`, `ur`, `bn`, `fa`, `fr`) and `islamify_quran_mushaf` (exact 604-page Medina Mushaf pages with optional 2–8 part study splits).
- **Hifz Memorization:** `islamify_hifz_helper` (deterministic twin-verse / Mutashabihat comparison and recall guidance).
- **Hadith & Quote Checks:** `islamify_hadith_search` (10 classical Hadith collections), `islamify_verify_quotes` (canonical Qur'an and Hadith quote checks), and standardized read-only `search` / `fetch` tools.
- **Classical Scholarly Library & Study:** `islamify_scholarly_sources` (classical public-domain and written-licensed works with book, author, volume, and page citations), `islamify_translate_source` (working translations alongside the original Arabic), and `islamify_ask_verified` (source-grounded educational answers).
- **Account & Key Management:** `islamify_account_status`, `islamify_manage_api_key`, and `islamify_revoke_api_key` (two-step confirmation flow) for checking usage allowances or managing Islamify REST API keys and spending caps (with the `keys:manage` scope) on request.

All outputs are intended strictly for education, study, and primary-source research and do not constitute a religious legal ruling (fatwa).

## Installation & Authentication

- **Claude (Web / Desktop / Cowork):** Install **Islamify.ai** directly from the Claude Connectors Directory or Marketplace and complete the OAuth 2.1 sign-in flow when prompted.
- **Claude Code:** Install this plugin bundle and sign in via your browser using OAuth 2.1 + PKCE (`S256`) with automatic loopback callback support. No local credentials or environment variables are required.

Full documentation and source/font attribution register:
- Setup & Documentation: https://platform.islamify.ai/mcp-setup?lang=en
- Sources & License Register: https://platform.islamify.ai/sources?lang=en
- Terms of Use: https://platform.islamify.ai/terms?lang=en

## Privacy Policy

Islamify.ai Platform and MCP (`https://platform.islamify.ai`, `https://mcp.islamify.ai/mcp`) are operated by **EMAD gUG (haftungsbeschränkt)** on servers in **Germany**:

- **What is stored:** Account identity (name, email, optional organization), SHA-256 hashed API keys (plaintext keys are never stored), OAuth 2.1 connection metadata, configured response rules, optional web billing records, and technical call counts (timestamp, tool name, duration, status). **Prompt text and generated answers are not stored in usage telemetry logs.**
- **Third-party processing:** Network security via Cloudflare; optional web prepaid top-ups via Stripe or PayPal; AI-assisted inference via Google Cloud strictly with **zero AI model training** on user queries. Tool outputs requested by the user are returned to the user's connected Claude client under Anthropic's privacy terms.
- **Retention periods:** OAuth access tokens expire after **30 days**, OAuth refresh tokens after **up to 365 days of inactivity** (or immediately upon Dashboard disconnect), technical usage events are purged after **90 days**, and statutory tax/billing records are retained for **8 years** under German law (§ 147 AO / § 257 HGB).
- **Full Privacy Policy:** https://platform.islamify.ai/privacy?lang=en

## Support & Contact

- **Publisher:** EMAD gUG (haftungsbeschränkt), Nawiaskystraße 27, 81735 Munich, Germany
- **Support:** help@islamify.ai
- **Privacy & Data Requests:** datenschutz@islamify.ai
- **Website:** https://islamify.ai
