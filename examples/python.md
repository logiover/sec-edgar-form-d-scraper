# Python — SEC EDGAR Form D Scraper

Call the [SEC EDGAR Form D Scraper](https://apify.com/logiover/sec-edgar-form-d-scraper) from Python using the official [`apify-client`](https://pypi.org/project/apify-client/). This calls the hosted Actor; no scraper internals live here.

## Install

```bash
pip install apify-client
```

## Run and read funding leads

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/sec-edgar-form-d-scraper").call(run_input={
    "keyword": "technology",
    "dateFrom": "2026-01-01",
    "dateTo": "2026-03-31",
    "minAmount": 1000000,
    "maxResults": 500,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"{len(items)} Form D filings")
for f in items:
    print(f"{f.get('companyName')} — ${f.get('totalOfferingAmount')} "
          f"({f.get('industryGroup')}, {f.get('state')}) — {f.get('executives')}")
```

## Load into pandas and rank by raise size

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/sec-edgar-form-d-scraper").call(run_input={
    "dateFrom": "2026-06-01",
    "dateTo": "2026-06-30",
    "maxResults": 2000,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)
df["totalOfferingAmount"] = pd.to_numeric(df["totalOfferingAmount"], errors="coerce")
top = df.sort_values("totalOfferingAmount", ascending=False)
print(top[["companyName", "totalOfferingAmount", "industryGroup", "state"]].head(20))
df.to_csv("form_d.csv", index=False)
```

## Export straight to a file (CSV / Excel)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/sec-edgar-form-d-scraper").call(run_input={"keyword": "health", "maxResults": 300})

with open("form_d.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
print("Saved form_d.csv")
```

Docs: [apify-client for Python](https://docs.apify.com/api/client/python/).
