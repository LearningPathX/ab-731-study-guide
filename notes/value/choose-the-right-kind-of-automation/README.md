# Choose the right kind of automation

[AB-731](../../../README.md) / [Identify the business value of generative AI solutions](../README.md) · Practice lesson · 9 min

**Should a model calculate a fixed fee?** Match the output and tolerance for variation to the method.

[Lab 1.3](#lab-13-adapt-a-pretrained-model)

## Core concepts

Rules implement an explicit policy. Predictive models estimate an outcome from examples. Generative systems draft new content. A pretrained model offers general abilities. Fine-tuning can adapt repeated behavior when representative examples and evaluation justify it.

## Worked example

A venue charges five dollars per ticket and wants a warm reminder. A rule computes the amount. A language model can draft around the approved amount, with review for tone and accuracy.

## Practice

Choose methods for applying a fixed refund formula, estimating attendance and drafting an event invitation. Explain why a single generative model is a poor default.

**Answer key**

Use deterministic calculation for refunds, a validated forecast for attendance and a drafting assistant for the invitation. Keep the fee and date as controlled inputs. Fluent output provides no guarantee of an exact calculation or calibrated forecast.

### Lab 1.3 Adapt a pretrained model

**Your turn.** The style rarely changes but the venue timetable changes daily. Which problem could justify fine-tuning?

**Lab answer 1.3**

Try prompt examples first. Repeated style failures with enough approved pairs could justify tuning. Retrieve the timetable from a current authorized source instead of teaching the model yesterday's dates.

## References

- [Identify benefits and capabilities of generative AI solutions](https://learningpathx.com/material/AB-731/identify-benefits-and-capabilities-of-generative-ai-solutions.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__choose-the-right-kind-of-automation) *Material*
- [AB-731: Generative AI Foundations and Business Value for Leaders](https://learningpathx.com/news/ab-731-generative-ai-foundations-and-business-value-for-leaders.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__choose-the-right-kind-of-automation) *Guide*
- [AB-731: Choosing Generative AI Solutions and Model Strategies](https://learningpathx.com/news/ab-731-choosing-generative-ai-solutions-and-model-strategies.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__choose-the-right-kind-of-automation) *Guide*
- [AB-731: Certification Guide: AI Transformation Leader Skills and Scope](https://learningpathx.com/news/ab-731-certification-guide-ai-transformation-leader-skills-and-scope.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=lesson_reference__choose-the-right-kind-of-automation) *Guide*
