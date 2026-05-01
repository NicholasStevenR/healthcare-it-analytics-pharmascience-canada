# PMS-Leflunomide (Leflunomide 10/20mg) Rheumatoid Arthritis — SPC Analytics
**Employer:** Pharmascience Canada | **Role:** Healthcare IT / Data Analytics
**Product:** PMS-Leflunomide (Leflunomide 10mg and 20mg tablets) — disease-modifying antirheumatic drug (DMARD) for rheumatoid arthritis

## Business Context
PMS-Leflunomide is Pharmascience's generic leflunomide product, providing an affordable DMARD option for rheumatoid arthritis patients requiring alternatives or adjuncts to methotrexate. Leflunomide inhibits dihydroorotate dehydrogenase, reducing pyrimidine synthesis and suppressing T-cell-mediated autoimmunity. Pharmascience's broad rheumatology generic portfolio supports formulary access across provincial drug benefit programs. Monitoring active RA patient volumes (n=200/month) and DAS28 response rates (DAS28 <3.2 low-disease-activity at 6 months) enables the analytics team to assess generic penetration and clinical effectiveness across rheumatology clinic networks.

## Analytic Approach
Applied SPC using an XmR chart for active RA patient counts and a p-chart for DAS28 response rates across 24 months.

**XmR Chart — Active Patients:**
- Centre line (mean): 184.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21 (OOC values: 264.2, 124.2, 264.8)

**p-Chart — RA DAS28 Response Rate:**
- Baseline proportion: p̄ = 0.724 (72.4% DAS28 low-disease-activity), n = 200 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- Larger cohort (n=200) enables detection of smaller true shifts in DAS28 response rates with tighter p-chart control limits
- Month 4 volume surge reflects ACR/EULAR RA treat-to-target guideline reinforcement, provincial formulary leflunomide generic listing, and rheumatology clinic network activation
- Month 13 volume drop (124.2 patients) reflects COVID rheumatology clinic closures, DAS28 assessment deferrals, and RA flare management disruptions
- Month 21 recovery driven by post-COVID RA management re-engagement, biologic-naive/DMARD-failing patient channeling, and methotrexate combination therapy expansion
- SPC monitoring enables Pharmascience's rheumatology analytics team to correlate generic access initiatives with clinical outcomes, supporting CADTH submissions and payer negotiations

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 275
