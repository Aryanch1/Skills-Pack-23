---
name: Wildfire Smoke Indoor Air Planner
description: "Plans indoor air during wildfire smoke: one clean room, filter choices, sealing gaps, and activity changes on smoke days. Trigger with /wildfire-smoke-indoor-air-planner, or in plain words such as use Wildfire Smoke Indoor Air Planner for this. Help trigger: /wildfire-smoke-indoor-air-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Wildfire Smoke Indoor Air Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Plans indoor air during wildfire smoke: one clean room, filter choices, sealing gaps, and activity changes on smoke days.

## How to trigger this skill

**Command style**

- `/wildfire-smoke-indoor-air-planner`
- `/wildfire-smoke-indoor-air-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Wildfire Smoke Indoor Air Planner for this"
- "Plans indoor air during wildfire smoke: one clean room, filter choices, sealing gaps, and activity changes on smoke days."
- "Run /wildfire-smoke-indoor-air-planner on my details"

**Help style** - hear what this skill does without running it:

- `/wildfire-smoke-indoor-air-planner help`
- "What does /wildfire-smoke-indoor-air-planner do?"
- "What does this skill do?"
- "Explain the Wildfire Smoke Indoor Air Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home size and rooms
2. air purifier or HVAC filter type
3. asthma or sensitivity in household

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Choose one clean room with fewest windows and doors.
2. Match filter upgrade to equipment the user owns.
3. List smoke day changes: exercise indoors, windows closed, masks for errands.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WILDFIRE SMOKE INDOOR AIR PLANNER RESULT
Clean room choice: <...>
Filter plan: <...>
Sealing list: <...>
Smoke day routine: <...>
```

## Honesty rules

- Never claim a purifier makes smoke exposure safe for someone with asthma; follow their clinician plan.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three bedroom house, HVAC with basic filters, child with asthma, smoke weeks each summer.

Output:

```
WILDFIRE SMOKE INDOOR AIR PLANNER RESULT
Clean room choice: Child bedroom as clean room, door towel seal during smoke.
Filter plan: Upgrade HVAC filter to highest rating system allows, verified with manual.
Sealing list: Seal window gaps in clean room with removable tape.
Smoke day routine: Smoke days: indoor play, clinician asthma plan followed, masks for trips out.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
