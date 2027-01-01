---
name: Agent Outage Fallback Roster Planner
description: "Plans what happens when the AI agent goes down: detection, customer message, human roster, and backlog recovery order. Trigger with /agent-outage-fallback-roster-planner, or in plain words such as use Agent Outage Fallback Roster Planner for this. Help trigger: /agent-outage-fallback-roster-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Outage Fallback Roster Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Plans what happens when the AI agent goes down: detection, customer message, human roster, and backlog recovery order.

## How to trigger this skill

**Command style**

- `/agent-outage-fallback-roster-planner`
- `/agent-outage-fallback-roster-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Outage Fallback Roster Planner for this"
- "Plans what happens when the AI agent goes down: detection, customer message, human roster, and backlog recovery order."
- "Run /agent-outage-fallback-roster-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-outage-fallback-roster-planner help`
- "What does /agent-outage-fallback-roster-planner do?"
- "What does this skill do?"
- "Explain the Agent Outage Fallback Roster Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent channels in use
2. staff who can cover
3. peak hours

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define how an outage is detected within minutes.
2. Write the customer facing fallback message per channel.
3. Order backlog recovery by urgency and revenue impact.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT OUTAGE FALLBACK ROSTER PLANNER RESULT
Detection method: <...>
Fallback messages: <...>
Cover roster: <...>
Recovery order: <...>
```

## Honesty rules

- Never leave customers messaging a dead agent with no notice or human path.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent handles website chat and texting, two staff can cover, peak 9am to noon.

Output:

```
AGENT OUTAGE FALLBACK ROSTER PLANNER RESULT
Detection method: Heartbeat check alerts owner if no runs for 30 peak minutes.
Fallback messages: Chat banner and text auto reply give phone number and hours.
Cover roster: Two named staff split chat and text cover.
Recovery order: Recovery order: emergencies, booked jobs, quotes, general questions.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
