# VDR/VER Migration Resources

The [VDR/VER Migration Resources site](https://www.fedramp.gov/vdr-migration/) helps cloud services migrate to FedRAMP's Vulnerability Detection and Response (VDR) and Vulnerability Evaluation and Reporting (VER) rules and prepare progress reports for [Public Notice NTC-0017](https://www.fedramp.gov/notices/0017).

## Published guidance and rules

Start with [llms.txt](https://www.fedramp.gov/vdr-migration/llms.txt) for links to individual Markdown pages such as [report/index.md](https://www.fedramp.gov/vdr-migration/report/index.md). Search [llms-full.txt](https://www.fedramp.gov/vdr-migration/llms-full.txt) for the combined guidance. The [fictional example reports](https://www.fedramp.gov/vdr-migration/examples/) are available separately.

Use the [FedRAMP source guide](https://www.fedramp.gov/2026/sources/) to select [machine-readable rules](https://www.fedramp.gov/2026/sources/rules/) for 20x Classes A–C or Rev5 Classes B–D. For narrative guidance, browse the [Consolidated Rules index](https://www.fedramp.gov/2026/llms.txt) or search the [full text](https://www.fedramp.gov/2026/llms-full.txt).

The [Mini-SDR schemas](content/schemas.md) and validator support `schemaVersion` `0.2.0` with `rulesVersion` `2026.11.02.01`, `CR26.v33`, or `CR26.v34`. Use one rules version per report.

## Local development

Contributors can review [site history](https://github.com/FedRAMP/vdr-migration/commits/main/), [report downloads](https://github.com/FedRAMP/vdr-migration/tree/main/overrides/assets), and the [validator source](https://github.com/FedRAMP/vdr-migration/blob/main/overrides/javascripts/validate.js). Use [FedRAMP/rules](https://github.com/FedRAMP/rules) for upstream commits, schema source, and release history.

Run either Zensical command from the repository root.

```sh
zensical serve  # Preview locally
zensical build  # Build into html/
```

Run the validator tests with Node.js.

```sh
node --test tests/validator.test.cjs
```

Contributors and AI agents should read [AGENTS.md](AGENTS.md) for source guidance, repository structure, and maintenance checks.
