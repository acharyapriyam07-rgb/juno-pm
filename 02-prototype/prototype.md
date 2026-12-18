[Juno · AI associate PM(1).html](https://github.com/user-attachments/files/36527371/Juno.AI.associate.PM.1.html)

# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://rocketship-dashboard-discovery.lovable.app/

https://claude.ai/artifact/5HtWN2bDBvsZWFhw9dNr5h
[Uploading Juno · AI associate PM(1).html…]()

## What it demonstrates

A clickable Juno workspace on mock data. A PM opens an initiative and sees a brief with coverage flags, customer vs. internal evidence, scope labeled Confirmed, Proposed, or Needs Clarification, open questions, risks, actions with owners, and talking points per stakeholder. It shows how Juno's trust signals can be visible at a glance. It does not prove Juno can produce an accurate brief from real sources.

## Debrief

**What worked:**
 - The readiness gauge and four graphics make weak spots obvious without reading anything. The payment recovery sample, with an empty Outlook source and no customer voice, shows this best.
- Clicking a scope pill, ticking a question, or changing an action's status updates the score and graphics right away.
- Splitting it into Brief, Risks and actions, Talking points, and Inputs keeps each screen easy to scan.

**What broke / felt like a toy:**
- All the data is hand-written, so it shows the layout, not accuracy.
- "Generate brief" runs on simple text rules, not AI, so real messy input gives rough results.
- Citations are just labels. You can't click one to see the source, and none of the PRD's automated checks are built, so nothing ever shows as Unverified.
- The readiness score uses weights I picked myself, not ones tested against anything.
- Edits save only in your own browser, so anyone you share it with starts from the samples.

**What I'd change next pass:**
- Run a real Claude call on pasted inputs and show the result next to the PRD's checks.
- Make citations open the exact source snippet, and mark failing lines Unverified.
- Test it on one real past feature and report what actually happened.
- Rethink or drop the single readiness score.
