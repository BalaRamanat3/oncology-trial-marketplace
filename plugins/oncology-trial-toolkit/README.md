# Oncology Trial Toolkit

Claude skills for clinical-trial and oncology research.

```
/plugin install oncology-trial-toolkit --marketplace BalaRamanat3/oncology-trial-marketplace
```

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

## Disclaimer

These skills return research information, not medical advice. Trial status, approvals and guidelines change; every output states its lookup date. Verify anything clinically important against primary sources and current NCCN guidelines.
