# API / cURL — SEC EDGAR Form D Scraper

Call the [SEC EDGAR Form D Scraper](https://apify.com/logiover/sec-edgar-form-d-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with the token from [your Apify account](https://console.apify.com/account/integrations).

## Run synchronously and get filings in one call

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~sec-edgar-form-d-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "keyword": "technology",
    "dateFrom": "2026-01-01",
    "dateTo": "2026-03-31",
    "minAmount": 1000000,
    "maxResults": 500
  }'
```

## Get CSV directly (drop into a spreadsheet)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~sec-edgar-form-d-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "keyword": "health", "minAmount": 5000000, "maxResults": 300 }' \
  -o form-d.csv
```

## Start an async run (for large pulls)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~sec-edgar-form-d-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "dateFrom": "2026-06-01", "dateTo": "2026-06-30", "maxResults": 2000, "formType": "D_AND_DA" }'
```

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

## Fetch dataset items once the run finishes

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=xlsx" -o form-d.xlsx
```

See the [Apify API reference](https://docs.apify.com/api/v2) for pagination and field options.
