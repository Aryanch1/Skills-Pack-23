---
name: Agent Invoice Reminder Tone Ladder Planner
description: "Builds an invoice reminder tone ladder for an agent: friendly nudge, firm notice, final notice, and human takeover point. Trigger with /agent-invoice-reminder-tone-ladder-planner, or in plain words such as use Agent Invoice Reminder Tone Ladder Planner for this. Help trigger: /agent-invoice-reminder-tone-ladder-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Invoice Reminder Tone Ladder Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Builds an invoice reminder tone ladder for an agent: friendly nudge, firm notice, final notice, and human takeover point.

## How to trigger this skill

**Command style**

- `/agent-invoice-reminder-tone-ladder-planner`
- `/agent-invoice-reminder-tone-ladder-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Invoice Reminder Tone Ladder Planner for this"
- "Builds an invoice reminder tone ladder for an agent: friendly nudge, firm notice, final notice, and human takeover point."
- "Run /agent-invoice-reminder-tone-ladder-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-invoice-reminder-tone-ladder-planner help`
- "What does /agent-invoice-reminder-tone-ladder-planner do?"
- "What does this skill do?"
- "Explain the Agent Invoice Reminder Tone Ladder Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. payment terms
2. typical late payer patterns
3. when owner takes over

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write three reminder stages matched to days late.
2. Include invoice copy and payment link in every stage.
3. Set the day a human calls instead of the agent messaging.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT INVOICE REMINDER TONE LADDER PLANNER RESULT
Stage timing: <...>
Message tone per stage: <...>
Payment link rule: <...>
Human takeover day: <...>
```

## Honesty rules

- Never threaten collections, legal action, or credit reporting the business has not actually decided to do.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Terms net 14, most pay by day 20, owner takes over at day 45.

Output:

```
AGENT INVOICE REMINDER TONE LADDER PLANNER RESULT
Stage timing: Stages day 15 friendly, day 25 firm, day 38 final notice.
Message tone per stage: Tone stays professional; each message carries invoice and pay link.
Payment link rule: Payment link tested before the ladder goes live.
Human takeover day: Day 45 owner calls personally; agent stops messaging.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
