---
name: next-steps
description: Use when the user asks to summarize a conversation, document, or work session into next steps / action items (e.g. "what's next", "next steps", "action items", "what should I do now"), including when asked with no context.
---

# Next Steps

Turn everything in scope into a short, ordered list of concrete actions. The output is a to-do list the user can act on immediately, not a recap of what was discussed.

## Scope

Resolve the scope in this order and stop at the first one that yields real material:

1. **Explicit target.** The user points at something specific (a document, a thread, a meeting note, a repo state). Use only that.
2. **Current conversation.** It contains substantive work: decisions, unfinished tasks, open questions. Use all of it, including attached files and tool results.
3. **Nothing specified and the conversation is empty or thin.** Do not ask what to summarize. Gather context yourself and recommend next steps from it:
   - **Session state**: the task list, project docs and instructions (CLAUDE.md, README, TASKS/TODO files), and the working directory when there is one (`git status`, current branch, recent commits, uncommitted changes, failing tests).
   - **Memory**: memory files and project memory, plus past-chat search or recent-chat tools when the session has them. Look for ongoing areas, unfinished work, pending decisions, and stated plans.
4. **Still nothing.** Say so in one line and ask one question about what the user is working on.

When the scope comes from step 3:

- Add a `Source:` line under the status naming where the steps came from (for example "last session on the auth migration", "uncommitted changes on branch feat/billing").
- Memory can be stale. Verify anything cheap to check (file exists, branch state, whether a task is already done) before listing it. Tag what could not be verified with `(from memory, unverified)`.
- If the context shows one clearly most recent or most active thread, give the full list for that thread.
- If it shows several unrelated threads, do not merge them. Show the top 2-3 threads with 1-3 steps each, most recently active first, and ask which one to expand.
- Use only work and project context. Leave out personal or sensitive details found in memory unless the user raised them in this conversation.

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
**Status:** <one line: where things stand>
**Source:** <only when the scope came from session state or memory>

**Next steps**
1. <action> — done when <criterion> [owner] [depends on: #n, if any]
2. ...

**Open questions**
- <question> — blocks #n

**Later**
- <item not needed yet>
```

- Omit "Open questions" and "Later" when they are empty.
- Owner is one of: `me` (the user), `Claude`, or a named person. Omit it when every step is the user's.
- For any step with owner `Claude`, end the reply by offering to start on it now.

## Rules

- Every step must be traceable to something in the scope: the conversation, the session state, or memory. A step that has no such source but is clearly needed is allowed only when marked `(suggested)`.
- Do not invent deadlines, owners, or estimates. Include them only when stated in the scope.
- An open question is not a step. Either write it as a decision action ("Decide A vs B") or list it under Open questions with the step it blocks.
- No recap of the discussion beyond the one-line status. No closing summary.
- Reply in the user's language, translating the section labels (Status, Source, Next steps, Open questions, Later) into it. Keep technical terms in English.
