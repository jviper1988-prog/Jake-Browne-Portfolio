# Jake Browne | AI-Assisted Software Development & Data Analytics

**Independent project · Browne Software Solutions · Data Science student, St. Petersburg College**

I build practical tools to solve business problems. My experience with invoice and work-order reconciliation in Oracle NetSuite inspired the Intelligent Invoice Auditor, an independent project combining data validation, financial analytics, automation, and software quality assurance.

## Featured project: Intelligent Invoice Auditor

A Python-based application that compares invoices with work orders, identifies discrepancies, assigns review priorities, and produces actionable reports.

![Synthetic audit results visualization](results-preview.png)

*Illustrative portfolio visualization of recorded synthetic benchmark results; not a screenshot of the commercial application.*

### What it does

- Validates invoice and work-order datasets before analysis.
- Flags duplicate invoices, missing work orders, customer mismatches, invalid amounts, overbilling and underbilling.
- Uses rule-based risk assessment and Isolation Forest anomaly detection to prioritize review.
- Provides an interactive dashboard, nine-sheet Excel reporting, CSV exports and SQLite audit history.

### Demonstrated results

Recorded development baseline (synthetic datasets, not real customer transactions):

| Metric | Result |
|---|---:|
| Automated tests passing | 566 |
| Largest benchmark dataset | 102,702 invoices |
| Financial precision equivalence comparisons | 1,511,020 |
| Observed precision mismatches | 0 |
| End-to-end median execution time | 47.06 s → 42.09 s |
| End-to-end execution time reduction | 10.57% |
| Large-scale average throughput | 2,429 invoices/sec |
| Rule-based audit component time reduction | 86.01% |
| Dashboard workspaces | 8 |
| Excel report worksheets | 9 |

These are documented historical development results. They are not production uptime, savings guarantees, or claims of independent financial certification.

### Example audit

Using 1,027 fictional invoices and 1,000 work orders:

| Finding | Result |
|---|---:|
| Flagged records | 380 |
| Clear records | 647 |
| Gross overbilling | $36,852 |
| Gross underbilling | $4,700 |
| Combined gross discrepancies | $41,552 |
| Machine-learning anomaly flags | 46 |

Flags indicate items needing investigation, not verified losses or fraud.

## How the system works

```mermaid
flowchart LR
    A[Invoice and work-order files] --> B[Validation and normalization]
    B --> C[Business rule checks]
    C --> D[Risk and anomaly analysis]
    D --> E[Financial summaries]
    E --> F[Dashboard and reports]
    E --> G[Audit history]
```

This diagram is a public, high-level overview rather than a description of the proprietary implementation.

## Explore a sample

- [Illustrative dashboard preview](results-preview.png)
- [Interactive miniature demonstration](demo.html) — download and open locally in a web browser. It uses newly created fictional records and does not execute the commercial auditor.
- [Example invoices](sample-invoices.csv) and [example work orders](sample-work-orders.csv) — small fictional examples created specifically for this showcase.
- [Testing and engineering notes](QUALITY.md)

## My contribution and technical stack

I identified the business problem, defined workflows and requirements, guided the development with AI coding assistants, reviewed audit results, investigated defects, directed iterations and verified changes through documented testing. I am continuing to build independent programming proficiency through coursework and hands-on projects.

**Technologies:** Python, pandas, NumPy, scikit-learn, Plotly, Streamlit, SQLite, SQL fundamentals, openpyxl, pytest, Git/GitHub, Visual Studio Code and AI-assisted development.

**Skills:** requirements gathering, data cleansing, reconciliation, data quality, anomaly detection, business intelligence, automated QA, regression testing, financial precision, root-cause analysis, performance optimization and technical documentation.

## Other experience

- **ATIS:** NetSuite customer and work-order records, invoice reconciliation, Zendesk support, scheduling and operational reporting.
- **Shopify catalog migration:** Migrated and checked 952 products for a family business, matching source records and correcting mismatched descriptions.
- **Education:** A.S. Data Science in progress (expected 2028), St. Petersburg College; A.S. Criminal Justice, 2020.

## Scope and privacy

This public repository is a case study and original sample demonstration. The private commercial repository, application source, customer data, credentials, licensing and payment implementation are not included. All example records in this repository are fictional.
