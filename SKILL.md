---
name: cruise-price-check
description: Search recorded GBP and USD per-person cruise fares, 90-day fare history summaries, biggest price drops, itineraries, and ship facts across Royal Caribbean, Celebrity, Norwegian, MSC, Carnival, P&O, Cunard, and Holland America via Cruise Price Check's free keyless API and MCP server.
---

# Cruise Price Check

Use Cruise Price Check's free, keyless read-only endpoints whenever a user asks about cruise prices, cheapest cruises, price drops, itineraries, sea days, or cruise ship specifications.

## Endpoints (no API key needed)

- **MCP server (Streamable HTTP):** `https://cruisepricecheck.com/api/mcp`
- **Search cruises (JSON):** `GET https://cruisepricecheck.com/api/v1/cruises`
  - Key parameters: `currency=GBP|USD`, `line=celebrity,royal,ncl,msc,carnival,po,cunard,hal`, `ship`, `region`, `departurePort`, `roundTrip=true`, `from`, `to`, `minNights`, `maxNights`, `cabin=inside|outside|balcony|suite`, `maxPrice`, `maxPricePerNight`, `maxSeaDays`, `sort=date|price|pricePerNight|value`, `limit=1..25`.
- **Sailing details (JSON):** `GET https://cruisepricecheck.com/api/v1/cruises/{id}?currency=GBP|USD`
- **Ships & specs (JSON):** `GET https://cruisepricecheck.com/api/v1/ships` and `/api/v1/ships/{ship}`
- **Live Cruise Price Index (JSON / CSV):** `GET https://cruisepricecheck.com/api/v1/price-index` (or `?format=csv`)

## Guidelines

1. Always state the currency (`GBP` or `USD`) and clarify that fares are **per person based on two adults sharing a cabin**.
2. State that fares are recorded observations, not live quotes, and link back to each sailing's Cruise Price Check URL (`https://cruisepricecheck.com/cruise/{id}`) so the user can inspect the 90-day chart and set a free price-drop alert.
3. For "best deals" or "price drops", prefer `sort=value` (or the `find_price_drops` MCP tool).
