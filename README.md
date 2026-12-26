# Spectra

Spectra tells you which vulnerabilities to patch first. Pick the vendors you use, and it merges their latest CVEs into one queue, ordered by whether attackers are actually exploiting them and not just by how severe they look.

It combines three public sources: CVE records from CIRCL's [Vulnerability-Lookup](https://vulnerability.circl.lu), CISA's [Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) catalog (KEV), and FIRST's [EPSS](https://www.first.org/epss/) exploit predictions.

**[Live demo](https://spectra-frontend-theta.vercel.app)** · **[API docs](https://cve-backend.vercel.app/docs)** · **[Roadmap](docs/PLAN.md)**

![Spectra's watchlist: Palo Alto Networks, Fortinet and VMware CVEs merged into one patch queue, with the ones attackers are exploiting at the top](docs/screenshots/dashboard.png)

## Why I built this

I wanted to build an app that showcases the vulnerabilities in products from the biggest vendors, and I found it really interesting to break down how severe they actually are. I also wanted to practice my development skills and learn some new technologies.

## The problem it solves

Most tools rank vulnerabilities by CVSS, which says how bad a flaw *would* be if someone exploited it. Most high-scoring flaws never are, so a team working down a CVSS list spends time on theoretical risks while a "medium" that ransomware crews already use waits its turn. Spectra puts each CVE in a tier, and says why:

| Tier | Rule |
|---|---|
| **P1 Act now** | Known to be exploited (in CISA KEV) |
| **P2 Fix next** | EPSS of 10% or more, or CVSS 9.0+ with an EPSS in the top 10% |
| **P3 Schedule** | CVSS 7.0 or higher, or an EPSS in the top 25% |
| **P4 Can wait** | Everything else |

## What it does

- **Get one patch queue for everything you run.** Watch up to 10 vendors, and the Watchlist page merges their CVEs, without duplicates, most urgent first. A share link shows the same list to a teammate without changing theirs.
- **Filter and export.** Filter by tier, ransomware use or text; filters live in the URL. Export the result as CSV for a ticket or a spreadsheet.
- **Look up any vendor.** Type a name (`fortinet`, `cisco`, `vmware`) and pick from the suggestions, or pick a preset. Spectra matches it to the vendor's official name in CIRCL, so `palo alto` becomes *Palo Alto Networks*.
- **See the riskiest products first.** It checks the vendor's most recently updated products and lists those with the most urgent CVEs at the top, with a count of exploited ones.
- **Read a product's CVEs.** Each CVE shows its priority, CVSS score, EPSS chance of exploitation, KEV status, CISA patch deadline, publish date and description. The table sorts by priority, CVSS, EPSS or date, and descriptions expand in place. Every CVE ID links to its full record on CIRCL.
- **Get the summary at a glance.** The page shows how many CVEs need action now, next to how many are merely "critical" by CVSS.
- **Share what you're looking at.** Every vendor and product has its own URL (`/vendors/cisco/IOS XE`), so views can be bookmarked and shared, and the back button works.
- **See how it works.** The Methodology page explains where the data comes from, how severity is graded, and what CVSS doesn't tell you.
- **Light or dark.** It follows your system theme, and the toggle in the top bar remembers your choice.
- **Use it from the keyboard.** `/` or `⌘K` focuses search, the arrow keys move through the product list, and the table headers support screen readers.

## How it works

```mermaid
flowchart LR
    B["Browser<br/>React + Vite SPA"] -- "GET /api/vendors/{name}" --> A["FastAPI<br/>Vercel Python function"]
    A -- "1. resolve vendor name" --> V["CIRCL<br/>/browse/vendors"]
    A -- "2. list recent products" --> P["CIRCL<br/>/browse/vendors/{v}/products"]
    A -- "3. fetch CVEs, 8 at a time" --> S["CIRCL<br/>/vulnerability/search/{v}/{p}"]
    A -- "4. exploited?" --> K["CISA KEV"]
    A -- "4. how likely?" --> E["FIRST EPSS"]
```

A lookup goes through five steps:

1. **Resolve the vendor.** CIRCL keeps stale duplicate vendor entries, such as `palo alto` next to `palo alto networks`. The resolver prefers an exact or whole-word match and picks the most recently updated entry.
2. **List products.** It takes the vendor's 15 most recently updated products.
3. **Fetch CVEs in parallel.** It requests each product's CVEs concurrently through one shared async HTTP client, 8 at a time, with an 8-second timeout per request. Failed requests (5xx, timeouts, dropped connections) are retried twice with exponential backoff. If one product's lookup still fails, the others are returned without it.
4. **Normalize the records.** CVE JSON 5 records are inconsistent, so the backend cleans them up:
   - It reads the score from the CNA's metrics, falling back to ADP metrics. It prefers CVSS 3.1, then 3.0, 4.0 and 2.0.
   - It drops records for other vendors, which CIRCL's product search sometimes returns.
   - It names products using the record's own `affected[].product` value.
5. **Prioritize.** It looks up every CVE in KEV (one file, cached for 6 hours) and EPSS (batches of 100), then assigns a tier, a 0–100 score and the reasons. If either source is down, the lookup still works, and the page says which signal is missing.

Results are cached in memory for 10 minutes. If CIRCL is down after that, the API serves the last good copy marked `stale: true` instead of failing; with nothing cached, it returns `502`.

## Engineering notes

- **Vendor resolution is generic.** No vendor needs special-case code: any vendor CIRCL knows about works.
- **Missing data is never an all-clear.** An empty KEV file is treated as an error, and a source that's down is reported in the response (`exploit_data`) and on the page, so "nothing exploited" always means the catalog was checked.
- **Exports are safe to open.** CVE descriptions are third-party text, so the CSV export neutralizes cells a spreadsheet would run as formulas.
- **Errors are honest.** An unknown vendor is a `404`, CIRCL being down is a `502` (or stale data), and invalid input is a `422`. The API never passes off sample data as live.
- **The API contract is typed end to end.** Every route declares a Pydantic response model, so the OpenAPI schema is exact. The frontend's types are generated from that schema, and CI fails if the schema or the generated types fall out of date.
- **Requests are traceable.** Every response carries an `X-Request-ID`, every log line is JSON tagged with that ID, and a `Server-Timing` header shows the total time and the time spent waiting on CIRCL in the browser's network panel.
- **It's polite to CIRCL.** Concurrent requests for the same vendor share one upstream lookup instead of each fanning out to ~17 CIRCL calls, and each client IP gets 60 vendor requests a minute (then `429` with `Retry-After`).
- **CORS is configured from the environment.** Exact origins come from `ALLOWED_ORIGINS`. Vercel preview URLs can be allowed through `ALLOWED_ORIGIN_REGEX`, which should be anchored on the team slug, because anyone can claim a `spectra-*.vercel.app` name. An invalid regex stops the app at startup instead of silently allowing nothing.
- **Production builds fail loudly.** If `VITE_API_URL` isn't set, the app shows a clear "no API URL" error instead of quietly calling `localhost`.
- **Theming uses design tokens.** Colors for surfaces, text and severity live in Tailwind v4's `@theme`, and components use them as utilities, never raw hex values.
- **Accessibility is built in:**
  - a "Skip to content" link, and text that meets WCAG AA contrast (4.5:1) in both themes;
  - the search form has a real label and `role="search"`;
  - preset buttons use `aria-pressed`;
  - the product list supports arrow-key navigation;
  - sortable table headers use `aria-sort`;
  - the loading skeleton announces itself with `aria-busy`.

## Known limitations

These are known gaps, and each one is scheduled in the [roadmap](docs/PLAN.md):

| Limitation | Planned fix |
|---|---|
| The cache lives in each serverless instance, so a cold instance refetches from CIRCL. | A shared Redis cache with request coalescing (PR 3) |
| The watchlist is stored in the browser, so it doesn't follow you to another device (the share link does). | Not planned; it would need accounts |
| CVEs don't have pages of their own. | A CVE detail drawer with its own URL (PR 5) |
| Each product shows at most 10 CVEs. | Pagination (PR 3) |

## Roadmap

[`docs/PLAN.md`](docs/PLAN.md) is the full upgrade plan, split into small PRs. Each one can be merged and deployed on its own, and each design decision lists the alternatives considered.

- [x] **0. Tooling:** linting, formatting, starter tests, GitHub Actions CI
- [x] **1. Backend foundation:** modular FastAPI app, async HTTP, Pydantic models, honest errors, structured logging
- [ ] **2. Frontend foundation:** React Router, TanStack Query, generated API types, app shell, light/dark themes
- [ ] **3. Data layer:** Postgres (Neon), Redis (Upstash), stale-if-error caching, rate limits
- [x] **4. Risk prioritization:** CISA KEV and FIRST EPSS enrichment, P1–P4 priority, filters, CSV export (without the daily database sync, which needs PR 3)
- [ ] **5. CVE inspector:** detail drawer, CVSS vector breakdown, 30-day EPSS sparkline
- [ ] **6. AI explainer:** plain-English CVE summaries and remediation steps from Claude, cached once per CVE
- [ ] **7. Overview and watchlist:** shareable watchlists (done), recent KEV additions, vendor leaderboard
- [ ] **8. Showcase polish:** Playwright and accessibility tests, security headers, analytics

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, React Router, TanStack Query, Tailwind CSS v4, self-hosted Inter and JetBrains Mono |
| Backend | Python 3.11+, FastAPI, Pydantic and pydantic-settings, httpx, Uvicorn |
| Data | CIRCL Vulnerability-Lookup API (CVE JSON 5 records), CISA KEV, FIRST EPSS |
| Hosting | Vercel: a static frontend plus a Python serverless function, both deployed from `main` |
| Quality | ruff, mypy (strict), pytest and respx; ESLint, Prettier, Vitest, Testing Library and MSW; GitHub Actions CI and Dependabot |

## Running locally

You need Python 3.11 or newer and Node.js 22 or newer.

**Backend** (http://localhost:8000; interactive docs at `/docs`):

```bash
cd cve-backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

> On Windows, if `python` opens the Microsoft Store, use `py -m venv .venv`. Then run the app with `.venv\Scripts\python.exe main.py`.

To run the backend checks, install the dev tools as well:

```bash
pip install -r requirements-dev.txt
pytest             # unit tests; add --cov for coverage
ruff check .       # lint
ruff format .      # format
mypy               # type-check
python -m scripts.export_openapi   # after changing the API: update cve-frontend/openapi.json
```

**Frontend** (http://localhost:5173):

```bash
cd cve-frontend
npm install
npm run dev        # dev server; calls the backend at http://localhost:8000
npm run build      # type-checks, then builds for production
npm run lint
npm test           # unit tests; npm run test:watch keeps watching
npm run format     # format with Prettier
npm run gen:api    # regenerate src/api/schema.d.ts from openapi.json
```

CI runs all of these checks on every pull request and every push to `main`.

### Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `ALLOWED_ORIGINS` | backend | Comma-separated frontend origins allowed by CORS. `http://localhost:5173` is always allowed. |
| `ALLOWED_ORIGIN_REGEX` | backend | Optional regex for Vercel preview URLs. Anchor it on your team slug. |
| `RATE_LIMIT_PER_MINUTE` | backend | Optional. Vendor requests per minute per client IP; `60` by default, `0` turns it off. |
| `LOG_LEVEL` | backend | Optional. `INFO` by default. |
| `CIRCL_BASE_URL` | backend | Optional. Defaults to `https://vulnerability.circl.lu/api`. |
| `VITE_API_URL` | frontend, at build time | The backend's base URL. Required for production builds. |

[`.env.example`](.env.example) describes each one in more detail.

## API

Interactive docs are at [`/docs`](https://cve-backend.vercel.app/docs).

| Route | Returns |
|---|---|
| `GET /api/vendors/{vendor}` | The vendor's top products and their latest CVEs. `404` for an unknown vendor, `502` if CIRCL is down and nothing is cached, `422` for an invalid name. |
| `GET /api/vendors?q=` | Vendor name suggestions for autocomplete. |
| `GET /api/health` | Each dependency: whether it's configured and whether it answers. |
| `GET /api/meta` | Feature flags for the frontend (AI, database, last ingest). All off for now. |
| `GET /api/vendor/{vendor_name}` | Deprecated: the old response shape, kept until the frontend moves to `/api/vendors/{vendor}`. |

`GET /api/vendors/palo alto`:

```json
{
  "vendor_label": "palo alto networks",
  "data": {
    "Cloud NGFW": [
      {
        "id": "CVE-2026-0322",
        "summary": "A remote code execution (RCE) vulnerability in the management interface…",
        "score": 8.6,
        "cvss_version": "4.0",
        "published": "2026-10-14"
      }
    ]
  },
  "stale": false,
  "fetched_at": "2026-11-05T07:15:54.950908Z"
}
```

`stale` is `true` when CIRCL was unavailable and this is the last good copy; `fetched_at` says when it was fetched.

## Deployment

The app runs as two Vercel projects from this one repository:

| Project | Root directory | Settings |
|---|---|---|
| Backend | `cve-backend` | Vercel detects the FastAPI `app` in `main.py`. Set `ALLOWED_ORIGINS` to the frontend URL. |
| Frontend | `cve-frontend` | Use the Vite preset. Set `VITE_API_URL` to the backend URL, then redeploy after changing it, because the value is baked in at build time. `vercel.json` sends every path to `index.html` so deep links work. |

Every push to `main` deploys both projects.

## Project structure

```
cve-backend/
  main.py            entry point for Vercel and `python main.py`
  app/
    main.py          app factory: middleware, routes, error handlers
    config.py        settings from environment variables
    api/             routes: vendors, health, meta
    clients/circl.py async CIRCL client: retries, timeouts, concurrency limit
    services/        vendor lookup and caching; CVE record parsing
    observability.py JSON logs, request IDs, Server-Timing
  requirements.txt   pinned runtime dependencies (dev tools are in requirements-dev.txt)
  pyproject.toml     ruff, mypy and pytest config
  tests/             pytest tests, with hand-written CIRCL fixtures in tests/fixtures/
cve-frontend/
  openapi.json       the API's schema, exported by cve-backend/scripts/export_openapi.py
  src/
    routes.tsx       URL routes; Layout.tsx is the shared frame
    pages/           vendor dashboard, methodology, watchlist, not-found and error pages
    api/             typed API client; schema.d.ts is generated from ../openapi.json
    severity.ts      CVSS severity bands
    components/      TopBar, VendorSummary, ProductList, ProductDetail, CveTable, …
docs/
  PLAN.md            phased upgrade plan with design decisions
.github/
  workflows/ci.yml   lint, format, type-check, test and build checks
```

## Credits

Vulnerability data comes from [CIRCL Vulnerability-Lookup](https://vulnerability.circl.lu), run by the Computer Incident Response Center Luxembourg. CVE records come from the [CVE Program](https://www.cve.org).

## License

MIT. See [LICENSE](LICENSE).
