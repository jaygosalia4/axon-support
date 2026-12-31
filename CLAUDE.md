# CLAUDE.md — Axon Support Site

**What it is:** the public support page for **Axon**, the iOS health-scores app (app repo: `github.com/jaygosalia4/Axon-Vital-Score`, private — local at `/Users/apple/Projects/axon`; this site lives inside it at `/Users/apple/Projects/axon/0-code/axon-support` as its own repo, ignored by the app repo, since Oct 1 2026). One static file, `index.html` (dark theme: four-score explainer, FAQ, contact `support@axon-app.com`). No build step, no dependencies.

**Where deployed:** GitHub Pages — **https://jaygosalia4.github.io/axon-support/** (this repo, source = `main` branch root, HTTPS enforced). App Store Connect's **Support URL** points here — keep it alive.

**How to update:** edit `index.html` → commit to `main` → `git push origin main`. Pages redeploys automatically in ~1 minute. Verify at the URL above.

**Rules:**
- This repo is **PUBLIC** (deliberately separate from the private app repo — see axon `ENGINEERING.md`). Never put keys, emails dumps, or anything private here.
- Keep it a single self-contained `index.html` — no frameworks.

**Google Search Console (verified 2026-10-16):** URL-prefix property for this site, verified by the `<meta name="google-site-verification" …>` tag in `index.html`'s `<head>`. **Never remove that tag** (Google drops the verification). `sitemap.xml` is submitted there: add every new page to it.

**Known issue (found 2026-07-12):** the "Privacy Policy" link points at `raw.githubusercontent.com/jaygosalia4/Axon-Vital-Score/main/PRIVACY_POLICY.md`, but that repo is private → the link 404s for users. Fix by hosting the policy on this public site (e.g. `privacy.html`) and relinking — coordinate with the v1.6.2 privacy-policy rewrite in the app repo.

## Sign-in page (live 2026-10-27)
`signin/` is the AI sign-in page (OAuth option B, app repo PR #14): the AI server's `/oauth/authorize` sends people here with a one-time handle in the URL fragment; they type the code from the Axon app. Private like `cockpit/` (noindex, no banner, not in the sitemap); its content policy, frame check and no-storage rule are checked by `validate_site.py`. Never add a tracker or an outside script to it. It always shows "only continue if you started this yourself" (review Oct 26). **Approve in Axon (Nov 4 2026, deploy only after `Supabase/ai_signin_app_approve.sql` is applied and the `ai` function carries `/v1/sign-in-approve`):** on an iPhone/iPad the page leads with an "Open Axon" button (`vitalscore://sign-in?r=<handle>`, the app's URL scheme from 2.2) and asks `/oauth/approve` with `via: "app"` every 2 s until the person taps Allow in Axon; the typed code sits behind "Use a code instead" (open by default on a computer).

**Reviewers' way in (written Dec 31 2026; publish only after the `ai` function carries it):** "Reviewing Axon for a directory?" sends the demo password to `/oauth/approve`, which opens the made-up demo account and no other. The password is never on this site (`validate_site.py` checks). `terms/` is the terms page ChatGPT's directory requires.

## Friends invite page (live 2026-11-10)
`f/` is where a Friends invite link lands (`/f/#CODE`; app 2.3+, behind `feature.friends`). github.io can't host universal links, so the page reads the 6-letter code from the fragment, points "Open Axon" at `vitalscore://friend?c=CODE`, and shows the code for people who install first. Private like `signin/` (noindex, no banner, not in the sitemap); no network call, no storage, no tracker, frame check, and the code alphabet mirrors the app's `FriendCode`. `validate_site.py` checks all of it.

## Guides (added 2026-09-12 — the GTM's search layer)
`guides/<slug>/index.html` × 6 + `guides/index.html`, shared `site.css`, `sitemap.xml`, `robots.txt`.
Written by the one Axon chat from the brief in the Axon repo session (facts verified against the US App
Store and Apple Newsroom on Sep 11–12 2026). Rules that hold for every page: truth only with a Sources list;
wellness not medicine; no founder name; USD; "free" is fine here (the App Store metadata ban does not apply to
the web); fair "who should NOT pick Axon" section on comparisons; store links carry `ct=web-<slug>` so ASC
attributes the download. Validate with `python3 scripts/validate_site.py` (stdlib only; h1/title/description/canonical/Smart App Banner/
JSON-LD FAQPage+Article/dates/related links/word count/banned words/sitemap) before pushing — it must print PASS. Strategy owner: the marketing
worktree's `marketing/SOCIAL.md`; GTM: J Brain `outputs/2026-09-11-axon-gtm-v1.md`.

## AI setup page: "Listed in" (visible since 2026-12-31)
`ai/` links to Axon's Glama page, https://glama.ai/mcp/connectors/io.github.jaygosalia4/axon (the MCP Registry import, published Dec 30). Glama's older `co.supabase.…/axon` page says that one replaces it, so never link the older one. The awesome-remote-mcp-servers PR needs this link to stay. Add another directory only once its real page is live.
