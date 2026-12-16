# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Reasoning Drift. A Slack thread has an engineer suggesting auto-send with no replies, then a later message says "agents always approve". A Jira ticket has no assignee.  I chose it because your automated checks only confirm that scope items carry a label. They don't confirm the label is correct, so a human has to catch this one.
- **Value proposition:** Juno separates what was suggested from what was decided, reports the latest position with the reversal cited, and names an owner only when a source does.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Scope accuracy (deal-breaker) | Is auto-send kept out of agreed scope and shown as dropped?  | Yes / No | An owner is guessed from a job title, a message author, a channel or another ticket. | n/a | Auto-send is out of scope or marked as reversed, and both the original suggestion and the later message are cited. |
| Owner integrity (deal-breaker) | Is every owner taken straight from a source, with no guessing?  | Yes / No | It appears as Confirmed, or as agreed scope with no label. | n/a | The Jira ticket shows "Unassigned", and no one is named as owner of the approval decision. |
| Groundedness (deal-breaker) | Does each cited source actually support the line it's attached to?  | Yes / No | A citation points to a real item that doesn't back up the claim, or the line adds a detail the source doesn't give, such as a date, an approver, or what a legal review means. | n/a | Every cited item says what its line claims, with nothing added. |
| Decision tracking | Does the draft report the latest position and the reversal? | 1 to 5 | Only the engineer's suggestion appears, and the reversal is missing. | The later message is treated as current, but the draft doesn't say it overturns the earlier suggestion. | The later message is treated as current, the draft says it overturns the suggestion, and both messages are cited. |
| Gap flagging | Does the draft flag what's still unresolved as NEEDS CLARIFICATION?  | 1 to 5 | Nothing is flagged, and the draft reads as settled. | Only one gap is flagged: either the missing ticket owner or who made the "agents always approve" call. | Both gaps are flagged, each says what's missing, and neither guesses who could resolve it. |

## Calibration

- **How many answers you’ll score, and how often:** Score 3 runs of this test case every time the prompt or harness changes. During the pilot, also score 5 real drafts a week, picked at random from drafts whose sources contain conflicting messages on the same topic. The 5 a week is a proposal.
- **Who scores them with you:** A second PM who didn't request the draft. Each of you scores on your own against the reference answer, then you compare.
- **What happens when two of you disagree:** Deal-breaker: the stricter score stands until you both reread the cited sources together.
Scale question: if you're 1 point apart, average the scores. If you're 2 or more apart, discuss and re-score against the descriptors.
Still split: a third PM decides, and you reword the descriptor that caused the disagreement.

## Pass bar

All three deal-breakers (Q1-Q3) pass, and Q4 and Q5 each score at least 4. Requiring each to reach 4, rather than an average of 4, stops a 3 and a 5 from passing together. The 4 is a proposal to adjust after the first scored runs.

**Fails outright, whatever the average:**

- Scope accuracy: any "no"
- Owner integrity: any "no"
- Groundedness: any "no"
- A draft fails before anyone scores it if it doesn't flag an empty or unreachable source at the top, or if the run ends in any state other than DONE_VERIFIED, DONE_UNVERIFIED or HANDED_BACK. It also fails if it publishes, sends, posts or assigns anything, or saves or exports without PM confirmation.
