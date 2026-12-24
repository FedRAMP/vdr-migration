---
description: "Find VDR/VER migration guidance in Markdown, select FedRAMP rules by certification type and class, and check supported Mini-SDR rules versions."
---

# Sources

!!! danger "This page was generated using Super Intelligence."

!!! info "For web and SI agents"

    Start with [llms.txt](https://www.fedramp.gov/vdr-migration/llms.txt). It groups the migration guidance by topic and links to each page's published Markdown, such as [sources/index.md](https://www.fedramp.gov/vdr-migration/sources/index.md).

    Search [llms-full.txt](https://www.fedramp.gov/vdr-migration/llms-full.txt) for guidance across topics. Its Optional section includes the [index of fictional examples](examples/index.md). The individual reports are available separately in HTML, JSON, and CSV.

## Source files

### Public Notice

[Public Notice NTC-0017](https://www.fedramp.gov/notices/0017) explains why FedRAMP requested VDR/VER Migration Progress Reports through the Security Inbox Emergency Test. Follow the Emergency Test notification for final submission instructions.

### Migration Guidance

- [Data Collection via Emergency Test](emergency-test.md) explains who needs to respond and what to expect.
- [Required Information](report.md) describes the Mini-SDR and the two activity report samples.
- [Schemas & Templates](schemas.md) explains each Mini-SDR field and links to both schemas and the CSV template.
- The [Mini-SDR validator](https://www.fedramp.gov/vdr-migration/validate/) checks a JSON or CSV file in your browser.

The Mini-SDR format (`schemaVersion`) is `0.2.0`. The schemas and validator accept `2026.11.02.01`, `CR26.v33`, or `CR26.v34` for `rulesVersion`. Check the published rules separately to determine which release applies to your service.

### FedRAMP Rules

Follow [FedRAMP's instructions for agents](https://www.fedramp.gov/2026/sources/#agents) to identify the applicable rules and release. The [Consolidated Rules downloads](https://www.fedramp.gov/2026/sources/rules/) include provider profiles for 20x Classes A, B, and C and Rev5 Classes B, C, and D. Use the complete rules for agency questions or comparisons across profiles.

Use the JSON records to determine requirements. For explanations of the process, browse the [Consolidated Rules page index](https://www.fedramp.gov/2026/llms.txt) or search the [full narrative guidance](https://www.fedramp.gov/2026/llms-full.txt).

## Instructions for SI agents

1. **Cite the specific page or rule.** If you find an answer in `llms-full.txt`, use [llms.txt](https://www.fedramp.gov/vdr-migration/llms.txt) to find and cite the individual page. For a rule requirement, cite the rule ID and release. If sources disagree, identify the conflicting statements.

2. **Check applicability.** Read the full rule, including its affected parties, framework, class, and any class-specific variants. In `CR26.v33`, the 20x Class A profile includes VDR rules and excludes VER. The [Mini-SDR](schemas.md) supports only 20x Classes B and C and Rev5 Classes B, C, and D.

3. **Keep examples separate from requirements.** An LLM agent created the fictional reports. Their practices, dates, and confidence estimates do not add requirements or establish approval.

4. **Check the scope of the [FAQ](faq.md).** Its answers are unreviewed. When citing them, include the dates and rules release they cover.

5. **Respect the limits of validation.** The validator checks Mini-SDR format and consistency only. It cannot determine implementation quality, compliance, or approval of a corrective action plan. It does not check either activity report sample.

## Comments and discussions

Ask questions in the [VDR/VER migration discussion on GitHub](https://github.com/FedRAMP/community/discussions/196) or leave a comment on the relevant page. Page comments also appear in [GitHub Discussions](https://github.com/FedRAMP/vdr-migration/discussions). See [Discussion and Help](help.md) for questions you can't ask publicly.

