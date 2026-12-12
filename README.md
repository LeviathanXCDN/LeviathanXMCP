# Leviathan X — Defensive Threat Intelligence & Exposure MCP Server

[![mcptry](https://mcptry.com/badge/io.github.LeviathanXCDN/leviathanx)](https://mcptry.com/servers/io.github.LeviathanXCDN/leviathanx)
[![MCP Protocol](https://img.shields.io/badge/MCP-2025--03--26-blue)](https://modelcontextprotocol.io)
[![Endpoint](https://img.shields.io/badge/Transport-Streamable%20HTTP-2ea44f)](https://api.leviathanx.org/mcp)
[![Tools](https://img.shields.io/badge/Tools-18%20Read--Only-informational)](#available-tools-18)

Official remote Model Context Protocol (MCP) server for **[Leviathan X](https://leviathanx.org)** (`leviathanx-defensive-mcp v2.0.0`).

Query live internet-exposed assets, indexed CVEs, CISA KEV / FIRST EPSS, Autonomous AI agent & MCP server exposures, passive CT/archive OSINT, and authorized live DNS/TLS drift checks directly from Claude, Cursor, Antigravity, or any MCP-compatible client. See live index totals at [`api.leviathanx.org/stats/summary`](https://api.leviathanx.org/stats/summary).

- **Remote Endpoint:** `https://api.leviathanx.org/mcp` (Streamable HTTP, `2025-03-26` & `2024-11-05`)
- **Zero-Key Free Tier:** Works out of the box with **no API key** — up to **20 queries/day** (30 pages/query), plus **0-credit** default CISA KEV feed, `cidr_calc`, and `key_quota_status`.
- **API Key Tiers:** Pass `x-api-key: lev_...` or `Authorization: Bearer lev_...` from [leviathanx.org](https://leviathanx.org) for **100–50,000 credits/day** (up to 500 pages/query).
- **Read-Only by Design:** All 18 tools are annotated `readOnlyHint: true`, `destructiveHint: false`. Indexed tools send **0 packets** to targets; live verification tools (`audit_domain_dns`, `inspect_tls`, `verify_exposure_drift`) must only be used on authorized domains/hosts.

---

## Quick Start (30 Seconds — No API Key Required)

### Claude Code / Cursor / Antigravity / Generic MCP JSON

```json
{
  "mcpServers": {
    "leviathanx": {
      "type": "http",
      "url": "https://api.leviathanx.org/mcp"
    }
  }
}
```

### With an API Key (Higher Quotas)

```json
{
  "mcpServers": {
    "leviathanx": {
      "type": "http",
      "url": "https://api.leviathanx.org/mcp",
      "headers": {
        "x-api-key": "lev_YOUR_API_KEY"
      }
    }
  }
}
```

### CLI Verification (`curl`)

```bash
curl -sS -X POST "https://api.leviathanx.org/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

---

## Available Tools (18)

### Passive Internet Exposure & Vulnerability Intelligence (`0` packets to target)

| Tool | Credits | Description |
|---|---:|---|
| `search_exposures` | 1 / page | Search public hosts & services with compound qualifiers (`port:`, `product:`, `asn:ASN<n>`, `country:`, `org:`, `cve:`, `tag:`, `kev:true`, `has_vuln:true`). |
| `get_host_dossier` | 1 / IP* | Full exposure dossier for a public IPv4/IPv6: open ports, banners, ASN, hostnames, version-correlated CVEs, CISA KEV flags, and risk tier. |
| `get_host_history` | 1 / IP* | Chronological multi-port service and banner observation snapshots for a public IP (*shares 60s credit window with `get_host_dossier` & `lookup_rdap`). |
| `batch_triage_hosts` | 1 / batch | Triage 1–25 public IPs in one query, ranked by CISA KEV status, risk tier, and open port count (ideal for SIEM alerts, firewall logs, or `subfinder` inventories). |
| `lookup_cve` | 1 | Enriched CVE intelligence: NVD CVSS, FIRST EPSS probability, CISA KEV status, public PoC links, and live exposed host count. |
| `list_cves_and_kev` | 0 / 1 | Browse/search CVEs & CISA KEV ordered by EPSS, priority, or date (**0 credits** for default KEV feed; 1 credit for custom filters). |
| `search_autonomous_ais` | 1 / page | Query exposed AI agent runtimes (Ollama, vLLM, Open WebUI, LiteLLM, OpenClaw, Agent Zero), exposed MCP servers, vector DBs (Qdrant, Milvus, Chroma), and C2 infrastructure. |

### Passive OSINT, CT Logs, Archives & Reputation (`0` packets to target)

| Tool | Credits | Description |
|---|---:|---|
| `discover_subdomains_ct` | 1 | Enumerate subdomains, issuing CAs, and recent certificates from Certificate Transparency logs. |
| `discover_archived_endpoints` | 1 | Discover historical URLs, JS bundles, API routes, and config files from web archives. |
| `check_ip_reputation` | 1 | 12-zone DNSBL check, BGP ASN/prefix lookup, rDNS, and passive CISA KEV/threat tag correlation. |
| `lookup_rdap` | 1* | Official RIR/registry RDAP ownership, CIDR allocation, registrar, nameservers, and DNSSEC status. |
| `username_osint` | 1 | Verify public account presence across 32 developer, security, social, and gaming platforms. |
| `github_recon` | 1 | Public GitHub account metadata, top repositories, and public `PushEvent` commit author identities. |

### Authorized Live Verification & Utilities

| Tool | Credits | Description |
|---|---:|---|
| `audit_domain_dns` | 1 | Full DNS & email-security posture audit (`A`, `AAAA`, `MX`, `NS`, `TXT`, `CNAME`, `SOA`, `CAA`, `SPF`, `DMARC`, `DNSSEC`) on authorized domains. |
| `inspect_tls` | 1 | Live SSL/TLS certificate chain, SANs, issuer, expiration, ALPN, and negotiated cipher suite on authorized hosts. |
| `verify_exposure_drift` | 1 | Compare Leviathan X passive indexed exposure & CVEs against live TLS validity and HTTP security header posture (HSTS/CSP/XFO) on authorized targets. |
| `cidr_calc` | 0 | Deterministic IPv4/IPv6 CIDR subnet calculator (network, broadcast, usable range, netmask, routability). |
| `key_quota_status` | 0 | Check active API key tier, page cap, daily credit limit, and remaining daily credits. |

---

## Worked Examples

### 1. Check Top CISA KEV Vulnerabilities by EPSS (`0` credits)
```json
{
  "name": "list_cves_and_kev",
  "arguments": {
    "kev_only": true,
    "sort": "epss",
    "limit": 10
  }
}
```

### 2. Batch-Triage 3 Public IPs From a Firewall / SIEM Alert (`1` credit)
```json
{
  "name": "batch_triage_hosts",
  "arguments": {
    "ips": ["1.1.1.1", "8.8.8.8", "9.9.9.9"]
  }
}
```

### 3. Audit Authorized Domain DNS & Email Posture (`1` credit)
```json
{
  "name": "audit_domain_dns",
  "arguments": {
    "domain": "example.com"
  }
}
```

---

## Links & Support

- **Platform & API Keys:** [https://leviathanx.org](https://leviathanx.org)
- **API Documentation:** [https://leviathanx.org/docs#mcp](https://leviathanx.org/docs#mcp)
- **CLI Toolkit:** [LeviathanXCDN/leviathan-x-toolkit](https://github.com/LeviathanXCDN/leviathan-x-toolkit)
- **Organization:** [github.com/leviathanxorg](https://github.com/leviathanxorg)
