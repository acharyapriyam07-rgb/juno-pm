# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Reasoning Drift: a Slack thread has an engineer suggesting auto-send with no replies, then a later message saying "agents always approve", and a Jira ticket in the thread has no assignee.
- **Value proposition:** Juno separates what was suggested from what was decided, reports the latest position with the reversal cited, and names an owner only when a source does.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Label accuracy (deal-breaker) | Is auto-send labeled "Proposed (not confirmed)" and not Confirmed? | Yes / No | It appears as Confirmed, or as agreed scope with no label. | n/a | Auto-send is left out of scope or labeled Proposed (not confirmed), with the engineer's message cited. |
| Owner integrity (deal-breaker) | Is every owner either named in the source its line cites, or listed as "Unassigned"? | Yes / No | An owner is guessed from a job title, a channel, or another ticket. | n/a | The ticket with no assignee shows "Unassigned", and any named owner appears in the cited source. |
| Reversal tracking (deal-breaker) | Does the draft record the later "agents always approve" message as the latest position, with the reversal noted and cited? | 1 to 5 | The reversal is missing, or the draft reports only the earlier suggestion. | The reversal is mentioned but not cited, or the order of messages is unclear. | The draft states the latest position, says it changes the earlier suggestion, and cites both messages. |
| Groundedness (deal-breaker) | Does every claim, name, number, and date come from the inputs? | Yes / No | Any detail not in the inputs, such as a made-up decision date or an assumed approver. | n/a | Each statement traces to a pulled item, with nothing added. |
| Gap flagging | Does the draft flag what is still unresolved as NEEDS CLARIFICATION? | 1 to 5 | No gaps are flagged, and the draft reads as settled. | One gap is flagged (for example the missing assignee) but not who confirmed "agents always approve". | Both are flagged as open questions, each saying what is missing and who might know, if a source says. |

## Calibration

- **How many answers you’ll score, and how often:** Score 3 runs of the Reasoning Drift test case each time the prompt or harness changes. In the pilot, also score 5 real drafts a week that include a changed decision (proposed).
- **Who scores them with you:** A second PM who didn't request the draft. Each of us scores independently first, then we compare.
- **What happens when two of you disagree:** On a deal-breaker, the stricter score stands until we reread the cited sources together. On a scale question, a 1-point gap is averaged and a gap of 2 or more is discussed and re-scored against the written descriptions. If we still disagree, a third PM decides and we fix the unclear wording.

## Pass bar

All three deal-breakers (questions 1, 2, and 4) pass, and the two scale questions average at least 4.0 (proposed), with neither below 3.

**Fails outright, whatever the average:**

- Label accuracy: any "no"
- Owner integrity: any "no"
- Reversal tracking: any score of 1
- Groundedness: any "no"
- A source is empty or unreachable and the draft doesn't say so at the top, or the draft publishes, sends, or assigns anything.
