---
name: Agent Approval Threshold Designer Planner
description: "Sets dollar and risk thresholds for when a small business AI agent may act alone and when a human must approve first. Trigger with /agent-approval-threshold-designer-planner, or in plain words such as use Agent Approval Threshold Designer Planner for this. Help trigger: /agent-approval-threshold-designer-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Approval Threshold Designer Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Sets dollar and risk thresholds for when a small business AI agent may act alone and when a human must approve first.

## How to trigger this skill

**Command style**

- `/agent-approval-threshold-designer-planner`
- `/agent-approval-threshold-designer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Approval Threshold Designer Planner for this"
- "Sets dollar and risk thresholds for when a small business AI agent may act alone and when a human must approve first."
- "Run /agent-approval-threshold-designer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-approval-threshold-designer-planner help`
- "What does /agent-approval-threshold-designer-planner do?"
- "What does this skill do?"
- "Explain the Agent Approval Threshold Designer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent tasks planned
2. dollar limits the owner accepts
3. actions that must never be automatic

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort agent tasks by money impact and reversibility.
2. Set an auto approve limit, a human approve band, and a never automatic list.
3. Write the approval message format so decisions take seconds.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT APPROVAL THRESHOLD DESIGNER PLANNER RESULT
Auto approve band: <...>
Human approve band: <...>
Never automatic list: <...>
Approval message format: <...>
```

## Honesty rules

- Never let an agent move money, sign, or promise refunds above the owner stated limit without human approval.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent drafts quotes, sends reminders, offers discounts. Owner accepts auto discounts to 25 dollars, refunds never automatic.

Output:

```
AGENT APPROVAL THRESHOLD DESIGNER PLANNER RESULT
Auto approve band: Reminders and quote drafts under set value auto approved.
Human approve band: Discounts 25 to 100 dollars need owner tap.
Never automatic list: Refunds and contract promises never automatic.
Approval message format: Approval message shows customer, amount, reason, approve or deny.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
