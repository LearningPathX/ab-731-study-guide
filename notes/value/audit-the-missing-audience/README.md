# Audit the missing audience

[AB-731](../../../README.md) / [Identify the business value of generative AI solutions](../README.md) · Practice lesson · 9 min

**Who is missing from the pilot sample?** Inspect language, input format, permission and error distribution before widening use.

[Lab 1.15](#lab-115-check-a-shared-connection)

## Core concepts

A generated statement can sound credible while inventing a detail. Quality on clean typed English gives limited evidence about scanned or translated notices. Security requires identity checks and authorization at each data boundary.

## Worked example

A pilot succeeds on 98 typed messages but fails on two scanned notices. The aggregate hides a zero success rate for scans.

## Practice

All 200 approved tests come from headquarters. New branches send handwritten forms in two languages and some contain private notes. Propose a test set and a safe release condition.

**Answer key**

Use authorized, minimized samples stratified by branch, language and input quality. Verify facts and unsupported claims per group. Keep unvalidated groups in manual review, authenticate the request and enforce source access before retrieval. Record errors without copying private notes.

### Lab 1.15 Check a shared connection

**Your turn.** An employee signs in, but a shared connector can read every branch. Which assumption failed?

**Lab answer 1.15**

Authentication established the employee's identity. The application still needs caller-specific authorization at retrieval, restricted tool permissions and a denial test using a different branch.

## References

- [AB-731: Data Quality, Reliability, Bias, and Security in Generative AI](https://learningpathx.com/news/ab-731-data-quality-reliability-bias-and-security-in-generative-ai.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__audit-the-missing-audience) *Guide*
