[Juno · AI associate PM(1).html](https://github.com/user-attachments/files/36527371/Juno.AI.associate.PM.1.html)# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://rocketship-dashboard-discovery.lovable.app/

https://claude.ai/artifact/5HtWN2bDBvsZWFhw9dNr5h
[Uploading Juno · AI associate PM(1).html…]()

## What it demonstrates

The one flow this prototype proves: a PM drops messy inputs into Juno and walks away with a
decision-ready brief they can defend in a meeting.

1. Open an initiative (or start one and paste raw sources — meeting notes, Jira, Slack, email).
2. Juno lays it out as a structured decision brief with a live Readiness gauge and four data
   graphics: Scope Pulse, Voice of User, Risk Radar, Action Pipeline.
3. The PM resolves open questions and clicks scope pills to move items from Needs
   clarification → Proposed → Confirmed — the gauge and charts update on the spot.
4. Export the same brief as clean markdown (or per-stakeholder talking points) and send it out.

The point being tested: does a PM trust and actually use a brief that shows its own evidence
gaps — empty sources, unowned actions, a flagged conflict between two numbers — instead of a
confident-looking write-up?

## Debrief

- **What worked:**
  - The readiness gauge plus the four charts made a long brief scannable in seconds — "is this
    ready to take to leadership?" is answered before anyone reads a sentence.
  - Splitting the brief into Visual Overview / Scope & Decisions / Actions & Stakeholders /
    Full Brief removed the wall-of-text problem; people stopped scrolling past the evidence.
  - Inline editing gave instant feedback: flipping one scope pill or ticking an open question
    visibly moves the readiness score, so it feels like a tool, not a document.
  - Sample briefs carrying verbatim customer quotes and an explicit conflict note (ticket
    counts that don't match the loud claim) made the value obvious in a demo.
  - Markdown export produced a clean, paste-ready artifact with no reformatting.
  - The meeting-summary card (attendees, decisions, parking lot) was the section people asked
    for first — good signal the source-to-brief framing is right.

- **What broke / felt like a toy:**
  - Draft generation is not AI. It's deterministic local logic that reorganizes pasted text,
    flags empty sources, and defaults owners to Unassigned. Fine on the sample briefs, but on
    fresh pasted input it doesn't synthesize anything — the biggest gap to the real product.
  - Nothing is connected. Jira, Slack, Outlook and notes are pasted by hand, so the "one
    place, every signal" promise isn't proven.
  - State lives in the browser's local storage — per device, gone if the cache clears. No
    accounts, comments, approvals, or shared viewing.
  - Every number is fictional. Baseline/target and ticket counts are written into sample data,
    so the success metric isn't a live figure.
  - Charts are simple bars with no drill-down: you see "3 high risks", not which one blocks.
  - No search, filter, or sort across initiatives — fine at 3 briefs, a problem at 30.
  - Stakeholder talking points use the same template per group, so they read similar.

- **What I'd change next pass:**
  - Real AI synthesis that must cite evidence for every claim and refuses to fill a section it
    has no source for.
  - Live source connectors (Jira, Slack, calendar/meeting notes) so coverage reflects what was
    actually pulled.
  - Server-side storage with team accounts so a brief is shared and reviewable, not personal.
  - Wire the success metric to a real funnel query so baseline and target are live numbers.
  - Make every chart clickable to drill into items, plus a "what changed since last review" diff.
  - Search/filter across initiatives, and per-stakeholder tailoring that actually differs.
