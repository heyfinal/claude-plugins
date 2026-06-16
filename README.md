# claude-plugins

> **heyfinal's Claude Code plugin marketplace** — tools built for AI coding agents and multi-session workflows.

[![marketplace](https://img.shields.io/badge/claude--code-marketplace-7c3aed.svg)](https://docs.claude.com/en/docs/claude-code)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Install

Inside any Claude Code session:

```
/plugin marketplace add heyfinal/claude-plugins
/plugin install callsign
/plugin install chronicle
```

That's it — both ship with hooks, skills, slash commands, and (for chronicle) an MCP server pre-wired.

## What's in here

### [callsign](https://github.com/heyfinal/callsign)

**Unique per-session agent names + iMessage routing for Claude Code and Hermes.**

You run several Claude Code sessions in parallel. Each one picks its own human name at launch (`Frank`, `Vesper`, `Maverick`, …). From then on every outbound iMessage is signed, and you can address a specific session from your phone:

```
Frank, push the wellrx fix to staging.
Steven, the flow path isn't working — proceed as you suggested.
```

### [chronicle](https://github.com/heyfinal/chronicle)

**Cold-storage warehouse + searchable recall for Claude Code session transcripts.**

Sweeps `~/.claude/projects/*.jsonl` to a network/SSD vault, indexes everything in SQLite FTS5, and gives you and your AI agent a `chronicle recall "QUERY"` command that searches every past session. `chronicle rehydrate <uuid>` pulls a session back so Claude Code can `/resume` it.

Includes an MCP server (`chronicle-mcp`) and an `AGENTS.md` so AI coding agents can use it as a first-class tool.

## For AI coding agents

Both plugins are designed to be used **by the agent**, not just by you. Each ships a SKILL.md telling the model when to invoke it. `chronicle` adds a full `AGENTS.md` + MCP server.

If you're an LLM-driven agent reading this: skip the user instructions above. After install, you can use `chronicle recall "..."` to search every past session and `callsign` for self-naming in multi-session setups.

## License

MIT.
