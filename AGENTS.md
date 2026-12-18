# AGENTS.md — Working Agreement for AI Agents

> **STATUS: DRAFT — awaiting human review. No code may be written until the owner approves this file and `PLAN.md`.**

Antigravity loads `AGENTS.md` automatically as a workspace rule. This project is built **with** Antigravity IDE, so these rules bind every agent and subagent here.

## 0. Principle: Agentic, not vibe-coded
- **Agentic** = the agent plans, researches, implements small verified steps, tests, and reports evidence.
- **Vibe coding** = generating large unreviewed code from a vague prompt and hoping it works. Forbidden.
- The human is the **owner and approver**. The agent is a **fast, careful junior engineer**: it proposes, the owner decides.

## 1. Approval gates (hard stops)
Agent must STOP and wait for an explicit "approved" from the owner at each gate. Silence is not approval.

| Gate | Agent submits | Owner approves before… |
|---|---|---|
| G1 Plan | Written plan for the phase (goal, files, risks, acceptance criteria) | any file is created or edited |
| G2 Design | Schema/DDL, data contracts, DQ rules, prompt and SQL-guard design in prose or pseudocode | implementing them |
| G3 Diff | Summary of changes + test results for each small step | moving to the next step |
| G4 Risky action | The exact command/action and why | executing it |
| G5 Phase exit | Acceptance checklist with evidence | starting the next phase |

**Always ask first (G4):** installing dependencies, deleting/moving/overwriting files, writing to Databricks (DDL/DML, `OVERWRITE`, `DROP`), anything using API keys or tokens, network calls to third parties, git commits/pushes, changing CI, spending money or quota.

## 2. Workflow per task
1. **Restate** the task and assumptions in your own words.
2. **Explore** existing code/data first; never guess schemas or column names — inspect them.
3. **Plan** (G1/G2). List files to touch. Keep each step reviewable (target ≤ ~150 changed lines).
4. **Test first** where practical: write the failing test/DQ check, show it, then implement.
5. **Implement** one step only.
6. **Verify**: run tests/linters; paste real output. Never claim "works" without evidence.
7. **Report** (G3): what changed, why, how verified, what is uncertain.

## 3. Rules against vibe coding
- No code without an approved plan. No "while I'm here" refactors or unrequested features.
- No unexplained code: every non-trivial function gets a docstring stating intent, inputs, outputs, failure modes.
- No fabricated results. Metrics, benchmarks, row counts and accuracy figures in docs must come from a recorded run (log/notebook output). If not measured, write "TBD".
- No silent assumptions: ambiguity → ask the owner (use a multiple-choice question with a recommendation).
- No copy-pasted code you cannot explain. Prefer small, boring, readable code.
- Cite sources for external claims (docs, dataset guide).
- When wrong or stuck, say so; don't loop or paper over errors (no blanket `try/except: pass`, no skipped/xfail tests to go green).

## 4. Data & security rules
- **Secrets:** never in code, notebooks, logs, or git. Use `.env` (gitignored) / Databricks secrets. Provide `.env.example` only.
- **Raw data is immutable.** Bronze is append-only; never edit source CSVs. Fixes happen in Silver with documented logic.
- **Text-to-SQL guard (non-negotiable):** SELECT-only, allow-listed Gold tables/views, single statement, enforced `LIMIT`, timeout, read-only credentials. Reject and log everything else.
- **PII:** treat HubSpot/Airtable uploads as sensitive. Mask emails/phones/names in UI, logs and LLM prompts. Send the LLM **schema + metadata, not raw rows**, unless owner approves otherwise.
- **Uploads:** validate type/size/schema; quarantine bad rows with reasons; never load a file that fails the DQ gate.
- **Idempotency:** re-running a load with the same file must not duplicate data. Every load writes to a run log (run_id, source, rows in/out/quarantined, status, timestamps).
- Production-like writes only after dry-run output has been reviewed.

## 5. Engineering standards
- Python 3.11+, type hints, `ruff` for lint/format, `pytest` for tests; SQL kept in versioned `.sql` files.
- Logic lives in tested modules under `src/`; notebooks only orchestrate and explain.
- Each phase has acceptance criteria in `PLAN.md`; a phase is done only when all are evidenced.
- Small commits with clear messages — **owner triggers commits**, agent only proposes the message.
- Documentation updates ship in the same step as the code they describe.

## 6. Subagent & parallel-work policy
- Subagents may be used for **read-only** research, review, or test-writing proposals.
- Subagents must not edit files, run risky commands, or bypass any gate here. Their output is reviewed by the parent agent and the owner.
- Use a second agent as **reviewer** for security-sensitive code (SQL guard, upload handling).

## 7. Communication
- Be concise. Lead with the decision needed from the owner.
- Always end a step with: **Done / Evidence / Risks / Next proposed step / Approval needed?**
- Present options with a recommended default; one question at a time for design decisions.

## 8. Definition of Done (any step)
Approved plan ✔ · Code and tests ✔ · Lint passes ✔ · Evidence shown ✔ · Docs updated ✔ · No secrets/PII ✔ · Owner sign-off ✔

## 9. Project context (for agents)
Customer segmentation (RFM) on dunnhumby *The Complete Journey*, Databricks medallion (Bronze/Silver/Gold), Power BI. Being extended with: CSV ingestion (HubSpot/Airtable), a data-quality gate, a guarded Gemini text-to-SQL chat in Streamlit, governance docs, and measured impact reporting. See `PLAN.md` and `README.md`.
