# Oncology Trial Marketplace

A community Claude plugin marketplace for oncology research and clinical-trial work.

## Install

**Claude Code**
```
/plugin marketplace add BalaRamanat3/oncology-trial-marketplace
/plugin install oncology-trial-toolkit@oncology-trial-marketplace
```

**Claude app** — download `oncology-trial-toolkit.plugin` from the Releases page and add it under plugins, or ask your organization admin to add this marketplace.

## Plugins

- [`oncology-trial-toolkit`](plugins/oncology-trial-toolkit) — Trial Decoder, oncology lines of therapy, cancer mutation/allele frequency.

## Contributing

Pull requests welcome. To add a skill:
1. Create `plugins/oncology-trial-toolkit/skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Cite sources for every figure and never invent NCT IDs, approvals or results.
3. Bump the version in `plugin.json` and `marketplace.json`.

To add a new plugin, put it under `plugins/` and add an entry to `.claude-plugin/marketplace.json`.

## Disclaimer

Research information only, not medical or investment advice.

## License

MIT
