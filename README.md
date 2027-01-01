# Medicare NPI & Provider Data MCP

**Verify US provider NPIs, and see what Medicare actually paid.**

A hosted remote MCP server (Streamable HTTP) with five read-only tools over public US federal data — CMS NPPES, Data.CMS.gov *Medicare Physician & Other Practitioners* (2020–2024), and NLM Clinical Tables (ICD-10-CM, HCPCS Level II).

> **Public CMS data lookup only. Not medical, coding, billing, or legal advice. Do not submit patient PHI.**

Publisher: **NPI Data Lab** · Server version `0.1.0`

---

## Hosted server — source code is not published here

- This repository is a **documentation and listing-metadata repository only** (README, client config, logo, manifest). It contains no server source code.
- The server itself is a **hosted remote MCP server** on MCPize: `https://medicare-npi-mcp.mcpize.run/mcp`. The server source code is **not published**, and no source license is offered.
- There is no npm or PyPI package, no `npx`/`uvx` stdio command, and no self-host path. Connect to it over Streamable HTTP.
- All five tools are read-only and use public CMS/NLM data only. No patient data, no PHI.

---

## Endpoint and authentication

| | |
|---|---|
| **Endpoint** | `https://medicare-npi-mcp.mcpize.run/mcp` |
| **Transport** | Streamable HTTP (MCP protocol version `2025-06-18`) |
| **Auth** | OAuth 2.1 via MCPize, or an MCPize API key as `Authorization: Bearer YOUR_MCPIZE_API_KEY` |
| **Health** | `https://medicare-npi-mcp.mcpize.run/health` → HTTP 200 |
| **Server version** | `0.1.0` |

An anonymous `POST /mcp` returns **HTTP 401** with the OAuth discovery header below. This is by design — an OAuth-capable MCP client reads `resource_metadata` and signs in through MCPize.

```http
POST https://medicare-npi-mcp.mcpize.run/mcp  ->  HTTP 401
WWW-Authenticate: Bearer realm="mcpize", scope="mcp:tools mcp:resources mcp:prompts",
  resource_metadata="https://mcpize.run/.well-known/oauth-protected-resource/medicare-npi-mcp"
```

`GET /health` returns HTTP 200 (`{"status":"healthy", ...}`).

---

## Tools (5, all read-only)

Every response includes `source`, `retrieved_at` and the disclaimer:

> Public CMS data lookup only. Not medical, coding, billing, or legal advice. Do not submit patient PHI.

| Tool | What it does | Key inputs |
|---|---|---|
| `lookup_npi_provider` | Full NPPES record by NPI, or search by name, organization, taxonomy, city, ZIP and state | `npi`, or `first_name` / `last_name` / `organization_name` / `taxonomy_description` + `state` / `city` / `postal_code`; `enumeration_type`; `limit` 1–200 (default 10); `skip` 0–1000 |
| `verify_billing_provider` | One call checks an NPI against your expectations: format, Luhn check digit, existence, active status, entity type, practice state, taxonomy (or name) | `npi` (required); `expected_state`, `expected_taxonomy`, `expected_name`, `expected_entity` |
| `search_taxonomy_providers` | Providers by state and specialty, city or ZIP; paginated | `state` (required) + at least one of `taxonomy_description`, `city`, `postal_code`; `enumeration_type`; `limit` 1–200 (default 25); `skip` 0–1000 |
| `lookup_medicare_provider_stats` | CMS Medicare Physician & Other Practitioners utilization and payment stats by NPI | `npi` (required); `year` 2020–2024 (default 2024) |
| `search_icd10_or_hcpcs` | ICD-10-CM and HCPCS Level II code search | `query` (required); `system` `auto` \| `icd10cm` \| `hcpcs`; `count` 1–50 (default 10); `offset` 0; `include_obsolete` false |

### `lookup_npi_provider`

Use a 10-digit NPI for an exact record, **or** search criteria (`last_name`, `first_name`, `organization_name`, `taxonomy_description` such as `"Internal Medicine"`, plus `state`, `city` or `postal_code`). `state` alone is rejected by NPPES. `limit` 1–200 (default 10), `skip` 0–1000 — one search reaches at most 1,200 records. Returns normalized records: status, entity type, display name, primary and all taxonomies (code, description, state, license, primary), location and mailing address, identifiers, enumeration dates, pagination.

