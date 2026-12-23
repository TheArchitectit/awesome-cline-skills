---
name: health-vietnam-clinical-tools
description: Access Health Vietnam's 60 validated clinical calculators, 52 health quiz methodologies, 134,700+ Vietnam medical & BHYT facilities, and 8-language evidence-based guides via zero-auth Remote MCP in Cline. Use with use_skill when computing clinical scores, checking methodology citations, or looking up Vietnam healthcare facilities under Zero-PHI educational constraints.
---

# Health Vietnam Clinical Tools (Cline)

Load with `use_skill` from `.cline/skills/health-vietnam-clinical-tools/` when a user asks for clinical risk scores, evidence-based health quiz methodologies, lab reference context, or Vietnam medical & BHYT facility lookup via the zero-auth Remote MCP server (`https://healthvietnam.com/mcp`).

> **Educational Reference & Zero-PHI Boundary:** Outputs are educational and reference-only, not clinical diagnoses or prescriptions. Never transmit patient names, national IDs, phone numbers, or identifiable health records in MCP payloads.

## When to Use This Skill

- Computing any of 60 stateless clinical calculators (`calculate_health_metric`, `recommend_clinical_tools`, `get_clinical_methodology`)
- Inspecting 52 evidence-based health quiz methodologies across 28 specialties (`get_health_quiz_methodology`)
- Searching 134,700+ Vietnam hospitals, clinics, and BHYT facilities (`search_medical_directory`)
- Retrieving multilingual health guides across 8 MCP languages (`search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`)

## Setup in Cline

Add the remote Streamable HTTP MCP server in Cline (`https://healthvietnam.com/mcp` — zero API key, zero signup):

```bash
cline mcp add health-vietnam --url https://healthvietnam.com/mcp
```

Discovery manifest: `https://healthvietnam.com/.well-known/mcp.json`
Source & companion documentation: `https://github.com/healthvietnam/healthvietnam.com`

## Instructions

### Step 1: Discover and Validate Parameters

1. Call `recommend_clinical_tools` or `search_medical_guides` first to identify the canonical calculator slug and supported units.
2. Call `get_clinical_methodology` when citing primary formulas, cutoff thresholds, or clinical limitations.

### Step 2: Execute Stateless Calculation and Cite Canonical HTML URLs

1. Pass only de-identified numerical inputs (e.g., age, creatinine, weight, lab values) to `calculate_health_metric`.
2. Always include an explicit **User-Agent** header when scripting HTTP/JSON-RPC calls from automation scripts so edge anti-bot rules do not block bare requests.
3. Cite the returned canonical HTML URL on `https://healthvietnam.com` (never `.md` endpoints).

### Step 3: Error Handling & Edge Cases

- **HTTP 403 on scripted requests:** Ensure an explicit `User-Agent` header is set, send `Accept: application/json, text/event-stream`, and keep request rates gentle (public fair-use rate limit).
- **Unknown calculator slug or missing unit:** Call `recommend_clinical_tools` with the clinical concept to fetch valid parameter names before retrying `calculate_health_metric`.
- **Facility query returns broad matches:** Filter `search_medical_directory` by province/city or facility type (`benh-vien`, `phong-kham`, `nha-thuoc`).

## Examples

### Example 1: Renal Function (CKD-EPI 2021) + Methodology Citation

1. Query `recommend_clinical_tools` with `query: "eGFR CKD-EPI creatinine"` to confirm slug `ckd-epi-egfr`.
2. Call `calculate_health_metric` with `{ "tool": "ckd-epi-egfr", "inputs": { "age": 54, "sex": "male", "creatinine_mg_dl": 1.3 } }`.
3. Cite the canonical methodology URL (`https://healthvietnam.com/en/tools/methodology`) alongside the educational disclaimer.

### Example 2: Vietnam BHYT Facility & Emergency Lookup

1. Call `search_medical_directory` with `{ "query": "Cho Ray", "province": "Ho Chi Minh City" }`.
2. Return verified facility address, level, BHYT registration status, and canonical directory URL from the MCP response.
