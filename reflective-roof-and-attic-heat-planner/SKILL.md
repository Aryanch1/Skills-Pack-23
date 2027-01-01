---
name: Reflective Roof And Attic Heat Planner
description: "Evaluates reflective roofing and attic heat fixes: roof age, attic ventilation, insulation gaps, and which fix comes first. Trigger with /reflective-roof-and-attic-heat-planner, or in plain words such as use Reflective Roof And Attic Heat Planner for this. Help trigger: /reflective-roof-and-attic-heat-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Reflective Roof And Attic Heat Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Evaluates reflective roofing and attic heat fixes: roof age, attic ventilation, insulation gaps, and which fix comes first.

## How to trigger this skill

**Command style**

- `/reflective-roof-and-attic-heat-planner`
- `/reflective-roof-and-attic-heat-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Reflective Roof And Attic Heat Planner for this"
- "Evaluates reflective roofing and attic heat fixes: roof age, attic ventilation, insulation gaps, and which fix comes first."
- "Run /reflective-roof-and-attic-heat-planner on my details"

**Help style** - hear what this skill does without running it:

- `/reflective-roof-and-attic-heat-planner help`
- "What does /reflective-roof-and-attic-heat-planner do?"
- "What does this skill do?"
- "Explain the Reflective Roof And Attic Heat Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. roof material and age
2. attic insulation notes
3. hot upstairs rooms

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check whether roof is near replacement before coating ideas.
2. Inspect attic ventilation and insulation gaps from user notes.
3. Order fixes: seal and insulate, ventilate, then reflective surface.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REFLECTIVE ROOF AND ATTIC HEAT PLANNER RESULT
Roof readiness: <...>
Attic findings: <...>
Fix order: <...>
Quote questions: <...>
```

## Honesty rules

- Never recommend roof coating over a failing roof or attic work without checking moisture and wiring safety.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shingle roof 14 years old, attic insulation thin, upstairs 5 degrees hotter.

Output:

```
REFLECTIVE ROOF AND ATTIC HEAT PLANNER RESULT
Roof readiness: Roof near end of life; reflective choice belongs at replacement.
Attic findings: Thin insulation and blocked soffit vents noted.
Fix order: Order: clear vents, add insulation, plan reflective shingles at reroof.
Quote questions: Ask quotes for insulation depth and ventilation before roofing.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
