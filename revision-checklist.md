# AB-731 revision checklist

Mark each decision after solving it and explaining what could change the result.

## 1. Identify the business value of generative AI solutions (35–40%)

- [ ] [Choose the right kind of automation](notes/value/choose-the-right-kind-of-automation/README.md) — Should a model calculate a fixed fee?
- [ ] [Lab 1.3 Adapt a pretrained model](notes/value/choose-the-right-kind-of-automation/README.md#lab-13-adapt-a-pretrained-model) — The style rarely changes but the venue timetable changes daily. Which problem could justify fine-tuning?
- [ ] [Count the time that can actually be reused](notes/value/count-the-time-that-can-actually-be-reused/README.md) — What is a saved minute worth?
- [ ] [Lab 1.4 Price a longer prompt](notes/value/count-the-time-that-can-actually-be-reused/README.md#lab-14-price-a-longer-prompt) — A metered model costs two credits per thousand input tokens and six per thousand output tokens. What does 3,000 in and 500 out cost?
- [ ] [Ground a changing answer](notes/value/ground-a-changing-answer/README.md) — How can a reader verify a date?
- [ ] [Lab 1.8 Test an example prompt](notes/value/ground-a-changing-answer/README.md#lab-18-test-an-example-prompt) — A worked example always contains June 9. How can you tell whether the model is copying it?
- [ ] [Audit the missing audience](notes/value/audit-the-missing-audience/README.md) — Who is missing from the pilot sample?
- [ ] [Lab 1.15 Check a shared connection](notes/value/audit-the-missing-audience/README.md#lab-115-check-a-shared-connection) — An employee signs in, but a shared connector can read every branch. Which assumption failed?
- [ ] [Plan a prediction lifecycle](notes/value/plan-a-prediction-lifecycle/README.md) — Would a forecast change an operational decision?

## 2. Identify benefits, capabilities, and opportunities for Microsoft’s AI apps and services (35–40%)

- [ ] [Distinguish chat from work context](notes/services/distinguish-chat-from-work-context/README.md) — Can the same question reach the same evidence everywhere?
- [ ] [Lab 2.6 Review the source permissions](notes/services/distinguish-chat-from-work-context/README.md#lab-26-review-the-source-permissions) — A worker receives a summary of a file already shared too widely. What should the owner inspect?
- [ ] [Separate research from analysis](notes/services/separate-research-from-analysis/README.md) — Does the team need sourced synthesis or computation?
- [ ] [Decide whether to extend an assistant](notes/services/decide-whether-to-extend-an-assistant/README.md) — Which requirement needs a custom action?
- [ ] [Lab 2.10 Recognize a build decision](notes/services/decide-whether-to-extend-an-assistant/README.md#lab-210-recognize-a-build-decision) — A specialist workflow needs a custom image pipeline and a response contract unsupported by the existing agent. What changes?
- [ ] [Connect a scan to an approved policy](notes/services/connect-a-scan-to-an-approved-policy/README.md) — What belongs between a scanned request and a reply?
- [ ] [Lab 2.13 Select a model on constraints](notes/services/connect-a-scan-to-an-approved-policy/README.md#lab-213-select-a-model-on-constraints) — Model P meets the required language score but exceeds the latency ceiling. Q is quick but fails one language. Which wins?
- [ ] [Lab 2.14 Plan for seasonal demand](notes/services/connect-a-scan-to-an-approved-policy/README.md#lab-214-plan-for-seasonal-demand) — A festival triples requests for two hours. What should the platform owner verify before promising availability?

## 3. Identify an implementation and adoption strategy for Microsoft’s AI apps and services (20–25%)

- [ ] [Give the council a decision](notes/adoption/give-the-council-a-decision/README.md) — Who can pause a release when a minority group fails?
- [ ] [Lab 3.4 Test a reporting route](notes/adoption/give-the-council-a-decision/README.md#lab-34-test-a-reporting-route) — A correction link exists but is unusable with keyboard navigation. Does publication alone meet the inclusion requirement?
- [ ] [Design a useful champions program](notes/adoption/design-a-useful-champions-program/README.md) — What prevents staff from using a trusted tool?
- [ ] [Lab 3.6 Measure useful repeat use](notes/adoption/design-a-useful-champions-program/README.md#lab-36-measure-useful-repeat-use) — Forty employees tried the tool and 18 used it successfully again next week. What can you report?
- [ ] [Budget seats and metered activity](notes/adoption/budget-seats-and-metered-activity/README.md) — Why can a pilot with existing accounts incur new charges?
- [ ] [Lab 3.10 Compare a commitment](notes/adoption/budget-seats-and-metered-activity/README.md#lab-310-compare-a-commitment) — A supported service offers 500 credits for up to 10,000 calls or 0.08 per call. Demand ranges from 3,000 to 9,000. Where is break-even?

- [ ] [The translation pilot vote](cases/the-translation-pilot-vote/README.md) — Would you expand a pilot that claims to save an hour a day but sends one wrong date?
