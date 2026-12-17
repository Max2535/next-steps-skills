# next-steps-skills

Skills for Claude (Claude Code and claude.ai). One folder per skill, each with a `SKILL.md`.

| Skill | Purpose |
|---|---|
| [next-steps](next-steps/SKILL.md) | Summarize a conversation, document, or work session into ordered, concrete next steps |

## Install

### Claude Code

```bash
git clone https://github.com/Max2535/next-steps-skills
cp -r next-steps-skills/next-steps ~/.claude/skills/      # all projects
# or: cp -r next-steps-skills/next-steps .claude/skills/  # current repo only
```

### claude.ai

Zip the skill folder (`next-steps/` with `SKILL.md` inside) and upload it as a skill.

## Usage

Ask for next steps in any conversation, for example:

- `สรุป next step`
- `ต่อไปทำอะไร`
- `what's next`
- `action items`

Output: a one-line status, up to 7 ordered steps (each with a done criterion), then open questions and a "Later" list when they exist.

## License

MIT
