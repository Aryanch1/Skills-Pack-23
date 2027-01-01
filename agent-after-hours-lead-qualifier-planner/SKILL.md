---
name: Agent After Hours Lead Qualifier Planner
description: "Designs an after hours AI lead qualifier that answers, asks three qualifying questions, and books a callback without overpromising. Trigger with /agent-after-hours-lead-qualifier-planner, or in plain words such as use Agent After Hours Lead Qualifier Planner for this. Help trigger: /agent-after-hours-lead-qualifier-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent After Hours Lead Qualifier Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Designs an after hours AI lead qualifier that answers, asks three qualifying questions, and books a callback without overpromising.

## How to trigger this skill

**Command style**

- `/agent-after-hours-lead-qualifier-planner`
- `/agent-after-hours-lead-qualifier-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent After Hours Lead Qualifier Planner for this"
- "Designs an after hours AI lead qualifier that answers, asks three qualifying questions, and books a callback without overpromising."
- "Run /agent-after-hours-lead-qualifier-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-after-hours-lead-qualifier-planner help`
- "What does /agent-after-hours-lead-qualifier-planner do?"
- "What does this skill do?"
- "Explain the Agent After Hours Lead Qualifier Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. business services and service area
2. qualifying questions that matter
3. callback hours offered

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write the greeting that discloses it is an automated assistant.
2. Pick three qualifying questions: need, location, urgency.
3. Set handoff rules for emergencies and angry callers.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT AFTER HOURS LEAD QUALIFIER PLANNER RESULT
Greeting with disclosure: <...>
Three questions: <...>
Callback booking rule: <...>
Emergency handoff: <...>
```

## Honesty rules

- Never let the agent pretend to be human, quote firm prices, or promise arrival times it cannot guarantee.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Plumbing company, serves one county, callbacks 8am to 6pm, emergencies are burst pipes.

Output:

```
AGENT AFTER HOURS LEAD QUALIFIER PLANNER RESULT
Greeting with disclosure: Greeting states automated assistant answering after hours.
Three questions: Questions: what is leaking, address area, is water shut off.
Callback booking rule: Callback booked next business morning in caller chosen window.
Emergency handoff: Burst pipe with active flooding routes to on call human immediately.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
