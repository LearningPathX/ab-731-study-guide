# Decide whether to extend an assistant

[AB-731](../../../README.md) / [Identify benefits, capabilities, and opportunities for Microsoft’s AI apps and services](../README.md) · Practice lesson · 9 min

**Which requirement needs a custom action?** Separate existing capabilities from the integration the business must own.

[Lab 2.10](#lab-210-recognize-a-build-decision)

## Core concepts

Buy a supported standard workflow when it fits. Use Copilot Studio to configure an agent with relevant knowledge and bounded actions when an existing experience needs extension. Consider custom development for specialized processing and controls.

## Worked example

A native editor can draft a letter. A booking lookup needs an approved connection. Issuing a refund adds authority, audit and confirmation requirements.

## Practice

An existing assistant drafts responses well. Staff must also read a current reservation from an internal service, but only supervisors can approve changes. Propose a minimum extension.

**Answer key**

Keep the existing drafting surface and add a narrowly scoped lookup through an approved agent or connector. Preserve caller permissions, show the returned reservation for verification and route changes to the existing supervisor workflow. Test denied requests and record action outcomes.

### Lab 2.10 Recognize a build decision

**Your turn.** A specialist workflow needs a custom image pipeline and a response contract unsupported by the existing agent. What changes?

**Lab answer 2.10**

Assess a custom service with explicit evaluation, hosting, support and integration costs. Retain standard components where they fit and assign an owner to the custom boundary.

## References

- [AB-731: Build, Buy, or Extend: Choosing Microsoft Copilot and Copilot Studio](https://learningpathx.com/news/ab-731-build-buy-or-extend-choosing-microsoft-copilot-and-copilot-studio.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__decide-whether-to-extend-an-assistant) *Guide*
