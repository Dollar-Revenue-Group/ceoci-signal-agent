# CEOCI stated-goal signal agent: team site

DRG's front end for the **CEO stated-goal signal agent** built for CEO Coaching International.
The agent finds CEOs who publicly state a numeric growth goal in news, press releases and interviews,
verifies the quote word for word, checks the company against the ICP with sources, scores it, and writes
the email and LinkedIn copy from verified facts only.

This branch (`staging`) holds the site. `main` intentionally has no site, so no production version exists.

## What the site does

- Team sign-in with a shared access code (stored in the browser after the first entry)
- Live signal list with status (Qualified, Review, Rejected), score and the reasons behind it
- ICP: private US/Canada companies with sourced annual revenue of $1M–$10M, no minimum staff count (franchises judged on franchisor revenue); banks, insurers and funds are out. A size or revenue figure with no source link is thrown away
- **Financial snapshot** per company: revenue (with basis: company-stated, press-reported or third-party estimate), headcount now vs. earlier, funding and growth facts, each linked to its source. Private companies publish no P&L, so these are sourced estimates, never invented
- Challenge-style copy built from the CEO's own numbers (pace needed vs. recent pace)
- **Personalized assets:** a 3-slide PPT (goal, the math, who has done it) and a 1080×1080 image card, generated in the browser from the checked facts. Client case-study lines stay out of the PPT until CCI signs them off (`CASE_STUDIES_APPROVED` in `docs/index.html`)
- Revenue filter ($1M–$5M, $5M–$10M, outside band, not found)
- For each signal: the stated goal (from, to, by when) and pace, the exact quote, the CEO and LinkedIn,
  company size, ownership and HQ with sources, plus Email 1, the LinkedIn note and the LinkedIn DM with Copy buttons
- Filters by status and goal type, search, **Download all as CSV** and **CSV of this view** (32 columns)
- **Run agent now** (full news scan) and **Check article links** (up to 10 URLs) with live progress
  and the failure reason when a run stops
- If the same article is checked twice, only the newest result is shown

## Where it runs

- **GitHub Pages (from this `staging` branch, `/docs` folder):**
  `https://dollar-revenue-group.github.io/ceoci-signal-agent/`
  Every push to `staging` republishes it within a minute or two.
- **Copy served by n8n:** `https://n8n-bkfvq-u78038.vm.elestio.app/webhook/ceoci-agent/app`

## How it is wired

| Piece | Where |
|---|---|
| Agent (news) | n8n workflow "CEOCI · Stated-goal signal agent" (folder `CEOCI_Signals_Jay`), weekdays 6:00 AM ET. Reads stated growth goals from news, plus state incentive awards (jobs + investment commitments backed by grants or tax credits) |
| Agent (SEC Form D) | n8n workflow "CEOCI · Form D capital-raise agent" (same folder), weekdays 6:30 AM ET. Reads SEC EDGAR daily indexes for new Form D filings (private capital raises), keeps US/Canada operating companies with a filed revenue band of $5M+ and $1M+ raised, then applies the same ICP |
| Agent (franchise FDDs) | n8n workflow "CEOCI · Franchise FDD agent" (same folder), weekdays 7:15 AM ET. Reads new Franchise Disclosure Documents filed with the Minnesota Department of Commerce (CARDS): outlets opened/closed, projected openings, audited franchisor revenue, owner and CEO. Every figure is checked against the PDF text; max 12 FDDs per run |
| Signal maintenance | n8n workflow "CEOCI · Signal maintenance", weekdays 8:00 AM ET and at the end of every site run. Rejects repeats of the same company + signal, sends Qualified rows that rest on a third-party estimate back to Review, rejects banks/insurers/funds. Never changes rows the team reviewed |
| Audited P&L | n8n workflow "CEOCI · FDD P&L extractor", weekdays 7:45 AM ET and on full scans from the site. For franchise (FDD) signals only: reads the audited income statement (Item 21), up to 3 years of revenue, royalties, fees, operating expenses, operating income and net income. Every figure must sit in its own row of the PDF, in the right year and with the right sign, or it is left out. Notes when the numbers are a parent group's consolidated results, or when a new franchisor has only an opening balance sheet. Saved in `pnl_json`; re-checked by the weekly audit. Other signals are private companies with no public P&L |
| Accuracy audit | n8n workflow "CEOCI · Accuracy audit", Mondays 9:00 AM ET or on demand. Re-opens the source of every live signal and checks the shown figures are still there word for word; the site shows the pass rate |
| Failure log | n8n workflow "CEOCI · Agent failure log" (error workflow of every CEOCI agent). A failed scheduled run shows as a red banner on the site |
| Site API | n8n workflow "CEOCI · Agent site API" (same folder) |
| Signals | n8n data table `ceoci_goal_signals` |
| Run log | n8n data table `ceoci_agent_runs` |
| Site page (n8n copy) | n8n data table `ceoci_site_files` (row `index.html`) |

API endpoints (all under `https://n8n-bkfvq-u78038.vm.elestio.app/webhook/ceoci-agent/`).
Every call needs `?code=<team access code>`; a wrong code gets HTTP 401.

| Method | Path | Returns |
|---|---|---|
| GET | `prospects` | `{ ok, rows: [...] }` newest first |
| GET | `status` | `{ ok, runs: [...] }` last 8 runs started from the site |
| POST | `run` | `{ ok, run_id, kind }`, or `{ ok: false, reason: "already_running" }`. Add `&urls=<comma-separated, URL-encoded>` to check specific articles (max 10). |

## Changing the site

1. Edit `docs/index.html` on this branch and open a pull request into `staging`.
2. Merging into `staging` updates GitHub Pages automatically. To refresh the n8n copy too:
   ```sh
   N8N_PUBLISH_CODE=<admin code> sh scripts/publish-to-n8n.sh
   ```
   The admin code is not stored in this repo. Ask Jay.

## Optional: Netlify branch deploy (0 credits to create)

If you connect this repo to a Netlify project, `netlify.toml` cancels every production build,
so only the `staging` branch deploy is built (`staging--<site>.netlify.app`).
In Netlify: Project configuration → Build & deploy → Branches and deploy contexts →
Branch deploys: **Let me add individual branches** → `staging`.

## Good to know

- Scheduled weekday runs add signals but are not listed in the site's run status (only site-started runs are).
- Some news sites block automated reading. Those signals are checked against the news snippet only and go to Review.
- Rotate the team access code in the three "Code OK?" checks of the site API if it is shared outside the team.
- **Rules updated 4 Dec 2026** in the news, Form D, FDD and maintenance workflows: revenue band $1M–$10M (a change from the v3 architecture, which said $10M–$1B and 50+ staff; was $10M–$1,000M; over $10M is rejected; Form D bands above $25M are dropped), no minimum staff count (the 50+ employee rule is dropped, franchisors too), news sources up to 48 months old (was 120 days / 12 months), unsourced employee counts thrown away, case-study claims held out of Email 1 (`CASE_STUDIES_APPROVED = false` in each agent's "ICP check + score + campaign copy" step). Signals saved before that date are not re-scored.
