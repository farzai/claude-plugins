# claude-plugins

The `farzai-labs` Claude Code plugin marketplace. Each plugin lives in its own
repository; this repository hosts only the marketplace manifest, so adding it
once makes every plugin installable.

## Installation

From inside Claude Code:

```
/plugin marketplace add farzai/claude-plugins
/plugin install <plugin>@farzai-labs
```

## Plugins

| Plugin | Repository | What it does |
| --- | --- | --- |
| `visualization` | [parsilver/visualization](https://github.com/parsilver/visualization) | Renders diagrams and charts to PNG/SVG locally — mingrammer/diagrams, Mermaid, matplotlib, Graphviz, PlantUML — with delivery to GitHub issues and PRs, Claude responses, docs, and local files. |
| `argus-mode` | [parsilver/argus-mode](https://github.com/parsilver/argus-mode) | Staged engineering pipeline with independent quality gates — plan review, TDD execution, 6-dimension code review. |

For example:

```
/plugin install visualization@farzai-labs
/plugin install argus-mode@farzai-labs
```

Each plugin's own README documents its prerequisites and usage.

## Updating

```
claude plugin marketplace update farzai-labs
claude plugin update <plugin>@farzai-labs
```

Update the marketplace first — the installer compares against your local
marketplace clone, so updating the plugin first reports "already installed"
against a stale snapshot. Restart the session to apply.

## License

MIT — see [LICENSE](LICENSE). Each plugin carries its own license in its
repository.
