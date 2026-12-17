# next-steps-skills

A Claude skill that turns a whole conversation, document, or work session into a short, ordered list of concrete next steps.

Long sessions end with decisions, half-finished work, and open questions scattered across the thread. Asking for a "summary" gives you a recap of what was said. This skill gives you a to-do list instead: what to do, in what order, and how to know each item is done.

## Example

After a long session about a multi-tenant API, you type:

```
what's next
```

Claude replies:

```
Status: Tenant isolation design is agreed; auth approach and migration order are still open.

Next steps
1. Decide JWT vs session auth for the tenant API — done when the choice is written in the ADR [me]
2. Add tenant_id to the orders and payments tables — done when the migration runs clean on staging [Claude] [depends on: #1]
3. Write the row-level security policies — done when cross-tenant read tests fail as expected [Claude] [depends on: #2]
4. Add a tenant-scoped integration test suite to CI (suggested) — done when the pipeline blocks a cross-tenant query [me]

Open questions
- Shared schema or schema-per-tenant for reporting tables? — blocks #3

Later
- Per-tenant rate limiting
```

## What you get

| Section | Content |
|---|---|
| Status | One line on where things stand |
| Next steps | Up to 7 actions, ordered by dependency, then impact |
| Open questions | Undecided items, each tagged with the step it blocks |
| Later | Overflow and anything not needed yet |

Each step is written as **verb + concrete object + done criterion**, and step 1 is always something you can start immediately.

## Install

### Claude Code (macOS / Linux)

```bash
git clone https://github.com/Max2535/next-steps-skills
mkdir -p ~/.claude/skills
cp -r next-steps-skills/next-steps ~/.claude/skills/
```

### Claude Code (Windows PowerShell)

```powershell
git clone https://github.com/Max2535/next-steps-skills
New-Item -ItemType Directory -Force $HOME\.claude\skills | Out-Null
Copy-Item -Recurse next-steps-skills\next-steps $HOME\.claude\skills\
```

To install for a single project instead, copy the folder into `.claude/skills/` at the root of that repo.

### claude.ai

Zip the `next-steps` folder so that `SKILL.md` sits inside it, then upload the zip as a skill.

```bash
cd next-steps-skills && zip -r next-steps.zip next-steps
```

```powershell
Compress-Archive -Path next-steps-skills\next-steps -DestinationPath next-steps.zip
```

## Usage

The skill triggers on requests like:

- `what's next`
- `action items`
- `summarize this into next steps`
- `สรุป next step`
- `ต่อไปทำอะไร`

By default it covers the entire current conversation, including attached files and tool results. Point it at something narrower when you need to:

```
next steps for the migration plan only
```

## How it decides

- **Grounded.** Every step traces back to something in scope. Steps Claude adds on its own are marked `(suggested)`.
- **Nothing invented.** Deadlines, owners, and estimates appear only when they were stated.
- **Done work is dropped.** Completed items are mentioned only when a next step depends on them.
- **Questions are not steps.** An undecided item becomes either a decision action ("Decide A vs B") or an entry under Open questions.
- **Big items are split.** Anything larger than about half a day is broken into smaller steps.
- **Your language.** Claude replies in the language you write in and keeps technical terms in English.

## Customize

Everything lives in [`next-steps/SKILL.md`](next-steps/SKILL.md). Common edits:

- Change the 7-step cap in the **Process** section.
- Edit the template in **Output format**, for example to emit a Markdown checklist for an issue tracker.
- Add your own trigger phrases to the `description` field in the frontmatter.

## License

[MIT](LICENSE)
