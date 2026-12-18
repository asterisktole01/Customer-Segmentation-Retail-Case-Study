# PLAN.md — Level-up Roadmap (DRAFT for owner review)

> No implementation has started. Each phase needs gate approval per `AGENTS.md`.

## Goal
Turn the RFM case study into a **Business Analyst + AI Engineering** showcase: users can **talk to the data** and **update the data**, with governance and measured impact. Aligned to a BI Analyst role (Power BI/DAX/Power Query, Databricks, Python, data quality, monthly KPI pipeline, documentation).

## Decisions already made
| Area | Decision |
|---|---|
| Warehouse | Databricks Free Edition (Delta, Unity Catalog), existing medallion kept |
| BI | Power BI over Gold; DAX measures + Power Query steps documented |
| App | Streamlit: Chat · Upload & Validate · KPI Dashboard · Pipeline Runs |
| LLM | Gemini API, text-to-SQL on Gold only, via a SQL guard |
| Sources | HubSpot Free CRM + Airtable Free, via CSV first; live API in Phase 6 |
| Impact | Measured only (refresh time, DQ issues caught, eval accuracy, latency) |
| Talk to dashboard | **Primary:** Streamlit page = embedded Power BI report + chat panel; Gemini writes DAX from semantic-model metadata (no row data), run via Power BI REST `executeQueries`. **Fallback (public demo):** mirror visuals + text-to-SQL on Gold. Licence: Power BI Pro/trial available. |
| DAX guard | `EVALUATE`-only, no DMV/write calls, row limit, timeout, logged; reuses existing measures where possible |

## Target architecture
```mermaid
flowchart LR
  A[HubSpot / Airtable / dunnhumby CSV] --> B[Upload & Validate]
  B -->|DQ gate| C{Pass?}
  C -->|No| Q[Quarantine + report]
  C -->|Yes| D[Bronze]
  D --> E[Silver] --> F[Gold: RFM + KPIs]
  F --> G[Power BI]
  F --> H[Guarded text-to-SQL - Gemini]
  H --> I[Streamlit Chat]
  B --> L[(Run log)]
  L --> J[Ops & Impact page]
```

## Phases
Each phase: Plan (G1) → Design (G2) → small steps (G3) → Exit (G5).

### Phase 0 — Foundations (no data changes)
- Repo layout (`src/`, `tests/`, `docs/`, `sql/`, `app/`), `pyproject`, `ruff`, `pytest`, `.env.example`, `.gitignore` review.
- **Accept:** lint + empty test suite pass in CI.

### Phase 1 — Pipeline hardening
- Move notebook logic into tested modules; SQL into versioned files.
- Data-quality framework: rules (not-null, uniqueness, ranges, referential, freshness), pass/quarantine output.
- Run log table (run_id, source, rows in/out/quarantined, status, duration).
- **Accept:** reproducible run on dunnhumby; DQ report generated; re-run is idempotent.

### Phase 2 — Update the data (ingestion)
- Source adapters + column-mapping config for HubSpot contacts/deals and Airtable exports (small synthetic sample files in `data_samples/`, no real PII).
- Upload → validate → quarantine → upsert to Bronze/Silver → refresh Gold RFM and KPIs.
- **Accept:** 2 sample CSVs load; a bad file is rejected with reasons; Gold refreshed; audit entry written.

### Phase 3 — Talk to the data
- Semantic layer: Gold table/column descriptions + business glossary (Champion, At Risk…).
- Text-to-SQL agent with guard (SELECT-only, allow-list, LIMIT, timeout, read-only creds, PII masking).
- Eval set of 30 questions with expected SQL/answers.
- **Accept:** guard blocks all injection test cases; eval accuracy recorded honestly (target set after baseline).

### Phase 4 — Streamlit app (dashboard + AI side by side)
- Layout: report on the left, chat on the right. Answer = explanation + generated DAX/SQL + small table/chart + data freshness.
- DAX agent: semantic-model metadata + glossary → DAX → guard → `executeQueries`. Needs Entra app registration (G4 approval for tokens/network).
- Fallback mode toggles to text-to-SQL when Power BI isn't reachable.
- Eval set scored on both DAX and SQL correctness.
- Four tabs; show generated SQL, chart, and data freshness with each answer.
- **Accept:** end-to-end demo: upload CSV → refresh → ask a question about new data.

### Phase 5 — Power BI & impact reporting
- Semantic model (star schema), DAX measures, RFM page, **Ops & Impact** page from run log and eval results.
- **Accept:** `.pbix` plus screenshots; every impact figure traceable to a logged run.

### Phase 6 — Governance, CI, polish (optional live APIs)
- Docs: architecture, data dictionary, DQ rules, security, monitoring, runbook, scalability.
- GitHub Actions (lint, test, SQL-guard tests); optional HubSpot/Airtable API sync; demo video/GIF; final README.
- **Accept:** a new reader can set up from docs alone.

## Deliverable → Outcome mapping
| Expected outcome | Delivered by |
|---|---|
| Integrated technology ecosystem | HubSpot/Airtable → Databricks → Power BI → Gemini/Streamlit |
| Governance & documentation | Phase 6 docs, DQ rules, SQL guard, run log, CI |
| Performance reporting | Phase 5 Ops & Impact dashboard with measured metrics |

## Risks
- Databricks Free Edition limits (compute/connectors) → verify the SQL connector works before Phase 3.
- Gemini free-tier quotas → cache and rate-limit; keep eval small.
- LLM SQL errors/injection → guard plus eval plus reviewer agent.
- Dunnhumby has no real CRM link → synthetic HubSpot/Airtable samples mapped to `household_key`; state this clearly.
- Power BI Desktop is Windows-only; publishing may need a licence (screenshots as fallback).

## Open questions for owner
1. Is `.pbix` to be committed, or screenshots/docs only?
2. Is a public live demo wanted (Streamlit Cloud), or local/Docker only?
3. Is a commit/PR workflow on GitHub desired?