```json
// lookup_npi_provider(npi="1003000126") -> providers[0] (trimmed)
{
  "npi": "1003000126",
  "entity_type": "individual",
  "status": "A",
  "status_label": "active",
  "is_active": true,
  "display_name": "ARDALAN ENKESHAFI, M.D.",
  "primary_taxonomy": { "code": "208M00000X", "description": "Hospitalist" },
  "location_address": { "city": "BETHESDA", "state": "MD", "postal_code": "20817-1841", "country_code": "US" },
  "dates": { "enumeration_date": "2007-08-31", "last_updated": "2026-11-17", "certification_date": "2026-11-17" }
}
```

### `verify_billing_provider`

One call checks NPI format, Luhn check digit, existence in NPPES, active status, entity type (individual / organization), practice-location state, taxonomy code (10-character, e.g. `207R00000X`) or taxonomy description, and name. Returns `verified` (true/false), `status` (`verified` \| `mismatch` \| `inactive` \| `not_found` \| `invalid_npi`), a per-check expected-vs-actual table, `checks_summary`, `warnings` for expectations you did not supply, and `risk_flags` (`STATE_MISMATCH`, `TAXONOMY_MISMATCH`, `NAME_MISMATCH`, `ENTITY_TYPE_MISMATCH`, `NPI_INACTIVE`, …).

An inactive NPPES record stops at `status: "inactive"` with `risk_flags: ["NPI_INACTIVE"]` instead of reporting misleading mismatches.

```json
// verify_billing_provider(npi="1003000126", expected_state="MD",
//   expected_taxonomy="208M00000X", expected_name="Ardalan Enkeshafi", expected_entity="individual")
{
  "ok": true,
  "verified": true,
  "status": "verified",
  "npi": "1003000126",
  "checks_summary": { "total": 8, "passed": 8, "failed": 0, "failed_names": [] },
  "risk_flags": [],
  "warnings": []
}
```

### `search_taxonomy_providers`

`state` is required plus at least one of `taxonomy_description` (e.g. `"Dentist"`, `"Internal Medicine"`), `city` or `postal_code`. `enumeration_type` optionally filters to `individual` (NPI-1) or `organization` (NPI-2).

```json
// search_taxonomy_providers(state="MD", taxonomy_description="Internal Medicine", city="BETHESDA", limit=5)
{
  "ok": true,
  "found": true,
  "result_count": 5,
  "returned": 5,
  "pagination": { "limit": 5, "skip": 0, "has_more": true, "next_skip": 5, "max_records_per_search": 1200 },
  "providers": [
    {
      "npi": "1942762604",
      "entity_type": "individual",
      "status_label": "active",
      "display_name": "Dr. ARSALAN ABBASI, MD",
      "primary_taxonomy": { "code": "207R00000X", "description": "Internal Medicine" },
      "location": { "city": "WESTMINSTER", "state": "MD", "postal_code": "21157-5726" }
    }
  ]
}
```

### `lookup_medicare_provider_stats`

CMS *Medicare Physician & Other Practitioners – by Provider* (Data.CMS.gov) for `year` 2020–2024; omit `year` for the latest (2024, dataset last updated `2026-05-21`). Returns beneficiaries, services, submitted charges, Medicare allowed and paid amounts, standardized amount, medical vs. drug split, beneficiary demographics and chronic-condition percentages, HCC risk score, and derived per-beneficiary / per-service ratios.

**When an NPI is not in that year's file, the response says `found: false` with hints — it never returns an invented zero.**

```json
// lookup_medicare_provider_stats(npi="1003000126") -> utilization (trimmed)
{
  "ok": true,
  "found": true,
  "dataset": { "year": 2024, "title": "Medicare Physician & Other Practitioners - by Provider : 2024-12-01", "last_updated": "2026-05-21" },
  "utilization": {
    "total": {
      "hcpc_codes": 15,
      "beneficiaries": 328,
      "services": 399,
      "submitted_charges_usd": 202783.88,
      "medicare_allowed_amount_usd": 46472.65,
      "medicare_payment_amount_usd": 35325.46
    },
    "derived": {
      "medicare_payment_per_beneficiary_usd": 107.7,
      "medicare_payment_per_service_usd": 88.53,
      "allowed_to_submitted_ratio": 0.2292
    }
  }
}
```

