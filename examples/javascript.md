# JavaScript / Node.js — SEC EDGAR Form D Scraper

Call the [SEC EDGAR Form D Scraper](https://apify.com/logiover/sec-edgar-form-d-scraper) from Node using the official [`apify-client`](https://www.npmjs.com/package/apify-client). This calls the hosted Actor; no scraper internals live here.

## Install

```bash
npm install apify-client
```

## Run and read funding leads

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/sec-edgar-form-d-scraper').call({
  keyword: 'technology',
  dateFrom: '2026-01-01',
  dateTo: '2026-03-31',
  minAmount: 1000000,
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`${items.length} Form D filings`);
for (const f of items) {
  console.log(`${f.companyName} — $${f.totalOfferingAmount} (${f.industryGroup}, ${f.state}) — ${f.executives}`);
}
```

## Filter to big raises and export the leads

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/sec-edgar-form-d-scraper').call({
  dateFrom: '2026-06-01',
  dateTo: '2026-06-30',
  maxResults: 2000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const bigRaises = items.filter((f) => Number(f.totalOfferingAmount) >= 10_000_000);
console.log(`${bigRaises.length} raises >= $10M`);
```

## Save results to a CSV file

```javascript
import { ApifyClient } from 'apify-client';
import { writeFileSync } from 'node:fs';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/sec-edgar-form-d-scraper').call({ keyword: 'health', maxResults: 300 });

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('form-d.csv', csv);
console.log('Saved form-d.csv');
```

Docs: [apify-client for JavaScript](https://docs.apify.com/api/client/js/).
