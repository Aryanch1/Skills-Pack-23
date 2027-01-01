---
name: Agent Quote Expiry Followup Guardrail Planner
description: "Plans agent follow ups before quotes expire: timing, tone, discount limits, and a stop rule so customers are never spammed. Trigger with /agent-quote-expiry-followup-guardrail-planner, or in plain words such as use Agent Quote Expiry Followup Guardrail Planner for this. Help trigger: /agent-quote-expiry-followup-guardrail-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Quote Expiry Followup Guardrail Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Plans agent follow ups before quotes expire: timing, tone, discount limits, and a stop rule so customers are never spammed.

## How to trigger this skill

**Command style**

- `/agent-quote-expiry-followup-guardrail-planner`
- `/agent-quote-expiry-followup-guardrail-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Quote Expiry Followup Guardrail Planner for this"
- "Plans agent follow ups before quotes expire: timing, tone, discount limits, and a stop rule so customers are never spammed."
- "Run /agent-quote-expiry-followup-guardrail-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-quote-expiry-followup-guardrail-planner help`
- "What does /agent-quote-expiry-followup-guardrail-planner do?"
- "What does this skill do?"
- "Explain the Agent Quote Expiry Followup Guardrail Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. quote validity period
2. follow up channels allowed
3. maximum discount agent may offer

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Schedule follow ups at midpoint and two days before expiry.
2. Write tone ladder: helpful reminder, then expiry notice, then close.
3. Cap agent discount authority and require approval beyond it.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT QUOTE EXPIRY FOLLOWUP GUARDRAIL PLANNER RESULT
Follow up schedule: <...>
Tone ladder: <...>
Discount cap: <...>
Stop rule: <...>
```

## Honesty rules

- Never extend a quote expiry or invent scarcity the business did not set.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Quotes valid 14 days, email and text allowed, agent discount cap 5 percent.

Output:

```
AGENT QUOTE EXPIRY FOLLOWUP GUARDRAIL PLANNER RESULT
Follow up schedule: Follow ups day 7 and day 12, none after expiry plus one close note.
Tone ladder: Reminder, expiry notice, polite close with reopen option.
Discount cap: Agent may offer up to 5 percent; more needs owner approval.
Stop rule: Stop after close note or any opt out, permanently for that quote.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
