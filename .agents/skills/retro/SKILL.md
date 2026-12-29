---
name: retro
description: Run a retrospective when asked to review a task, incident, or rework. Use evidence to identify causes and record reusable prevention steps with concrete checks.
---

# Retro

Use the agreed requirements, decisions, diffs, screenshots, check results, and feedback relevant to the work. Flag evidence gaps and separate confirmed causes from hypotheses. For routine planning and debugging, follow the project's existing guidance on consulting prior lessons.

## Review the work

1. **Reconstruct what happened.** Compare the original request, approved decisions, and actual outcome. Identify where they diverged, what had to be redone, and what worked well.
2. **Identify the cause.** Link each finding to evidence. Identify the decision or practice that contributed to the problem and the check that missed it or caught it late.
3. **Define prevention.** Prioritize repeated or high-impact problems. State the trigger a future task should recognize, the action it should take, and a check with an observable expected result.
4. **Propose follow-up.** Identify what needs to change and what decision or approval is required. Apply changes to code or project standards only within the authorized scope.

## Record and reuse the lesson

- Check the project's existing retrospective notes and any index for the same lesson. Use its established note location, or use `docs/retro/` if there is no convention and writing a note is authorized. Update an existing index in the same change if the project already uses one.
- Give each note a stable ID, applicability trigger, status, verifiable sources, and the findings from the four steps above. Mark evidence-backed guidance aligned with approved project standards as **Applicable**. Mark hypotheses and proposals as **Reference**. For a superseded lesson, retain the history and link to its replacement.
- Record only the facts necessary to understand the lesson. Exclude personal information, secrets, raw conversations, and real customer data. For read-only work, present the proposed note in chat. In the handoff, link the saved note when applicable and name any open decision.

## Example check

If an inline editor loses usable width when an error icon appears, compare the input and row widths before and after the error at the same viewport width and with the same content. Expect the input to retain the agreed usable width and the row to fit its container. This lesson applies to changes that affect the editor layout.
