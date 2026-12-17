# ELI5

ELI5 gives you the big picture of a plan, report, ticket, or concept in plain language. The agent reads its instructions from [SKILL.md](SKILL.md).

## Install

### Copy into your project

Download the repository ZIP from GitHub or clone the repository with Git. Copy the entire `skills/eli5` folder into your project's skills directory. The resulting path should end in `eli5/SKILL.md`.

| Agent | Project directory |
| --- | --- |
| Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode | `.agents/skills/` |
| Claude Code | `.claude/skills/` |

To install ELI5 across your projects in Claude Code, copy it into `~/.claude/skills/`.

### Install directly from GitHub

In a Codex session, enter the following prompt.

```text
$skill-installer install https://github.com/leolas95/skills/tree/main/skills/eli5
```

For Gemini CLI, run this command in your terminal.

```bash
gemini skills install https://github.com/leolas95/skills.git --path skills/eli5
```

## Use ELI5

Ask the agent to “eli5 this plan” and paste the plan or point it at the file. Say “deeper” to explore one part in more detail.

## License

[MIT](../../LICENSE)
