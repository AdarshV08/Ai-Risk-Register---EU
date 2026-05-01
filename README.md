# 🛡️ AI Risk Register — EU AI Act Compliance Framework

> A structured, portfolio-grade AI Risk Register built against **Regulation (EU) 2024/1689** (the EU AI Act).  
> Covers 12 AI systems across 4 risk tiers, 6 Annex III categories, and the full Article 9 risk management lifecycle.

---

## 📌 Project Overview

This project demonstrates practical AI governance capability by building a complete **AI Risk Register** aligned with the EU AI Act — the world's first comprehensive legal framework for artificial intelligence, fully applicable from **2 August 2026**.

The register catalogues real-world AI use cases (CV screening, credit scoring, facial recognition, medical diagnosis, and more), classifies each under the EU AI Act risk framework, scores their likelihood and impact, documents mitigations, and tracks compliance status across the AI lifecycle.

It is intended to show what an AI Risk Manager actually *produces* — not just theoretical knowledge of governance frameworks, but the artefacts that make governance real.

---

## 📂 Repository Contents

| File | Description |
|------|-------------|
| `AI_Risk_Register.xlsx` | Interactive Excel workbook — 5 sheets with risk register, heat map, dashboard charts, and Annex III guide |
| `AI_Risk_Register.docx` | Word document — full narrative report with methodology, coloured tables, risk matrix, and compliance timeline |
| `README.md` | This file |

---

## 🇪🇺 EU AI Act — Framework Summary

The **EU AI Act (Regulation EU 2024/1689)** classifies all AI systems into four risk tiers:

| Tier | Description | Examples | Obligation |
|------|-------------|----------|------------|
| ⛔ **Unacceptable** | Banned outright | Real-time biometric ID in public spaces, social scoring | Decommission immediately |
| 🔶 **High** | Heavily regulated | CV screening, credit scoring, medical AI, border control | Full Art.9–15 compliance required |
| 🔷 **Limited** | Transparency only | Customer chatbots, deepfakes | Disclose AI to users |
| 🟢 **Minimal** | No mandatory rules | Spam filters, recommendations | Voluntary codes of conduct |

### Compliance Timeline

```
Feb 2025 ──── Prohibited AI practices effective (Art.5)
Aug 2025 ──── GPAI model obligations apply (Art.51–55)
Aug 2026 ──── Full EU AI Act application — HIGH-RISK deadline ⚠️
Aug 2027 ──── Legacy systems on market before Aug 2026 must comply
```

---

## 📊 What's in the Excel Workbook

### Sheet 1 — 📋 Cover
- Dark-themed landing page with live KPI cards (total systems, high risk count, active count)
- Risk tier colour legend and project metadata

### Sheet 2 — 📊 Risk Register
- **12 AI systems** catalogued with full detail
- Columns: ID · System Name · Use Case · Department · EU AI Act Tier · Annex III Category · Likelihood · Impact · Risk Score (auto-calculated) · Risk Level · Primary Risk · Mitigations · Residual Risk · Owner · Review Date · Status
- Conditional formatting: green → amber → red gradient on risk scores
- Data bars on Likelihood and Impact columns
- Auto-filter and freeze panes for easy navigation

### Sheet 3 — 🔥 Risk Matrix
- Full 5×5 Likelihood × Impact heat map
- Each cell shows the risk score AND which system IDs fall in that zone
- System index legend with tier colour coding

### Sheet 4 — 📈 Dashboard
- 6 KPI stat cards at the top
- **4 charts**: systems by EU AI Act tier (column), status breakdown (pie), risk score per system (horizontal bar), systems by department (pie)

### Sheet 5 — 📘 Annex III Guide
- All 8 Annex III high-risk categories with examples, obligations, and which register entries apply
- EU AI Act compliance timeline table

---

## 📄 What's in the Word Document

The Word report provides the narrative layer on top of the data — written for a senior leadership or regulatory audience.

| Section | Content |
|---------|---------|
| Cover | Title page with KPI stats table |
| §1 What Is an AI Risk Register? | Definition, Article 9 obligations, governance rationale |
| §2 EU AI Act Tier Framework | Colour-coded tier table with examples and obligations |
| §3 Risk Scoring Methodology | Formula, 5×5 matrix visualised as a table, score thresholds |
| §4 Risk Register — All Systems | Full 12-system summary table with tier, score, status, primary risk |
| §5 Mitigation Detail | Deep-dive mitigation tables for the 5 highest-risk systems |
| §6 Annex III Categories | All 8 high-risk domains with examples and obligations |
| §7 Compliance Timeline | Phase-by-phase EU AI Act rollout dates |
| §8 Lifecycle Management | Draft → Pilot → Active → Under Review → Decommission |
| §9 How to Use This | Adaptation guide for real organisations |

---

## 🗂️ Systems Catalogued

