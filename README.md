# Customer Success AI Copilot (Showcase)

**A human-in-the-loop, multi-agent decision support system for B2B customer success.** It flags at-risk accounts, explains why they are at risk, recommends a next best action and drafts the outreach. A person approves every message.

> This repository is a showcase of the architecture and design decisions. The full source code is private. All data is synthetic. **A live walkthrough is available on request.**

![Overview page listing the top accounts by revenue at risk](01-at-risk-accounts.png)

## The problem

In B2B export sales, customers rarely announce that they are leaving. Orders shrink, reorders slow down, complaints build up, and the pattern is often noticed too late. Customer-facing teams spend their day on operations, with little time to look for early signals.

The copilot turns those signals into a short, explained list of accounts to act on.

## How it works

| Step | What happens | Who does it |
|---|---|---|
| **Watch** | Scans accounts and flags those at risk | Monitoring Agent |
| **Understand** | Predicts lifetime value and churn risk, and explains the drivers | Analyst Agent |
| **Recommend** | Selects a next best action and drafts the outreach | NBA playbook and Writer Agent |
| **Decide** | Reviews the draft and makes the final call | Human |

## Product tour

### 1. Why an account is at risk

Each flagged account shows its warning signs, the SHAP contribution of each risk factor, a recommended action and a draft message.

![Account page with warning signs, SHAP risk factors, recommended action and draft](02-shap-explanation.png)

### 2. A person decides

The reviewer can edit the draft, then approve it, send it back or reject it. A reason and an explanation are required for anything that is not approved.

![Review queue with an editable draft and Approve, Needs edit and Reject buttons](03-human-review.png)

### 3. The writer learns from each decision

Approved drafts become examples for the writer, and rejections become corrections. On the next cycle, a rejected account gets a new draft written with that feedback. An approved account is not contacted again.

## Architecture

```mermaid
flowchart TD
    DATA[("Synthetic B2B data<br/>PostgreSQL")] --> MON["Monitoring Agent<br/>flags at-risk accounts"]
    MON --> ANA["Analyst Agent<br/>CLV, churn, RFM, SHAP"]
    ANA --> NBA["Next best action<br/>editable playbook"]
    NBA --> WRI["Writer Agent<br/>LLM drafts outreach"]
    KB[("Knowledge base<br/>ChromaDB")] -->|RAG context| WRI
    WRI --> HUM{"Human review"}
    HUM --> LOG[("Audit log")]
```

## Services

The system runs as five Docker Compose services.

```mermaid
flowchart TD
    UI["frontend<br/>Streamlit review console"] --> API["api<br/>FastAPI"]
    API <--> DB[("db<br/>PostgreSQL")]
    PIPE["pipeline<br/>agents and ML, scheduled"] <--> DB
    PIPE <--> VS[("vectorstore<br/>ChromaDB")]
    MCP["MCP server<br/>optional, outside the stack"] -.-> API
```

- **Agents hand off through the database.** Each stage writes to PostgreSQL and the next one reads from it, so there is no message broker and any run can be replayed by its run ID.
- **Images stay small and separate.** The API image has no ML libraries, and the frontend image has no backend code.
- **The same agent code runs in two ways:** as the Docker stack, or as a single-process laptop demo that uses SQLite and in-memory search.

## MCP server

An MCP server exposes the copilot as eight tools, so an AI assistant such as Claude Desktop or GitHub Copilot agent mode can work with it directly.

| Stage | Tools |
|---|---|
| Monitoring | `list_at_risk_accounts` |
| Analyst | `get_account_profile`, `explain_churn_risk`, `recommend_next_best_action` |
| Writer | `get_writer_feedback`, `submit_draft_for_review` |
| Review and metrics | `list_drafts`, `get_copilot_metrics` |

The assistant can write a draft into the review queue, but it **cannot approve or send one**. The approval endpoint is deliberately not exposed as a tool.

## Guardrails

