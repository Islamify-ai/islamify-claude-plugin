---
name: islamify-platform
description: Look up original Arabic Qur'an verses, Medina Mushaf page splits, Hifz twin-verse comparisons, 10 classical Hadith collections, and Islamic scholarly citations via the Islamify.ai remote MCP server.
---

# Islamify.ai Primary Sources

Use the `islamify` remote MCP server whenever the user asks for original Arabic Qur'an verses, exact Medina Mushaf page boundaries or study splits, Hifz / Mutashabihat twin-verse comparisons, classical Hadith citations, Islamic quote verification, or classical Islamic scholarly excerpts.

## Tool Overview

- `islamify_quran_lookup`: Retrieve unaltered Arabic Qur'an verses (up to 8 per call) with Medina Mushaf page numbers and translations in 10 languages (`de`, `en`, `ar`, `tr`, `bs`, `id`, `ur`, `bn`, `fa`, `fr`).
- `islamify_quran_mushaf`: Retrieve exact 604-page Medina Mushaf pages (1–604) with optional `divide_into` (2–8) sections for structured daily reading or memorization plans.
- `islamify_hifz_helper`: Identify similar or twin verses (Mutashabihat) for Hifz memorization alongside structured comparison and recall notes.
- `islamify_hadith_search`: Search 10 classical Hadith collections by collection and number or keyword, returning Arabic text and multilingual translations.
- `islamify_scholarly_sources`: Search over 5,100 public-domain classical Islamic books and written-licensed partner works with title, author, volume, and page citations.
- `islamify_translate_source`: Generate a working translation of short Arabic scholarly passages while preserving the original Arabic excerpt.
- `islamify_verify_quotes`: Verify Qur'an and Hadith quotations in user-provided text against canonical primary corpora.
- `islamify_ask_verified`: Provide a source-grounded educational overview drawing on Sunni scholarship across the four schools of law (not a personal fatwa).
- `search` and `fetch`: Read-only reference search and document retrieval across Qur'an and Hadith entries.
- `islamify_account_status`, `islamify_manage_api_key`, and `islamify_revoke_api_key`: Inspect current usage allowance or, with the `keys:manage` scope, list, create, update, and permanently revoke REST API keys and set spending caps (revocation uses a two-step confirmation flow requiring `confirm=true` after explicit user confirmation).

## Output Format & Attribution

- Tool responses include unaltered Arabic script in standalone paragraphs marked with `U+200F` for right-to-left display, followed by translations in separate left-to-right paragraphs.
- Structured citations provide Surah, verse, and Medina Mushaf page numbers for Qur'an verses, collection and number for Hadiths, and book title, author, volume, and page for classical works — alongside partner foundation or publisher credits whenever returned for written-licensed works.
- Full corpus, translation, and font licence attributions are published at https://platform.islamify.ai/sources?lang=en.
- All outputs are for education and primary-source research and do not constitute a binding religious ruling (fatwa).
