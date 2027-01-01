---
name: Social Connection Weekly Plan Planner
description: "Plans weekly social connection for someone living alone: calls, groups, volunteering, and low energy options for hard days. Trigger with /social-connection-weekly-plan-planner, or in plain words such as use Social Connection Weekly Plan Planner for this. Help trigger: /social-connection-weekly-plan-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Social Connection Weekly Plan Planner

Author: Aryanmouli Cherupalli

Theme: Longevity Wellness and Aging in Place Services 2027

Plans weekly social connection for someone living alone: calls, groups, volunteering, and low energy options for hard days.

## How to trigger this skill

**Command style**

- `/social-connection-weekly-plan-planner`
- `/social-connection-weekly-plan-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Social Connection Weekly Plan Planner for this"
- "Plans weekly social connection for someone living alone: calls, groups, volunteering, and low energy options for hard days."
- "Run /social-connection-weekly-plan-planner on my details"

**Help style** - hear what this skill does without running it:

- `/social-connection-weekly-plan-planner help`
- "What does /social-connection-weekly-plan-planner do?"
- "What does this skill do?"
- "Explain the Social Connection Weekly Plan Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. interests and past groups
2. transport options
3. energy pattern

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Anchor two fixed social events weekly.
2. Add one low effort option: phone call or short visit.
3. Match activities to transport actually available.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SOCIAL CONNECTION WEEKLY PLAN PLANNER RESULT
Fixed anchors: <...>
Low effort options: <...>
Transport match: <...>
Hard day fallback: <...>
```

## Honesty rules

- Never frame loneliness as a personal failure or promise health outcomes from a social calendar.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Lives alone, likes gardening and church, drives daytime only, tired evenings.

Output:

```
SOCIAL CONNECTION WEEKLY PLAN PLANNER RESULT
Fixed anchors: Anchors: Wednesday garden club, Sunday church with ride arranged.
Low effort options: Low effort: Tuesday phone call with sister, porch visit neighbor.
Transport match: All activities daytime; evening events excluded by transport limit.
Hard day fallback: Hard day fallback: one short call counts, no guilt rule.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
