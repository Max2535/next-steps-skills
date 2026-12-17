---
name: next-steps
description: Use when the user asks to summarize a conversation, document, or work session into next steps / action items (e.g. "สรุป next step", "ต่อไปทำอะไร", "what's next", "action items").
---

# Next Steps

Turn everything in scope into a short, ordered list of concrete actions. The output is a to-do list the user can act on immediately, not a recap of what was discussed.

## Scope

- Default scope: the entire current conversation, including attached files and tool results.
- If the user points at something specific (a document, a thread, a meeting note, a repo state), use only that.
- If the scope is empty or too thin to produce real actions, say so in one line and ask what to summarize.

## Process

1. Collect raw material from the scope:
   - decisions already made
   - work started but not finished
   - open questions and undecided choices
   - blockers and things waiting on someone else
   - commitments ("I'll do X", "we should Y")
2. Drop anything already done. Mention completed work only if a next step depends on it.
3. Convert each remaining item into an action: verb + concrete object + done criterion.
   - Bad: "Look into auth"
   - Good: "Decide JWT vs session auth for the tenant API — done when the choice is written in the ADR"
4. Split any item that would take more than about half a day into smaller steps.
5. Order by dependency first, then by impact. Step 1 must be something the user can start right now with no missing input.
6. Cap the list at 7 steps. Move the overflow to "Later".

## Output format

```
**สถานะตอนนี้:** <one line: where things stand>

**Next steps**
1. <action> — done when <criterion> [owner] [depends on: #n, if any]
2. ...

**รอตัดสินใจ / Open questions**
- <question> — blocks #n

**Later**
- <item not needed yet>
```

- Omit "Open questions" and "Later" when they are empty.
- Owner is one of: `me` (the user), `Claude`, or a named person. Omit it when every step is the user's.
- For any step with owner `Claude`, end the reply by offering to start on it now.

## Rules

- Every step must be traceable to something in the scope. A step that was not discussed but is clearly needed is allowed only when marked `(suggested)`.
- Do not invent deadlines, owners, or estimates. Include them only when stated in the scope.
- An open question is not a step. Either write it as a decision action ("Decide A vs B") or list it under Open questions with the step it blocks.
- No recap of the discussion beyond the one-line status. No closing summary.
- Reply in the user's language (Thai when they write Thai) and keep technical terms in English.
