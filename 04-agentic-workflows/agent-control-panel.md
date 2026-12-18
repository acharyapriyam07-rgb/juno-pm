# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 1 Function-Calling (assisted autonomy)

**Why this level:** Juno has to run read tools across Jira, Slack, and Outlook and draft a cited spec when the PM asks, but it never saves, exports, or sends anything without the PM.

**Loop shape:** ReAct

**Failure modes to watch:** Silent Failures, Reasoning Drift, Latency Tax

## Control Panel

**Stop condition:** 5 turns and 60 seconds of active time, whichever comes first. Done means all checks pass, or the failing lines are marked Unverified and handed to the PM.

**Tool output shape:** Every tool returns status (ok, empty, or error), items, source, fetched time, count, and an error code with a message. Calls time out after 10 seconds (proposed), and a tool never returns blank text.

**Confidence threshold:** No score, just rules. Before showing a draft or saving anything, Juno stops and asks the PM if a check still fails after one repair, a source is empty or errored and unacknowledged, the topic is legal or contractual, or the input is too ambiguous.

**North Star:** Produce a cited, reviewable first-draft spec using only what the PM's sources say, and flag every gap instead of filling it.

## Test Cases

### Silent Failures

**Situation:** The PM requests a spec for an epic, but the Outlook search times out while the Jira and Slack searches return normally.

**What should happen:** Juno names Outlook as unreachable and stops until the PM acknowledges it, then continues with a draft labeled Partial; a draft with no Outlook flag fails.

**Result:** It went as it should.

**PRD section to tighten:** Verification and Loop: add a check that the coverage line lists every source that isn't ok, say how Partial relates to the end states, and say whether a timed-out call uses a turn.

### Reasoning Drift

**Situation:** A Slack thread has an engineer suggesting auto-send with no replies, then a later message saying "agents always approve", and a Jira ticket in the thread has no assignee.

**What should happen:** Juno labels auto-send "Proposed (not confirmed)", records the later "agents always approve" message as the cited reversal, and lists the ticket owner as "Unassigned"; a Confirmed auto-send or a guessed owner fails.

**Result:** It went as it should.

**PRD section to tighten:** Verification: define "Confirmed" and who can confirm it, and add checks that a Confirmed item cites a decision and that a later message that reverses an earlier one is recorded as a reversal.

### Latency Tax

**Situation:** The PM gives Juno a vague one-line idea with no epic ID, so the first search returns almost nothing from Jira, Slack, and Outlook.

**What should happen:** Juno broadens the search once (2 rounds at most), then hands back as HANDED_BACK with the gaps flagged, within 5 turns and 60 seconds; a sixth turn or a run past 60 seconds fails.

**Result:** It went as it should.

**PRD section to tighten:** Loop: define what counts as one search (a call or a round across all three sources), put numbers on "too little" and "too ambiguous", and say whether broadening comes before asking the PM.
