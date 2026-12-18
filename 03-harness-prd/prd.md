# AI PRD · Juno

## Problem & user

A PM spends hours rebuilding context from scattered Jira, Slack, and Outlook threads before they can write a spec. Juno (pillar: drafting specs; archetype: Tool-Using Copilot) drafts a cited first-pass spec from a raw idea, meeting notes, and related threads, for the PM to review. The boring killer is the thread-to-spec draft. Success is a draft that is faster to fix than to write from scratch; the baseline is not yet measured and will be captured in the pilot.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Jira, Slack, and Outlook items found from the PM's idea and notes: last 90 days, max 100, only what the PM can access. Coverage line on every run. |
| 02 Tools | Read: search, fetch, run checks. Draft: spec, actions, talking points, gap flags. Write: save, export, memory entries (confirmed). Send: none. |
| 03 Loop | 5 turns, 60 seconds. Ends as DONE_VERIFIED, DONE_UNVERIFIED, or HANDED_BACK, with the reason. |
| 04 Memory | Per PM: spec template, decision log, glossary. 90-day expiry. The PM approves entries and outranks Juno. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked |
| 06 Verification | Automated checks on citations, owners, numbers, dates, and labels. Failures marked Unverified. Human spot-check in the pilot. |

## 01 Context · Data Requirements

- **Required sources:** The PM's raw idea and notes; Jira epics, tickets, and comments; Slack threads and Outlook emails the PM can already access. In the prototype these are pasted or mocked.
- **Deliberate exclusions:** Private channels and DMs, HR and legal mailboxes, and confidential items, because a shared draft must not expose what its readers can't see. Also anything older than 90 days or beyond 100 items; the coverage line says how many were dropped.
- **How fresh it must be:** Searched at run time with no cache. Each draft shows a "built from" time and is marked stale if a cited source changes.
- **When a source is unreachable:** Fail loudly. The coverage line names it, Juno stops until the PM acknowledges it, then the draft continues labeled Partial with the missing source named.

## 02 Tools · System Capabilities

- **The verb list:**
  - **Read:** `search_jira`, `search_slack`, `search_outlook`, `fetch_item`, `run_checks`.
  - **Draft:** `draft_spec`, `draft_actions` (owner only if a source names one, otherwise "Unassigned"), `draft_talking_points`, `flag_gap`.
  - **Write (PM confirms):** `save_draft`, `export_draft`, `propose_memory_entry`.
  - **Send:** none.

  Every tool returns the same result format (status ok, empty, or error, plus items, error code, and message), never blank text. Calls time out after 10 seconds (proposed), with no retry.
- **Deliberate omissions:** No tool to post, send email, edit Jira tickets, or assign owners, because each acts in front of other people and is hard to undo. None for customer messages or legal interpretation; those go to the human PM.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 5 turns: up to 2 searches, 1 draft, 1 check, and 1 repair.
- **Escalation trigger:** Juno hands back to the PM, with the reason, if a check still fails after the repair, a source is unreachable and unacknowledged, the topic is legal or contractual, the input is too ambiguous, or 60 seconds of active time pass (the clock pauses while it waits for the PM).
- **Latency and cost target:** Hard limit of 60 seconds. Proposed targets, to be measured in the pilot: under 45 seconds and under $0.50 per draft.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Per PM: spec template, decision log, glossary. Per session: the current draft and pulled items. No raw messages or personal details.
- **How long it keeps it:** Entries expire after 90 days unless the PM re-confirms them.
- **Write rules:** Juno only proposes entries and the PM approves each one. A PM correction replaces the old entry. Text in Slack or email never writes to memory.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification:** Read is auto because it changes nothing and stays within the PM's access; widening scope needs confirmation. Draft is auto because only the PM sees it and it can be discarded. Write is confirm because it changes Juno's own store, and a wrong entry would shape later drafts. Send is blocked because it reaches other people at once and can't be undone. Text inside sources is data, never instructions.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** The PM sees the pulled-items list first. Then every citation must point to a pulled item, every owner must appear in the source its line cites ("Unassigned" passes), every number and date must be in the inputs, and every scope item must be labeled Confirmed, Proposed, or NEEDS CLARIFICATION. The bar is zero failures. In the pilot, a human checks 5 citations per draft, and at least 90% must hold up.
- **Failure behavior:** One repair attempt, then the failing lines are shown marked Unverified with a list at the top. Nothing is silently dropped.

## Out of scope

Posting, sending email, editing Jira tickets, assigning owners, customer communications, legal interpretation, and any write to Jira, Slack, or Outlook. Predictive scores such as churn or success likelihood are also not built. These are decisions on the record, not omissions.
