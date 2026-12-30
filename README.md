# ShinSkills

Give Claude Code a rough idea and get back a finished result. **Shin** is a project lead that questions the idea, splits it into tasks, starts other agents, has them check each other, and reports back once.

## How it works

1. **You drop an idea.** One vague sentence is enough.
2. **Shin questions it.** Facts get looked up. Small choices become written assumptions.
3. **Shin challenges it.** If the idea is too big or already exists, Shin says so and shrinks it.
4. **Shin assigns the work.** Small jobs go to sub-agents. Bigger ones get their own chats, three at most.
5. **The agents challenge each other.** One round, passed through Shin.
6. **You get one report,** with the decisions only you can make at the end.

Shin never sends, posts, spends, installs or deletes without your yes.

## What's inside

| File | What it is |
|---|---|
| `skills/shin/SKILL.md` | The full flow |
| `agents/council-member.md` | One seat in a three-agent debate: growth, money or skeptic. It can only read |
| `templates/personality.md` | Shin's personality, for use in `CLAUDE.md` |
| `templates/agent-brain.md` | An empty shared memory file for your agents |

## Access

ShinSkills is public to read, but it is not free to use. You need written permission before you copy, install, change or sell it. See [LICENSE](LICENSE).

To ask for access, [open an issue](https://github.com/DDragunar/ShinSkills/issues) and say how you plan to use it. Issues are public, so leave out private details.

## Good to know

- Separate chats need the Claude Code desktop app. Elsewhere, Shin uses sub-agents instead.
- More agents use more tokens. Shin starts none when one agent can do the job.
- Agents agreeing with each other is not proof. Check anything that matters.
