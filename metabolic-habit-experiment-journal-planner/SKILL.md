---
name: Metabolic Habit Experiment Journal Planner
description: "Runs one metabolic habit experiment at a time: post meal walks, protein at breakfast, or late snack cutoff, with simple tracking. Trigger with /metabolic-habit-experiment-journal-planner, or in plain words such as use Metabolic Habit Experiment Journal Planner for this. Help trigger: /metabolic-habit-experiment-journal-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Metabolic Habit Experiment Journal Planner

Author: Aryanmouli Cherupalli

Theme: Longevity Wellness and Aging in Place Services 2027

Runs one metabolic habit experiment at a time: post meal walks, protein at breakfast, or late snack cutoff, with simple tracking.

## How to trigger this skill

**Command style**

- `/metabolic-habit-experiment-journal-planner`
- `/metabolic-habit-experiment-journal-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Metabolic Habit Experiment Journal Planner for this"
- "Runs one metabolic habit experiment at a time: post meal walks, protein at breakfast, or late snack cutoff, with simple tracking."
- "Run /metabolic-habit-experiment-journal-planner on my details"

**Help style** - hear what this skill does without running it:

- `/metabolic-habit-experiment-journal-planner help`
- "What does /metabolic-habit-experiment-journal-planner do?"
- "What does this skill do?"
- "Explain the Metabolic Habit Experiment Journal Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. habit the user wants to test
2. current routine
3. tracking method preferred

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick one habit and a 14 day test window.
2. Define the daily yes or no measure before starting.
3. Review energy and hunger notes alongside adherence.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
METABOLIC HABIT EXPERIMENT JOURNAL PLANNER RESULT
Experiment choice: <...>
Daily measure: <...>
Tracking format: <...>
Review rule: <...>
```

## Honesty rules

- Never interpret glucose or lab values, recommend medication changes, or promise weight outcomes.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Wants to test 10 minute walks after dinner, eats dinner 8pm, tracks in phone notes.

Output:

```
METABOLIC HABIT EXPERIMENT JOURNAL PLANNER RESULT
Experiment choice: Experiment: 10 minute walk after dinner for 14 days.
Daily measure: Measure: walked yes or no plus hunger note at 10pm.
Tracking format: Phone note template with date, walk, hunger 1 to 5.
Review rule: Review adherence first; keep, adjust, or drop the habit.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
