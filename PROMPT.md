# Milan's Desk — Tesla Browser UI Review & Redesign Prompt

Use this prompt with Claude (or another AI design/engineering partner) to review the whole **Milan's Desk** project, share an honest opinion, and design a Tesla Model 3 in-car browser UI.

---

## Copy-Paste Prompt

You are reviewing and helping redesign **Milan's Desk** — a personal, visual life-overview web app built for **Milan**, who is a visual learner and drives a **Tesla Model 3**.

Before writing code, **give me your honest opinion and critique first** (layout, information hierarchy, Tesla browser ergonomics, architecture, and what you would change or cut), then propose a concrete UI redesign.

### 1. Project Context & Live Setup
- **Live URL:** `https://sharmingmilan.github.io/milans-desk/`
- **GitHub Repo:** `https://github.com/sharmingmilan/milans-desk` (public repo)
- **Hosting & Deployment:** Static GitHub Pages published from the `gh-pages` branch (`index.html` + `.nojekyll` at repo root; `main` stays in sync). **No build step or GitHub Actions CI required** (keep it zero-build static HTML/CSS/JS or static HTML + JSON so automated updates stay fast and reliable).
- **Automated Refresh Loop:**
  - Personal assistant (**Pass**) runs a daily morning refresh around 8:00 AM PT scanning Gmail, Google Drive, and GitHub, updating the page and pushing to `gh-pages`.
  - On car voice calls, Pass surfaces the fixed GitHub Pages URL so **Tesla Grok** can open it directly in the Tesla browser, and refreshes the page after car check-ins that change tasks or plans.
- **User Preferences:**
  - Visual learner — prefers spatial/visual layouts (mind maps, grouped boards, clear visual hierarchy, glanceable status) over dense text lists.
  - Grounded, practical aesthetic ("Milan's Desk" — not an overly aggressive "Command Center" and not a soft "Life Map").
  - Prefers concise, high-signal wording (Caveman-style: short, clear, zero filler).

### 2. Current Implementation (`index.html`)
Right now, `index.html` is a single self-contained ~30 KB HTML/CSS/JS file (zero external fonts, frameworks, or CDNs) with:
- **6 Life Branches** (`<details class="branch">`, currently 19 items total):
  1. **Now / Urgent Admin** — e.g. Asta's Boxes Shipping (Dec 26–28, RPV `90275` → Issaquah `98029`, Pirate Ship UPS Ground vs freight quotes, `<50 lb` and `≤105 in` L+G rules), BayOne Timesheet, Ecovacs warranty reply, DMV REAL ID check, Car Check-In & Daily Capture.
  2. **Full-Time Job Search** — `mass-apply` PR/scans, LinkedIn messages, interview threads, resume drafts.
  3. **Housing Search** — target under $2,400/mo, `LA Housing Data` sheet, Redfin alerts, `la-housing-search` repo.
  4. **Mom's Catering Website (`Mamta's Menu`)** — PR #1 CI billing blocker, gated production site vs public mockup, Apps Script sheet integration, Netlify credit watch.
  5. **Health / Daily Life / Tech Stack** — insurance + physical/contacts/glasses, personal Netlify sites, connected stack, next connectors.
  6. **Travel** — Costa Rica (Feb 26 – Mar 7, 2027, flights booked, hotel & rental car open), travel sites.
- **5 Status Pills:** `Urgent`, `Blocked`, `Active`, `Open`, `Booked` (with live summary counts).
- **4 Lens Filters:** `All`, `Focus Today`, `Budget`, `Infra & Sites`.
- **Controls:** Live text search input, `Expand all` / `Collapse all`, `Light / Dark mode` toggle persisted in `localStorage`.
- **Current Visual Style:** Warm editorial paper/ink serif (`Iowan Old Style` / `Georgia`) with light mode default and dark mode toggle.

### 3. Privacy & Hard Constraints (Non-Negotiable)
- Repo is **public** (required for free GitHub Pages), with `<meta name="robots" content="noindex, nofollow">` in `<head>`.
- **Zero PII on the page:** Never include street addresses, flight/order confirmation codes, personal emails, or phone numbers. General ZIP codes (like `90275`, `98029`) and public project names are fine.
- **Zero external dependencies / CDNs** (or strictly minimal): Must load fast and reliably over cellular in a Tesla browser.
- **Easy for an AI assistant to update:** Pass updates the content daily and after car calls — evaluate whether separating data into a clean `data.json` (rendered by `index.html`) is better than rewriting inline HTML every time.

### 4. Target Environment: Tesla Model 3 In-Car Browser
Design specifically for the **Tesla Model 3 Chromium touchscreen browser** (while still working cleanly on iPhone and desktop):
- **Screen & Viewing Distance:** ~15" landscape touchscreen viewed from arm's length in the driver's seat (used while parked, charging, or glancing alongside voice check-ins with Pass / Tesla Grok).
- **Touch Ergonomics:** Large tap targets (≥ 48–56 px height), generous spacing, zero hover-only interactions, minimal scrolling to see "what matters right now."
- **No Typing Friction:** On-screen keyboard in a Tesla is slow and covers half the screen — rely on one-tap filters, branch tabs/chips, or visual node selection instead of requiring text search.
- **Cabin Lighting & Contrast:** High legibility in both bright daylight glare and night driving (consider **dark-first** or Tesla-native charcoal/slate surfaces with crisp sans-serif typography instead of small serif text).
- **Voice-Companion Workflow:** Milan talks to Pass hands-free while looking at Milan's Desk on the Tesla screen. Think about what makes a screen genuinely useful *while talking* (e.g., numbered or clearly labeled focus cards, visual mind-map / spatial hub view vs. "Today's 3 Things" hero strip, quick visual status at a glance).

### 5. What I Want From You (Claude)
1. **Your Honest Opinion & Critique:**
   - What works well in the current single-file `index.html` approach, and what fails specifically in a **Tesla browser**?
   - For a visual learner in a car: should this be a **spatial mind map**, a **Tesla-native bento/cockpit dashboard**, or a **hybrid** (e.g., big visual overview + one-tap branch drill-down)? Defend your recommendation.
2. **Architecture Recommendation:**
   - Should we split `data.json` from `index.html` so Pass only updates structured JSON on daily/car refreshes without risking UI regressions? Show the proposed JSON schema if yes.
3. **Concrete Tesla UI Proposal:**
   - Layout wireframe (landscape 16:9 Tesla viewport + iPhone fallback).
   - Typography, color palette (day/night cabin readability), touch target sizing, and interaction model without keyboard typing.
   - Any clever Tesla-browser-friendly features (e.g., "Car Mode" / "Focus Now" top view, tap-to-highlight while speaking with Pass, visual progress/urgency indicators, last-updated timestamp).
4. **Top 3–5 Highest-Leverage Changes** to ship first in v2.
