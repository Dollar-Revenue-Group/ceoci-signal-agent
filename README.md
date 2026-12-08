# CEOCI stated-goal signal agent: team site

DRG's front end for the **CEO stated-goal signal agent** built for CEO Coaching International.
The agent finds CEOs who publicly state a numeric growth goal in news, press releases and interviews,
verifies the quote word for word, checks the company against the ICP with sources, scores it, and writes
the email and LinkedIn copy from verified facts only.

This branch (`staging`) holds the site. `main` intentionally has no site, so no production version exists.

## What the site does

- Team sign-in with a shared access code (stored in the browser after the first entry)
- Live signal list with status (Qualified, Review, Rejected), score (capped at 100), criteria match % and the reasons behind it
- **Criteria match** per lead: revenue, 50+ staff, independent US/Canada, growth evidence and CEO confirmed in the contact database, 20% each. Qualified = 90%+ match and a score of 60+
- ICP: private US/Canada companies with 50+ employees and sourced annual revenue of $10M–$1,000M (franchises judged on franchisor revenue and franchisor staff); banks, insurers and funds are out. A size or revenue figure with no source link is thrown away
- **Financial snapshot** per company: revenue (with basis: company-stated, press-reported or third-party estimate), headcount now vs. earlier, funding and growth facts, each linked to its source. Private companies publish no P&L, so these are sourced estimates, never invented
- Challenge-style copy built from the CEO's own numbers (pace needed vs. recent pace)
- **Contact data** per lead: CEO email (with verified flag), phone, LinkedIn, location and company estimates
- **More growth evidence** for Review leads: growth quotes and extra openings or deals, each checked word for word on the live page
- **Personalized assets:** an 8-slide PPT (plan, math, problem, how we solve it, next step) and a 1080×1080 image card, generated in the browser from the checked facts. Client case-study lines stay out of the PPT until CCI signs them off (`CASE_STUDIES_APPROVED` in `docs/index.html`)
- Revenue filter ($10M–$50M, $50M–$200M, $200M–$1,000M, outside band, not found)
- For each signal: the stated goal (from, to, by when) and pace, the exact quote, the CEO and LinkedIn,
  company size, ownership and HQ with sources, plus a 3-step email sequence (Email, Follow-up, Reply; 5 variations each), the LinkedIn note and the LinkedIn DM with Copy buttons
- Filters by status and goal type, search, **Download all as CSV** and **CSV of this view**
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
| Agent (franchise FDDs) | n8n workflow "CEOCI · Franchise FDD agent" (same folder), weekdays 7:15 AM ET. Reads new Franchise Disclosure Documents filed with the Minnesota Department of Commerce (CARDS): outlets opened/closed, projected openings, audited franchisor revenue, owner and CEO. Every figure is checked against the PDF text; franchisors with fewer than 50 staff are rejected; max 12 FDDs per run |
| Signal maintenance | n8n workflow "CEOCI · Signal maintenance", every hour at :55, weekdays 8:00 AM ET and at the end of every site run. Rejects repeats of the same company + signal and banks/insurers/funds, then sets every lead's criteria match (`match_json`), adds contact points to the score (CEO confirmed +10, verified email +5, LinkedIn +5, capped at 100, never stacked: `score_seen`) and sets Qualified or Review. Never changes rows the team reviewed |
| Contact data | n8n contact-data workflow (id 3etG7sjyvYt1DT9e), every hour at :20. Looks up the CEO (email, phone, LinkedIn, location) and company estimates for each lead; saved in `contact_json` |
| Review rescue | n8n workflow "CEOCI · Review rescue", every hour at :40. Searches the web for a growth statement, revenue and a second opening or deal for Review leads; every quote must be found word for word on the live page. Saved in `rescue_json` |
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
- Rules: revenue $10M–$1,000M, news sources up to 48 months old, unsourced employee counts thrown away, franchisors under 50 staff rejected, case-study claims held out of the copy (`CASE_STUDIES_APPROVED = false`). Since 8 Dec every lead is re-scored every hour, so rule changes reach old signals too.
- Every change is listed in [CHANGELOG.md](CHANGELOG.md) with its date, pull request and commit.

## Commit and pull request naming

So the history always says what changed and when:

1. One change per branch, named after it in kebab case (`email-sequence`, `score-cap`).
2. Commit subject: what the change does for the user, in the imperative, under 72 characters ("Show the score cap in the criteria match panel"). No "fix", "update" or "wip" on their own.
3. Commit body: why, plus any rule or number that changed.
4. The pull request title matches the commit subject; merge with a merge commit so the PR number stays in the history.
5. Add a line to `CHANGELOG.md` in the same pull request.
