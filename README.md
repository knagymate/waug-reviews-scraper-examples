# WAUG Reviews Scraper: Python & JavaScript examples

Download reviews of tours, tickets and activities on WAUG, a Korean booking site, as JSON, CSV or Excel, in English, Korean or Japanese.

These examples use the [WAUG Reviews Scraper](https://apify.com/knagymate/waug-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by WAUG.

## What you get

- Rating out of 5, text and date of every review
- Texts in the language you choose: English, Korean or Japanese
- Replies of the seller, when there are any
- Number of likes and links to the photos of a review
- Several activity pages in one run
- Four sort orders: most useful, newest, best and worst rating

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 40 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Attractions and tour operators:** follow new visitor reviews of your own tickets and tours
- **Product managers at ticket sellers:** see what visitors complain about before you change a ticket, an entry slot or a meeting point
- **Competitor monitoring:** compare what visitors praise and criticise at similar attractions
- **Academic NLP and sentiment research:** collect review texts with ratings and dates as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.waug.com/en/activities/102845"
        }
    ],
    "maxReviews": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/waug-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("regDate"), item.get("commentRate"), item.get("commentMsg"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.waug.com/en/activities/102845"
    }
  ],
  maxReviews: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/waug-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.regDate, item.commentRate, item.commentMsg);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.12 |
| 1,000 reviews | $5.00 | $2.50 |
| 10,000 reviews | $50.00 | $25.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/waug-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Reviews since a date. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/waug-reviews-scraper) |
| Find complaints | Worst ratings first, to see what goes wrong most often. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/waug-reviews-scraper) |
| Read the reviews in Korean | The texts on the Korean version of the site, for analysis in Korean. | [korean-originals.json](examples/korean-originals.json) | [Run it](https://apify.com/knagymate/waug-reviews-scraper) |
| Compare two activities | SUMMIT One Vanderbilt and the Sagrada Familia in one run. Group the results by `goodsId`. | [compare-activities.json](examples/compare-activities.json) | [Run it](https://apify.com/knagymate/waug-reviews-scraper) |

## FAQ

**What are the limits?** Add as many activity URLs as you need. `maxReviews` applies to each URL and is 100 by default.

**Can I sort and set a date at the same time?** With `cutoff_date` the Actor always reads the newest reviews first, so `sort_by` is ignored.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of WAUG and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [MyRealTrip Tours & Tickets Scraper](https://apify.com/knagymate/my-real-trip-tours-scraper): prices, discounts and ratings of tours, tickets and activities on MyRealTrip (마이리얼트립).
- [Klook Reviews Scraper](https://apify.com/knagymate/klook-reviews-scraper): activity and hotel reviews from Klook, with original and translated text and photos.
- [KKday Reviews Scraper](https://apify.com/knagymate/kkday-reviews-scraper): customer reviews from KKday product pages, with optional translation.
- [Yanolja (NOL) Reviews Scraper](https://apify.com/knagymate/yanolja-nol-reviews-scraper): hotel and attraction reviews from Yanolja (NOL / 야놀자) in Korea, with partner replies.
- [Kakao Map Reviews Scraper](https://apify.com/knagymate/kakao-map-reviews-scraper): reviews of restaurants, cafés, hotels and other places on Kakao Map (카카오맵) in South Korea.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
