---
name: Rainwater Drainage Yard Audit Planner
description: "Audits yard drainage: downspout discharge, low spots, driveway runoff, and rain garden or French drain suitability. Trigger with /rainwater-drainage-yard-audit-planner, or in plain words such as use Rainwater Drainage Yard Audit Planner for this. Help trigger: /rainwater-drainage-yard-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Rainwater Drainage Yard Audit Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Audits yard drainage: downspout discharge, low spots, driveway runoff, and rain garden or French drain suitability.

## How to trigger this skill

**Command style**

- `/rainwater-drainage-yard-audit-planner`
- `/rainwater-drainage-yard-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Rainwater Drainage Yard Audit Planner for this"
- "Audits yard drainage: downspout discharge, low spots, driveway runoff, and rain garden or French drain suitability."
- "Run /rainwater-drainage-yard-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/rainwater-drainage-yard-audit-planner help`
- "What does /rainwater-drainage-yard-audit-planner do?"
- "What does this skill do?"
- "Explain the Rainwater Drainage Yard Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. downspout locations
2. low spots after rain
3. soil type if known

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Trace each downspout to where water actually lands.
2. Mark low spots holding water over 24 hours.
3. Match fix to spot: extension, regrade, rain garden, or drain.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RAINWATER DRAINAGE YARD AUDIT PLANNER RESULT
Downspout trace: <...>
Low spot map: <...>
Fix per spot: <...>
Digging safety: <...>
```

## Honesty rules

- Never dig without utility marking, and never drain water onto a neighbor property as the fix.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Downspouts discharge at foundation, backyard low spot ponds two days, clay soil.

Output:

```
RAINWATER DRAINAGE YARD AUDIT PLANNER RESULT
Downspout trace: Three downspouts end at foundation; extensions first fix.
Low spot map: Backyard low spot mapped away from house and neighbor line.
Fix per spot: Extensions now; rain garden candidate at low spot with clay caveat.
Digging safety: Call utility marking before any digging.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
