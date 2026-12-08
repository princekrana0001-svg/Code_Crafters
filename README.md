# BriefReady — Code Sprinters

> **Paste a messy client request → get an evidenced, editable draft brief that quotes what's confirmed, flags what's vague, and asks what's missing — without inventing a single fact.**

A **local-first, deterministic web app** (installable PWA). Zero runtime dependencies, no build step, no accounts, no database — the request never leaves the browser.

🔴 **Live:** [https://briefready-project.vercel.app](https://code-crafters-alpha-ruby.vercel.app/) 

🩺 **Health (read-only):** https://code-crafters-alpha-ruby.vercel.app/api/health 

📦 Repo: this repository (public)

---

## What it does

| Step | What happens |
|---|---|
| 1 · Paste | Paste a chat/email message, pick one of **13 example cards** (status chips computed live), or import a `.txt`. Visible **50,000-char** cap; Ctrl/⌘+Enter works |
| 2 · Analyse | Deterministic engine splits clauses and extracts deliverables, scope, features, constraints, dates, owners, purpose — with **exact UTF-16 offsets + line numbers** for every quote |
| 3 · Review (I-1) | The original is **annotated inline**: green = confirmed & quoted, amber wavy = vague term (click → why + the question that resolves it), red = gap marker. Readiness dial shows **x/9** essentials |
| 4 · Findings | Confirmed / Unclear / Missing lists — every item carries its **verbatim quote**; negations land in **“Explicitly NOT included”** |
| 5 · Ask | Prioritised **P1/P2/P3** client questions with impact labels; copy one / copy all / email-ready text |
| 6 · Merge (I-2) | Paste the client's written reply → Missing→Confirmed upgrades **cited from the answer**; conflicts preserved side-by-side; immutable snapshots; score animates |
| 7 · Radar (I-3) | Mark an agreed baseline → paste a newer client message → **Added / Changed / Conflict / Already agreed / Needs review**, quoted from both sides. Human decides |
| 8 · Brief & checklist | Editable **DRAFT** brief (letterhead + stamp) and deliverables checklist; edits autosave to local history |
| 9 · Export & share | Copy text / Markdown / `.md` download / email-ready questions / **print-to-PDF** (clean print stylesheet) / **share link** (`#br1.` URL-hash codec: request + replies + edits + exclusions, compressed when supported, 8,000-char cap with copy fallback, privacy warning first) |
| 10 · Extras | Local history (10 projects, versioned storage + memory fallback) · welcome tour · system-states gallery · offline banner · dark mode · demo sign-in (clearly labeled; credentials never leave the device) · landing video hero |

## Run locally

```bash
# any static server works — no npm install needed (zero dependencies)
python3 -m http.server 8000        # or: npx serve .
# open http://localhost:8000
```

## Test

```bash
node --test tests/briefready.test.js    # 87 checks, Node's built-in runner, no deps
# or via npm script if package.json is present: npm test
```

The suite covers 9 groups: input validation · UTF-16 span provenance · detection rules & 9 dimensions · negation/exclusions · determinism · pass-2 merge & immutable snapshots · storage v1 persistence/recovery · share codec & exports · Scope Drift Radar + security/PWA statics + performance budget (median < 15 ms, p95 < 40 ms over 100 runs, 50k-char input < 150 ms).

## Deploy (Vercel)

1. Import this repo → framework preset **Other** → no build command → Deploy.
2. **Deployment Protection OFF** so judges can open the URL logged out.
3. `vercel.json` already ships security headers: `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; font-src 'self'; img-src 'self' data:; connect-src 'self'; worker-src 'self'; manifest-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'; frame-ancestors 'self'` + `nosniff`, `no-referrer`, `Permissions-Policy`. SW is served `no-cache`.
4. `api/health.js` is a read-only serverless function → `GET /api/health` returns `{ ok: true, mode: "local-first", … }`. It stores nothing.
5. PWA: `manifest.webmanifest` + versioned `sw.js` (precaches only same-origin assets incl. self-hosted fonts and the hero video) — **works offline after the first successful visit**.

Verify after deploy:

```bash
curl -I https://code-crafters-alpha-ruby.vercel.app/         # 200 + CSP headers
curl -s https://code-crafters-alpha-ruby.vercel.app/api/health # {"ok":true,...}
# then open the URL in an incognito window and run the smoke flow below
```

## 60-second smoke flow for judges

Live app → click **“Bakery website”** example → **Request** tab (click an amber word → popover) → **Findings** (every point quoted; “Explicitly NOT included” if negated) → **Questions** (Copy all) → paste demo reply → **Merge** (score animates, e.g. 1/9 → 8/9, conflicts kept) → **Radar** (set baseline → paste changed message → Conflict with both quotes) → **Brief** (edit a line; save status shows) → **Export** (Copy Markdown / create share link → open in new tab) → Print preview → dark mode → mobile width (dock nav) → collapse… n/a, use the hamburger.

## Project structure

```
index.html               app shell (landing video hero, skip link, offline banner)
assets/                  ambient hero video (mp4/webm) + poster
css/styles.css           "Editorial Stationery" design system (+ dark theme)
css/print.css            print stylesheet (only the brief prints)
css/fonts.css            @font-face for self-hosted fonts
fonts/                   Bodoni Moda · Gelasio · Raleway woff2 (SIL OFL, latin)
js/analyzer.js           deterministic engine: spans/offsets/line numbers, 9 dimensions,
                         negation→exclusions, pass-2 merge, scope-drift radar
js/app.js                SPA router + views (welcome, new, project tabs, radar, states, …)
js/data.js               demo accounts, 13 examples, sample replies, seed projects
js/storage.js            versioned localStorage adapter (probe + memory fallback)
js/share.js              #br1. URL-fragment share codec (deflate-raw/base64url + fallback, 8k cap)
js/export.js             copy/clipboard fallback, Markdown download, email text, print
js/icons.js              inline SVG icon set
tests/briefready.test.js  87-check verification suite (node --test)
api/health.js            read-only health endpoint (Vercel function, no storage)
manifest.webmanifest     PWA manifest
sw.js                    versioned app-shell service worker
vercel.json              security headers + SW no-cache
```

## Privacy & safety

- **No accounts, analytics, cookies, or runtime network calls** — analysis is 100% local; the CSP proves it (`default-src 'self'`; fonts self-hosted).
- All user-supplied text is rendered through escaped DOM APIs only — XSS payloads are inert (covered by tests).
- Share links contain the request + brief **unencrypted** by design: the UI warns before creating one, and links cannot be revoked (there is no server).
- **Human oversight:** nothing is auto-filled — unresolved fields read “To be confirmed”, every upgrade cites the client's written answer, conflicts are never silently overwritten, and the Radar only flags for a human decision.
- Input is capped at 50,000 chars with a visible counter (no silent truncation).

## Disclosures (event rules)

- **Rule 7:** AI assistance (Claude Code via Arena) was used for planning and code **during the official build window (5–8 Dec 2026)**; all output was reviewed, tested and edited by the team. See `docs/DISCLOSURES.md` if present in your submission pack.
- **Rule 4/6:** all product code in this repo was committed inside the build window; commit history is honest and inspectable.
- Licences: code is original (MIT — add `LICENSE` if missing); fonts are SIL Open Font License (self-hosted); no datasets, no copyrighted material, no third-party runtime packages.

## Team — Code Sprinters (We Code Coders Hackathon)

| Member | Role | Contribution |
|---|---|---|
| Shivansh Gupta | PM / Product (Team Lead) | PDFs & decks, forms, judging mapping, demo script, final pitch |
| Smeet Jariwala | Frontend | App shell, sidebar/dock, annotated view, dark mode, a11y, print |
| Prafull Mayank Singh | Backend / Engine | analyzer (spans, dimensions, negation, merge, radar), share codec, storage, 87 tests |
| Prince Rana | QA & Testing | Test matrix & fixtures, interviews/survey, user testing, Lighthouse |
| Omkar Solat | DevOps / Deploy | Public repo + in-window commits, Vercel deploy + headers, PWA/SW, api/health, CI, link checks |
| Abhay Parihar | Docs & Demo | README/docs, landing video asset, demo video |

## Known limitations (honest)

- Rule engine covers English-language patterns; anything unrecognized is labelled **Unclear / Needs review**, never guessed — “not detected” ≠ “absent”.
- The x/9 readiness dial counts confirmed essential dimensions; it is **not** a % of total scope.
- Offline works only after a successful first online visit (service-worker cache).
- Share links are unencrypted and non-revocable by design (no server).
- Demo sign-in screen is a labelled demo only — the product has no real accounts.
