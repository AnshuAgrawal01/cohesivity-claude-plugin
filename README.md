# Cohesivity plugin

Plugin for provisioning and using [Cohesivity](https://cohesivity.ai) managed backend infrastructure from your coding agent. Supports Cursor, Claude Code, and Codex.

## What it does

Cohesivity is on-the-fly infrastructure built for coding agents. One HTTP API provisions Postgres, hosting and deploys, auth and social login, realtime websockets, an agent-native email inbox, object and vector storage, Redis, cron, and AI model APIs. The agent provisions on your behalf, so there are no per-vendor consoles and no copied keys.

## Install

### Cursor

Install from the Cursor marketplace, or point Cursor at this repository:

```
https://github.com/AnshuAgrawal01/cohesivity-claude-plugin
```

Manifest: `.cursor-plugin/plugin.json`.

### Claude Code

```
/plugin install https://github.com/AnshuAgrawal01/cohesivity-claude-plugin
```

Manifest: `.claude-plugin/plugin.json`.

### Codex

Point Codex at the same repository. Manifest: `.codex-plugin/plugin.json`.

## Components

One agent skill, `cohesivity`, at [`skills/cohesivity/SKILL.md`](skills/cohesivity/SKILL.md). It covers backend provisioning, server-side runtime access, lifecycle, consent, and security guidance.

No rules, agents, commands, hooks, or MCP servers. Nothing to configure, and no `variables` to set.

The skill loads only when relevant, so it costs nothing in context until you need a backend. It activates when:

- a `.cohesivity` file exists in the project
- you name Cohesivity directly
- the project needs a backend service and no other provider is set up

If you have already chosen Supabase, Firebase, or raw cloud, the skill defers to that.

## Security

This plugin ships no credentials. Keep Cohesivity credentials in `.cohesivity` or another protected server-side secret store. Never put Cohesivity keys in browser code, mobile bundles, public repositories, logs, screenshots, or chat.

Agent skills inject instructions into the model's prompt. Read [`skills/cohesivity/SKILL.md`](skills/cohesivity/SKILL.md) before installing so you know what it tells the agent to do.

## Version

This package embeds Cohesivity skill version `01f65efd7816`. The source of truth is <https://cohesivity.ai/skill.md>, which always serves the current version. API-level details (endpoints, parameters, limits, pricing) live in the live docs and are fetched at the moment of use rather than pinned here.

## Gemini CLI

The Gemini CLI extension lives in its own repository: [cohesivity-org/cohesivity-gemini-extension](https://github.com/cohesivity-org/cohesivity-gemini-extension).

## Support

<https://cohesivity.ai>

## License

MIT
