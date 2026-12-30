# SEC Form D Startup Funding Radar (MCP Server + n8n Workflow)

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify%20Store-00C853?style=for-the-badge&logo=apify)](https://apify.com/b2bradar/sec-form-d-radar)
[![MCP Ready](https://img.shields.io/badge/MCP-Streamable%20HTTP-0B132B?style=for-the-badge)](https://mcp.apify.com?tools=b2bradar/sec-form-d-radar)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**Extract freshly funded US startups & private operating companies directly from official SEC EDGAR Form D & Form D/A filings — with ~74% hedge fund, PE, and REIT noise automatically stripped out.**

This public companion repository provides:
- Ready-to-paste **Claude Desktop / Cursor / Windsurf MCP configuration** (hosted Streamable HTTP via Apify MCP)
- Plug-and-play **n8n weekday alert workflow** (`n8n-sec-form-d-workflow.json`)
- Verified live SEC EDGAR **JSON sample output** (`sample-output.json`)

👉 **Try the live Actor on Apify Store ($5/mo free tier covers ~2,000 leads)**: https://apify.com/b2bradar/sec-form-d-radar

---

## Why Use SEC Form D Radar?

| Pain Point | Raw SEC EDGAR / Generic Scrapers | `b2bradar/sec-form-d-radar` |
| --- | --- | --- |
| **Hedge Fund & REIT Noise** | ~70–75% of filings are pooled funds | Auto-filtered (`excludePooledFunds: true`) |
| **SAFE Round Detection** | Buried in unstructured text | Explicit `isSafeNote: true` + exact USD sold/remaining |
| **Amendment Duplicates** | Duplicate `D` and `D/A` rows | Deduplicated into latest offering record |
| **PII / GDPR Compliance** | Scrapes personal home addresses | Zero personal PII by default (`includeRelatedPersons: false`) |
| **Cost** | $15,000+/yr enterprise databases | **$0.003–$0.005 / lead** (~$0.06 per 25-lead run) |

---

## Verified Live Sample (Dec 29, 2026 SEC Form D Batch)

Out of 200 raw filings scanned, **148 pooled funds/REITs were stripped**, yielding **51 deduplicated operating companies**, including:

| Company | State | Industry | Offering (USD) | Sold (USD) | Notes |
| --- | --- | --- | --- | --- | --- |
| **Polt AI, Inc.** | FL | Other Technology | $3,000,000 | $240,000 | 2026 Inc., **SAFE Round**, 12 investors |
| **Pod Connect Inc** | FL | Other Technology | $750,000 | $200,000 | 2026 Inc., **SAFE Round** |
| **Adze Biotechnology Inc** | FL | Biotechnology | $11,753,969 | $9,253,969 | 28 investors |
| **GL-Carroll's Creek LLC** | OR | Commercial | $5,002,951 | $5,002,951 | 2026 Inc., 100% subscribed |
| **Advanced Magnet Lab Inc** | FL | Other | $4,000,000 | $4,000,000 | 100% subscribed |

See full typed JSON records in [`sample-output.json`](./sample-output.json).

---

## Quick Start 1: Connect via MCP (Claude Desktop / Cursor / Windsurf)

Hosted Streamable HTTP endpoint:
```
https://mcp.apify.com?tools=b2bradar/sec-form-d-radar
```

Add to `claude_desktop_config.json` or `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "sec-form-d-radar": {
      "url": "https://mcp.apify.com?tools=b2bradar/sec-form-d-radar",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Quick Start 2: Import the n8n Weekday Slack Alert Workflow

1. Download [`n8n-sec-form-d-workflow.json`](./n8n-sec-form-d-workflow.json) and import it into n8n.
2. Add an **HTTP Header Auth** credential (`Authorization: Bearer YOUR_APIFY_API_TOKEN`) to the **Run SEC Form D Radar (Apify)** node.
3. Connect your Slack channel (or swap for HubSpot / Clay / Google Sheets) and click **Test workflow**.

## Quick Start 3: Direct REST API (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/b2bradar~sec-form-d-radar/run-sync-get-dataset-items?token=YOUR_APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"lookbackDays": 7, "excludePooledFunds": true, "maxLeads": 25}'
```

---

## License

MIT — applies to the companion templates, sample data, and documentation in this repository.
