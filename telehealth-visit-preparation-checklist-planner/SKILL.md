---
name: Telehealth Visit Preparation Checklist Planner
description: "Prepares a telehealth visit: connection test, medicine list, symptom timeline, questions, and a backup phone plan. Trigger with /telehealth-visit-preparation-checklist-planner, or in plain words such as use Telehealth Visit Preparation Checklist Planner for this. Help trigger: /telehealth-visit-preparation-checklist-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Telehealth Visit Preparation Checklist Planner

Author: Aryanmouli Cherupalli

Theme: Longevity Wellness and Aging in Place Services 2027

Prepares a telehealth visit: connection test, medicine list, symptom timeline, questions, and a backup phone plan.

## How to trigger this skill

**Command style**

- `/telehealth-visit-preparation-checklist-planner`
- `/telehealth-visit-preparation-checklist-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Telehealth Visit Preparation Checklist Planner for this"
- "Prepares a telehealth visit: connection test, medicine list, symptom timeline, questions, and a backup phone plan."
- "Run /telehealth-visit-preparation-checklist-planner on my details"

**Help style** - hear what this skill does without running it:

- `/telehealth-visit-preparation-checklist-planner help`
- "What does /telehealth-visit-preparation-checklist-planner do?"
- "What does this skill do?"
- "Explain the Telehealth Visit Preparation Checklist Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. appointment type and platform
2. medicines taken
3. symptoms and questions

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Test camera, microphone, and login the day before.
2. Write medicine list with doses from bottles, not memory.
3. Order questions by importance in case time runs short.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TELEHEALTH VISIT PREPARATION CHECKLIST PLANNER RESULT
Tech test: <...>
Medicine list: <...>
Symptom timeline: <...>
Question order: <...>
```

## Honesty rules

- Never interpret symptoms or suggest what diagnosis to ask for; preparation only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Follow up video visit Thursday, takes three medicines, knee pain questions, shaky wifi.

Output:

```
TELEHEALTH VISIT PREPARATION CHECKLIST PLANNER RESULT
Tech test: Test call Wednesday; sit near router for visit.
Medicine list: Medicine list copied from bottle labels with doses.
Symptom timeline: Knee pain timeline: started March, worse on stairs, noted plainly.
Question order: Top three questions listed first; backup phone number ready.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
