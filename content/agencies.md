---
description: "Learn how federal agencies can track cloud service migration, review provider reports, and work with FedRAMP on CISA BOD 26-04 compliance."
---

# FedRAMP Guidance on Ensuring BOD 26-04 Compliance for FedRAMP Certified Cloud Services

!!! abstract ""

    A PDF version of this guidance is also available:

    :fontawesome-regular-file-pdf:{ .xl .middle .empty } [FedRAMP Guidance on Ensuring BOD 26-04 Compliance](agencies/FedRAMP Guidance on Ensuring BOD 26-04 Compliance.pdf)

| Version | CR26.v01 |
| ----: | :---- |
| **Released** | Fri Dec 18 15:00 EST 2026 |
| **Expires** | May 28, 2027<br><br>This is time-limited guidance that will be replaced with standard ongoing continuous monitoring. It will no longer be necessary or applicable after the date above; if appropriate, it will be replaced with guidance on fedramp.gov. |
| **Distributed From** | FedRAMP VDR/VER Migration Resources @ [https://fedramp.gov/vdr-migration](https://fedramp.gov/vdr-migration)  |
| **Web Version** | [https://fedramp.gov/vdr-migration/agencies](https://fedramp.gov/vdr-migration/agencies)  |
| **Structured Text Version (for LLMs)** | [https://fedramp.gov/vdr-migration/agencies/index.md](https://fedramp.gov/vdr-migration/agencies/index.md) |
| **Authority** | [The FedRAMP Authorization Act](https://www.fedramp.gov/2026/authority/law/) *(44 USC § 3607 - 3616, established in Subtitle I, Title LIX, Subtitle C, Section 5921 of [Public Law 117-263 - James M. Inhofe National Defense Authorization Act for Fiscal Year 2023](https://www.govinfo.gov/app/details/PLAW-117publ263) )*<br><br>[OMB Memorandum M-24-15](https://www.fedramp.gov/2026/authority/m-24-15/) *Modernizing the Federal Risk and Authorization Management Program (FedRAMP)*<br><br>[CISA BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) *Prioritizing Security Updates Based on Risk* |
| **Applicability** | All agency usage of FedRAMP Certified cloud services. |

## Purpose

[CISA Binding Operational Directive (BOD) 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) directs a comprehensive government-wide migration to risk-based vulnerability management. BOD 26-04 directs agencies to work through FedRAMP to ensure vendor compliance with its requirements when FedRAMP is in scope.

This guidance helps agencies understand the actions FedRAMP is taking to enforce compliance with this BOD for FedRAMP Certified cloud services and provides instructions and additional information for agencies related to this BOD.

!!! quote "CISA BOD 26-04, Scope:"

    *“For federal information systems hosted in third-party environments, including Federal Risk and Authorization Management Program (FedRAMP) certified environments, each agency is responsible for maintaining an inventory of those systems, obtaining status updates pertaining to this Directive, and ensuring compliance with its requirements through collaborative continuous monitoring.*

    *For FedRAMP certified cloud service offerings, agencies must work through the FedRAMP PMO to ensure compliance with this Directive.”*

## Background

In early 2025, FedRAMP began a modernization effort called FedRAMP 20x to align the FedRAMP program with the vision outlined by OMB Memorandum M-24-15. Over the following year, FedRAMP worked closely with agencies, cloud service providers, and CISA to develop new guidelines that address the emerging threat posed by increasingly sophisticated malicious cyber campaigns. These new guidelines were released in the FedRAMP Consolidated Rules for 2026 as two related rulesets:

* The [**Vulnerability Detection and Response (VDR)**](https://www.fedramp.gov/2026/reference/vulnerability-detection-and-response/) ruleset established requirements for a highly technical approach to detecting and responding to vulnerabilities that enhanced traditional “vulnerability scanning” with a variety of modern cyber threat detection expectations.

* The [**Vulnerability Evaluation and Reporting (VER)**](https://www.fedramp.gov/2026/reference/vulnerability-evaluation-and-reporting/) ruleset established updated expectations for evaluating the risk of vulnerabilities. The ruleset requires vendors to consider factors such as likely exploitability, internet reachability, and likely Potential Agency Impact of exploitation (PAIN). The VER replaced POA&M spreadsheets with both human and machine-readable reporting requirements and enforced significantly more stringent response timelines.

The VDR/VER rulesets were developed before CISA BOD 26-04 was published, but FedRAMP worked with CISA in the final stages of BOD 26-04 to confirm that FedRAMP’s VDR/VER rulesets exceeded the security expectations of BOD 26-04 (including timelines for mitigation and remediation).

BOD 26-04 was released on June 10, 2026, giving agencies 180 days (December 7, 2026) to reach Phase III where vulnerabilities would be remediated as quickly as possible based on risk and internet-reachable assets would be identified and monitored.

FedRAMP responded to BOD 26-04 on June 16, 2026 by posting [Public Notice NTC-0014](https://www.fedramp.gov/notices/0014/). The notice explained the alignment of the VDR/VER rulesets with BOD 26-04 and required all cloud service providers to migrate to the VDR/VER rulesets by the same December 7, 2026 deadline.

The accelerated deadline required a shift in planning and resources for cloud service providers. FedRAMP allowed a grace period for cloud services through March 7, 2027 before FedRAMP would revoke an offering’s FedRAMP Certification.

FedRAMP calls the process of aligning FedRAMP Certified cloud service offerings with BOD 26-04 the “VDR/VER Migration.”

## Cloud Service Compliance Progress Reporting

On November 10, 2026, [Public Notice NTC-0017](https://www.fedramp.gov/notices/0017/) announced that FedRAMP would begin collecting mandatory VDR/VER Migration Progress Reports during the first three weeks of December. A [VDR/VER Migration Resources](https://www.fedramp.gov/vdr-migration/) website was launched at the same time with schemas, templates, validators, and reports for cloud service providers.

On December 3, 2026, FedRAMP notified 544 cloud service providers that they must submit a VDR/VER Migration Progress Report no later than 2pm Eastern on December 17, 2026.

This was the largest and most complex data call in FedRAMP’s history. All cloud service providers were required to supply a machine-readable file that included a responsible description of their progress and status for each rule in the VDR/VER ruleset as well as supply sample reports for review. These materials were submitted directly to FedRAMP and placed in the cloud service offering’s secure document repository for access by agency review teams.

FedRAMP will supply summaries of reporting to agency teams through our [Agency Liaison Program](https://www.fedramp.gov/2026/agencies/support/liaisons/) mailing list. Some information will also be published publicly on the [VDR/VER Migration Resources](https://www.fedramp.gov/vdr-migration/) website.

## FedRAMP’s Compliance Expectations

FedRAMP considers a cloud service to have “fully migrated” to the VDR/VER rules when they indicate that all related FedRAMP rules with a force of MUST have been fully implemented and all FedRAMP rules with a force of SHOULD have been either fully implemented or otherwise addressed.

FedRAMP rules with a force of SHOULD supply additional assurance to help agencies make security determinations. Unlike rules with a force of MUST, providers may respond to a SHOULD rule by supplying a justification for partially implementing the rule or not implementing it at all. Justifications may include logistical or cost challenges as well as technical details.

If a rule is not fully implemented but the cloud service provider is continuing to work on implementation, they will volunteer a corrective action plan for the rule complete with a target date. Corrective action plans are a positive framework that allows a provider to clearly demonstrate what they are doing, what the risk is during the corrective action period, and how long they expect to take. The corrective action plan is drafted by the cloud service provider. FedRAMP and agencies can access corrective action plans and monitor the cloud service provider’s progress. For agencies, it is generally appropriate to consider corrective action plans for the VDR/VER Migration to be similar to traditional Plans of Action & Milestones.

FedRAMP will accept these corrective action plans by default through February. In February, FedRAMP will work with remaining cloud services to create a more formal review process and require cloud services who do not fully migrate on time to agree to a red team assessment.

Any cloud service that is not operating under a FedRAMP-approved corrective action plan after early March 2027 will have its FedRAMP Certification rescinded and be banned from FedRAMP for one year. FedRAMP will work extensively with providers and agency customers to limit the impact and likelihood of such action.

Agencies should understand that FedRAMP’s review is focused on government-wide risks; FedRAMP does not have insight into each agency’s specific use cases for a cloud service or the agency’s risk tolerance.

## Agency Support from FedRAMP

FedRAMP will supply the following compliance support for agency teams by coordinating through the [Agency Liaisons Program](https://www.fedramp.gov/2026/agencies/support/liaisons/):

1. FedRAMP will maintain a VDR/VER Migration Progress Status Report showing the overall status for all cloud service offerings to allow agencies to quickly review high level metrics.
2. Recommended Agency Actions for agencies to follow are provided in the next section of this document.
3. FedRAMP will supply additional information for widely used cloud services that have not fully migrated to help with ongoing risk determinations in early January.
4. FedRAMP will update Marketplace listings to reflect offerings that require significant remediation by placing them into In Remediation status as follows:
   1. Offerings with Corrective Action Plan dates for MUST rules later than February 3, 2027.
   2. Offerings that did not respond to the emergency communication from FedRAMP.
5. In February, FedRAMP will request updated progress reports and begin meeting with at-risk cloud service offerings to ensure their remediation plan is reasonable and achievable. This information will be shared with agencies and will be used to update Marketplace listing statuses.

Given the coordinated government-wide nature of this response, FedRAMP intends to rely entirely on the [Agency Liaisons Program](https://www.fedramp.gov/2026/agencies/support/liaisons/) mailing list for communication and discussion. If your agency does not have an assigned liaison, [now is the time to assign one](https://www.fedramp.gov/2026/agencies/support/liaisons/#join-the-program). Please follow the instructions at the link above to engage directly with us.

!!! tip "For Agency Liaisons:"

    If you are an Agency Liaison: please use the mailing list for questions about BOD 26-04 compliance instead of emailing info@fedramp.gov!

## Recommended Agency Actions

If an agency has a documented risk acceptance for continuing to use a cloud service regardless of ongoing vulnerabilities as long as it maintains FedRAMP Certification, then no action is needed at this time.

FedRAMP anticipates that most agencies are using FedRAMP Certified cloud services within federal information systems that have some level of ongoing continuous monitoring and risk determination. To ensure that the agency complies with BOD 26-04 and maintains updated risk determinations in the use of all cloud services, FedRAMP recommends the following actions for all agencies:

### 1. Assess Targeted Risk by Impact Level

Agencies should review all cloud service offerings used by their information systems beginning with systems that are FIPS 200 rated at a High impact level. Once the expectations and status of all systems at High impact have been assessed following these actions, repeat the process for Moderate then Low.

### 2. Review VDR/VER Migration Progress and Evaluate Risk of Continued Use

For each cloud service, review the offering’s VDR/VER migration progress to see if it has fully migrated or not (FedRAMP will supply a high-level progress spreadsheet to [Agency Liaisons](https://www.fedramp.gov/2026/agencies/support/liaisons/)). If it has fully migrated, we recommend moving on to reviewing the next cloud service unless the use case is sensitive enough that the implementations for SHOULD rules are worth reviewing to make a risk assessment.

If it has not fully migrated, or you need to make an assessment regardless, then review the Mini-SDR (Security Decision Record) of their VDR/VER Migration Progress Report located in the FedRAMP repository or trust center for the specific cloud service offering to understand the risk from a partial implementation. This report may not have a standardized name but should be easy to locate as a JSON or CSV file called a Mini-SDR or VDR/VER Progress Report. Agencies are encouraged to collaborate with other customer agencies to discuss use cases, risk assessments, and other observations using the Agency Liaison group.

In most cases, we anticipate that agencies will accept this risk during the migration period. In some cases the agency may take action to stop use of the system, implement compensating controls, or remove sensitive information from it until migration is completed. This is an agency decision that should be made based on the specific use case, the potential threat,  and the resulting risk of using a cloud service that has not fully implemented a risk-based approach to vulnerability detection and response.

### 3. Create a Plan of Action & Milestones

If an agency information system uses a FedRAMP Certified cloud service offering that is undertaking corrective action to fully migrate to the VDR/VER and accepts the risk of doing so, the agency system owner should create an agency Plan of Action & Milestones (POA&M) to ensure compliance with BOD 26-04.

This POA&M should reflect the action and milestones that the *agency* will take as they manage the ongoing risk of vulnerabilities in their FedRAMP Certified cloud service. The POA&M should NOT include actions that the *cloud service provider* will take as those are outside the control of the agency, but a good agency POA&M will align agency actions such as reviewing updated materials to proposed corrective action dates from the provider.

FedRAMP recommends that this POA&M include at a minimum:

* Notify the provider that they have a critical gap you are monitoring following the appropriate agency procedure, for the awareness of the provider.
* Determine exactly how long and in what form the risk will be accepted - what happens if the provider takes many months to implement their corrective action plan?
* Check for progress updates on VDR/VER migration at least monthly by reviewing continuous monitoring or other ongoing certification reports supplied by the cloud service provider.
* Ensure that non-compliance with BOD 26-04 is tracked for this information system in your overall agency tracking system.
* Create a tentative plan to stop use of the cloud service and remove agency information from it if the risk ends up being no longer acceptable or if the cloud service’s FedRAMP Certification is revoked

This POA&M should be closed as completed once the cloud service offering fully migrates to the VDR/VER and the agency has confirmed.

If the cloud service provider is unable to fully migrate in a timely manner, you may need to stop use of the cloud service and remove agency information from it to comply with BOD 26-04 and agency policy. The POA&M should help the agency prepare for this scenario.

### 4. Review Third-Party / Indirect Use Risk

Once risk has been assessed for all cloud services used directly by the agency, the agency may wish to consider indirect or supply chain risk. This is risk inherited from a third-party service used by a cloud service used by the agency.

For example, the agency may use a Software-as-a-Service (SaaS) cloud service offering that is hosted on an Infrastructure-as-a-Service (IaaS) provider. The directly used SaaS offering might fully migrate to the VDR/VER in a timely manner but the agency will inherit risk if the underlying IaaS does not also fully migrate to the VDR/VER in a timely manner.

To review indirect risk, FedRAMP recommends reviewing the vulnerability reports from cloud services that have fully migrated to see if they document any inherited vulnerabilities from third-party information resources and how they mitigate those vulnerabilities. These vulnerabilities should begin appearing in reports by February (FedRAMP will supply additional guidance to providers to ensure they do so).

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAE8AAAA7CAYAAAA6h9dRAAADDUlEQVR4Xu2aPY7VMBSFL38CJAo6REfBAtgAmgVQIbZBDxtAbIKeAgk6JIZqutkCFQUSQqJBCAmG/5y8l+G9Y8c5zxlDrvGRPmnGvvcmOfFL7CRmoU5zQ8XCsZ7jxlz96vja8XP9d838sNWxDv/f6DhlmTqycAP/G986PtgOOmvbZ6DxhzM2ofsWJjVW4NeYFCc0tkkayMGNEBh43iLiwEYczEACcVBjHBi4NS/kgEaa57Yh7mykwbTuWNzZmOaWrcUdDY3+GQA3KjzreOqY9zZ//d6LGxWwpPMu3DXvWf7SdM8ijQo1mLepnFH4DoncqFCbeXx8KkGDQm3mQXyMCkGDQo3m5Vz7ggaFZt6KoEGhRvP4GBWCBoXazDuw8Bin+IREblSozbycqcptJHKjQg3mYZL8wPKudaAXNyrsd7zIBI90Uu+GcWKu27xtpEDdj7Z69cjHtQvZa9s54EynzMsdCX+Tu7YWd5QmZd4XC+OXBvb/+LLFnaUZM8+DceC1bYg7SxMzDy+XOW6JYN//6TuMMfO+Wxi7NAJxQGk8modvWG5aRBxYGm/mHVlCHFwaT+ZhxF2yhDihNJ7MmxQnlGbJ5g1r3IsmfujIBUqzZPPATuLk0sA8/mgw1zzUGoNjFaIf86TEBRQwrDFZzIWVY15sBG/qjoU5KrF9jIoTFU76kVSueanrEvpyRiDusBdMFCcreDAPemJhngpfWqLiJAUv5mE/c0YfuGaCOEnBi3nQQwtzVSZHHycoeDIPF//c0bdnE+IEBU/mQa8szFdJioMVvJkH5Y6+5E+XgxU8mrdvYQ2VUQM5UMGjedgG11C5YiPiQAWP5g3iOipRcZCCV/OwnOM6Ko8tIg5S8GoedNnCWgrYXrCW5iAFz+bNGX2HRuIABc/mDeJ6CtjHLXGAgnfzkMf1VN7ahrhTwbt5g7imwtbo406FGsybM+97ZGtxh0IN5kFXLe9TM2y7X3XgyekuILmEeXi5DANVPtt883DnfWNhbYWXHb0Ru1JCMJC3k6I/8ycgnACurdKUq99+7j1GJMGeeQAAAABJRU5ErkJggg==>


