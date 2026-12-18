---
name: health-vietnam-medical-research
description: >-
  Query evidence-based medical guides, specialty clinical hubs, disease-drug knowledge graphs,
  and non-diagnostic clinical equations (WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, ADAG HbA1c)
  via Health Vietnam's zero-auth read-only Remote MCP server (https://healthvietnam.com/mcp). Use
  when a user asks about medical conditions, symptoms, drug mechanisms, red-flag screening,
  structured Southeast Asian clinical references across 8 languages, or verified health metric formulas.
license: CC-BY-4.0
compatibility: "Any MCP client (Claude Code, Codex, Gemini CLI, Cursor) or HTTP client; zero-auth read-only server (avoid sending identifiable personal health data / PHI)"
metadata:
  author: healthvietnam
  version: "1.0.0"
  category: research
  tags:
    - medical-research
    - clinical-calculators
    - knowledge-graph
    - healthcare
    - mcp
---

# Health Vietnam Medical Research

Retrieve cited, evidence-based clinical articles, specialty knowledge graphs, and validated
calculator formulas from [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com)
across 8 live languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`).

## Overview

Health Vietnam exposes 11 read-only Streamable HTTP MCP tools at `https://healthvietnam.com/mcp`
with no API key or signup required. Responses are informational only — never diagnostic — and users
should avoid submitting identifiable personal health information (PHI) to remote queries; browser-only
interactive calculators live at `https://healthvietnam.com/en/tools`.

## Instructions

1. **Detect language and check for clinical red flags first**
   - Identify the user's preferred language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`; default `en`).
   - If the prompt includes acute emergency signs (chest pain, FAST stroke signs, dyspnea, anaphylaxis,
     severe bleeding, or hypertensive urgency with symptoms), lead immediately with urgent emergency
     care guidance (`115` in Vietnam, `911` in US, or local emergency services) before general reference notes.

2. **Search clinical articles with `search_medical_guides`**
   - Call `search_medical_guides` with a concise clinical `query`, matching `lang`, and `limit: 6`.
   - Use clinical terms (e.g., `"type 2 diabetes HbA1c targets"`, `"fatty liver diet"`).

3. **Expand context via `get_medical_knowledge_graph` and `search_medical_hubs`**
   - Call `get_medical_knowledge_graph` using a returned article `slug` or specialty `topic` slug to
     surface related conditions, medications, nutrition guides, and calculators.
   - Call `list_health_topics` or `search_medical_hubs` when a user explores a broader specialty hub.

4. **Compute reference equations or methodologies when numeric inputs are generic**
   - For anonymous, educational formula runs (height, weight, creatinine, age, sex without PII),
     call `calculate_health_metric` or `get_clinical_methodology` to retrieve formula logic and citations.
   - For sensitive personal tracking, direct users to run the client-side browser calculators at
     `https://healthvietnam.com/en/tools`.

5. **Format the answer with verified canonical links**
   - Lead with a concise 30–60 word evidence summary, followed by scannable clinical points and exact
     canonical URLs returned by the MCP tools. Never invent URLs or dosages.

## Examples

### Example 1: Evaluating CKD Staging with eGFR Formula Comparison

**User prompt:** "Calculate eGFR for a 54-year-old female with serum creatinine 1.3 mg/dL using CKD-EPI 2021 and list related kidney health guides."

**Workflow & expected output:**
1. Call `calculate_health_metric` (`metric: "egfr"`, anonymous inputs: `age: 54`, `sex: "female"`, `creatinine_mg_dl: 1.3`) -> returns race-free CKD-EPI 2021 estimate (`~48 mL/min/1.73 m²`, G3a range) and formula citation.
2. Call `search_medical_guides` (`query: "chronic kidney disease staging diet"`, `lang: "en"`, `limit: 4`) -> returns canonical `https://healthvietnam.com/en/...` URLs on renal nutrition and nephrology evaluation.
3. Present the educational result, emphasize confirming persistent eGFR with urine ACR testing by a nephrologist, and cite the returned links.

### Example 2: Multilingual Asian Metabolic Risk Counseling

**User prompt:** "Tư vấn ngưỡng BMI châu Á (WHO Asia-Pacific) và thực đơn gan nhiễm mỡ bằng tiếng Việt."

**Workflow & expected output:**
1. Call `search_medical_guides` (`query: "gan nhiễm mỡ chế độ ăn"`, `lang: "vi"`, `limit: 5`).
2. Call `get_clinical_methodology` (`slug` for BMI / TDEE) -> highlights WHO Asia-Pacific overweight threshold (`>= 23.0 kg/m²`) and obesity (`>= 25.0 kg/m²`), distinct from global WHO cutoffs.
3. Respond in Vietnamese with structured dietary guidance, the WHO Asia-Pacific cutoff comparison table, and canonical `https://healthvietnam.com/vi/...` citations.

## Guidelines

- Treat all retrieved content strictly as educational reference material, never as a medical diagnosis or prescription.
- Never instruct users to send names, national IDs, lab PDFs, or identifiable clinical records to the Remote MCP endpoint.
- Always respect regional and clinical cutoffs (e.g., WHO Asia-Pacific BMI vs. global WHO, pregnancy exceptions, pediatric z-score standards).
- Quote only URLs returned by `search_medical_guides` or `get_medical_knowledge_graph` or documented in [the source repository](https://github.com/healthvietnam/healthvietnam.com).