```json
// Not in the dataset -> found: false (never an invented zero)
{
  "ok": true,
  "found": false,
  "npi": "<10-digit NPI>",
  "dataset": { "year": 2024 },
  "message": "NPI <npi> is not present in the Medicare Physician & Other Practitioners - by Provider dataset for 2024.",
  "hints": [
    "The provider may not bill Original Medicare (fee-for-service), may have had all values suppressed for small counts, or may be new to Medicare.",
    "Try an earlier year, or confirm the NPI with lookup_npi_provider."
  ]
}
```

Scope: **Original Medicare fee-for-service Part B only** — not total practice revenue; Medicare Advantage is excluded; beneficiaries and beneficiaries' characteristics can be blank when CMS suppresses small counts. Submitted charges are billed amounts, usually far above what Medicare allows and pays. `derived` ratios are computed by this server and labeled as such.

### `search_icd10_or_hcpcs`

Search public-domain code sets: **ICD-10-CM** (CDC/NCHS via NLM Clinical Tables) and **HCPCS Level II** (CMS). `system`: `auto` (both), `icd10cm`, or `hcpcs`. `count` 1–50 (default 10), `offset` for pagination, `include_obsolete` (default false). Returns code, long/short description, dates, obsolete/NOC flags, totals and attribution.

**CPT (5-digit numeric codes, AMA copyright) and CDT (dental `D`-codes, ADA copyright) are refused by design** with a license explanation and no code content.

```json
// search_icd10_or_hcpcs(query="J1100", system="hcpcs") -> items[0]
{
  "code": "J1100",
  "description": "Injection, dexamethasone sodium phosphate, 1 mg",
  "system": "HCPCS Level II",
  "added_date": "19820101",
  "obsolete": false
}
```

```json
// search_icd10_or_hcpcs(query="99213") -> refused (CPT)
{
  "ok": true,
  "found": false,
  "items": [],
  "excluded": [
    { "system": "HCPCS Level I (CPT)", "reason": "CPT is copyrighted by the American Medical Association. ..." }
  ]
}
```

---

## CMS data quirks this server handles

The upstream federal APIs have behaviors that silently break naive wrappers. Field notes with measured payload sizes, error shapes and timings (2027-01-01) are published here:

