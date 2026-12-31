# ApisCS2

**CS2 market data API for deep analysis.**

One API key, one format and US dollar prices for the most popular marketplaces, such as Buff163, Youpin, CSFloat, Skinport, DMarket and Market.CSGO, and many others.

[Website](https://apiscs2.com) · [Docs](https://apiscs2.com/docs) · [Pricing](https://apiscs2.com/pricing) · [Uptime](https://apiscs2.com/status)

## What you get

- **Whole marketplaces at once:** every listed item in one response, as well as batch and single-item lookups
- **Offers and buy orders:** the lowest offer for each item, plus the highest buy order wherever the marketplace supports them
- **Historical data:** offers, orders and sales, some dating back to 2013
- **Doppler phases:** each phase has its own price, wherever the marketplace tells them apart
- **The same item names everywhere:** Steam market hash names, so you can compare marketplaces directly
- **No monthly request cap:** a flat monthly price, with a 1-day free trial for new accounts

## Example

```bash
curl -G \
  https://api.apiscs2.com/v1/cs2/offers/current/market_csgo/item \
  --data-urlencode "name=Charm | Semi-Precious" \
  -H "Authorization: Bearer $API_KEY"
```

```json
{
  "provider": "market_csgo",
  "timestamp": 1797899215000,
  "market_hash_name": "Charm | Semi-Precious",
  "price": 10.325
}
```

Create an account and an API key on your [dashboard](https://apiscs2.com/dashboard).

## For AI tools

- [MCP server](https://apiscs2.com/docs#mcp): price lookups for AI assistants
- [OpenAPI description](https://apiscs2.com/openapi.json): every endpoint, parameter and response
- [llms.txt](https://apiscs2.com/llms.txt): a summary for language models

## Contact

- Support: [support@apiscs2.com](mailto:support@apiscs2.com)
- Partnerships: [partnership@apiscs2.com](mailto:partnership@apiscs2.com)

Not affiliated with, endorsed by or sponsored by Valve Corporation.
