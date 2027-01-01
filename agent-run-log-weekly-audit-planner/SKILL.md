---
name: Agent Run Log Weekly Audit Planner
description: "Audits one week of AI agent run logs: completed tasks, human rescues, errors, and cost per successful task. Trigger with /agent-run-log-weekly-audit-planner, or in plain words such as use Agent Run Log Weekly Audit Planner for this. Help trigger: /agent-run-log-weekly-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Run Log Weekly Audit Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Audits one week of AI agent run logs: completed tasks, human rescues, errors, and cost per successful task.

## How to trigger this skill

**Command style**

- `/agent-run-log-weekly-audit-planner`
- `/agent-run-log-weekly-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Run Log Weekly Audit Planner for this"
- "Audits one week of AI agent run logs: completed tasks, human rescues, errors, and cost per successful task."
- "Run /agent-run-log-weekly-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-run-log-weekly-audit-planner help`
- "What does /agent-run-log-weekly-audit-planner do?"
- "What does this skill do?"
- "Explain the Agent Run Log Weekly Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. run log export or summary
2. human rescue count
3. agent tool cost for the week

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Count runs by outcome: done, rescued, failed, abandoned.
2. Find the top three error patterns with example runs.
3. Compute cost per successful task with arithmetic shown.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT RUN LOG WEEKLY AUDIT PLANNER RESULT
Outcome counts: <...>
Top error patterns: <...>
Cost per success: <...>
Fix list: <...>
```

## Honesty rules

- Never judge an agent by demo runs; only real logged runs with rescues counted honestly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Week log: 210 runs, 168 done alone, 30 rescued, 12 failed. Tool cost 84 dollars.

Output:

```
AGENT RUN LOG WEEKLY AUDIT PLANNER RESULT
Outcome counts: 168 done alone, 30 rescued, 12 failed of 210 runs.
Top error patterns: Top errors: wrong appointment times, duplicate messages, missing prices.
Cost per success: 84 dollars over 168 successes equals 0.50 dollars per success, math shown.
Fix list: Fix appointment timezone handling first; it caused most rescues.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
