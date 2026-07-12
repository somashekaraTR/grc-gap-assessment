# NordCloud GRC Gap Assessment & Risk Register

A complete, fresher-friendly GRC (Governance, Risk & Compliance) portfolio project simulating a real ISO 27001 / GDPR gap assessment engagement for a fictional German SaaS company.

**Built for:** Werkstudent / entry-level GRC, Compliance Analyst, and IT Auditor roles in the German/EU market.

## Scenario

**NordCloud Project Solutions GmbH** is a fictional 30-person B2B SaaS startup based in Berlin, hosting a project management platform on AWS (Frankfurt). It has never undergone a formal security or compliance assessment. This project simulates the first GRC gap assessment engagement: identifying risks, scoring them, mapping current practice against ISO/IEC 27001:2022 Annex A, and producing audit-ready deliverables.

## What's included

| File | Description |
|---|---|
| `NordCloud_GRC_Workbook.xlsx` | Core working file: Asset Inventory, Risk Register (20 risks, likelihood x impact scoring), full ISO 27001:2022 Annex A Gap Analysis (all 93 controls), Remediation Roadmap, and an auto-calculated Summary Dashboard with charts |
| `Statement_of_Applicability_NordCloud.docx` | The auditor-facing SoA document — applicability, status, and justification for all 93 Annex A controls |
| `Executive_Summary_NordCloud.docx` | A leadership-facing summary translating technical findings into business risk and recommended actions |

## Methodology

1. **Asset inventory** — catalogued 15 information assets (infrastructure, data stores, SaaS tools, physical premises) with CIA (Confidentiality/Integrity/Availability) priority ratings.
2. **Risk identification & scoring** — 20 realistic risks identified across access control, vendor management, business continuity, and data governance, each scored by Likelihood (1–5) x Impact (1–5) with automatic risk-level classification (Low/Medium/High/Critical).
3. **Control gap analysis** — every one of the 93 ISO/IEC 27001:2022 Annex A controls assessed as Implemented / Partial / Missing / Not Applicable, with evidence notes and priority ratings, cross-referenced to specific risks.
4. **Statement of Applicability** — the formal audit deliverable documenting applicability and justification per control, structured the way an ISO 27001 lead auditor would expect to see it.
5. **Remediation roadmap** — 20 prioritized actions sequenced across four quarters, split into Quick Wins / Foundational / Maturity tiers, each mapped to the control(s) and risk(s) it closes.
6. **Executive summary** — a one-page leadership briefing translating the technical assessment into business risk language and a clear recommendation.

## Key findings (assessment snapshot)

- 93 Annex A controls assessed: **11 Implemented, 38 Partial, 42 Missing, 2 N/A**
- 20 risks identified, **9 rated High or Critical**
- Top risks: no MFA on production cloud accounts, shared admin credentials, no incident response plan, untested backups, no documented business continuity plan
- GDPR exposure: missing Data Processing Agreements with sub-processors, no formal data retention policy, no Records of Processing Activities (Art. 30)

## Frameworks referenced

- ISO/IEC 27001:2022 (Annex A controls)
- GDPR / DSGVO (Articles 5, 24, 28, 30, 32, 33/34)
- BSI IT-Grundschutz (referenced as the German-market equivalent framework)

## Why this project

GRC roles, especially at entry level, require demonstrating the ability to translate a security framework into a practical risk register, a defensible gap analysis, and a business-readable summary — not just listing controls. This project produces the actual artifact set a junior GRC analyst would be asked to deliver in their first 90 days: a risk register, a Statement of Applicability, and an executive summary.

## Disclaimer

NordCloud Project Solutions GmbH is a fictional company created for portfolio demonstration purposes. All data, risks, and findings are illustrative and not based on any real organization.
