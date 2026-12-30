# Distinguish chat from work context

[AB-731](../../../README.md) / [Identify benefits, capabilities, and opportunities for Microsoft’s AI apps and services](../README.md) · Practice lesson · 9 min

**Can the same question reach the same evidence everywhere?** Check the user's entitlement, application surface and permitted sources.

[Lab 2.6](#lab-26-review-the-source-permissions)

## Core concepts

Copilot Chat can support conversational work through eligible web and mobile experiences. In-app capabilities and organizational grounding depend on plan, configuration and access. Microsoft Graph provides access to permitted work context in supported experiences.

## Worked example

A user can draft public copy on mobile. That success does not establish that a separate role can summarize a restricted meeting or edit a presentation in place.

## Practice

The communications team needs public brainstorming, an internal document revision and a meeting follow-up. Choose an experience for each and identify the checks before promising access.

**Answer key**

Use an approved chat experience for public brainstorming, Word for supported document editing and Teams for a supported meeting recap. Verify the applicable plan, tenant settings, document rights and available meeting artifacts. Confirm the intended workflow on the actual device.

### Lab 2.6 Review the source permissions

**Your turn.** A worker receives a summary of a file already shared too widely. What should the owner inspect?

**Lab answer 2.6**

Review the file's sharing scope and effective permissions, including group grants. Graph-based work context can surface permitted content. Correct excessive sharing and retest with representative users.

## References

- [Identify benefits and capabilities of Microsoft 365 Copilot and Microsoft Copilot](https://learningpathx.com/material/AB-731/identify-benefits-and-capabilities-of-microsoft-365-copilot-and-microsoft-copilot.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__distinguish-chat-from-work-context) *Material*
- [AB-731: Microsoft 365 Copilot Architecture, Chat, Apps, and Microsoft Graph](https://learningpathx.com/news/ab-731-microsoft-365-copilot-architecture-chat-apps-and-microsoft-graph.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__distinguish-chat-from-work-context) *Guide*
