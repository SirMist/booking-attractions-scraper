[Booking Attractions Scraper](https://apify.com/crawlerbros/booking-attractions-scraper?fpr=data)

Scrape tours, activities, and things to do from Booking.com. Extract attraction names, prices, ratings, durations, and booking details for any city.

## What does it do?

This scraper extracts available tours, activities, and experiences from Booking.com's attractions section. Search by city and get detailed information about available activities including pricing, ratings, and cancellation policies.

## Features

- Search attractions in any city worldwide
- Extract prices, ratings, and review counts
- Activity duration and description
- Free cancellation information
- Activity category tags
- Scroll pagination for more results

## Input

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| city | string | Yes | — | City name (e.g., "paris", "london", "new-york") |
| country | string | No | fr | 2-letter country code |
| maxResults | integer | No | 50 | Maximum attractions to return |
| proxyConfiguration | object | No | Residential | Proxy settings (recommended) |

## Output

| Field | Type | Description |
| --- | --- | --- |
| name | string | Attraction/activity name |
| url | string | Booking.com URL |
| price | number | Price per person |
| currency | string | Price currency |
| rating | number | Guest rating |
| reviewCount | integer | Number of reviews |
| description | string | Short description |
| duration | string | Activity duration |
| photoUrl | string | Main photo URL |
| freeCancellation | boolean | Free cancellation available |
| category | string | Activity category |
| city | string | City name |
| scrapedAt | string | Extraction timestamp |

## FAQ

**Does it require a Booking.com account?**
No. Attractions data is publicly accessible.

**Does it work without proxy?**
Attractions pages are less protected than hotel pages — it often works without proxy, but residential proxy is recommended for reliability.

**What cities are supported?**
Any city where Booking.com offers attractions (most major tourist destinations).