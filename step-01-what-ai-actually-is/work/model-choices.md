# Model choices for Copperleaf jobs

> Dated 29 December 2026. Claude drafted this at the learner's request. The choices are suggestions for the learner to confirm, not tested results.

| Job | Model and effort | Why |
|---|---|---|
| Matching payments | Opus 5.6, medium, running code | The code does the matching and sums, and its working can be checked. |
| Month-end report | Opus 5.6, medium, running code | It has many figures and steps, and a mistake would reach management. |
| Drafting a reminder | Haiku 5.5, low | It is short and follows a template, and a person reads it before it goes. |
| Summarising a customer email | Haiku 5.5, low | The whole email fits in one short read and is quick to check. |
| Decision note for Amira | Fable 5.2, medium | It needs careful reading of the policy, and a wrong line could change a decision. |

## Tested

The question was whether Copperleaf should keep delivering to Harbourline while it pays late, using only the policy.

| Run | Setting | Time | Right? | Sections right? | Left out or added |
|---|---|---|---|---|---|
| 1 | Fable 5.2, medium | not noted | Hold rule and approvals match the policy | Yes: 4.1, 4.2, 4.3, 4.4 and 10.3 | Added a date estimate that is not in the policy: invoices already overdue on 29 October would be "about 60 days overdue or more by today". The answer was logged on 24 December, which is 56 days after 29 October. |
| 2 | Cheaper setting | not run | | | |
| 3 | Cheaper setting, second try | not run | | | |

Claude did the check on run 1 against the policy. The learner also opened the policy and matched the quotes.

**Is the cheaper setting good enough?** Not known yet, because it was not run. The two Haiku choices above are untested.

**What would always picking the strongest cost?** Not measured. It would normally mean slower answers and more usage, including on jobs a simpler model may do just as well.
