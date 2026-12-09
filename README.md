<div align="center">

# Agentic Cost Forecasting — Construction Cost & Contract Intelligence

**XGBoost + LightGBM trade-package cost forecasting with SHAP auditability, CPWD DSR 2023 rates, Rate Vault v2, and RAG4CM contract analysis.**

<p>
  <img src="https://img.shields.io/badge/Domain-Construction_Cost_Consultancy-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Phases_1%E2%80%933_Active-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `agentic-cost-forecasting`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `agentic-cost-forecasting-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Quantity surveyors and construction cost consultants face silent budget overruns from volatile trade rates, buried EPC contract penalty clauses, and unverified BIM model revisions between tender stages.

### The Solution
**Agentic Cost Forecasting** combines three containerized pillars: an **XGBoost + LightGBM** trade-package forecasting ensemble with **SHAP** auditability, **Rate Vault v2** covering real **CPWD DSR 2023** rates across all six trades, and **RAG4CM** + **BIM GlobalId-exact revision intelligence** wired into an Evidence Graph.

### Key Capabilities
- **Predictive Analytics Engine**: XGBoost + LightGBM trade-package forecasts fused with WPI and labor indices plus SHAP explanations for quantity surveyors.
- **Rate Vault v2 & Revision Intelligence**: Append-only versioned CPWD DSR 2023 rates across all six trades and BIM GlobalId-exact revision diffs.
- **RAG4CM & Evidence Graph**: OCR + structured EPC contract retrieval wired into auditable findings reports.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Rate Coverage** | `All 6 CPWD DSR 2023 trades` | Earthworks, Concrete, MEP, Facade, Finishes, and Structural |
| **Architecture Pillars** | `3 integrated engines` | Predictive ML (SHAP) · Rate Vault v2 · RAG4CM & Evidence Graph |
| **BIM Diff Precision** | `GlobalId-exact (Phase 3)` | Tracks exact element additions/deletions/quantity shifts across revisions |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Data["EPC Contracts + BIM Revisions + CPWD DSR 2023"] --> Vault["Rate Vault v2 & GlobalId Diff"]
  Data --> ML["XGBoost / LightGBM + SHAP Forecast"]
  Data --> RAG["RAG4CM Contract Retrieval"]
  Vault --> Graph["Evidence Graph & Audit Report"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Docs as EPC Contracts + BIM IFC + Macro Signals
  participant Vault as Rate Vault v2 (CPWD DSR 2023)
  participant ML as XGBoost / LightGBM + SHAP
  participant RAG as RAG4CM + Evidence Graph
  Docs->>Vault: Match trade items to versioned DSR rates
  Docs->>ML: Forecast package cost deviations + SHAP
  Docs->>RAG: Extract contract clauses & GlobalId diffs
  RAG-->>Docs: Produce surveyor-auditable findings report
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Ingested: Contracts, BIM Revisions & Macro Indices
  Ingested --> Priced: Rate Vault v2 Lookup (6 Trades)
  Priced --> Forecasted: ML Ensemble + SHAP Attribution
  Forecasted --> Audited: Evidence Graph & Findings Report
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Predictive ML Engine** | XGBoost + LightGBM + SHAP | Fuses trade-package history with macroeconomic WPI/labor indices. |
| **Rate Vault v2** | Append-Only Versioning | Auditable historical CPWD DSR 2023 rate snapshots across all six trades. |
| **RAG4CM & Evidence Graph** | EPC Contracts + Findings | OCR + `RecursiveCharacterTextSplitter` feeding traceable cost findings. |
| **Revision Intelligence** | BIM GlobalId Diff | Pinpoints exact element changes driving cost variance. |

### Technology Stack
`Python` `XGBoost` `LightGBM` `SHAP` `RAG4CM` `CPWD DSR 2023` `Docker` `CI`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Phase 1 Rate Vault v2 (All 6 CPWD Trades)** | `Completed` | Append-only versioned rate store covering every core trade. |
| **Phase 2 Evidence Graph & Phase 3 BIM GlobalId Diff** | `Completed` | Findings table wiring and GlobalId-exact revision diffing. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Published public architecture and roadmap portal; commercial forecasting models and rate vault code stay private.

### Phases 1–3 (Rate Vault, Evidence Graph, Revision Diff) (2026-08-20)
- Shipped Rate Vault v2 across all six CPWD trades, Evidence Graph findings table, and GlobalId-exact revision intelligence.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Why use SHAP on cost forecasts?</strong></summary>

Quantity surveyors must defend contingency and escalation figures in audits—SHAP reveals the exact macro and trade drivers.

</details>

<details>
<summary><strong>Where is the private codebase?</strong></summary>

Maintained privately in `agentic-cost-forecasting-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

