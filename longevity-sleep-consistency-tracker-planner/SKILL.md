---
name: Longevity Sleep Consistency Tracker Planner
description: "Tracks sleep consistency for longevity habits: fixed wake time, light exposure, caffeine cutoff, and weekly review without medical claims. Trigger with /longevity-sleep-consistency-tracker-planner, or in plain words such as use Longevity Sleep Consistency Tracker Planner for this. Help trigger: /longevity-sleep-consistency-tracker-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Longevity Sleep Consistency Tracker Planner

Author: Aryanmouli Cherupalli

Theme: Longevity Wellness and Aging in Place Services 2027

Tracks sleep consistency for longevity habits: fixed wake time, light exposure, caffeine cutoff, and weekly review without medical claims.

## How to trigger this skill

**Command style**

- `/longevity-sleep-consistency-tracker-planner`
- `/longevity-sleep-consistency-tracker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Longevity Sleep Consistency Tracker Planner for this"
- "Tracks sleep consistency for longevity habits: fixed wake time, light exposure, caffeine cutoff, and weekly review without medical claims."
- "Run /longevity-sleep-consistency-tracker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/longevity-sleep-consistency-tracker-planner help`
- "What does /longevity-sleep-consistency-tracker-planner do?"
- "What does this skill do?"
- "Explain the Longevity Sleep Consistency Tracker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current sleep and wake times
2. work schedule
3. caffeine and screen habits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set one fixed wake time for seven days including weekends.
2. Add morning light and caffeine cutoff rules the user chooses.
3. Review consistency score weekly, not single bad nights.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LONGEVITY SLEEP CONSISTENCY TRACKER PLANNER RESULT
Wake time anchor: <...>
Light and caffeine rules: <...>
Consistency score: <...>
Weekly review: <...>
```

## Honesty rules

- Never diagnose sleep disorders or sell supplements; persistent sleep problems belong with a clinician.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sleeps midnight to 7am weekdays, 2am to 10am weekends, coffee at 4pm, desk job.

Output:

```
LONGEVITY SLEEP CONSISTENCY TRACKER PLANNER RESULT
Wake time anchor: Wake anchor 7am daily for the trial week.
Light and caffeine rules: Morning walk light before 9am; caffeine cutoff noon.
Consistency score: Score counts days wake time within 30 minutes of anchor.
Weekly review: Review after 7 days; adjust one variable only.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
