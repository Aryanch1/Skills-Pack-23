---
name: Agent No Show Reduction Reminder Planner
description: "Designs appointment reminders that cut no shows: timing, confirm or reschedule options, and deposit policy wording. Trigger with /agent-no-show-reduction-reminder-planner, or in plain words such as use Agent No Show Reduction Reminder Planner for this. Help trigger: /agent-no-show-reduction-reminder-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent No Show Reduction Reminder Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations 2027

Designs appointment reminders that cut no shows: timing, confirm or reschedule options, and deposit policy wording.

## How to trigger this skill

**Command style**

- `/agent-no-show-reduction-reminder-planner`
- `/agent-no-show-reduction-reminder-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent No Show Reduction Reminder Planner for this"
- "Designs appointment reminders that cut no shows: timing, confirm or reschedule options, and deposit policy wording."
- "Run /agent-no-show-reduction-reminder-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-no-show-reduction-reminder-planner help`
- "What does /agent-no-show-reduction-reminder-planner do?"
- "What does this skill do?"
- "Explain the Agent No Show Reduction Reminder Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. appointment type and lead time
2. current no show rate if known
3. deposit policy

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set reminder at booking, 48 hours, and morning of appointment.
2. Give one tap confirm and one tap reschedule in every reminder.
3. Write deposit wording plainly before booking, not after.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT NO SHOW REDUCTION REMINDER PLANNER RESULT
Reminder timing: <...>
Confirm and reschedule design: <...>
Deposit wording: <...>
Measure rule: <...>
```

## Honesty rules

- Never charge a no show fee that was not disclosed before booking.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dental cleanings booked 3 weeks out, no show rate about 15 percent, no deposit currently.

Output:

```
AGENT NO SHOW REDUCTION REMINDER PLANNER RESULT
Reminder timing: Reminders at booking, 48 hours before, and 8am same day.
Confirm and reschedule design: Confirm or reschedule buttons in text and email.
Deposit wording: No deposit; instead two no shows moves patient to same day booking only.
Measure rule: Measure no show rate monthly against the 15 percent baseline.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
