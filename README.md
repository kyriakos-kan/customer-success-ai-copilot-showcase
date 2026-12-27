# Customer Success AI Copilot (Showcase)

**A human-in-the-loop, multi-agent decision support system for B2B customer success.** It flags at-risk accounts, explains why they are at risk, recommends a next best action and drafts the outreach. A person approves every message.

> This repository is a showcase of the architecture and design decisions. The full source code is private. All data is synthetic. **A live walkthrough is available on request.**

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
flowchart LR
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

## Key design decisions

- **A human approves every message.** The system drafts and recommends, and the review step is recorded in an audit log.
- **Every risk flag comes with its reasons.** SHAP values show what drove a prediction, so a user can challenge it.
- **Actions come from an editable playbook.** Business users can change the recommended actions without retraining a model.

## Limitations and lessons learned

- **Synthetic data.** Results show that the approach works end to end. They are not evidence of business impact.
- **Data leakage in the churn model.** The first churn label overlapped with the model's own features. I redefined it as a composite risk score and added a churn-risk override flag. This reduces the problem but does not fully remove it.
- **Dominant feature.** Average order value carries a lot of weight in the predictions.
- **Playbook coverage.** The playbook has 22 entries and does not cover every situation.

## Author

**Kyriakos Kanaridis**, Customer Success and B2B export professional building applied AI for customer retention.

[GitHub](https://github.com/kyriakos-kan)

---

© 2026 Kyriakos Kanaridis. All rights reserved.
