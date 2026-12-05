---
name: cancer-mutation-prevalence
description: Reports how often a gene or specific allele (e.g. KRAS G12C, PIK3CA H1047R, EGFR L858R) is mutated across cancers, or which mutations dominate one cancer, with cohort sources. Use for "how common is", "mutation frequency", "prevalence of X in Y cancer", "which cancers carry".
---

# Cancer Mutation Prevalence

Answer mutation-frequency questions with numbers tied to a named cohort.

## 1. Scope

- **Gene across cancers** — frequency per cancer type, and allele breakdown for hotspot genes.
- **Cancer across genes** — top altered genes in one cancer, noting cancers driven mainly by wild-type biology, amplification, fusions or copy loss rather than point mutation.
- **Allele level** — when asked, break a gene down by specific alleles (e.g. KRAS G12C / G12D / G12V / G13D / Q61H) with each allele's share per cancer.

## 2. Sources, in order of preference

1. **cBioPortal** studies (TCGA PanCancer Atlas, MSK-IMPACT, AACR Project GENIE) via web search/fetch of cBioPortal pages or published summaries.
2. **Published literature** via SciSpace or PubMed connectors: large sequencing cohorts and pan-cancer analyses.
3. **COSMIC / OncoKB** public pages for allele-level context and actionability.

Always record: cohort name, sample count (n), sample type (primary vs metastatic), and whether frequency is per patient or per sample.

## 3. Reconcile

- Frequencies differ between primary (TCGA) and metastatic/clinical (MSK, GENIE) cohorts — show both when they differ meaningfully.
- Distinguish mutation, amplification, fusion and deletion; do not add them together unless the user asks for "altered".
- Note ethnicity-driven differences where documented (e.g. EGFR in East Asian NSCLC).

## 4. Output

Table: Cancer | Gene / allele | Frequency (%) | Cohort | n | Alteration type

Follow with 2–3 sentences on clinical relevance (approved targeted drugs, if any) and a **Sources** list. State the lookup date.

## Guardrails

- Never produce a percentage without a named source. If none is found, say "not found".
- Research information only.
