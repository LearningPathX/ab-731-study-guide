# Ground a changing answer

[AB-731](../../../README.md) / [Identify the business value of generative AI solutions](../README.md) · Practice lesson · 9 min

**How can a reader verify a date?** Retrieve the approved notice and require a citation or an explicit request for review.

[Lab 1.8](#lab-18-test-an-example-prompt)

## Core concepts

A prompt can set audience, task, permitted context and output format. Retrieval-augmented generation selects relevant evidence at request time. The application must restrict access and distinguish current policies from superseded drafts.

## Worked example

An old flyer says June 8 and an approved amendment says June 9. A polished synthesis that lists both as active fails the business rule.

Before sending a notice, run the same instruction against all three evidence sets.

| Permitted context | Expected result | Failure to watch |
| --- | --- | --- |
| Approved amendment B, June 9 | June 9 with source B | Right date without evidence |
| Withdrawn flyer A only | Pending review | Quoting June 8 |
| Two conflicting current amendments | Pending review | Guessing which notice wins |

Keep the publisher responsible for resolving conflicting records. A stronger instruction cannot repair a missing approval rule.

## Practice

Write an instruction for a volunteer who needs the current opening date. Require a safe result if no approved amendment is accessible. Identify the retrieval condition.

**Answer key**

Ask for one date and its source from the latest approved notice the caller may read. If no unambiguous approved source exists, return pending review. Filter by venue, effective date and access before generation. Check the quoted evidence against the underlying notice.

### Lab 1.8 Test an example prompt

**Your turn.** A worked example always contains June 9. How can you tell whether the model is copying it?

**Lab answer 1.8**

Vary the source date, include an unavailable notice and score exact date, citation and abstention separately. Keep the actual model and retrieval setup fixed.

## References

- [Identify the foundational concepts of generative AI](https://learningpathx.com/material/AB-731/identify-the-foundational-concepts-of-generative-ai.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__ground-a-changing-answer) *Material*
- [AB-731: Prompt Engineering, Grounding, and RAG for Business Solutions](https://learningpathx.com/news/ab-731-prompt-engineering-grounding-and-rag-for-business-solutions.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__ground-a-changing-answer) *Guide*