| ID | System | Tier | Score | Status |
|----|--------|------|-------|--------|
| AR-001 | CV / Résumé Screening Tool | 🔶 High | 16 | Active |
| AR-002 | Customer Service Chatbot | 🔷 Limited | 4 | Active |
| AR-003 | Credit Risk Scoring Model | 🔶 High | 20 | Under Review |
| AR-004 | Product Recommendation Engine | 🟢 Minimal | 1 | Active |
| AR-005 | Real-Time Facial Recognition | ⛔ Unacceptable | 25 | **Decommission** |
| AR-006 | Medical Diagnosis Assistant | 🔶 High | 15 | Active |
| AR-007 | Predictive Maintenance AI | 🔶 High | 12 | Active |
| AR-008 | Fraud Detection Filter | 🟢 Minimal | 4 | Active |
| AR-009 | Student Assessment AI | 🔶 High | 12 | Pilot |
| AR-010 | Insurance Risk Profiler | 🔶 High | 16 | Under Review |
| AR-011 | Border Control Risk Assessment | 🔶 High | 25 | Under Review |
| AR-012 | Employee Monitoring AI | 🔶 High | 12 | Draft |

> **AR-005 is flagged as a prohibited system** under Article 5 of the EU AI Act (effective February 2025). It constitutes real-time remote biometric identification in a publicly accessible space and must be decommissioned immediately.

---

## 📐 Risk Scoring Methodology

```
Risk Score = Likelihood (1–5) × Impact (1–5)

Score Thresholds:
  1–6    🟢  Low      — Monitor; annual review
  7–12   🟡  Medium   — Implement controls; quarterly review
  13–18  🔴  High     — Escalate to senior leadership
  19–25  💀  Critical — Immediate action required
```

**Residual Risk** is assessed after mitigations are applied. The gap between inherent risk score and residual risk score indicates the effectiveness of controls in place.

---

## 🔑 Key EU AI Act Articles Referenced

| Article | Topic |
|---------|-------|
| Art. 5 | Prohibited AI practices |
| Art. 9 | Risk management system for high-risk AI |
| Art. 10 | Data governance requirements |
| Art. 13 | Transparency and provision of information |
| Art. 14 | Human oversight |
| Art. 15 | Accuracy, robustness, and cybersecurity |
| Art. 22 | GDPR right to explanation (cross-reference) |
| Art. 51–55 | General-Purpose AI model obligations |
| Annex III | List of high-risk AI system categories |

---

## 🧠 Skills Demonstrated

- **AI Governance** — Article 9 risk management lifecycle, Annex III classification, prohibited practice identification
- **Risk Management** — Likelihood × Impact scoring, residual risk assessment, mitigation design
- **Regulatory Knowledge** — EU AI Act tier framework, compliance timelines, GDPR cross-reference (Art.22, Art.88)
- **Data Analytics** — Risk heat map visualisation, dashboard design, conditional formatting, chart design
- **Documentation** — Executive-level reporting, narrative framing of technical risk, structured methodology

---

## 🚀 How to Use

### Open the Excel Workbook
1. Download `AI_Risk_Register.xlsx`
2. Open in Microsoft Excel (or Google Sheets — note: some conditional formatting may differ)
3. Start on the **📋 Cover** sheet
4. Navigate to **📊 Risk Register** to see all 12 systems with filtering
5. Use **📈 Dashboard** to see the executive summary charts

### Open the Word Report
1. Download `AI_Risk_Register.docx`
2. Open in Microsoft Word
3. Use the navigation pane (View → Navigation Pane) to jump between sections
4. The document is print-ready at A4 size

### Adapt for a Real Organisation
1. Replace sample entries in the Risk Register sheet with your organisation's actual AI systems
2. Reassign owners to real roles
3. Update review dates to align with your governance calendar
4. Add your organisation's logo to the Word document header
5. Schedule quarterly reviews for all High and Unacceptable tier systems

---

## 📚 References & Further Reading

- [EU AI Act Full Text — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689)
- [European AI Office](https://digital-strategy.ec.europa.eu/en/policies/ai-office)
- [EU AI Act Annex III — High-Risk AI Categories](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689#anx_III)
- [NIST AI Risk Management Framework](https://airc.nist.gov/Home) — US complement to EU AI Act
- [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) — AI Management System Standard
- [ICO AI Guidance (UK)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/)

---

## 👤 Author

Built as a portfolio project demonstrating AI risk management capability for an **AI Risk Manager** role application.

**Methodology aligned with:**
- Regulation (EU) 2024/1689 — EU AI Act
- ISO 31000 — Risk Management Guidelines
- NIST AI RMF — Govern, Map, Measure, Manage

---

> *This register is a portfolio demonstration. For production use, engage your legal, compliance, and data protection teams to validate classifications and mitigations against your specific organisational context and jurisdiction.*
