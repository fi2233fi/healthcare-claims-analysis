# Healthcare Claims Data Quality Analysis

Python and Power BI analysis of 202,000+ Medicare fee-for-service claims 
identifying reconciliation failures, payment errors, and data quality 
issues across providers, procedures, and geography.

---

## Background

In revenue cycle management, bad data doesn't just create reporting 
problems — it costs money. Duplicate submissions, miscoded providers, 
and unreconciled payments translate directly to lost or delayed revenue. 
This project was built to surface those issues systematically before 
they become write-offs, using real Medicare claims data as the foundation.

---

## What the data shows

| Metric | Finding |
|--------|---------|
| Total claims analyzed | 202,000+ |
| Reconciliation failures | $10.6B |
| Identified payment errors | $3.2M |
| Error types flagged | Duplicates, miscodes, mismatches |
| Data sources reconciled | Billed vs paid across providers |

**$10.6B in claims could not be reconciled**
Billed amounts and payment records failed to match at a scale that 
points to systemic data integrity issues, not isolated billing mistakes. 
At this volume, the problem lives in the workflow, not the individual claim.

**$3.2M in actionable payment errors identified**
Overpayments, underpayments, and duplicate submissions were flagged 
and categorized by remediation type. The categorization matters because 
overpayments require refunds, underpayments require appeals, and 
duplicates require workflow correction — three different operational 
responses to what looks like one problem on the surface.

**Error rates cluster by state and procedure code**
Certain states and CPT codes showed disproportionate error rates 
compared to the national average. This kind of geographic and 
procedural concentration suggests the issue is not random data 
noise but specific billing workflows that need targeted review.

---

## Dashboard

See `healthcare claims data quality analysis.pdf` for the full 
Power BI dashboard and findings.

---

## Files

- `healthcare claims data quality analysis.pdf` — dashboard export

---

## Tools

Python, Pandas, Power BI

Claims data pulled and cleaned in Python, reconciliation logic 
built in Pandas, findings visualized in Power BI.

---

*The same data quality and reconciliation logic applied here transfers 
directly to any high-volume billing environment — insurance, 
government programs, or multi-payer provider networks.*
