---
name: readability-audit
description: Audit Markdown documents and linked PNG or JPEG diagrams for clarity, jargon, structure, and visual legibility using Readability Remote MCP (readability_audit and readability_balance).
---

# Readability Audit Skill

Use this skill whenever a user asks to audit, review, or improve the readability of a Markdown document (`spec`, `prd`, `guide`, `report`, `article`, `essay`, `story`, or `script`) and its linked PNG or JPEG diagrams.

## Available Tools

1. **`readability_balance` (`0` credits):** Checks available prepaid credits, held credits, supported profiles, and the account top-up URL (`https://readability-app.togeprii.com/`).
2. **`readability_audit` (`1` credit on completion; `0` credits on error):** Audits Markdown prose (`1` byte to `512 KiB`) and up to `4` attached PNG/JPEG diagrams (`<= 1 MiB` each, `<= 3.75 MiB` total).

## Recommended Workflow

1. **Choose the right profile:** Pass `"auto"` by default, or an explicit profile (`spec`, `prd`, `guide`, `report`, `article`, `essay`, `story`, `script`) when the user names the document type.
2. **Pass domain terms when known:** Supply `accept_terms` (up to 100 strings) for valid product names or acronyms that should not be flagged as jargon.
3. **Check `diagram_checks_skipped`:** If the document links local images that the chat client did not attach, Readability still audits the prose and returns `diagram_checks_skipped: true`. Tell the user prose was checked and suggest running `prii audit <file.md>` locally to inspect linked diagrams.
4. **Revise and stop cleanly:**
   - Fix flagged line ranges starting with hard errors, then high-impact clarity warnings.
   - Stop as soon as the verdict is `PASS`, after at most `5` revision turns (`max_turns_hint: 5`), or immediately on `insufficient_credits` (`isError: true`).
   - On `insufficient_credits`, never retry automatically. Share the returned top-up URL (`https://readability-app.togeprii.com/`, prepaid credit packs starting at `$5` for 200 audits, zero subscriptions).

## Privacy & Limits

- Audit inputs stay in memory only and are not stored in Readability databases; upstream abuse logs are kept up to 55 days (voluntary support tickets are retained up to 90 days).
- Rate limits apply per connected app grant (`15` audits/minute, `60` audits/hour).
- Full documentation: `https://readability.togeprii.com/docs` · Privacy: `https://readability.togeprii.com/privacy` · Terms: `https://readability.togeprii.com/terms`.
