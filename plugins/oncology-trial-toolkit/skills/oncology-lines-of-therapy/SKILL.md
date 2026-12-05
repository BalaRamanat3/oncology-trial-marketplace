---
name: oncology-lines-of-therapy
description: Maps US-approved standard of care by line of therapy (1L, 2L, 3L, 4L+) for a cancer and biomarker, flagging practice-changing Phase 3 data. Use for "what is 2L SOC in EGFR NSCLC", "lines of therapy for", "treatment sequence for", "what's approved after progression on".
---

# Oncology Lines of Therapy

Build a line-of-therapy map for one cancer (optionally one biomarker or mutation subgroup) from US FDA approvals and published pivotal trials.

## 1. Scope the question

- Identify cancer type, stage/setting (metastatic, locally advanced, adjuvant, neoadjuvant, maintenance), and biomarker (e.g. EGFR exon 19 del, HER2-low, MSI-H, KRAS G12C, BRCA).
- If no biomarker is given, cover the major biomarker-defined subgroups in separate rows.
- If the setting is unclear, default to metastatic/advanced and say so.

## 2. Gather evidence (run independent calls in parallel)

1. **FDA labels** (Arca FDA connector, openFDA, or Drugs@FDA via web search): every US-approved drug for the indication, with the exact labeled line ("after prior platinum", "previously treated with", "first-line") and approval date. The label wording defines the line; never infer it.
2. **Pivotal trials** (ClinicalTrials.gov connector): Phase 3 trials supporting each approval — NCT ID, comparator, primary endpoint.
3. **Published results** (SciSpace or PubMed connector): primary endpoint results (HR, median OS/PFS, ORR) for each pivotal trial.
4. **Recent practice-changing data**: Phase 3 results from the last ~18 months (ASCO, ESMO, ASH, AACR, SABCS, WCLC, ESMO GI, EORTC-NCI-AACR and disease-specific meetings) that are not yet on the label. Use web search for conference abstracts. Label these clearly as "data, not yet approved".

## 3. Assign lines

- Place each regimen in 1L, 2L, 3L or 4L+ using label language.
- Where several options exist in one line, list all and note what drives choice (biomarker, prior therapy, PD-L1 level, fitness).
- Mark the comparator used in the pivotal trial — this is usually the prior SOC.
- Note NCCN category only if a public source states it; NCCN guidelines are the clinical authority and require their own access. Do not quote NCCN text.

## 4. Output

**Lines of Therapy — <cancer> <biomarker> (<setting>), as of <date>**

Table: Line | Regimen | Biomarker requirement | Approval year | Pivotal trial (NCT) | Key result vs comparator

Then:
- **What's changing** — practice-changing Phase 3 data not yet on label, with expected FDA action if known.
- **Gaps** — lines with no approved option or where only chemotherapy remains.
- **Sources** — FDA label links, ClinicalTrials.gov links, paper links.

## Guardrails

- Research information, not treatment advice. State that treating oncologists and current NCCN guidelines determine care.
- Never invent approvals, dates, hazard ratios or NCT IDs. If a figure is not found, write "not found".
- Approvals change often; always state the lookup date.
