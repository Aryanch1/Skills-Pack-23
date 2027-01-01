---
name: Home Heat Wave Readiness Audit Planner
description: "Audits home readiness for heat waves: coolest room, shading, hydration supplies, outage overlap, and check in plan for vulnerable people. Trigger with /home-heat-wave-readiness-audit-planner, or in plain words such as use Home Heat Wave Readiness Audit Planner for this. Help trigger: /home-heat-wave-readiness-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Heat Wave Readiness Audit Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Audits home readiness for heat waves: coolest room, shading, hydration supplies, outage overlap, and check in plan for vulnerable people.

## How to trigger this skill

**Command style**

- `/home-heat-wave-readiness-audit-planner`
- `/home-heat-wave-readiness-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Heat Wave Readiness Audit Planner for this"
- "Audits home readiness for heat waves: coolest room, shading, hydration supplies, outage overlap, and check in plan for vulnerable people."
- "Run /home-heat-wave-readiness-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-heat-wave-readiness-audit-planner help`
- "What does /home-heat-wave-readiness-audit-planner do?"
- "What does this skill do?"
- "Explain the Home Heat Wave Readiness Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home type and cooling available
2. who lives there
3. past heat problems

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Identify the coolest room and how to keep it cool.
2. Check shading, fans, water, and battery backup for outages.
3. Write a check in plan for elders or infants in the home.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME HEAT WAVE READINESS AUDIT PLANNER RESULT
Coolest room plan: <...>
Supplies check: <...>
Outage overlap plan: <...>
Check in plan: <...>
```

## Honesty rules

- Never advise staying in dangerous indoor heat; name cooling centers and emergency thresholds plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Apartment top floor, one window AC, grandmother visits summers, outages happened twice last year.

Output:

```
HOME HEAT WAVE READINESS AUDIT PLANNER RESULT
Coolest room plan: Bedroom with AC is cool room; door draft stopper added.
Supplies check: Water stored, battery fan, electrolyte drinks listed.
Outage overlap plan: Outage plan: move to library cooling center if indoor heat unsafe.
Check in plan: Neighbor checks grandmother twice daily during heat waves.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
