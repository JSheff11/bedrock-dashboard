# BedRock Dashboard — Claude Code Handoff

## What this is
A financial operations dashboard for BedRock Real Estate Partners. It displays live data from QuickBooks Online exports stored in a OneDrive folder. The front-end is already fully built (`index.html`). Your job is to wire it up to real data from OneDrive via the Microsoft Graph API and get it running as a web server.

---

## What's already built
- `index.html` — the complete dashboard UI with collapsible sections, color-coded tables, and editable notes/actions at the bottom. All styling and layout is done. Do not redesign it.

---

## What needs to be built

### 1. Backend server (Node.js preferred)
Build a small Express server (`server.js`) that:
- Serves `index.html` at the root route `/`
- Exposes a `/api/data` endpoint that reads the four OneDrive Excel files and returns parsed JSON
- Caches the data so it doesn't re-fetch on every page load (refresh every 60 minutes or on manual trigger)
- Exposes a `/api/refresh` endpoint that forces a fresh fetch from OneDrive

### 2. Microsoft Graph API integration (`graph.js`)
Authenticate silently using stored credentials (client credentials flow — no user login required) and fetch the four Excel files from a specified OneDrive folder.

**Auth approach:** OAuth 2.0 client credentials (app-only). Requires:
- `AZURE_TENANT_ID`
- `AZURE_CLIENT_ID`
- `AZURE_CLIENT_SECRET`
- `ONEDRIVE_USER_ID` (the email or user ID of the OneDrive account)
- `ONEDRIVE_FOLDER_PATH` (path to the folder containing the Excel files)

Use the `@microsoft/microsoft-graph-client` npm package with `@azure/identity` for auth.

### 3. Excel parser (`parser.js`)
Parse each Excel file using the `xlsx` npm package and extract the specific data the dashboard needs.

**File 1: `ar_aging_fees_due.xlsx`**
- Sheet: Sheet1
- Skip rows 1–3 (title/header rows)
- Row 4 is the column header: blank, CURRENT, 1-30, 31-60, 61-90, 91 AND OVER, Total
- Rows 5 onward: investor name in col A, aging buckets in cols B–F, total in col G
- Stop at the TOTAL row
- Extract: investor name, 1-30 days amount, 91+ days amount, total owed
- Derive status: if 91+ days > 0 → "Past due", if 1-30 days only → "1–30 days"
- Output: `{ unpaidInvestors: [...], totalOutstanding: number, totalOneThrityDays: number, totalNinetyPlus: number }`

**File 2: `income_by_investor_paid.xlsx`**
- Sheet: Sheet1
- Row 4 is the investor name header row (columns B onward are investor names)
- Row 10 (Gross Profit) has the actual collected amounts per investor
- Last column is the Total
- Extract: each investor name + their collected amount, grand total
- Output: `{ paidInvestors: [...], totalCollected: number }`

**File 3: `capital_calls.xlsx`** (or `Fountain_St_Capital_Call.xlsx`)
- Sheet: first sheet
- Row 4: totals row — Total Called (col A), Funded to Date (col B), Outstanding (col C), % Funded (col D), Investors Funded (col E), Investors Outstanding (col F)
- Row 6 onward: investor rows — Position Owner (col A), Total Called (col B), Contributed (col C), Outstanding (col D), % Funded (col E), Status (col F)
- Extract: each investor, their called/contributed/remaining/status, plus the summary totals
- Cross-reference investors who appear in BOTH this file and the ar_aging file — flag them with `alsoOwesFees: true`
- Output: `{ unfundedInvestors: [...], fundedInvestors: [...], totalCalled: number, totalOutstanding: number, fundedPct: number }`

**File 4: `pl_by_property.xlsx`**
- Sheet: Sheet1
- Row 4: property names across the top (every 2 columns: Apr 2026, then YTD)
- Row 13 (Gross Profit): actual income values per property
- Extract: property name, April 2026 amount, YTD amount
- Calculate each property's YTD share as a percentage of total YTD
- Output: `{ properties: [...], totalApril: number, totalYTD: number }`

