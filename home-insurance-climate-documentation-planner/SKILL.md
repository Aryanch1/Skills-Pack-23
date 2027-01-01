---
name: Home Insurance Climate Documentation Planner
description: "Builds climate claim documentation before disaster: room by room photo inventory, receipts, policy limits, and offsite copies. Trigger with /home-insurance-climate-documentation-planner, or in plain words such as use Home Insurance Climate Documentation Planner for this. Help trigger: /home-insurance-climate-documentation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Insurance Climate Documentation Planner

Author: Aryanmouli Cherupalli

Theme: Climate Adaptation Home Services 2027

Builds climate claim documentation before disaster: room by room photo inventory, receipts, policy limits, and offsite copies.

## How to trigger this skill

**Command style**

- `/home-insurance-climate-documentation-planner`
- `/home-insurance-climate-documentation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Insurance Climate Documentation Planner for this"
- "Builds climate claim documentation before disaster: room by room photo inventory, receipts, policy limits, and offsite copies."
- "Run /home-insurance-climate-documentation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-insurance-climate-documentation-planner help`
- "What does /home-insurance-climate-documentation-planner do?"
- "What does this skill do?"
- "Explain the Home Insurance Climate Documentation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. policy type and limits given
2. rooms and major items
3. where documents stored

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Photograph every room and major item serial numbers.
2. Store copies outside the home: cloud and trusted person.
3. List policy exclusions the user must confirm with insurer.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME INSURANCE CLIMATE DOCUMENTATION PLANNER RESULT
Inventory method: <...>
Offsite copies: <...>
Exclusions to confirm: <...>
Update rhythm: <...>
```

## Honesty rules

- Never state what a policy covers beyond the documents the user provided; insurer wording decides.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Homeowners policy, flood not included, photos only on phone, receipts in desk drawer.

Output:

```
HOME INSURANCE CLIMATE DOCUMENTATION PLANNER RESULT
Inventory method: Room by room video plus serial photos for electronics.
Offsite copies: Copies to cloud folder and sister in another state.
Exclusions to confirm: Confirm flood, sewer backup, and wildfire smoke cleanup wording.
Update rhythm: Update inventory after major purchases and yearly.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
