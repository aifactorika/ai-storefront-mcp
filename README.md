# AI Storefront MCP

[![AI Storefront MCP connector](https://glama.ai/mcp/connectors/io.github.aifactorika/ai-storefront-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.aifactorika/ai-storefront-mcp)

Turn any public **Shopify**, **WooCommerce**, **Google Merchant XML**, **YML**, **JSON**, or **CSV** product catalog into a live commerce **Model Context Protocol (MCP)** server, `/llms.txt`, OpenAPI 3.1 API, and `/stats` AI-demand analytics dashboard in 30 seconds - with **$0/mo in merchant AI token costs**.

- **Cloud SaaS (14-day free trial, no card):** https://aifactorika.com/en/mcp-saas/
- **Instant Self-Serve Sign-In:** https://mcp.aifactorika.com/auth?lang=en
- **Live Public Demo MCP Endpoint:** `https://demo.mcp.aifactorika.com/mcp`
- **Live Public Demo `/stats`:** https://demo.mcp.aifactorika.com/stats
- **Live Public Demo `/llms.txt`:** https://demo.mcp.aifactorika.com/llms.txt
- **Official MCP Registry:** `io.github.aifactorika/ai-storefront-mcp`
- **Glama Connector (Rated A & MCP Inspector):** https://glama.ai/mcp/connectors/io.github.aifactorika/ai-storefront-mcp
- **Self-Hosted On-Premise Docker Box:** https://aifactorika.com/en/boxes/

---

## Why AI Storefront MCP

High-ticket shoppers increasingly ask ChatGPT, Claude, and Perplexity to compare product specs, prices, and live availability before ever visiting a store. Even when a store exposes a boilerplate `/llms.txt`, direct Storefront MCP endpoints typically return `404`, leaving merchants blind to AI shopping demand and unable to capture structured quote inquiries.

**AI Storefront MCP** solves this deterministically:
- **$0/mo LLM token spend for the merchant:** deterministic read-only catalog search runs on the storefront; the shopper's own AI assistant covers 100% of LLM inference.
- **Public retail catalog only (zero margin exposure):** automated input filters strip wholesale cost, margin, markup, and supplier attributes before records enter the index.
- **Built-in `/stats` demand analytics:** track top queried SKUs, AI client calls, zero-result queries, and submitted leads.
- **Consent-guarded lead capture (`submit_inquiry`):** captures buyer contact details and SKU notes only with explicit consent (`personal_data_consent: true`) and routes them to email, webhook, or CRM.

---

## Exposed MCP Tools (Streamable HTTP JSON-RPC 2.0, Spec `2025-03-26`)

| Tool | Description |
|---|---|
| `search_catalog` | Search the public product catalog by query, category, brand, price range, and live stock availability. |
| `get_product` | Retrieve full product specifications, variants, retail price, stock status, lead time, and direct store URL by slug or SKU. |
| `get_categories` | List all catalog categories with SKU counts and min/max price ranges. |
| `get_price_list` | Return a clean structured price and availability sheet (`all`, `in_stock`, or `on_order`) for buyer comparisons. |
| `submit_inquiry` | Submit a consented buyer quote or product inquiry (`personal_data_consent: true`) directly to the merchant's email, webhook, or CRM. |

### Public Discovery Endpoints (per tenant)
- `POST /mcp` - Streamable HTTP MCP (JSON-RPC 2.0)
- `GET /.well-known/mcp.json` - MCP server metadata and tool list
- `GET /llms.txt` and `GET /llms-full.txt` - structured AI catalog maps
- `GET /openapi.json` - OpenAPI 3.1 schema for REST integrations
- `GET /api/v1/catalog/products`, `/categories`, `/price-list` - read-only public REST API
- `GET /stats` - real-time AI-demand analytics dashboard

---

## Quick Connect (Claude Desktop / Cursor / MCP Clients)

Test right now against our live public demo (`demo.mcp.aifactorika.com`), or replace the URL with your own tenant endpoint (`https://<your-store>.mcp.aifactorika.com/mcp` or custom `https://mcp.yourstore.com/mcp`):

```json
{
  "mcpServers": {
    "ai-storefront-demo": {
      "url": "https://demo.mcp.aifactorika.com/mcp",
      "transport": "streamable-http"
    }
  }
}
```

### Quick Verification via `curl`

```bash
curl -sS https://demo.mcp.aifactorika.com/.well-known/mcp.json
```

```bash
curl -sS -X POST https://demo.mcp.aifactorika.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Supported Catalog Formats

- **Shopify** (paste store domain -> automatic `/products.json` sync)
- **WooCommerce** (automatic `/wp-json/wc/store/v1/products` Store API sync)
- **Google Merchant Center XML / RSS**
- **YML Product Feeds**
- **JSON & CSV Feeds**

---

## Pricing & Deployment

| Plan | Price | Includes |
|---|---|---|
| **Trial (14 days)** | `$0` (no card) | Up to 500 SKUs, auto-sync every 6h, `*.mcp.aifactorika.com`, `/mcp`, `/llms.txt`, `/stats` |
| **Starter** | `$99 / month` | Up to 2,000 SKUs, hourly sync, Webhook & CRM lead routing |
| **Growth** | `$249 / month` | Up to 25,000 SKUs, 15-min sync, custom domain (`mcp.yourstore.com`), priority queue |
| **Enterprise / Box** | `$499 / month` or one-time Docker license | Unlimited SKUs, dedicated instance, or isolated On-Premise Docker container |

Start your 14-day free trial in 30 seconds: https://mcp.aifactorika.com/auth?lang=en

---

## Legal & Support

- **Operator:** Individual Entrepreneur Grigorii Shchukin (Georgia, ID `345877704`) · AI FACTORIKA
- **Support:** `info@aifactorika.com`
- **Policies:** [Terms of Service](https://aifactorika.com/en/terms/) · [Privacy Policy](https://aifactorika.com/en/privacy-policy/) · [Refund Policy](https://aifactorika.com/en/refund-policy/)
- **Note:** This repository contains public documentation, MCP client configurations, and registry metadata (MIT License). The hosted multi-tenant SaaS engine is proprietary software operated by AI FACTORIKA.
