# core-costs-60-site

Read the root `../AGENTS.md` first for workspace-wide rules.

Public static copy of the **60% Core Cost Dashboard**: product cost + labour as a share of sales against the 60% target, all company and by venue (OSF, Cathedral, Scotland Yard, Dolly's, Eloise + Bar Cart), fiscal 2026 P1 to P12.

- **Live:** https://ghnatiw-ship-it.github.io/core-costs-60/ (repo `ghnatiw-ship-it/core-costs-60`, public, Pages from `main` /).
- **Source of truth:** `../Esplanade Restaurants/_general/_projects/core-costs-60-2026-11-20/` (`parse_fs.py` -> `model.py` -> `build_dashboard.py`, reading accounting's income statements in `data/`). To update: rebuild there, copy `Core_Costs_60_Dashboard.html` to `index.html` here, commit, push.
- `robots.txt` + noindex meta keep it out of search engines; anyone with the link can still open it. Shows internal financials (sales, product cost, labour by type including management, by venue and period). Graham asked for public GitHub hosting 2026-11-27.
- Link a view directly with a hash: `#SY/P7`, `#OSF+CATH/YTD`.
