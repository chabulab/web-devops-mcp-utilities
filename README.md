# Web & DevOps MCP Utility Suite (9 Hosted Tools via Apify MCP)

Nine lightweight, deterministic, non-scraping utility tools for AI agents (Claude Desktop, Claude Code, Cursor, VS Code, Windsurf) and automation pipelines (n8n, Make, Zapier). Powered by official public standards (RDAP, DNS/TLS, OSV.dev, RSS/Atom, HTTP headers) with Pay-Per-Event pricing — no subscriptions or self-hosting required.

## Available Tools (9 Live Hosted Actors)

| Tool | Apify Actor | What it checks / outputs | Price (Pay-Per-Event) |
|---|---|---|---|
| **AI-Readiness & SEO Auditor** | [`chabulab/ai-readiness-site-auditor`](https://apify.com/chabulab/ai-readiness-site-auditor) | `llms.txt`, `robots.txt`, AI crawler rules, schema/JSON-LD, meta tags | `$0.005` / page |
| **RAG Document Cleaner** | [`chabulab/rag-doc-to-json-cleaner`](https://apify.com/chabulab/rag-doc-to-json-cleaner) | Cleans HTML/Markdown/text into token-chunked JSON ready for vector DBs | `$0.01` / document |
| **RSS / Atom / Status Delta Monitor** | [`chabulab/rss-status-delta-monitor`](https://apify.com/chabulab/rss-status-delta-monitor) | Diffs RSS/Atom/status feeds and returns only new/changed entries | `$0.003` / feed |
| **Bulk URL & Redirect Checker** | [`chabulab/bulk-url-redirect-checker`](https://apify.com/chabulab/bulk-url-redirect-checker) | Full redirect hops, HTTP status, TTFB, canonical & sitemap checks | `$0.002` / URL |
| **Domain Email Auth & TLS Auditor** | [`chabulab/domain-email-tls-auditor`](https://apify.com/chabulab/domain-email-tls-auditor) | Live SPF, DMARC, MX, CAA, and TLS certificate expiry/SAN audit | `$0.005` / domain |
| **Package CVE Auditor (OSV.dev)** | [`chabulab/package-cve-osv-auditor`](https://apify.com/chabulab/package-cve-osv-auditor) | Checks npm/PyPI/Go/Cargo/Maven deps against Google OSV.dev advisories | `$0.003` / package |
| **Bulk Email & MX Validator** | [`chabulab/bulk-email-mx-validator`](https://apify.com/chabulab/bulk-email-mx-validator) | RFC syntax, 120+ disposable domains, typo hints, role flags & live MX | `$0.0015` / email |
| **RDAP / WHOIS Domain Checker** | [`chabulab/rdap-domain-whois-checker`](https://apify.com/chabulab/rdap-domain-whois-checker) | Official IANA RDAP age, expiry countdown, registrar & EPP statuses | `$0.003` / domain |
| **Website Tech Stack Detector** | [`chabulab/website-tech-stack-detector`](https://apify.com/chabulab/website-tech-stack-detector) | Detects 45+ frameworks, CMS, CDNs, analytics & payment providers | `$0.004` / site |

## Quick MCP Setup (Zero Local Install)

All 9 tools are hosted on Apify's native Streamable HTTP MCP server (`https://mcp.apify.com`). Free Apify accounts include **$5/month free credits** (enough for ~1,000–3,000 calls/month).

### Claude Code / Cursor / VS Code (Streamable HTTP)

Add to your MCP config (`.mcp.json`, `.cursor/mcp.json`, or VS Code `mcp.json`):

```json
{
  "mcpServers": {
    "chabulab-web-devops-utils": {
      "url": "https://mcp.apify.com/?actors=chabulab/ai-readiness-site-auditor,chabulab/rag-doc-to-json-cleaner,chabulab/rss-status-delta-monitor,chabulab/bulk-url-redirect-checker,chabulab/domain-email-tls-auditor,chabulab/package-cve-osv-auditor,chabulab/bulk-email-mx-validator,chabulab/rdap-domain-whois-checker,chabulab/website-tech-stack-detector",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Desktop (via `mcp-remote` or OAuth)

Connect directly to `https://mcp.apify.com/?actors=chabulab/domain-email-tls-auditor,chabulab/bulk-email-mx-validator,chabulab/rdap-domain-whois-checker,chabulab/website-tech-stack-detector,chabulab/package-cve-osv-auditor` using OAuth in Claude's Custom Connectors settings, or pick only the specific Actor(s) you need.

## Example Prompts for AI Agents

- *"Check SPF, DMARC, MX, and TLS expiry for `example.com` and `acme.io`."*
- *"Audit `package.json` dependencies against OSV.dev for known CVEs."*
- *"Validate these 50 lead emails for syntax, disposable domains, and active MX records without sending mail."*
- *"Detect the tech stack, CDN, and AI readiness (`llms.txt`, crawler rules) of `https://example.com`."*

## Privacy & Compliance

- Zero scraping behind logins or CAPTCHAs; uses standard public protocols (HTTP/TLS, DNS, IANA RDAP, OSV.dev API).
- Runs with `LIMITED_PERMISSIONS` on Apify Cloud.