- **No context, no draft.** If nothing is retrieved for an account, the writer marks it as `insufficient_data` instead of inventing something.
- **Drafts must cite their sources.** An LLM draft that does not cite the retrieved documents, or cites them wrongly, is discarded.
- **Customer data stays separate.** Retrieval is always filtered by account.
- **Nothing is sent by the system.** Every draft waits for a person, and every decision is logged.
- **Data can stay on the machine.** The writer can use a local open model through Ollama instead of a cloud API, with the same guardrails. If the model is unavailable, it falls back to grounded templates.

## Technology

| Layer | Tools | Purpose |
|---|---|---|
| Machine learning | Python, gradient boosting | CLV regression and churn classification |
| Explainability | SHAP | Shows which factors drive each prediction |
| Segmentation | RFM analysis | Groups accounts by recency, frequency and value |
| Generative AI | Claude / Ollama, RAG with ChromaDB | Drafts outreach grounded in retrieved context |
| Integration | MCP | Lets AI assistants use the copilot as tools |
| Application | FastAPI, Streamlit | API and review interface |
| Storage and deployment | PostgreSQL, SQLite (demo), Docker Compose | Persistence and reproducible setup |

## Model results on synthetic data

The churn model on its own, measured on held-out accounts:

![ROC-AUC 0.72, precision 52%, recall 40%, base churn rate 25%](04-model-quality.png)

The full pipeline first requires at least two warning signs, then applies the model. On 500 held-out accounts:

![Share of accounts that churned: high risk 65%, medium 18%, low 19%, not flagged 22%](05-flag-accuracy.png)

| | Model only | Full pipeline |
|---|---|---|
| High-risk accounts that churned (precision) | 52% | 65% |
| Churners flagged as high risk (recall) | 40% | 20% |

The extra filter gives the team a shorter, more reliable list, at the cost of missing more churners.

## How a pilot would measure impact

The results above show whether the system flags the right accounts. They do not show whether outreach keeps customers. That needs a pilot with real outcomes, **which has not been run**.

The measurement is already built in. 20% of flagged accounts are held back at random as a control group, and retention is then compared:

```text
retention rate = customers who kept buying / customers with a known outcome
uplift         = retention rate (outreach group) - retention rate (control group)
```

**Illustrative example, not a result:**

| Group | Known outcome | Retained | Retention rate |
|---|---|---|---|
| Outreach (80%) | 240 | 197 | 82% |
| Control (20%) | 60 | 41 | 68% |
| **Uplift** | | | **+14 points** |

Two rules keep the comparison honest:

- **Compare everyone who was not held back, not only those contacted.** Reviewers choose which drafts to approve, so the contacted accounts are not a random group (intention-to-treat).
- **Report a margin of error.** With small groups, part of the difference can be chance.

## Key design decisions

- **A human approves every message.** The system drafts and recommends, and the review step is recorded in an audit log.
- **Every risk flag comes with its reasons.** SHAP values show what drove a prediction, so a user can challenge it.
- **Actions come from an editable playbook.** Business users can change the recommended actions without retraining a model.
- **A control group is built in.** 20% of flagged accounts are held back at random, so that a future pilot could measure the effect of outreach fairly.

## Limitations and lessons learned

- **Synthetic data.** Results show that the approach works end to end. They are not evidence of business impact.
- **Data leakage in the churn model.** The first churn label overlapped with the model's own features. I redefined it as a composite risk score and added a churn-risk override flag. This reduces the problem but does not fully remove it.
- **Small high-risk group.** The 65% is based on 40 high-risk accounts in the held-out set, so it carries a wide margin of error.
- **Missed churners.** The full pipeline catches about 1 in 5 churners as high risk.
- **Only the high-risk tier is informative.** Medium- and low-risk flags churned no more often than accounts that were not flagged, so these tiers need rework.
- **Dominant feature.** Average order value carries a lot of weight in the predictions.
- **Playbook coverage.** The playbook has 22 entries and does not cover every situation.

## Author

**Kyriakos Kanaridis**, Customer Success and B2B export professional building applied AI for customer retention.

[GitHub](https://github.com/kyriakos-kan)

---

© 2026 Kyriakos Kanaridis. All rights reserved.
