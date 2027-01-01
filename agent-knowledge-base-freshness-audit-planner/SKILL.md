---
name: Agent Knowledge Base Freshness Audit Planner
description: "Audits the documents an AI agent answers from: outdated prices, old policies, missing pages, and an owner review rhythm. Trigger with /agent-knowledge-base-freshness-audit-planner, or in plain words such as use Agent Knowledge Base Freshness Audit Planner for this. Help trigger: /agent-knowledge-base-freshness-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Knowledge Base Freshness Audit Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Audits the documents an AI agent answers from: outdated prices, old policies, missing pages, and an owner review rhythm.

## How to trigger this skill

**Command style**

- `/agent-knowledge-base-freshness-audit-planner`
- `/agent-knowledge-base-freshness-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Knowledge Base Freshness Audit Planner for this"
- "Audits the documents an AI agent answers from: outdated prices, old policies, missing pages, and an owner review rhythm."
- "Run /agent-knowledge-base-freshness-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-knowledge-base-freshness-audit-planner help`
- "What does /agent-knowledge-base-freshness-audit-planner do?"
- "What does this skill do?"
- "Explain the Agent Knowledge Base Freshness Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. documents the agent uses
2. last updated dates if known
3. questions customers ask most

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Flag documents older than the business change cycle.
2. Match top customer questions to documents that answer them.
3. Assign an owner and monthly review date per document.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT KNOWLEDGE BASE FRESHNESS AUDIT PLANNER RESULT
Stale documents: <...>
Unanswered top questions: <...>
Document owners: <...>
Review rhythm: <...>
```

## Honesty rules

- Never let an agent answer from a price list or policy nobody has verified as current.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent uses price list from 8 months ago, FAQ, service area page. Customers ask warranty terms most.

Output:

```
AGENT KNOWLEDGE BASE FRESHNESS AUDIT PLANNER RESULT
Stale documents: Price list flagged stale; verify before agent quotes again.
Unanswered top questions: Warranty question has no source document; gap named.
Document owners: Owner assigned per document with named backup.
Review rhythm: Monthly 30 minute review; changes logged with dates.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
