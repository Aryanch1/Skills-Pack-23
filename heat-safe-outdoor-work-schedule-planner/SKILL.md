---
name: Heat Safe Outdoor Work Schedule Planner
description: "Schedules outdoor work safely in heat: early hours, shade and water stations, buddy checks, and stop thresholds. Trigger with /heat-safe-outdoor-work-schedule-planner, or in plain words such as use Heat Safe Outdoor Work Schedule Planner for this. Help trigger: /heat-safe-outdoor-work-schedule-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Heat Safe Outdoor Work Schedule Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Schedules outdoor work safely in heat: early hours, shade and water stations, buddy checks, and stop thresholds.

## How to trigger this skill

**Command style**

- `/heat-safe-outdoor-work-schedule-planner`
- `/heat-safe-outdoor-work-schedule-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Heat Safe Outdoor Work Schedule Planner for this"
- "Schedules outdoor work safely in heat: early hours, shade and water stations, buddy checks, and stop thresholds."
- "Run /heat-safe-outdoor-work-schedule-planner on my details"

**Help style** - hear what this skill does without running it:

- `/heat-safe-outdoor-work-schedule-planner help`
- "What does /heat-safe-outdoor-work-schedule-planner do?"
- "What does this skill do?"
- "Explain the Heat Safe Outdoor Work Schedule Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. work type and crew size
2. forecast temperatures given
3. shade and water available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Shift heavy work to early morning hours.
2. Set water, rest, and shade cycle by temperature band.
3. Assign buddy checks for heat illness signs.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HEAT SAFE OUTDOOR WORK SCHEDULE PLANNER RESULT
Work hours: <...>
Rest cycle: <...>
Buddy checks: <...>
Stop threshold: <...>
```

## Honesty rules

- Never push through dizziness, nausea, or confusion in heat; stop, cool, and seek medical help for those signs.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Landscaping crew of three, forecast 98 degrees, shade from truck awning, water cooler on site.

Output:

```
HEAT SAFE OUTDOOR WORK SCHEDULE PLANNER RESULT
Work hours: Heavy digging 6am to 11am; light tasks after.
Rest cycle: Water every 20 minutes, shade rest hourly at this band.
Buddy checks: Buddies check each other for confusion or stopped sweating.
Stop threshold: Stop work at agreed threshold or any heat illness signs.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
