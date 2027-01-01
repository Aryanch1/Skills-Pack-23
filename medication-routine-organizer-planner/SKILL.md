---
name: Medication Routine Organizer Planner
description: "Organizes a medication routine: pill organizer layout, refill reminders, travel supply, and what to confirm with the pharmacist. Trigger with /medication-routine-organizer-planner, or in plain words such as use Medication Routine Organizer Planner for this. Help trigger: /medication-routine-organizer-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Medication Routine Organizer Planner

Author: Aryanmouli Cherupalli

Theme: Longevity Wellness and Aging in Place Services 2027

Organizes a medication routine: pill organizer layout, refill reminders, travel supply, and what to confirm with the pharmacist.

## How to trigger this skill

**Command style**

- `/medication-routine-organizer-planner`
- `/medication-routine-organizer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Medication Routine Organizer Planner for this"
- "Organizes a medication routine: pill organizer layout, refill reminders, travel supply, and what to confirm with the pharmacist."
- "Run /medication-routine-organizer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/medication-routine-organizer-planner help`
- "What does /medication-routine-organizer-planner do?"
- "What does this skill do?"
- "Explain the Medication Routine Organizer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. medicines and times from labels
2. pharmacy used
3. travel plans

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each medicine to morning, midday, evening, or bedtime from labels.
2. Set refill reminder seven days before running out.
3. List questions for the pharmacist about timing with food.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MEDICATION ROUTINE ORGANIZER PLANNER RESULT
Daily layout: <...>
Refill reminders: <...>
Travel supply plan: <...>
Pharmacist questions: <...>
```

## Honesty rules

- Never change doses, timing, or combinations; organizer layout follows label and pharmacist direction only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Four medicines: two morning, one evening, one bedtime. Pharmacy delivers. Trip next month 10 days.

Output:

```
MEDICATION ROUTINE ORGANIZER PLANNER RESULT
Daily layout: Organizer layout matches label times exactly.
Refill reminders: Refill reminder set 7 days before each bottle ends.
Travel supply plan: Travel supply packed in hand luggage with label copies.
Pharmacist questions: Ask pharmacist about food timing for the evening medicine.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
