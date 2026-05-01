# PMS-Clobazam (Clobazam 10mg) Lennox-Gastaut Syndrome — SPC Analytics
**Employer:** Pharmascience Canada | **Role:** Healthcare IT / Data Analytics
**Product:** PMS-Clobazam (Clobazam 10mg tablets) — benzodiazepine antiepileptic for adjunctive treatment of Lennox-Gastaut syndrome (LGS) seizures

## Business Context
PMS-Clobazam is Pharmascience's generic clobazam product indicated as adjunctive therapy for seizures associated with Lennox-Gastaut syndrome (LGS), a severe pediatric-onset epilepsy characterized by multiple seizure types and intellectual disability. Pharmascience Inc. is a leading Canadian generic pharmaceutical company with a broad CNS and neurology portfolio. Monitoring active LGS patient volumes and seizure reduction response rates (≥50% reduction in tonic-atonic seizure frequency vs baseline) enables Pharmascience's analytics team to track generic penetration, compassionate access program performance, and clinical outcomes across pediatric neurology and epilepsy clinic networks.

## Analytic Approach
Applied SPC using an XmR chart for active LGS patient counts and a p-chart for seizure reduction response rates across 24 months.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21

**p-Chart — LGS Seizure Reduction Rate:**
- Baseline proportion: p̄ = 0.724 (72.4% seizure responders), n = 100 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- Month 4 patient volume surge correlates with Health Canada clobazam LGS adjunctive indication, CADTH review, and ILAE/CEN epilepsy guideline endorsement of clobazam as an adjunctive option for LGS with broad-spectrum antiseizure activity
- Month 13 volume drop reflects COVID pediatric neurology clinic closures, LGS seizure monitoring deferrals, and caregiver EEG assessment access barriers
- Month 21 recovery driven by post-COVID pediatric epilepsy management catchup, continued rare disease patient support program engagement, and neurology clinic re-opening
- Seizure reduction response OOC events guide Pharmascience MSL outreach to pediatric neurology centers with performance below LCL
- SPC monitoring converts pediatric epilepsy outcomes data into actionable intelligence for Pharmascience's specialty generics commercial team

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 274
