---
name: Home Water Leak Detection Routine Planner
description: "Sets a leak detection routine: meter checks, sensor placement, shutoff valve knowledge, and a monthly walk through. Trigger with /home-water-leak-detection-routine-planner, or in plain words such as use Home Water Leak Detection Routine Planner for this. Help trigger: /home-water-leak-detection-routine-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Water Leak Detection Routine Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Sets a leak detection routine: meter checks, sensor placement, shutoff valve knowledge, and a monthly walk through.

## How to trigger this skill

**Command style**

- `/home-water-leak-detection-routine-planner`
- `/home-water-leak-detection-routine-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Water Leak Detection Routine Planner for this"
- "Sets a leak detection routine: meter checks, sensor placement, shutoff valve knowledge, and a monthly walk through."
- "Run /home-water-leak-detection-routine-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-water-leak-detection-routine-planner help`
- "What does /home-water-leak-detection-routine-planner do?"
- "What does this skill do?"
- "Explain the Home Water Leak Detection Routine Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home plumbing age
2. sensors owned or budget
3. shutoff valve location known

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Place sensors at water heater, under sinks, and laundry.
2. Teach every adult the main shutoff location and direction.
3. Schedule monthly meter and under sink checks.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME WATER LEAK DETECTION ROUTINE PLANNER RESULT
Sensor placement: <...>
Shutoff knowledge: <...>
Monthly checks: <...>
Leak response steps: <...>
```

## Honesty rules

- Never ignore a running meter with all taps off; that pattern means find the leak or call a plumber.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: House 25 years old, no sensors yet, shutoff in basement, water bill rose last month.

Output:

```
HOME WATER LEAK DETECTION ROUTINE PLANNER RESULT
Sensor placement: Sensors planned water heater, kitchen sink, laundry first.
Shutoff knowledge: Shutoff labeled with tag and direction arrow.
Monthly checks: Monthly meter read with taps off; photo logged.
Leak response steps: Response: shut off, photograph, call plumber, notify insurer if damage.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
