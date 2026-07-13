# SEC EDGAR Form D Scraper — Regulation D Private Placement Filings & Funding Leads (No API Key)

[![Run on Apify](https://img.shields.io/badge/▶️_Run_on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/sec-edgar-form-d-scraper)
![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)
![No login](https://img.shields.io/badge/No%20login-needed-00C853)
![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

> **▶️ [Run SEC EDGAR Form D Scraper on Apify →](https://apify.com/logiover/sec-edgar-form-d-scraper)**
> This repository is **documentation only**. The scraper runs as a hosted Actor on the Apify platform — no servers, no API keys, no code to maintain.

Extract **Regulation D private placement filings (Form D)** from the official **SEC EDGAR** system and turn a public disclosure feed into structured **funding leads**. Every US company raising capital under a Reg D exemption — seed, Series A/B/C, venture and private-equity rounds — must file **Form D**, which makes this an authoritative, always-fresh source of recently funded startups and private companies. Pull **company name, offering amount, amount sold, executive names and titles, industry, securities and exemption codes** in one clean row per filing. **No API key, no login, no browser, no proxy — thousands of filings per run.**

Leave everything blank and the scraper pulls the last 30 days of Form D filings. Add a keyword, date range or minimum offering amount to focus on exactly the deals you want.

---

## What you get

One row per Form D filing, **30+ fields** each, exportable to JSON, CSV, JSONL, Excel or XML:

| Field | Description |
|-------|-------------|
| `companyName` / `cik` | Issuer legal name; SEC Central Index Key |
| `entityType` | Corporation, LLC, Limited Partnership, etc. |
| `phone` / `address` / `city` / `state` / `zip` | Full issuer contact block |
| `yearOfInc` / `stateOfInc` | Year and jurisdiction of incorporation |
| `industryGroup` / `investmentFundType` | SEC industry classification; fund type if applicable |
| `totalOfferingAmount` / `totalAmountSold` / `totalRemaining` | Total raise, amount sold and remaining (USD, or "Indefinite") |
| `numberOfInvestors` | Investors who have already invested |
| `dateOfFirstSale` / `isMoreThanOneYear` | First-sale date (or "Yet to occur"); >1-year duration flag |
| `securityTypes` | Equity, debt, options, etc. |
| `federalExemptions` | Reg D exemption codes claimed (506(b), 506(c), …) |
| `salesCommissions` / `findersFeesExpenses` | Commissions and finder's fees paid (USD) |
| `executives` / `executivesDetail` | Related-person summary (name + role); structured array with name, title, location |
| `filingDate` / `formType` / `accessionNumber` | Filing date; D or D/A; SEC accession number |
| `edgarUrl` / `filingUrl` | Link to the issuer's EDGAR page and the specific filing folder |
| `scrapedAt` | ISO 8601 scrape timestamp |

## Use cases

- **B2B sales prospecting** — find companies that just raised money (and are about to hire and buy software) before they hit Crunchbase or PitchBook.
- **Investor & VC deal sourcing** — track new Reg D filings, monitor industries for deal flow and spot co-investors.
- **Recruiter targeting** — surface freshly funded startups about to hire, with executive contacts for outreach.
- **Market & capital-formation research** — analyze private capital raised by state, industry and offering size.
- **CRM enrichment** — append funding amounts, executives and industry to your pipeline.
- **Newsletter & data products** — build a "who just raised" feed segmented by industry and geography.
- **Competitive intelligence** — watch a sector for new entrants and their raise sizes.

## Quick start

You only need a free [Apify account](https://console.apify.com/sign-up). Pick any method below.

### 1. Apify Console (no code)

1. Open the **[SEC EDGAR Form D Scraper](https://apify.com/logiover/sec-edgar-form-d-scraper)** on Apify.
2. Click **Try for free**.
3. Leave the input empty for the last 30 days of filings, or set a `keyword` / date range / `minAmount`, then click **Start**.
4. **Export** the dataset to CSV, JSON or Excel.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/sec-edgar-form-d-scraper --input '{
  "keyword": "technology",
  "dateFrom": "2026-01-01",
  "dateTo": "2026-03-31",
  "minAmount": 1000000,
  "maxResults": 500
}'
```

### 3. API / cURL

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~sec-edgar-form-d-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "keyword": "health",
    "minAmount": 5000000,
    "maxResults": 300
  }'
```

### 4. apify-client (JavaScript & Python)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/sec-edgar-form-d-scraper').call({
  keyword: 'technology',
  minAmount: 1000000,
  maxResults: 500,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/sec-edgar-form-d-scraper").call(run_input={
    "keyword": "technology",
    "minAmount": 1000000,
    "maxResults": 500,
})
items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items)
```

More detailed, copy-pasteable snippets live in **[`examples/`](examples/)**.

## Input

Everything is optional — with no input the Actor pulls the last 30 days of Form D filings.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `formType` | string (dropdown) | `D` | `Form D only (new offerings)` or `Form D + amendments (D/A)`. |
| `dateFrom` | string | 30 days ago | Start date (YYYY-MM-DD). |
| `dateTo` | string | today | End date (YYYY-MM-DD). |
| `keyword` | string | (all) | Filter by company name or keyword (e.g. `technology`, `health`, `real estate`). |
| `minAmount` | integer | `0` | Only include filings whose offering amount / amount sold is at least this USD value. |
| `maxResults` | integer | `100` | Maximum filings to scrape (1–10,000). Raise it to pull more. |
| `includeAmendments` | boolean | `false` | Legacy toggle — prefer `formType` above. Includes D/A amendments even when `formType` is `D`. |

### Example inputs

Funded technology companies raising ≥ $1M this quarter:

```json
{ "dateFrom": "2026-01-01", "dateTo": "2026-03-31", "keyword": "technology", "minAmount": 1000000, "maxResults": 500 }
```

All recent filings including amendments (deal-flow monitor):

```json
{ "dateFrom": "2026-06-01", "dateTo": "2026-06-30", "maxResults": 2000, "formType": "D_AND_DA" }
```

## Output

A realistic sample record (trimmed):

```json
{
  "companyName": "Acme AI Technologies LLC",
  "cik": "0001234567",
  "phone": "+1-415-555-0142",
  "address": "500 Market St, Suite 400",
  "city": "San Francisco",
  "state": "CA",
  "zip": "94105",
  "entityType": "Limited Liability Company",
  "yearOfInc": "2023",
  "stateOfInc": "DE",
  "industryGroup": "Technology",
  "totalOfferingAmount": 5000000,
  "totalAmountSold": 3200000,
  "totalRemaining": 1800000,
  "numberOfInvestors": 12,
  "dateOfFirstSale": "2026-01-15",
  "securityTypes": "Equity",
  "federalExemptions": "06b, 3C.1",
  "executives": "John Smith (Executive Officer, Director); Jane Doe (Executive Officer)",
  "salesCommissions": 0,
  "findersFeesExpenses": 0,
  "filingDate": "2026-02-01",
  "formType": "D",
  "accessionNumber": "0001234567-26-000001",
  "edgarUrl": "https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001234567",
  "filingUrl": "https://www.sec.gov/Archives/edgar/data/0001234567/000123456726000001/",
  "scrapedAt": "2026-07-06T10:30:00.000Z"
}
```

## Integrations & automation

Running on Apify means the scraper drops into your stack:

- **Scheduler** — run daily or weekly to catch new funding filings as they post.
- **Webhooks** — POST fresh filings to your own endpoint on run completion.
- **Google Sheets / Drive** — auto-export each run to a live spreadsheet for your sales team.
- **Amazon S3 / storage** — pipe the dataset to your warehouse.
- **Salesforce / HubSpot / Pipedrive** via **Zapier, Make, n8n or Pipedream** — insert new "just raised" companies straight into your CRM, or fire a Slack alert.

## Export formats

Every dataset can be downloaded or fetched via API as **CSV, JSON, JSONL, Excel (XLSX) or XML**.

## FAQ

### Do I need an SEC API key or login?
No. The Actor uses the official public SEC EDGAR system — no key, browser or proxy needed — and respects SEC fair-access rate limits (max 10 requests/second).

### What is SEC Form D?
Form D is the public notice every US company must file when raising capital through a Regulation D private placement (seed, Series A/B/C, VC, PE). It discloses the company, offering amount, executives, industry and the exemption used.

### What's the difference between Form D and Form D/A?
Form D is the original filing; Form D/A is an amendment that updates previously filed information. Set `formType` to `Form D + amendments (D/A)` to capture both.

### How do I find recently funded startups by industry?
Set a `keyword` like `technology`, `health` or `real estate` and a recent date range. Each Form D filing returns the company, offering amount, industry group and executives — so you can source deals before they hit Crunchbase.

### Can I filter Form D filings by minimum offering amount?
Yes. Set `minAmount` to only include filings raising at or above that USD figure, so you focus on larger private placements and skip small offerings.

### Is this a SEC EDGAR Form D API alternative?
Yes. This Actor reads the official public EDGAR data, parses each Form D into a clean structured row and returns a ready-to-use dataset — a no-key SEC EDGAR Form D API alternative with no developer app to set up.

### How do I export SEC Form D data to CSV or Excel?
Run the Actor and download the dataset as CSV, JSON, Excel or XML, or fetch it through the Apify API — ready for spreadsheets and CRMs.

### Can I use this data for cold outreach?
Form D data is public information, but you are responsible for complying with applicable laws (CAN-SPAM, GDPR, etc.) when using contact information for outreach.

### How many filings can I get per run?
Up to 10,000 per run via `maxResults`. The default of 100 keeps an empty-input run fast; raise it for larger pulls.

### Is it legal to scrape SEC EDGAR?
Yes. SEC EDGAR is a US government public database maintained for investor access and all data is in the public domain. This Actor accesses it in a well-behaved way with a descriptive User-Agent and rate limiting. It is not affiliated with the U.S. Securities and Exchange Commission.

## Related actors

- **[USA New York Company Registry Scraper](https://apify.com/logiover/usa-new-york-company-registry-scraper)** — NY State business entity records.
- **[GLEIF LEI Scraper](https://apify.com/logiover/gleif-lei-scraper)** — Global Legal Entity Identifiers and ownership.
- **[Y Combinator Companies Directory Scraper](https://apify.com/logiover/y-combinator-companies-directory-scraper)** — YC-backed startup directory.

Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — the Actor runs on the Apify platform. **▶️ Run it: https://apify.com/logiover/sec-edgar-form-d-scraper**

Licensed under the [MIT License](LICENSE) · © 2026 logiover
