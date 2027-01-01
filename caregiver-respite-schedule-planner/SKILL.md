---
name: Caregiver Respite Schedule Planner
description: "Builds a respite schedule for a family caregiver: cover people, handover notes, emergency contacts, and guilt free breaks. Trigger with /caregiver-respite-schedule-planner, or in plain words such as use Caregiver Respite Schedule Planner for this. Help trigger: /caregiver-respite-schedule-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Caregiver Respite Schedule Planner

Author: Aryanmouli Cherupalli

Theme: Longevity Wellness and Aging in Place Services 2027

Builds a respite schedule for a family caregiver: cover people, handover notes, emergency contacts, and guilt free breaks.

## How to trigger this skill

**Command style**

- `/caregiver-respite-schedule-planner`
- `/caregiver-respite-schedule-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Caregiver Respite Schedule Planner for this"
- "Builds a respite schedule for a family caregiver: cover people, handover notes, emergency contacts, and guilt free breaks."
- "Run /caregiver-respite-schedule-planner on my details"

**Help style** - hear what this skill does without running it:

- `/caregiver-respite-schedule-planner help`
- "What does /caregiver-respite-schedule-planner do?"
- "What does this skill do?"
- "Explain the Caregiver Respite Schedule Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. care duties and hours
2. family or friends who can cover
3. caregiver break needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List duties that need cover versus duties that can pause.
2. Match cover people to time blocks they actually offered.
3. Write a one page handover: medicines routine, contacts, quirks.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CAREGIVER RESPITE SCHEDULE PLANNER RESULT
Duty split: <...>
Cover schedule: <...>
Handover page: <...>
Emergency contacts: <...>
```

## Honesty rules

- Never schedule respite that leaves the care recipient with someone unable to handle stated medical needs.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Daughter cares for father daily, brother can cover weekends, neighbor weekday evenings, needs two full days monthly.

Output:

```
CAREGIVER RESPITE SCHEDULE PLANNER RESULT
Duty split: Daily duties listed; laundry and errands can pause.
Cover schedule: Brother covers two Saturdays monthly; neighbor two evenings weekly.
Handover page: Handover page covers routine, doctor number, calming preferences.
Emergency contacts: Emergency contacts printed on fridge and in phones.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
