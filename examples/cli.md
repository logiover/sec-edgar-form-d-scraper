# Apify CLI — SEC EDGAR Form D Scraper

Run the [SEC EDGAR Form D Scraper](https://apify.com/logiover/sec-edgar-form-d-scraper) from your terminal. These snippets call the hosted Actor — no scraper source code lives here.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Basic run — last 30 days of Form D filings

```bash
apify call logiover/sec-edgar-form-d-scraper
```

## Funded technology companies raising ≥ $1M this quarter

```bash
apify call logiover/sec-edgar-form-d-scraper --input '{
  "keyword": "technology",
  "dateFrom": "2026-01-01",
  "dateTo": "2026-03-31",
  "minAmount": 1000000,
  "maxResults": 500
}'
```

## Deal-flow monitor including amendments

```bash
apify call logiover/sec-edgar-form-d-scraper --input '{
  "dateFrom": "2026-06-01",
  "dateTo": "2026-06-30",
  "maxResults": 2000,
  "formType": "D_AND_DA"
}'
```

## Large healthcare raises only

```bash
apify call logiover/sec-edgar-form-d-scraper --input '{
  "keyword": "health",
  "minAmount": 5000000,
  "maxResults": 300
}'
```

## Use an input file

```bash
apify call logiover/sec-edgar-form-d-scraper --input-file ./input.json
```

## Export the last run's dataset

```bash
apify datasets get-items --dataset=DATASET_ID --format=csv > form-d.csv
apify datasets get-items --dataset=DATASET_ID --format=json > form-d.json
```
