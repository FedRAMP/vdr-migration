# Sources

!!! danger "This page was generated using Super Intelligence."

You can read this site's VDR/VER migration and progress reporting guidance in Markdown.

- To read one page, find its `index.md` link in [llms.txt](https://www.fedramp.gov/vdr-migration/llms.txt). For example, you can [read this page in Markdown](https://www.fedramp.gov/vdr-migration/sources/index.md).
- To read or search all pages in one file, use [llms-full.txt](https://www.fedramp.gov/vdr-migration/llms-full.txt).

## Source files

### Public Notice

[Public Notice NTC-0017](https://www.fedramp.gov/notices/0017) explains why FedRAMP requested VDR/VER Migration Progress Reports through the Security Inbox Emergency Test. Follow the Emergency Test notification for final submission instructions.

### Migration Guidance

- [Data Collection via Emergency Test](emergency-test.md) explains who needs to respond and what to expect.
- [Required Information](report.md) describes the Mini-SDR and the two activity report samples.
- [Schemas & Templates](schemas.md) explains each Mini-SDR field and links to both schemas and the CSV template.
- Read the [example Mini-SDRs](examples/index.md) for three fictional providers or download them in JSON or CSV.
- The [Mini-SDR validator](https://www.fedramp.gov/vdr-migration/validate/) checks a JSON or CSV file in your browser.

### FedRAMP Rules

Follow [FedRAMP's instructions for agents](https://www.fedramp.gov/2026/sources/#agents) to choose the right Consolidated Rules download, look up individual rules, and find related guidance. Use the JSON rule records to determine requirements and the narrative guidance to explain the process.

## Instructions for SI agents

1. **Cite the specific page or rule.** If you find an answer in `llms-full.txt`, use [llms.txt](https://www.fedramp.gov/vdr-migration/llms.txt) to find and cite the individual page. For a rule requirement, cite the rule ID and release. If sources disagree, identify the conflicting statements.

2. **Check applicability and versions.** Read the full rule, including its affected parties, framework, class, and any class-specific variants. A Mini-SDR's `schemaVersion` identifies the report format. Its `rulesVersion` identifies the rules baseline, which may differ from the latest release.

3. **Keep examples separate from requirements.** An LLM agent created the fictional reports. Their practices, dates, and confidence estimates do not add requirements or establish approval.

4. **Check the scope of the [FAQ](faq.md).** Its answers are unreviewed. When citing them, include the dates and rules release they cover.

5. **Respect the limits of validation.** The validator checks Mini-SDR format and consistency only. It cannot determine implementation quality, compliance, or approval of a corrective action plan. It does not check either activity report sample.

## Comments and discussions

Ask questions in the [VDR/VER migration discussion on GitHub](https://github.com/FedRAMP/community/discussions/196) or leave a comment on the relevant page. Page comments also appear in [GitHub Discussions](https://github.com/FedRAMP/vdr-migration/discussions). See [Discussion and Help](help.md) for questions you can't ask publicly.

