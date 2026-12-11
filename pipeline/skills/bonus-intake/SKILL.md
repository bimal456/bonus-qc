---
name: bonus-intake
description: Step 1 of the bonus-site pipeline. Collect brand, geo and domain, read the brand's public bonus code and bonus terms from its own site, verify brand facts, and write the project's site.json and QC config.
---

# Bonus intake (Step 1)

Goal: one `site.json` that every later step trusts. A bonus-code site lives or dies on its code and its numbers, so nothing in the `bonus` block may be invented.
Pipeline overview and folder layout: `pipeline/README.md` in repo `bimal456/bonus-qc`.

## 0. Get the files
Scripts and templates are in the public repo `bimal456/bonus-qc` (folder `pipeline/`). Get it with `git clone https://github.com/bimal456/bonus-qc /tmp/bonus-qc` (public repo, no login needed; if it is already there, `git -C /tmp/bonus-qc pull`); paths below are relative to the repo root.

## 1. Ask the user (one round)
Required: **brand**, **geo(s)**, **domain**. Ask in one round only for what is missing:
- Affiliate path if not `/play`.
- Names to avoid (sister or parent brands).
- Any rule that differs for this site (word count, noindex).

The site type is always `bonus`: one main page (the bonus code page, served at `/`) plus the 5 mandatory pages (responsible gambling, terms, privacy, about, contact). The voice is the brand's own (first person: we / our / <brand>), as on the brand sites.

## 2. The bonus code and offer (most important)
The code comes from the brand's own site, never from an affiliate, review or coupon site and never from memory.
1. Open the brand site in the user's browser (Chrome), in the geo's version (casino sites often show other offers per country). Read, in this order: the promotions page, the welcome bonus page, the bonus terms / bonus policy page, the registration and cashier forms (is there a "bonus code" / "promo code" field, and what does the offer banner say).
2. Fill `bonus` in `site.json`, each field exactly as the brand shows it:
   - `code`: the public code the brand shows for this offer (e.g. on the banner or in the terms). If the brand shows no code and the bonus is credited without one, set `code` to `""` and `code_required` to `false`; the page then says that no code is needed. Never make a code up, never use a code seen on another site.
   - `offer` (one line as the brand writes it), `percent`, `max_bonus`, `currency`, `free_spins`, `min_deposit`, `wagering` and `wagering_base` (`b` = bonus only, `db` = deposit + bonus), `max_cashout`, `expiry_days`, `eligible_games`, `max_bet`, `countries` (who can claim it)
   - `other_promos`: every other promotion the brand runs (no deposit, free spins, reload, cashback, VIP), each with its terms and source; only what the brand really offers
   - `source` (promotions page URL), `terms_source` (bonus terms URL), `checked` (today)
3. A field you could not read stays empty. Do not fill it from another market's page or another brand of the same group. If the brand site does not open in the user's browser for this geo (geo block, login wall), also try WebFetch of the promotions and terms URLs. If the code (or the fact that no code is needed), the offer line and the source are still missing, **stop**: ask the user for screenshots of the promotions and bonus terms pages, or for the values with the page they came from (store `"source": "user"` and the page). Nothing else starts until these core facts are in site.json: `pipeline_status.py` keeps Step 1 open and `build.py` refuses to build, not even a draft, so no page ever shows `[VERIFY]` in the H1, the intro or the code box.
4. If the offer for the geo differs from what the user expects, show both in the summary and let the user decide.

## 3. Other brand facts
- **Operator and licence: find them yourself first** (brand footer, then terms / about / responsible-gambling pages, then the regulator's public register; never an affiliate or review site). Store `"operator": {"name", "company_number", "source"}` and `"licence": {"regulator", "number", "source"}`. Only if not found, ask the user in the summary under "Operator / licence not found", saying where you looked. A value the user gives goes in with `"source": "user"`.
- `same_as` (the brand's official social profiles); `contact_email` is always `support@<site domain>` (the only email on the site); `min_age` = the legal gambling age for the geo (18, or 21 where the law says 21).
- Payment methods with their minimum deposit, withdrawal times, game count, top providers, support hours: each with its source URL, or left out.
- `brand_assets` for the designer: logo, colours (hex, button gradients), fonts, button shape, and screenshots of the promotions page, the welcome-offer banner, the lobby and the cashier, saved in `<project>/assets-in/`.

A fact without a source goes in with an empty `source` and is marked unverified. Later steps must not use unverified facts; the content step writes `[VERIFY]` placeholders for them.

## 4. Keywords
One page, one cluster. For each geo, check with DataForSEO (`dataforseo_labs/google/keyword_suggestions/live` and `keyword_ideas`, location and language of the geo) the brand's bonus-intent keywords: "<brand> bonus code", "<brand> promo code", "<brand> no deposit bonus (code)", "<brand> free spins (code)", "<brand> welcome bonus", "<brand> bonus", and their wording in the geo's language. The main keyword (`keywords`) is the one with the most demand; the rest go into `keyword_cluster` (only those with demand). Mandatory pages need no keyword.

## 5. Write the files
1. Copy `pipeline/templates/site.example.json` to `<project>/site.json` and fill every field.
2. Run `python3 pipeline/scripts/make_qc_config.py <project>/site.json` to create `qc/config.json` (it carries the verified bonus numbers so QC can check the site against them).
3. Self-check: every geo has location_name and language_code, the home page has a keyword and a cluster per geo, `bonus.source` and `bonus.terms_source` are filled, every fact has a source or is marked unverified.

## 6. Hand off
Show the user a short summary: the code (or "no code needed") and the offer line with their sources, the bonus terms table, other promotions, operator name and licence number with sources (or the "not found" question), the keyword and cluster per geo, unverified facts, and criteria that differ from defaults. Step 2 starts after the user confirms; then set `"intake_confirmed": "<date>"` in `site.json`.
