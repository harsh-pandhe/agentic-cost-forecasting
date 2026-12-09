<div align="center">

# Agentic Cost Forecasting — Construction Cost & Contract Intelligence

**XGBoost + LightGBM trade-package cost forecasting with SHAP auditability, CPWD DSR 2023 rates, Rate Vault v2, and RAG4CM contract analysis.**

<p>
  <img src="https://img.shields.io/badge/Status-Phases_1%E2%80%933_Active-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `agentic-cost-forecasting`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `agentic-cost-forecasting-core`.

## Overview

Agentic Cost Forecasting: predictive construction cost forecasting (XGBoost/LightGBM + SHAP), versioned CPWD DSR 2023 Rate Vault, Evidence Graph, and EPC contract RAG. Public docs & updates.

## Key Capabilities

- **Predictive Analytics Engine**: XGBoost + LightGBM trade-package forecasts fused with WPI and labor indices plus SHAP explanations for quantity surveyors.
- **Rate Vault v2 & Revision Intelligence**: Append-only versioned CPWD DSR 2023 rates across all six trades and BIM GlobalId-exact revision diffs.
- **RAG4CM & Evidence Graph**: OCR + structured EPC contract retrieval wired into auditable findings reports.

## High-Level Architecture

```mermaid
flowchart LR
  Data["EPC Contracts + BIM Revisions + CPWD DSR 2023"] --> Vault["Rate Vault v2 & GlobalId Diff"]
  Data --> ML["XGBoost / LightGBM + SHAP Forecast"]
  Data --> RAG["RAG4CM Contract Retrieval"]
  Vault --> Graph["Evidence Graph & Audit Report"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `XGBoost` |
| `LightGBM` |
| `SHAP` |
| `RAG4CM` |
| `CPWD DSR 2023` |
| `Docker` |
| `CI` |

## Latest Updates

### Phases 1–3 (Rate Vault, Evidence Graph, Revision Diff) (2026-08-20)
- Shipped Rate Vault v2 across all six CPWD trades, Evidence Graph findings table, and GlobalId-exact revision intelligence.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
