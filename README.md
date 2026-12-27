# Agent Skills

Skills such as `dotnet-project-setup` contain agent guidelines (AGENTS.md) for that specific framework.

Use these easily by symlinking to the proper agents skill directory.

## Codex

Link the skill into [Codex’s personal skills directory](https://developers.openai.com/api/reference/cli).

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$HOME/agent-skills/dotnet-project-setup" "$HOME/.agents/skills/"
```

## Claude Code

Link the same skill into [Claude Code’s personal skills directory](https://code.claude.com/docs/en/skills#choose-where-skills-load).

```sh
mkdir -p "$HOME/.claude/skills"
ln -s "$HOME/agent-skills/dotnet-project-setup" "$HOME/.claude/skills/"
```
