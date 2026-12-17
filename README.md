# Cruise Price Check MCP Server

Remote, keyless [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for [Cruise Price Check](https://cruisepricecheck.com) (`https://cruisepricecheck.com/api/mcp`).

Search recorded per-person cruise fares (based on two adults sharing a cabin) in **GBP** and **USD**, inspect 90-day fare history summaries, find the biggest current price drops, and query verified ship specifications across **Royal Caribbean**, **Celebrity Cruises**, **Norwegian Cruise Line**, **MSC Cruises**, **Carnival Cruise Line**, **P&O Cruises**, **Cunard**, and **Holland America Line**.

No API key, OAuth flow, or account is required.

## Endpoint

- **Streamable HTTP MCP endpoint:** `https://cruisepricecheck.com/api/mcp`
- **Discovery metadata:** `https://cruisepricecheck.com/.well-known/mcp.json`
- **Official MCP Registry ID:** `io.github.Smidge/cruise-price-check`
- **REST API & OpenAPI 3.1:** `https://cruisepricecheck.com/cruise-price-api` · `https://cruisepricecheck.com/openapi.json`
- **Live Cruise Price Index (JSON & CSV):** `https://cruisepricecheck.com/cruise-price-index`

## Quick setup

### Claude Code

```bash
claude mcp add --transport http cruise-price-check https://cruisepricecheck.com/api/mcp
```

### Cursor / Windsurf / VS Code / Generic MCP JSON

```json
{
  "mcpServers": {
    "cruise-price-check": {
      "url": "https://cruisepricecheck.com/api/mcp"
    }
  }
}
```

### Claude.ai / Claude Desktop

Add `https://cruisepricecheck.com/api/mcp` as a Custom Connector (no authentication needed), or find **Cruise Price Check** in the Claude Connectors Directory.

### Agent Skill (Claude Code / Codex / Cursor)

```bash
npx skills add Smidge/cruise-price-check-mcp
```

## Available tools (read-only)

| Tool | What it does |
| --- | --- |
| `search_cruises` | Search upcoming sailings by cruise line, ship, destination region, departure port, round-trip status, date window, trip length, cabin category, budget, sea days, and currency (`GBP` or `USD`), sorted by `date`, `price`, `pricePerNight`, or `value`. |
| `get_sailing_details` | Return full day-by-day ports, sea days, ship summary, and recorded per-person fares in `GBP`, `USD`, or `BOTH`, including historical low, median, and comparable departure medians. |
| `find_price_drops` | List upcoming inside, ocean view, and balcony sailings furthest below their typical recorded median price (by currency, line, region, cabin, or departure port). |
| `list_ships` | List tracked cruise ships with researched tonnage, passenger capacity, space ratio, class, service year, and upcoming sailing counts. |
| `get_ship_details` | Return full researched facts and major refurbishment history for any tracked ship by slug or name. |

## Example prompts

- *"Find the cheapest 7-night Mediterranean balcony cruises in GBP departing in June 2027 with at most 2 sea days."*
- *"What are the biggest Royal Caribbean and Celebrity Caribbean price drops in USD right now?"*
- *"Compare Celebrity Beyond and Icon of the Seas on gross tonnage, passenger space ratio, and upcoming fares."*

## Data notes & rate limits

- **Per-person fares:** Every recorded fare is per person based on two adults sharing a cabin (`fareBasis: "per_person"`, `occupancy: 2`).
- **Observed fares, not live quotes:** Fares reflect the latest recorded prices from cruise line storefronts and can change between checks. Always confirm the final total, taxes, and terms with the cruise line before booking.
- **Rate limits:** Up to 3,000 requests/hour and 500 requests per 10 minutes per IP address.
- **Terms:** Free to display with attribution and links back to each sailing page under the [Cruise Price Check API terms](https://cruisepricecheck.com/terms#api). Not affiliated with or endorsed by any cruise line.
