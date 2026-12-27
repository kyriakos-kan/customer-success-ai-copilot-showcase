# Customer Success AI Copilot (Showcase)

**A human-in-the-loop, multi-agent decision support system for B2B customer success.** It flags at-risk accounts, explains why they are at risk, recommends a next best action and drafts the outreach. A person approves every message.

> This repository is a showcase of the architecture and design decisions. The full source code is private. All data is synthetic. **A live walkthrough is available on request.**

![Overview page listing the top accounts by revenue at risk](screenshots/01-at-risk-accounts.png)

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

![Account page with warning signs, SHAP risk factors, recommended action and draft](screenshots/02-shap-explanation.png)

### 2. A person decides

The reviewer can edit the draft, then approve it, send it back or reject it. A reason is required for anything that is not approved.

![Review queue with an editable draft and Approve, Needs edit and Reject buttons](screenshots/03-human-review.png)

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
    UI["frontend<br/>Streamlit"] --> API["api<br/>FastAPI"]
    API --> PIPE["pipeline<br/>agents and ML"]
    PIPE --> DB[("db<br/>PostgreSQL")]
    PIPE --> VS[("vectorstore<br/>ChromaDB")]
```

## Technology

| Layer | Tools | Purpose |
|---|---|---|
| Machine learning | Python, gradient boosting | CLV regression and churn classification |
| Explainability | SHAP | Shows which factors drive each prediction |
| Segmentation | RFM analysis | Groups accounts by recency, frequency and value |
| Generative AI | Claude / Ollama, RAG with ChromaDB | Drafts outreach grounded in retrieved context |
| Application | FastAPI, Streamlit | API and review interface |
| Storage and deployment | PostgreSQL, Docker Compose | Persistence and reproducible setup |

## Model results on synthetic data

The churn model on its own, measured on held-out accounts:

![ROC-AUC 0.72, precision 52%, recall 40%, base churn rate 25%](screenshots/04-model-quality.png)

The full pipeline first requires at least two warning signs, then applies the model. On 500 held-out accounts:

![Share of accounts that churned: high risk 65%, medium 18%, low 19%, not flagged 22%](screenshots/05-flag-accuracy.png)

| | Model only | Full pipeline |
|---|---|---|
| High-risk accounts that churned (precision) | 52% | 65% |
| Churners flagged as high risk (recall) | 40% | 20% |

The extra filter gives the team a shorter, more reliable list, at the cost of missing more churners.

## Key design decisions

- **A human approves every message.** The system drafts and recommends, and the review step is recorded in an audit log.
- **Every risk flag comes with its reasons.** SHAP values show what drove a prediction, so a user can challenge it.
- **Actions come from an editable playbook.** Business users can change the recommended actions without retraining a model.
- **A control group is built in.** 20% of flagged accounts are held back at random, so that a future pilot could compare contacted and non-contacted customers fairly.

## Limitations and lessons learned

- **Synthetic data.** Results show that the approach works end to end. They are not evidence of business impact.
- **Data leakage in the churn model.** The first churn label overlapped with the model's own features. I redefined it as a composite risk score and added a churn-risk override flag. This reduces the problem but does not fully remove it.
- **Missed churners.** The full pipeline catches about 1 in 5 churners as high risk.
- **Only the high-risk tier is informative.** Medium- and low-risk flags churned no more often than accounts that were not flagged, so these tiers need rework.
- **Dominant feature.** Average order value carries a lot of weight in the predictions.
- **Playbook coverage.** The playbook has 22 entries and does not cover every situation.

## Author

**Kyriakos Kanaridis**, Customer Success and B2B export professional building applied AI for customer retention.

[GitHub](https://github.com/kyriakos-kan)

---

© 2026 Kyriakos Kanaridis. All rights reserved.
