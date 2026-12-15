# support-calm

An Agent Skill: Handle customer support that calms people and fixes root causes. Use when replying to angry customers, refunds, outages, complaints or repeated tickets.

Part of the 99-skill locked one-stop kit at aruntito/skills, built around the mistakes everyone makes with AI.

## Install: per AI, not one global process

The skill content is the same everywhere. Installation is not: each AI has its own skills folder, upload flow or invocation style. Follow the route for your AI in [PORTABILITY.md](PORTABILITY.md): Muse, OpenAI Dots, Grok Bot and Grok Build, Claude Code, Claude apps, ChatGPT, Codex, Cursor, GitHub Copilot / VS Code, Gemini CLI, messaging-platform bots, other Agent Skills agents, and a paste-in fallback for any AI without skills support.

For agents supported by the `npx skills` CLI, install this dedicated repo with your agent's flag, for example:

```bash
npx skills add aruntito/support-calm -a claude-code
npx skills add aruntito/support-calm -a codex
npx skills add aruntito/support-calm -a cursor
```

Plain Markdown with YAML frontmatter, no dependencies.

## Complete kit

This skill is part of [aruntito/skills](https://github.com/aruntito/skills), the complete kit and source of truth: foundation skills that help beginners avoid common AI mistakes and work like advanced operators, plus operator skills for releases, web accounts and inbox batches. This dedicated repo mirrors the same `SKILL.md` and references.

## License

MIT. See [LICENSE](LICENSE).

Handle customer support that calms people and fixes root causes. Use when replying to angry customers, refunds, outages, complaints or repeated tickets. Covers: answer the actual problem first, in plain words, with what happens; own the mistake without blaming the customer, the system or a; give the remedy in the first reply where policy allows; never promise a fix time you do not control. For founders, builders, creators and teams using Muse, ChatGPT, Codex, Cursor, Grok Bot or any AI agent who want the result done right first time, without the common mistakes, rework, lost trust or wasted money.
