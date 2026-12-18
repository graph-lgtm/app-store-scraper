# App Store Scraper: Reviews & App Details ($0.10/1k)

This App Store scraper pulls customer reviews, app details, search results and developer app lists from Apple's App Store for the storefront you choose. Give it app URLs, numeric app IDs or bundle IDs, search terms, or developer IDs, and get one dataset with `app` rows (ratings, price, version, genres, languages, screenshots) and `review` rows (star rating, title, text, app version, date, helpful votes). No Apple account, no API key and no proxies are needed.

It is built for product teams who read reviews after each release, ASO and market researchers who compare apps by storefront, and analysts who export review text for sentiment work. Reviews come from Apple's public customer-reviews feed: newest first, up to 500 per app and storefront.

**Where it runs:** [https://apify.com/graphphd/app-store-scraper](https://apify.com/graphphd/app-store-scraper) on the Apify platform. **Price:** $0.10 per 1,000 rows; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/app-store-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "apps": [
    "https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580"
  ],
  "countries": [
    "us"
  ],
  "includeDetails": true,
  "includeReviews": true,
  "maxReviewsPerApp": 50,
  "maxResults": 100
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `apps` | list | prefilled: `["https://apps.apple.com/us/app/spotify-music-and-podcasts/i` | App Store URLs, numeric app IDs or bundle IDs (com.spotify.client). |
| `searchQueries` | list |  | App Store search terms; returns matching apps. |
| `developerIds` | list |  | Numeric developer (artist) IDs; returns all their apps. |
| `country` | string | `"us"` | Two-letter code: us, gb, de, ua, jp... |
| `countries` | list |  | Optional list of storefront codes, e.g. us, gb, de, fr. Each app is looked up and its reviews read once per storefront (one details row per storefront); overrides the single country above. |
| `language` | string | `"en-US"` | Locale for search results, e.g. en-US. |
| `includeDetails` | boolean | `true` | Save a details row for each item. |
| `includeReviews` | boolean | `true` | Save customer reviews for each app (up to 500 most recent per storefront). |
| `maxReviewsPerApp` | integer | `100` | How many of the most recent reviews to save per app and storefront (after the filters below). |
| `reviewsSince` | string |  | Keep only reviews written on or after this date (YYYY-MM-DD). |
| `reviewStars` | list |  | Keep only reviews with these ratings, e.g. 1 and 2 for complaints. |
| `reviewKeywords` | list |  | Keep only reviews whose title or text contains one of these words or phrases (case-insensitive), e.g. crash, subscription, login. |
| `onlyNew` | boolean | `false` | Remember the reviews you already received and save only the ones not seen before; app details rows are always saved. |
| `stateName` | string |  | Optional. Separate onlyNew memories for different schedules or filter sets, e.g. complaints. |
| `maxAppsPerQuery` | integer | `50` | Cap per search query or developer. |
| `maxResults` | integer | `1000` | You pay per app or review row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Only new rows on every run

Switch on `onlyNew` and give the watch a `stateName`. The Actor remembers what it already delivered under that name and the next run saves only rows it has not seen before, so a daily schedule produces a clean stream of new rows without duplicates. Skipped rows are not charged. The second example input does exactly that:

```json
{
  "apps": [
    "https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580"
  ],
  "countries": [
    "us"
  ],
  "includeDetails": true,
  "includeReviews": true,
  "maxReviewsPerApp": 50,
  "maxResults": 100,
  "reviewsSince": "2026-12-01",
  "onlyNew": true,
  "stateName": "spotify-reviews"
}
```

To start over, run with a new `stateName`.

## Output

One row per result. Fields in the sample: `appId`, `appName`, `country`, `date`, `rating`, `reviewId`, `scrapedAt`, `source`, `text`, `title`, `type`, `url`, `userName`, `userUrl`, `version`, `voteCount`, `voteSum`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

**Full sample dataset:** [App Store reviews of finance apps, five storefronts (December 2026)](https://huggingface.co/datasets/wferewrgg/app-store-finance-reviews-2026-12) on Hugging Face: 4,973 reviews and 281 app rows from one run of this Actor, reviewer names removed, with the input that produced them in the dataset card. Open it in the Hugging Face viewer to see what the columns look like at scale before you run anything.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: Apple's public App Store pages and feeds. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
