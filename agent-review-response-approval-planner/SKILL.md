---
name: Agent Review Response Approval Planner
description: "Sets rules for AI drafted review responses: which reviews auto post, which need owner approval, and how negative reviews are handled. Trigger with /agent-review-response-approval-planner, or in plain words such as use Agent Review Response Approval Planner for this. Help trigger: /agent-review-response-approval-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Review Response Approval Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Sets rules for AI drafted review responses: which reviews auto post, which need owner approval, and how negative reviews are handled.

## How to trigger this skill

**Command style**

- `/agent-review-response-approval-planner`
- `/agent-review-response-approval-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Review Response Approval Planner for this"
- "Sets rules for AI drafted review responses: which reviews auto post, which need owner approval, and how negative reviews are handled."
- "Run /agent-review-response-approval-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-review-response-approval-planner help`
- "What does /agent-review-response-approval-planner do?"
- "What does this skill do?"
- "Explain the Agent Review Response Approval Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. review platforms used
2. owner tone preferences
3. topics that must escalate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Auto approve only short positive reviews with template variety.
2. Route negative, detailed, or legal sounding reviews to the owner.
3. Ban fake detail: responses may only reference what the review said.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT REVIEW RESPONSE APPROVAL PLANNER RESULT
Auto post rules: <...>
Owner approval rules: <...>
Negative review path: <...>
Template variety rule: <...>
```

## Honesty rules

- Never post a response claiming facts not in the review, and never argue with a reviewer in public.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Google and Yelp reviews, owner wants warm brief tone, injury or billing complaints escalate.

Output:

```
AGENT REVIEW RESPONSE APPROVAL PLANNER RESULT
Auto post rules: Five star short reviews auto post from rotating templates.
Owner approval rules: Three stars and below wait for owner approval.
Negative review path: Negative path: thank, apologize for experience, offer offline contact.
Template variety rule: Templates rotate so consecutive responses never repeat wording.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
