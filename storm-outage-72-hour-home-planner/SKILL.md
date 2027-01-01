---
name: Storm Outage 72 Hour Home Planner
description: "Plans 72 hours without power: water, food that needs no cooking, light, phone charging, medicine cooling, and neighbor checks. Trigger with /storm-outage-72-hour-home-planner, or in plain words such as use Storm Outage 72 Hour Home Planner for this. Help trigger: /storm-outage-72-hour-home-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Storm Outage 72 Hour Home Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Plans 72 hours without power: water, food that needs no cooking, light, phone charging, medicine cooling, and neighbor checks.

## How to trigger this skill

**Command style**

- `/storm-outage-72-hour-home-planner`
- `/storm-outage-72-hour-home-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Storm Outage 72 Hour Home Planner for this"
- "Plans 72 hours without power: water, food that needs no cooking, light, phone charging, medicine cooling, and neighbor checks."
- "Run /storm-outage-72-hour-home-planner on my details"

**Help style** - hear what this skill does without running it:

- `/storm-outage-72-hour-home-planner help`
- "What does /storm-outage-72-hour-home-planner do?"
- "What does this skill do?"
- "Explain the Storm Outage 72 Hour Home Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. household size
2. medical needs needing power or cooling
3. supplies on hand

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute water and food for 72 hours, arithmetic shown.
2. Plan phone charging rotation from power banks or car.
3. Solve medicine cooling with cooler and ice plan, pharmacist confirmed.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
STORM OUTAGE 72 HOUR HOME PLANNER RESULT
Water and food math: <...>
Charging plan: <...>
Medicine cooling: <...>
Neighbor check plan: <...>
```

## Honesty rules

- Never run a generator indoors or in a garage; carbon monoxide rules stated every time generators are mentioned.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Family of four, insulin needs cooling, two power banks, canned food some.

Output:

```
STORM OUTAGE 72 HOUR HOME PLANNER RESULT
Water and food math: Water 12 gallons for four people three days, math shown.
Charging plan: Power banks rotate phones; car charging only outdoors, engine safety noted.
Medicine cooling: Cooler with ice packs; pharmacist asked about insulin temperature range.
Neighbor check plan: Check elderly neighbor morning and evening during outage.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
