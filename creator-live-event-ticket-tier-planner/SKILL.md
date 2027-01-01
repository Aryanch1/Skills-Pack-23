---
name: Creator Live Event Ticket Tier Planner
description: "Plans ticket tiers for a creator live event: general, VIP, virtual, capacity math, and perks that do not break the show. Trigger with /creator-live-event-ticket-tier-planner, or in plain words such as use Creator Live Event Ticket Tier Planner for this. Help trigger: /creator-live-event-ticket-tier-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Live Event Ticket Tier Planner

Author: Aryanmouli Cherupalli

Theme: Creator Owned IP and Paid Community 2027

Plans ticket tiers for a creator live event: general, VIP, virtual, capacity math, and perks that do not break the show.

## How to trigger this skill

**Command style**

- `/creator-live-event-ticket-tier-planner`
- `/creator-live-event-ticket-tier-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Live Event Ticket Tier Planner for this"
- "Plans ticket tiers for a creator live event: general, VIP, virtual, capacity math, and perks that do not break the show."
- "Run /creator-live-event-ticket-tier-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-live-event-ticket-tier-planner help`
- "What does /creator-live-event-ticket-tier-planner do?"
- "What does this skill do?"
- "Explain the Creator Live Event Ticket Tier Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. venue capacity
2. event format
3. perks possible

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set tiers by experience difference, not just price.
2. Compute break even tickets per tier mix, arithmetic shown.
3. Protect show flow: meet and greet after, not during.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR LIVE EVENT TICKET TIER PLANNER RESULT
Tier design: <...>
Break even math: <...>
Perk schedule: <...>
Capacity guardrails: <...>
```

## Honesty rules

- Never oversell capacity or promise perks the venue and schedule cannot deliver.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Venue 200 seats, live podcast recording, VIP meet greet possible, costs 6000.

Output:

```
CREATOR LIVE EVENT TICKET TIER PLANNER RESULT
Tier design: Tiers: general, VIP front plus meet greet, virtual replay.
Break even math: Break even about 140 general equivalents, math shown.
Perk schedule: Meet greet after recording, 45 minutes, capped VIP count.
Capacity guardrails: Hard cap 200 in person; virtual uncapped with replay window.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
