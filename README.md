# ZafarIQ — B2B Domain & Email Enrichment Kit (n8n, Postman, MCP & API)

Enrich a list of B2B company domains in seconds (**$2.90 per 1,000 live domains**, from **$2.00/1K** on Business plan — dead, parked, or unreachable domains cost **$0**) using the [ZafarIQ Apify Actor](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher).

> 🎥 **Live Walkthrough:** [Watch ZafarIQ + n8n Automated Outreach Demo](https://youtu.be/9IdFdMhvbIQ)  
> 🌐 **Live on n8n.io:** [Template #23955 — Enrich and Score B2B Domains](https://n8n.io/workflows/23955-enrich-and-score-b2b-domains-for-crm-outreach-with-apify-zafariq/)  
> 🤖 **Live on Glama MCP (Grade A — 4.1/5.0 TDQS):** [ZafarIQ MCP Server](https://glama.ai/mcp/servers/muzammilhussain5/zafariq-mcp-server) ([GitHub Repo](https://github.com/muzammilhussain5/zafariq-mcp-server))  
> 📮 **Postman Public Workspace:** [ZafarIQ API Collection](https://www.postman.com/hussainmuzammil150-6458732/muzammil-hussain-s-workspace/overview)

---

## Included Assets

### n8n Workflows (Header Auth — Cloud & Self-Hosted)
| Workflow File | Best For | What It Does |
|---|---|---|
| [`zafariq-b2b-enrichment-n8n.json`](./zafariq-b2b-enrichment-n8n.json) | RevOps, Outbound & General B2B | Enriches domains, filters `leadScore >= 70`, formats CRM & cold email rows |
| [`templates/shopify-lead-qualifier-n8n.json`](./templates/shopify-lead-qualifier-n8n.json) | E-commerce, Klaviyo & Paid Ads Agencies | Filters live **Shopify** stores (`leadScore >= 60`) and tags outreach angles (`No Klaviyo`, `Missing TikTok Pixel`, `Weak DMARC`, `Full Stack`) |
| [`templates/cold-email-dmarc-audit-n8n.json`](./templates/cold-email-dmarc-audit-n8n.json) | Cold Email Agencies & MSPs | Skips dead domains, routes `Missing` / `Monitor Only (none)` DMARC prospects to a tailored deliverability pitch vs standard outreach |

### Developer & AI Agent Integrations
| File | Purpose |
|---|---|
| [`integrations/zafariq-postman-collection.json`](./integrations/zafariq-postman-collection.json) | Ready-to-import **Postman Collection** (bulk sync + real-time Standby `/enrich` + tests) |
| [`integrations/mcp.json`](./integrations/mcp.json) | Drop-in **MCP config** for Claude Desktop, Cursor, and VS Code via `mcp.apify.com` |
| [`integrations/server.json`](./integrations/server.json) | Official **MCP Registry** manifest (`registry.modelcontextprotocol.io`) |
| [`articles/devto-b2b-domain-enrichment-tutorial.md`](./articles/devto-b2b-domain-enrichment-tutorial.md) | Full API, n8n, Postman & MCP walkthrough article |

---

## 3-Minute n8n Setup

1. **Get an Apify API Token:** Sign up or log in to [Apify](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher) and copy your **Personal API Token** from **Settings → API & Integrations**.
   - *Free Trial Note:* Free Apify accounts can run pre-filled demo domains freely and test up to **25 custom domains lifetime**. Paid Apify plans unlock up to **1,000 domains per run** (`$2.90/1K`, from `$2.00/1K` on Business).
2. **Import Any Workflow into n8n:** Download your chosen JSON → open n8n → **Menu (⋮) → Import from File**.
3. **Add Your Header Auth Credential:**
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_APIFY_API_TOKEN`
4. **Run the Pipeline:** Replace sample domains with your own list (or swap in Google Sheets / Webhook) and click **Test workflow**.

## Real-Time Single-Domain API (Standby Mode)

```bash
curl "https://muzammilhussain5--b2b-domain-lead-enricher.apify.actor/enrich?domain=apify.com" \
  -H "Authorization: Bearer YOUR_APIFY_API_TOKEN"
```