**→ [CMS NPI API data quirks — field notes](https://medicare-npi-mcp-hub.pages.dev/quirks/)**

Highlights:

- **NPPES returns no total match count.** `result_count` is the size of this page, not the population. `has_more` is true when the page is full, `next_skip` gives the next offset, `max_records_per_search` is 1,200 (200 per page, `skip` up to 1,000).
- **Data.CMS.gov "no row" is an empty array `[]`.** The server maps that to `found: false` with hints instead of `medicare_payment_amount_usd: 0`, which a model would misread as "paid nothing".
- **`state` alone is rejected by NPPES.** `search_taxonomy_providers` requires a second criterion; `lookup_npi_provider` needs an NPI or a real search criterion.
- **Small counts are suppressed by CMS.** Beneficiary characteristics can be blank (`suppressed: true`); drug or medical-service values can be suppressed independently.
- **Deactivated NPPES records** are shown with only NPI, status and dates (`withheld`), following CMS guidance.
- **Error contract**: upstream failures never crash the tool; they return `{"ok": false, "error": {"code", "message", "source", "http_status"?}, "disclaimer", "retrieved_at"}` with codes such as `INVALID_NPI`, `INVALID_NPI_CHECKSUM`, `MISSING_SEARCH_CRITERIA`, `TAXONOMY_DESCRIPTION_REQUIRED`, `UNSUPPORTED_YEAR`, `QUERY_TOO_SHORT`, `UPSTREAM_TIMEOUT`.

---

## Client setup

Any MCP client that speaks Streamable HTTP works. With OAuth 2.1 the client discovers MCPize's authorization server from the `401` response; with an API key, pass it as a Bearer token. Replace `YOUR_MCPIZE_API_KEY` with a key from your MCPize account.

### Claude (web, Desktop, mobile)

Settings → Connectors → **Add custom connector** → URL:

```
https://medicare-npi-mcp.mcpize.run/mcp
```

Claude runs MCPize's OAuth 2.1 sign-in — no JSON needed.

### Claude Desktop (config file, API key via `mcp-remote`)

`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "medicare-npi-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://medicare-npi-mcp.mcpize.run/mcp",
        "--header",
        "Authorization: Bearer YOUR_MCPIZE_API_KEY"
      ]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http medicare-npi-mcp https://medicare-npi-mcp.mcpize.run/mcp \
  --header "Authorization: Bearer YOUR_MCPIZE_API_KEY"
```

### Cursor

`~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project). Drop the `headers` block to let Cursor try OAuth discovery from the `401` response:

```json
{
  "mcpServers": {
    "medicare-npi-mcp": {
      "url": "https://medicare-npi-mcp.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

### VS Code

`.vscode/mcp.json` (workspace) or **MCP: Open User Configuration**. The key is prompted once and kept by VS Code, not written into the file:

```json
{
  "inputs": [
    {
      "id": "mcpize-api-key",
      "type": "promptString",
      "description": "MCPize API key",
      "password": true
    }
  ],
  "servers": {
    "medicare-npi-mcp": {
      "type": "http",
      "url": "https://medicare-npi-mcp.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${input:mcpize-api-key}"
      }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`. Windsurf names the remote field `serverUrl`; refresh MCP servers from the Cascade panel after saving:

```json
{
  "mcpServers": {
    "medicare-npi-mcp": {
      "serverUrl": "https://medicare-npi-mcp.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

### Project `.mcp.json` (Claude Code project scope / auto-discovery)

The root `.mcp.json` in this repository carries the same entry:

```json
{
  "mcpServers": {
    "medicare-npi": {
      "type": "http",
      "url": "https://medicare-npi-mcp.mcpize.run/mcp"
    }
  }
}
```

### Try this prompt

```
Verify NPI 1487948030 against TX, taxonomy 207RA0001X, individual — and tell me
their 2024 Medicare beneficiaries and amount paid. If anything is missing, say so
instead of estimating.
```

---

## Official links

| Surface | Link |
|---|---|
| **Docs hub** | https://medicare-npi-mcp-hub.pages.dev/ |
| **Quirks guide** | https://medicare-npi-mcp-hub.pages.dev/quirks/ |
| **MCPize listing** | https://mcpize.com/mcp/medicare-npi-mcp |
| **Glama connector** | https://glama.ai/mcp/connectors/dev.pages.medicare-npi-mcp-hub/medicare-npi-mcp |
| **Official MCP Registry** | `dev.pages.medicare-npi-mcp-hub/medicare-npi-mcp` (status: active) |
| Server card | https://medicare-npi-mcp-hub.pages.dev/server-card.json |
| `.well-known/mcp.json` | https://medicare-npi-mcp-hub.pages.dev/.well-known/mcp.json |
| llms.txt | https://medicare-npi-mcp-hub.pages.dev/llms.txt |
| Health | https://medicare-npi-mcp.mcpize.run/health |

---

## What is in this repository

| File | Purpose |
|---|---|
| `README.md` | This document |
| `.mcp.json` | Root MCP client config (`medicare-npi`, Streamable HTTP) for auto-discovery |
| `lhm.plugin.json` | LobeHub marketplace plugin manifest |
| `logo-400.png` | 400×400 RGB PNG logo (NPI Data Lab) |
| `SUBMISSION-TEXTS.md` | Copy-ready listing texts for directory submissions (Korean working notes) |

---

## Scope, limits and disclaimer

- **Not a drop-in replacement for Anthropic's connector.** Anthropic publishes an official hosted NPI Registry connector inside Claude with no separate sign-in. This server adds `verify_billing_provider` (an expectation check in one call) and `lookup_medicare_provider_stats` (2020–2024 Medicare FFS payment stats by NPI).
- Verification is **against NPPES only**. It does not check state licensure, Medicare enrollment, OIG LEIE/SAM exclusions, or claims history. An NPI record is not proof of licensure or credentialing.
- Medicare stats are **Original Medicare fee-for-service Part B only**. Not total revenue; Medicare Advantage excluded; small counts may be suppressed.
- **CPT and CDT are not included**, by license. Only ICD-10-CM and HCPCS Level II are searchable.
- NPPES search is fuzzy. A city search can return nearby cities or organizations; name the exact constraint in your prompt rather than assuming the first row.
- **Public CMS data only. Do not submit patient PHI. Not medical, coding, billing, or legal advice.**
- Free community server on MCPize today; usage is being watched and a paid tier may be decided later.
- Data comes from public federal sources and can change as CMS refreshes its files.

**Not affiliated with CMS, HHS, NLM, NCHS, Anthropic, or MCPize.**

---

**Maintainer:** NPI Data Lab · Questions or corrections: open an issue in this repository.
