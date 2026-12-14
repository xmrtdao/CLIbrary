# CLIbrary

**A curated library of agentic CLIs, agent harnesses, and common tool CLIs for AI agents.**

Discover, evaluate, and equip autonomous agents with the right command-line tools.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![CI](https://github.com/xmrtdao/CLIbrary/actions/workflows/ci.yml/badge.svg)](https://github.com/xmrtdao/CLIbrary/actions/workflows/ci.yml)

---

## Why CLIbrary?

AI coding agents (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, etc.) are increasingly powerful, but they still need **well-designed CLIs** they can discover, understand, and call reliably.

CLIbrary is a living catalog focused on:

| Category | Description |
|----------|-------------|
| **Agent CLIs** | Full agent runtimes and coding agents that live in the terminal |
| **Agent Harnesses** | Orchestration, security gates, audit trails, multi-agent coordination |
| **Tool CLIs** | Single-purpose or domain CLIs made agent-friendly (structured output, clear help, machine-readable modes) |
| **MCP / Skill Bridges** | Tools that expose CLI capabilities via MCP or agent skill formats |

## Quick Start for Humans

Browse the [catalog/](catalog/) directory or jump to a section below.

## Quick Start for Agents

Agents can treat this repo as a knowledge base:

1. Read `catalog/index.json` (or the markdown indexes) for structured discovery.
2. Prefer tools marked with clear install commands, `--json` / structured output, and agent-oriented docs.
3. Use the contribution guidelines when proposing new entries.

## Catalog Structure

```
catalog/
├── agent-clis/          # Full agent runtimes & coding agents
├── harnesses/           # Orchestration, gates, multi-agent
├── tool-clis/           # Domain & utility CLIs (agent-ready)
├── mcp-bridges/         # MCP servers & skill wrappers around CLIs
└── index.json           # Machine-readable index
```

Each entry aims to include:

- Name + one-line description
- Primary language / install method
- Agent readiness notes (structured output? self-describing help? skill file?)
- Links (repo, docs, homepage)
- Status (active / experimental / archived)

## Featured Starting Points

> These will be expanded as the catalog grows. Contributions welcome.

### Agent CLIs
- Coming soon — submit PRs for Claude Code alternatives, terminal-native agents, etc.

### Harnesses
- Coming soon — security gates, role-based tool issuance, audit trails.

### Tool CLIs (agent-friendly patterns)
- Prefer CLIs that support `--json`, exit codes that mean something, and help that agents can parse.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

We welcome:

- New catalog entries (with clear rationale for agent usefulness)
- Improvements to existing entries
- Schema refinements for `index.json`
- Better agent-facing documentation

## Related Projects

- [awesome-agent-clis](https://github.com/ComposioHQ/awesome-agent-clis) — curated list with SKILL.md focus
- Agent skill ecosystems and MCP server directories

## License

MIT — see [LICENSE](LICENSE).

---

*Built for the age of autonomous agents. Maintainers: [xmrtdao](https://github.com/xmrtdao).*