### 4. Data injection into the dashboard
Two options — use whichever is simpler:
- **Option A (server-side render):** On page load, server fetches data, injects values directly into the HTML before serving it (replace placeholder text in the HTML with real values using template strings)
- **Option B (client-side fetch):** `index.html` calls `/api/data` on load and uses JS to populate the table rows and KPI values

Option B is cleaner for future updates. If going that route, add a small `<script>` block to `index.html` that calls `/api/data` and populates:
- All KPI values (`#kpi-fees-collected`, `#kpi-fees-outstanding`, `#kpi-collection-rate`, `#kpi-capital-outstanding`, `#kpi-ytd-income`)
- All accordion summary values (`#acc-fees-collected`, `#acc-fees-outstanding`, etc.)
- All table bodies (clear existing rows, insert rows from API data)
- Sub-bar counts and totals
- The `#last-updated` timestamp

### 5. Notes & Actions persistence
The bottom two sections (Recommended Actions, Weekly Notes) are editable in the UI. Right now they reset on page refresh. Add a simple persistence mechanism:
- Save notes/actions to a `notes.json` file on the server
- Expose `GET /api/notes` and `POST /api/notes` endpoints
- On page load, fetch from `/api/notes` and populate the lists
- On any edit (input event), debounce and POST the current state back

### 6. Config file (`.env`)
```
AZURE_TENANT_ID=
AZURE_CLIENT_ID=
AZURE_CLIENT_SECRET=
ONEDRIVE_USER_ID=
ONEDRIVE_FOLDER_PATH=/Dashboard Data
PORT=3000
```

---

## File naming convention
The OneDrive folder should contain these exact filenames (team drops updated exports here weekly):
- `ar_aging_fees_due.xlsx`
- `income_by_investor_paid.xlsx`
- `capital_calls.xlsx`
- `pl_by_property.xlsx`

---

## Project structure
```
bedrock-dashboard/
├── index.html          ← already built, do not redesign
├── server.js           ← Express server
├── graph.js            ← Microsoft Graph API auth + file fetch
├── parser.js           ← Excel parsing logic
├── notes.json          ← persisted notes/actions (auto-created)
├── cache.json          ← cached parsed data (auto-created)
├── .env                ← credentials (never commit this)
├── .gitignore          ← include .env and node_modules
└── package.json
```

---

## npm packages needed
```
express
xlsx
@microsoft/microsoft-graph-client
@azure/identity
dotenv
node-fetch (if Node < 18)
```

---

## Azure app registration steps (do this first, before writing code)
1. Go to portal.azure.com → Azure Active Directory → App registrations → New registration
2. Name it "BedRock Dashboard", single tenant
3. Under API permissions → Add → Microsoft Graph → Application permissions → add: `Files.Read.All`, `User.Read.All`
4. Grant admin consent
5. Under Certificates & secrets → New client secret → copy the value into `.env`
6. Copy the Application (client) ID and Directory (tenant) ID into `.env`

---

## Cross-reference logic (important)
When both `ar_aging_fees_due.xlsx` and `capital_calls.xlsx` are parsed, compare investor names between the two datasets. Any investor appearing in both unpaid lists should be flagged. In the rendered table rows, add the `⚠ also owes fees` / `⚠ also owes cap call` badge. Do this comparison in `parser.js` after both files are parsed — use fuzzy name matching (lowercase + trim) since names may differ slightly between QBO reports.

---

## Deployment (after local testing works)
Deploy to Vercel or Railway. Both support Node.js. Environment variables go into the platform's dashboard settings — never in the code. The `notes.json` file will need persistent storage (Railway has a persistent filesystem; Vercel does not — for Vercel, swap `notes.json` for a free PlanetScale or Supabase database, or just store notes in OneDrive as a JSON file via Graph API).

---

## What NOT to change
- The visual design, colors, layout, or structure of `index.html`
- The accordion behavior
- The collapsible paid/unpaid sub-sections
- The KPI row at the top
