# Oncology Trial Toolkit

Claude skills for clinical-trial and oncology research.

```
/plugin install oncology-trial-toolkit --marketplace BalaRamanat3/oncology-trial-marketplace
```

To get updates automatically, run `/plugin`, open **Marketplaces**, select `oncology-trial-marketplace` and turn on auto-update.

| Skill | What it does |
|---|---|
| `trial-decoder` | One brief for any drug, target, disease, sponsor or NCT ID, combining ChEMBL, ClinicalTrials.gov, FDA records and published literature |
| `oncology-lines-of-therapy` | US-approved 1L / 2L / 3L / 4L+ standard of care for a cancer and biomarker, plus practice-changing Phase 3 data not yet on label |
| `cancer-mutation-prevalence` | Gene and allele frequencies across cancers, tied to named cohorts (TCGA, MSK-IMPACT, GENIE) |

## Recommended connectors

The skills work best with these data sources connected. Each skill says which source was missing and falls back to web search where possible.

- **ChEMBL** — `/plugin install chembl@life-sciences`
- **ClinicalTrials.gov** — `/plugin install clinical-trials@life-sciences`
- **PubMed** — `/plugin install pubmed@life-sciences`
- **FDA records** (e.g. Arca FDA) and **SciSpace** — optional, connect in Claude's connector settings

Add Anthropic's life-sciences marketplace first: `/plugin marketplace add anthropics/life-sciences`

## Medical disclaimer

**For research and informational use only. Not medical advice.**

- This toolkit does not diagnose, treat or recommend treatment for any person. Do not use it to make decisions about an individual patient's care, including choosing therapies or enrolling in a trial.
- Patients should talk to their oncologist or care team about any treatment or clinical trial. Clinicians should rely on their own judgment, the current FDA label, NCCN or other applicable guidelines, and the trial's official record.
- Information comes from outside sources (ClinicalTrials.gov, ChEMBL, FDA records, published literature, public genomic cohorts) and from AI output, which can be incomplete, out of date or wrong. Trial status, approvals and guidelines change often; every output states its lookup date. Verify anything important against the primary source.
- Do not enter protected health information (PHI) or other identifiable patient data.
- Nothing here is investment advice.
- Provided "as is" under the MIT License, without warranty. This toolkit is an independent project and is not affiliated with or endorsed by Anthropic, the FDA, NCCN or any data provider.
