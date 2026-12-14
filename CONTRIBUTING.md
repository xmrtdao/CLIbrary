# Contributing to CLIbrary

Thank you for helping grow a high-signal catalog of agent-ready CLIs.

## Adding a new CLI / tool

1. Fork the repo and create a branch: `git checkout -b add/<tool-name>`
2. Add an entry under the appropriate `catalog/` subdirectory (or propose a new category).
3. Follow the entry template (see below).
4. Update `catalog/index.json` if you add a structured entry.
5. Open a Pull Request with a short rationale: **why is this useful for agents?**

### Entry template (Markdown)

```markdown
# Tool Name

**One-line description.**

- **Repo / Homepage**: 
- **Install**: `...`
- **Primary language**: 
- **Agent readiness**:
  - Structured output (`--json` / machine-readable)? 
  - Clear, parseable `--help`?
  - Existing SKILL.md / MCP server?
  - Permission / safety model notes
- **Status**: active | experimental | archived
- **Notes**: (any gotchas for agents)
```

## Quality bar

- Prefer tools that agents can actually invoke usefully (not just “has a CLI”).
- Prefer tools with stable interfaces and good documentation.
- Avoid pure marketing pages or vaporware.
- Disclose affiliation if you are the author/maintainer.

## Code of Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
