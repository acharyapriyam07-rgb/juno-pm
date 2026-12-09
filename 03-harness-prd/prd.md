# AI PRD · Juno

## Problem & user

Product managers at RocketShip spend hours rebuilding context from Jira epics, Slack threads, Outlook emails, and meeting notes before they can write a spec, and open questions often surface only after engineering starts. Juno (pillar: drafting specs; archetype: Tool-Using Copilot) takes a raw idea and meeting notes, finds the related Jira, Slack, and Outlook content on its own, and returns a cited first-draft spec with open questions, action items with owners (only where a source names one), and talking points for each stakeholder. Every output is a draft for the PM to review. The boring killer is the thread-to-spec draft: unglamorous, used on every feature, and checkable against its sources. Success is a reviewable draft that takes less time to fix than to write from scratch; the baseline time is not yet measured and will be captured in the pilot.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Jira, Slack, and Outlook items found from the PM's idea and notes, last 90 days, max 100 items, only what the PM can access; every run opens with a coverage line. |
| 02 Tools | Read: search and fetch across the three sources, run checks. Draft: spec, actions, talking points, gap flags. Write: save, export, memory entries (all confirmed). Send: none built. |
| 03 Loop | 5 turns per request, 60-second hard stop; hands back to the PM on a failed check, an unacknowledged empty or unreachable source, or a legal or contract topic. |
| 04 Memory | Per PM: spec template, decision log, glossary. 90-day expiry unless re-confirmed. The PM approves every entry and outranks the model. |
| 05 Permissions | read auto (PM's access only) · draft auto · write confirm (Juno's own store only) · send blocked |
| 06 Verification | Automated checks on citations, owners, numbers, dates, and scope labels; failures are shown as Unverified, never dropped; a human spot-checks 5 citations per draft in the pilot. |

## 01 Context · Data Requirements

- **Required sources:** The PM's raw idea and meeting notes (pasted into the dashboard); Jira epics, linked tickets, and comments; Slack threads in channels the PM can already access; Outlook emails in the PM's own mailbox. Search starts from the epic ID, project, key terms, and named people found in the idea and notes. Each pulled item is tagged with why it matched. In the current prototype these inputs are pasted or mocked, and live reads are the target state.
- **Deliberate exclusions:** Private channels and direct messages, HR and legal mailboxes, and anything marked confidential, because a shared draft must not leak what the audience cannot already see. Items older than 90 days unless the PM widens the range. Anything beyond the 100-item cap is dropped, and the coverage line states how many. During testing, anything written after the PM's original spec is removed, so the test is not contaminated by hindsight.
- **How fresh it must be:** Sources are searched at run time with no cache, so a change in Jira, Slack, or Outlook appears in the next run. Every draft carries a "built from" timestamp and is marked stale if a cited source changes after that time.
- **When a source is unreachable:** Fail loudly. The coverage line names the source as empty or unreachable, and Juno stops until the PM acknowledges it. After acknowledgment, the draft continues but is labeled Partial and says which source is missing. It never presents partial data as complete.

## 02 Tools · System Capabilities

- **The verb list:**
  - `search_jira`, `search_slack`, `search_outlook` (read): query a source within the PM's access, date range, and item cap.
  - `fetch_item` (read): get the full text of one found item for citation.
  - `run_checks` (read): run the automated verification checks on a draft.
  - `draft_spec` (draft): produce the spec sections with citations and status labels.
  - `draft_actions` (draft): list pending action items; an owner is filled in only if a source names one, otherwise "Unassigned".
  - `draft_talking_points` (draft): produce talking points and asks for Leadership, UX, Engineering, and Other.
  - `flag_gap` (draft): mark NEEDS CLARIFICATION, source conflicts, and coverage gaps.
  - `save_draft` and `export_draft` (write): store or export a draft; each needs PM confirmation.
  - `propose_memory_entry` (write): suggest a decision-log or glossary entry; it takes effect only when the PM approves it.
- **Deliberate omissions:** No tool to post to Slack, send email, create or edit Jira tickets, or assign owners. Each would act in front of other people and is hard to undo, and the product's value is a reviewed draft, not an autonomous action. There is also no tool to write external customer communications and none to interpret contracts or legal terms; those route to the human PM.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 5 turns per request: up to 2 search rounds (a second round only to broaden once if the first finds too little), 1 draft, 1 automated check, and 1 repair attempt on failing lines only. No further turns.
- **Escalation trigger:** Juno stops and hands back to the PM when (1) a check still fails after the repair, with failing lines marked Unverified; (2) a source is empty or unreachable and the PM has not acknowledged it; (3) the request touches a contract, legal term, or regulator; (4) the 60-second hard stop is reached; or (5) the pulled items are too ambiguous to draft from, in which case it returns what it has with gaps flagged.
- **Latency and cost target:** Proposed targets, to be measured in the pilot rather than assumed: most drafts finish in under 45 seconds, with the 60-second hard stop as the ceiling, and cost stays under $0.50 per draft. Both targets are revised once real runs exist.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Per PM: the spec template, a decision log (decision, date, who decided, source link), and a glossary of product terms and acronyms. Per session: the current draft and the list of pulled items. Per turn: working notes only. Raw Slack and Outlook messages and PII are never stored, and memory is not shared between PMs.
- **How long it keeps it:** Decision-log and glossary entries expire after 90 days unless the PM re-confirms them. The session draft and pulled-items list end with the session unless the PM saves the draft. The spec template stays until the PM changes it.
- **Write rules:** Juno can only propose memory entries. The PM approves every one, and when the PM corrects Juno, the PM's version replaces the old entry and the old value is deleted. Text found inside Slack or Outlook can never write to memory.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification:** Read is auto because it changes nothing and is limited to what the PM can already access; widening the date range or project scope needs the PM's confirmation, since that is where over-collection starts. Draft is auto because a draft only appears in the dashboard, reaches no one else, and can be discarded at no cost. Write is confirm because it changes Juno's own store (saved drafts, exports, memory entries) and a wrong entry would quietly shape later drafts; writing to Jira, Slack, or Outlook is not built at all, which makes it blocked in practice. Send is blocked because a message or post reaches other people immediately and cannot be recalled, so the blast radius is highest and recoverability lowest. Text inside Slack or Outlook is treated as data, never as instructions, so a message saying "assign this to Sam" cannot trigger an action.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Automated checks run on every draft before the PM sees it: every citation points to an item in the pulled list; every named owner appears in a source; no number or date appears that is absent from the inputs; every scope item is labeled Confirmed, Proposed (not confirmed), or NEEDS CLARIFICATION. The bar is zero failures. The PM also sees the list of pulled items first and can remove any, and the draft cites only items on that list. In the pilot, a human spot-checks 5 citations per draft, and the pilot continues only if at least 90% hold up, because the automated checks confirm that a source exists but not that it supports the claim.
- **Failure behavior:** One repair attempt on the failing lines only. If a check still fails, the draft is shown with those lines marked Unverified and a list of what failed at the top. Nothing is silently dropped or fixed without a note, and the PM decides what to do next.

## Out of scope

Not in the verb list, so not built: posting to Slack, sending email, creating or editing Jira tickets, assigning owners, drafting external customer communications, and interpreting contracts, legal terms, or regulator matters. Blocked actions: send, and any write to Jira, Slack, or Outlook. Predictive scores such as churn or success likelihood are also not built, because there is no historical data to calibrate them. These are decisions on the record, not omissions.
