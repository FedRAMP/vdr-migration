---
description: "Look up the 37 provider rules in the VDR/VER Mini-SDR and see which ones apply to each supported certification type and class."
---

# Reference List of Applicable Rules

Include a response for every rule below in your Mini-SDR. Use the force for your offering's framework and class; explain when a rule does not apply. Put any required Corrective Action Plan in that rule's response.

The three [supported rules versions](schemas.md) (`2026.11.02.01`, `CR26.v33`, and `CR26.v34`) share the same 37 provider rule IDs and the same force for each supported profile. These tables cover Rev5 Classes B, C, and D and 20x Classes B and C. Consult the rule text for the version you used.

For current requirements, check the [provider JSON for your certification type and class](https://www.fedramp.gov/2026/sources/rules/). The `CR26.v33` release excludes VER from the 20x Class A profile. Class A is outside the scope of these tables and the Mini-SDR.

!!! danger "This list is supplied for reference only!"

    In the event of a conflict between this list and the actual Consolidated Rules for 2026, **always** follow the official rules.

## VDR Rules

| ID | Name | FORCE | What to provide |
| --- | --- | --- | --- |
| [VDR-CSO-DET](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Vulnerability Detection | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VDR-CSO-RES](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Vulnerability Response | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VDR-CSO-FAV](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Failures Are Vulnerabilities | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VDR-CSO-DFR](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Design For Resilience | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-CSO-ADT](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Automate Detection | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-CSO-DAC](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Detect After Changes | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-CSO-MSP](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Maintain Security | SHOULD NOT | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-CSO-AKE](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Avoid KEVs | SHOULD NOT | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-CSO-SIR](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Sampling | MAY | Describe implementation if applicable. |
| [VDR-TFR-NMV](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Non-Machine Verification and Validation | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VDR-TFR-PDD](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Persistent Drift Detection | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-TFR-PCD](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Persistently Complete Detection | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-TFR-PVR](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Mitigation and Remediation Expectations | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-TFR-RMN](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Remaining Vulnerabilities | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-TFR-KEV](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Remediate KEVs | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-TFR-PSD](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Persistent Sample Detection | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VDR-TFR-MVX](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Persistent Machine Verification and Validation for 20x (20x only) | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VDR-TFR-MVF](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) | Persistent Machine Verification and Validation for Rev5 (Rev5 only) | Rev5 Class B: SHOULD<br>Rev5 Class C/D: MUST | Class B: Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented.<br><br>Class C/D: Describe implementation; supply a Corrective Action Plan if not fully implemented. |

## VER Rules

| ID | Name | FORCE | What to provide |
| --- | --- | --- | --- |
| [VER-EVA-ELX](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Evaluate Exploitability | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-EVA-EIR](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Evaluate Internet-Reachability | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-EVA-EPA](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Estimate Potential Agency Impact | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-EVA-AIA](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Assume It's Automatable | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-EVA-GRV](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Group Vulnerabilities | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-EVA-EFP](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Evaluate False Positives | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-EVA-EFA](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Evaluation Factors | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-RPT-PER](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Persistent Reporting | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. Separately, supply a sample / example. |
| [VER-RPT-VDT](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Vulnerability Details | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-RPT-AVI](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Accepted Vulnerability Info | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-RPT-NID](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Responsible Disclosure | MUST NOT | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-RPT-HLO](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | High-Level Overviews | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-RPT-RPD](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Responsible Public Disclosure | MAY | Describe implementation if applicable. |
| [VER-TFR-MHR](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Monthly Activity Report | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. Separately, supply a sample / example. |
| [VER-TFR-MAV](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Mark Accepted Vulnerabilities | MUST | Describe implementation; supply a Corrective Action Plan if not fully implemented. |
| [VER-TFR-MRH](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Historical Activity | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-TFR-EVU](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Evaluate Vulnerabilities Quickly | SHOULD | Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-TFR-IRI](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Internet-Reachable Incidents | Class B: MAY<br>Class C/D: SHOULD | Class B: Describe implementation if applicable.<br><br>Class C/D: Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
| [VER-TFR-NRI](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) | Non-Internet-Reachable Incidents | Class B/C: MAY<br>Class D: SHOULD | Class B/C: Describe implementation if applicable.<br><br>Class D: Describe implementation; supply an explanation, resulting risk, and risk compensation options if not fully implemented. |
