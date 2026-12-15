# Oncology Trial Marketplace

A community Claude plugin marketplace for oncology research and clinical-trial work.

## Install

**Claude Code**
```
/plugin marketplace add BalaRamanat3/oncology-trial-marketplace
/plugin install oncology-trial-toolkit@oncology-trial-marketplace
```

To get updates automatically, run `/plugin`, open **Marketplaces**, select `oncology-trial-marketplace` and turn on auto-update.

**Claude app** — download `oncology-trial-toolkit.plugin` from the Releases page and add it under plugins, or ask your organization admin to add this marketplace.

## Plugins

- [`oncology-trial-toolkit`](plugins/oncology-trial-toolkit) — Trial Decoder, oncology lines of therapy, cancer mutation/allele frequency.

## Contributing

Pull requests welcome. To add a skill:
1. Create `plugins/oncology-trial-toolkit/skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Cite sources for every figure and never invent NCT IDs, approvals or results.
3. Bump the version in `plugin.json` and `marketplace.json` whenever any skill changes (1.0.x for fixes, 1.x.0 for new skills or features). An automatic check blocks changes to the skills that skip this.

To add a new plugin, put it under `plugins/` and add an entry to `.claude-plugin/marketplace.json`.

## Medical disclaimer

**For research and informational use only. Not medical advice.**

- This toolkit does not diagnose, treat or recommend treatment for any person. Do not use it to make decisions about an individual patient's care, including choosing therapies or enrolling in a trial.
- Patients should talk to their oncologist or care team about any treatment or clinical trial. Clinicians should rely on their own judgment, the current FDA label, NCCN or other applicable guidelines, and the trial's official record.
- Information comes from outside sources (ClinicalTrials.gov, ChEMBL, FDA records, published literature, public genomic cohorts) and from AI output, which can be incomplete, out of date or wrong. Trial status, approvals and guidelines change often; every output states its lookup date. Verify anything important against the primary source.
- Do not enter protected health information (PHI) or other identifiable patient data.
- Nothing here is investment advice.
- Provided "as is" under the MIT License, without warranty. This toolkit is an independent project and is not affiliated with or endorsed by Anthropic, the FDA, NCCN or any data provider.

## License

MIT
