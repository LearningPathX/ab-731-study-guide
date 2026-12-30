# Connect a scan to an approved policy

[AB-731](../../../README.md) / [Identify benefits, capabilities, and opportunities for Microsoft’s AI apps and services](../README.md) · Practice lesson · 11 min

**What belongs between a scanned request and a reply?** Separate visual extraction, evidence retrieval and generated wording.

[Lab 2.13](#lab-213-select-a-model-on-constraints) · [Lab 2.14](#lab-214-plan-for-seasonal-demand)

## Core concepts

A supported vision service can extract printed text. Azure AI Search can retrieve relevant indexed passages. Microsoft Foundry supports model selection, deployment and evaluation. Each step has its own errors and access requirements.

## Worked example

A scan reads room 18 as 13. The search service returns a perfectly relevant policy for room 13. The first error occurred before retrieval.

## Practice

Design a response workflow for printed tickets and private venue policies. A low-confidence ticket number must never trigger an automated reply.

**Answer key**

Use a supported Vision OCR capability to read the ticket. Route ambiguous identifiers to review. Retrieve permitted policy passages with Azure AI Search, then use a qualified Foundry model to draft with citations. Log stage outcomes and withhold unsupported replies.

### Lab 2.13 Select a model on constraints

**Your turn.** Model P meets the required language score but exceeds the latency ceiling. Q is quick but fails one language. Which wins?

**Lab answer 2.13**

Neither meets the full acceptance rule. Test another supported model or narrow the approved pilot with a manual path for excluded language groups.

### Lab 2.14 Plan for seasonal demand

**Your turn.** A festival triples requests for two hours. What should the platform owner verify before promising availability?

**Lab answer 2.14**

Validate supported regional capacity, quota, throughput and monitored limits under a realistic load. Test access boundaries and fallback behavior at peak demand. Scaling alone does not guarantee correct permissions.

## References

- [Identify benefits and capabilities of Foundry Tools](https://learningpathx.com/material/AB-731/identify-benefits-and-capabilities-of-foundry-tools.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__connect-a-scan-to-an-approved-policy) *Material*
- [AB-731: Matching Business Needs to Microsoft Foundry and Foundry Tools](https://learningpathx.com/news/ab-731-matching-business-needs-to-microsoft-foundry-and-foundry-tools.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__connect-a-scan-to-an-approved-policy) *Guide*
