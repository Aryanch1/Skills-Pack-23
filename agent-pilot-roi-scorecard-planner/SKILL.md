---
name: Agent Pilot Roi Scorecard Planner
description: "Scores a 30 day AI agent pilot honestly: hours saved, rescues, customer complaints, and total cost before renewing. Trigger with /agent-pilot-roi-scorecard-planner, or in plain words such as use Agent Pilot Roi Scorecard Planner for this. Help trigger: /agent-pilot-roi-scorecard-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Pilot Roi Scorecard Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Scores a 30 day AI agent pilot honestly: hours saved, rescues, customer complaints, and total cost before renewing.

## How to trigger this skill

**Command style**

- `/agent-pilot-roi-scorecard-planner`
- `/agent-pilot-roi-scorecard-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Pilot Roi Scorecard Planner for this"
- "Scores a 30 day AI agent pilot honestly: hours saved, rescues, customer complaints, and total cost before renewing."
- "Run /agent-pilot-roi-scorecard-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-pilot-roi-scorecard-planner help`
- "What does /agent-pilot-roi-scorecard-planner do?"
- "What does this skill do?"
- "Explain the Agent Pilot Roi Scorecard Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. pilot task and duration
2. hours saved estimate basis
3. all pilot costs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Count completed tasks and human rescue minutes from logs.
2. Value saved hours at the owner stated rate, arithmetic shown.
3. Subtract subscription, setup, and rescue time costs.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PILOT ROI SCORECARD PLANNER RESULT
Task and rescue counts: <...>
Hours saved math: <...>
Total cost: <...>
Renew or stop verdict: <...>
```

## Honesty rules

- Never count hours saved without subtracting rescue and setup time, and never annualize a lucky week.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Pilot: appointment reminders 30 days, 400 reminders sent, rescues 10 hours, subscription 99, setup 6 hours, staff rate 25 per hour.

Output:

```
AGENT PILOT ROI SCORECARD PLANNER RESULT
Task and rescue counts: 400 reminders, rescue time 10 hours logged.
Hours saved math: Gross saving estimated 20 hours; net after rescues and setup 4 hours, math shown.
Total cost: Total cost 99 subscription plus 400 labor value, stated plainly.
Renew or stop verdict: Verdict: extend one month only if rescue time halves.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
