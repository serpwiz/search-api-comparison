# Best Google Maps APIs in 2026, by cost per place

Full write-up with per-provider notes: https://serpwiz.com/vs/best-google-maps-apis

Cost of 100,000 Google Maps places at each API's entry rate, from public pricing. APIs that bill per request are counted at the places a request returns (20 for most); per-place APIs at their per-record price. SerpWiz returns up to 200 places for one query.

| # | Name | Best for | $ / 100K places (entry rate) | Places per request | Billed | Extras |
|---|---|---|---|---|---|---|
| 1 | [SerpWiz](https://serpwiz.com/api/google-maps) | Most places per query | $0.075 | up to 200 | per query | reviews, popular times, images on the same request |
| 2 | [DataForSEO](https://dataforseo.com/pricing/serp/google-maps-serp-api) | SEO data beyond SERPs | $2.00 | up to 100 per SERP (Live mode) | per request from the same balance as search, priced like a search, up to 100 places each | Popular times via Business Info ($5.40/1K profiles live); reviews from $0.75 per 10,000 |
| 3 | [Scrapingdog](https://www.scrapingdog.com/pricing) | General scraping on a budget | $5.00 | 20 per page | per request from the same plan as search, priced like a search, up to 20 places each | Reviews and photos are separate endpoints, billed per request; no popular times |
| 4 | [ValueSERP](https://www.valueserp.com/docs/search-api/searches/google/places) | Low-cost Google SERP plans | $10.00 | 20 per page | per request from the same plan as search, priced like a search, up to 20 places each | Place details are a separate request; no reviews, photos or popular times |
| 5 | [HasData](https://hasdata.com/prices) | Scrapers for many sites | $12.25 | 20 per page | per request from the same plan as search, priced like a search, up to 20 places each | Reviews, photos and place details are separate requests, 10 credits each |
| 6 | [ScrapingBee](https://www.scrapingbee.com/documentation/google/) | Headless-browser scraping | $12.67 | not published (assumed 20) | per request from the same plan as search, priced like a search, up to 20 places each | Name, address, phone, rating and review count only |
| 7 | [Serper](https://serper.dev) | Simple prepaid credits | $15.00 | 20 per page | per request from the same credits as search: 3 credits per request, up to 20 places each | Reviews are a separate request; no popular times in Maps results |
| 8 | [SearchApi](https://www.searchapi.io/docs/google-maps) | Many search engines | $20.00 | 20 per page (not published) | per request from the same plan as search, priced like a search, up to 20 places each | Reviews (max 20 per call) and place details (where popular times live) are separate searches |
| 9 | [ScraperAPI](https://docs.scraperapi.com/getting-started/quick-start/credits-and-requests-costs) | All-purpose scraping API | $61.25 | about 20 per page | per request from the same plan as search, priced like a search, up to 20 places each | Rating count and open status only; no reviews or popular times |
| 10 | [SerpApi](https://serpapi.com/google-maps-api) | Widest engine coverage | $125.00 | 20 per page | per request from the same plan as search, priced like a search, up to 20 places each | Reviews, photos and place details (where popular times live) are separate searches |
| 11 | [Bright Data](https://brightdata.com/pricing/web-scraper) | Enterprise proxy infrastructure | $150.00 | up to 200 per location | per place returned | Full reviews come from a separate Reviews dataset, billed per record; popular times not listed |
| 12 | [Google Places API](https://developers.google.com/maps/billing-and-pricing/pricing) | Official Google data, with Google's terms | $175.00 | 20 (60 max per search) | per request, by fields requested | reviews and atmosphere fields cost more per request |
| 13 | [Outscraper](https://outscraper.com/pricing/) | Spreadsheet exports | $300.00 | 1 record = 1 place | per place returned | Reviews $1–3/1K and photos $1–2/1K, billed separately; popular times only on single-place lookups |
| 14 | [Apify](https://apify.com/compass/crawler-google-places) | No-code scheduling and exports | $400.00 | 1 result = 1 place | per place returned | Extra details +$1.05–2/1K places, reviews +$0.26–0.50/1K, images +$0.26–0.50/1K |

## FAQ

### What is the best Google Maps API?

For the most places per dollar, SerpWiz. For point-and-click exports to spreadsheets, Outscraper or Apify. For official Google data under Google's terms, the Google Places API, at a much higher price per place.

### What is the cheapest Google Maps API?

SerpWiz: up to 200 places for one query at $0.15 per 1,000 queries, about $0.075 per 100,000 places. The next cheapest is DataForSEO at $2.00 per 100,000 places.

### Which Google Maps API returns popular times and reviews?

SerpWiz returns popular times, reviews and images as options on the same request. Most others bill them as separate requests or a separate service.

### How were the Google Maps APIs compared?

Cost of 100,000 places at each API's entry rate, from public pricing, counting the places one request returns.

### Is this cheaper than the Google Places API?

Yes. Google's Places API Text Search costs $32–35 per 1,000 requests of up to 20 places.
