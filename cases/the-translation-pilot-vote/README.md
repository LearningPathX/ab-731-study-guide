# The translation pilot vote

[AB-731 home](../../README.md) / [Identify an implementation and adoption strategy for Microsoft’s AI apps and services](../../notes/adoption/README.md)

**20-minute case** · Fictional records · Paper or Python 3

A nonprofit sends 600 translated notices a month. A committee meets tomorrow to decide whether to expand the drafting tool to every branch. The rates below are fictional. Use only the incremental costs in the table.

## Finance note

| Input | Pilot observation |
| --- | ---: |
| Old time per completed notice | 12 minutes |
| New drafting time | 5 minutes |
| Required review time | 3 minutes |
| Expected correction time per notice | 1 minute |
| Share of saved hours that can be reassigned | 60% |
| Capacity value per reusable hour | 30 credits |
| Additional licenses per month | 240 credits |
| Metered actions per notice | 2 |
| Credits per action | 0.05 |
| Monthly support | 90 credits |

## Quality and governance note

The evaluation included 90 notices in language A and ten in language B. A had no wrong dates. B had one wrong date. The council requires at least 98% date accuracy in each language, zero unauthorized disclosures and a working correction route. One test user could retrieve an unrelated branch's draft through an over-broad shared connection. The correction route is staffed only for language A.

## Prepare a one-page decision

1. Calculate monthly reusable hours, capacity value, incremental cost and ROI. Test the sponsor's claim that the pilot saves an hour per working day in a 20-day month.
2. Report the aggregate and separate language results. Decide whether to expand, continue under restrictions or pause.
3. Assign remediation to the right people. Identify an action that a volunteer champion cannot authorize.
4. The next proposal lowers support to zero by removing review staff. Explain why copying the earlier quality and time figures into that proposal would be unsafe.

## Reference solution

The new process takes nine minutes. Three saved minutes across 600 notices yield 30 hours, but only 18 can be reassigned. This is 54 reusable minutes per working day. Capacity value is 540 credits. Actions cost 60 and the total incremental cost is 390. Net value is 150 and the modeled ROI is about 38.46%. The calculation assumes the observed mix remains stable. It does not show that wages will fall.

Aggregate accuracy is 99%. A is at 100% and B at 90%. The latter fails its floor and ten observations provide weak assurance even after a correction. A positive return cannot cancel a disclosure. Pause the affected connection and keep notices on the approved manual route. Do not roll out this configuration to branch A either.

The access owner should restrict the connector and verify both allowed and denied requests. The language lead should validate official dates against current sources and test supported correction channels in both languages. Champions can teach safe review and report problems. The council and accountable sponsor must review evidence before resuming under policy. A champion cannot waive the privacy gate.

Removing reviewers changes the tested workflow. Re-estimate support and correction time, rerun quality and access tests and protect the human escalation path. Do not reuse a quality score produced with a different control.

## Offline sensitivity check

```python
from fractions import Fraction as F
def net(reuse, review):
    hours = F(600 * (12 - 5 - review - 1), 60)
    return hours * reuse * 30 - 240 - 600 * 2 * F(5, 100) - 90

assert net(F(3, 5), 3) == 150
assert net(F(3, 5), 4) == -30
assert net(F(13, 30), 3) == 0
assert F(99, 100) >= F(98, 100) > F(9, 10)
```

One additional minute of review per notice reverses the financial result. Apply the quality and permission gates even when the financial estimate is positive.

## Further reading

[AB-731: Business Case Exercise: Decide Whether an AI Pilot Is Ready to Expand](https://learningpathx.com/news/ab-731-business-case-exercise-decide-whether-an-ai-pilot-is-ready-to-expand.html?utm_source=github&utm_medium=referral&utm_campaign=ab-731_study_pack&utm_content=case_review)
