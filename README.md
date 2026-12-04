# DCC-MCP Qt UI Inspector

Read-only Qt widget inspection for DCC-MCP UI Control and dcc-cua workflows.
The package exposes the `qt-ui-inspector` skill as a marketplace install for
PySide, PyQt, and qtpy hosts.

<p align="center">
  <img src="docs/assets/dcc-ui-qt-inspector.svg" alt="DCC-MCP · QT-UI-INSPECTOR" width="600">
</p>

## Install

Install the official `dccmcp` CLI from the
[DCC-MCP CLI repository](https://github.com/dcc-mcp/dcc-mcp-cli). On a shell-capable
agent, install the `dcc-mcp` skill so the agent uses the same CLI. Enable the
DCC-MCP adapter in the target DCC host; direct MCP hosts may connect to the
registered instance instead.

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

`dcc-mcp-cli` remains a compatibility alias for `dccmcp`.

```bash
dccmcp update check
dccmcp update apply
```

To install this package:

```bash
dccmcp marketplace add dcc-mcp/dcc-ui-qt-inspector
dccmcp marketplace install dcc-ui-qt-inspector
```

## Agent workflow

Shell-capable agents use `dccmcp` for discovery and calls:

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --json '{"key":"value"}'
```

`update apply` stages the latest CLI for the next launch; update a running
`dcc-mcp-server` in its own environment.

```bash
dccmcp load-skill <skill-name> --dcc-type <host>
dccmcp stats --range 24h --session-id <task-id>
```

After a task, pass only bounded evidence to the `review_skill_improvement`
prompt from `dcc-mcp-skills-creator`.

![Workflow showcase](docs/images/dcc-ui-qt-inspector-showcase.webp)

## Tools

- `list_windows`
- `find_widgets`
- `describe_widget`
- `snapshot_tree`
- `wait_for_widget`

Use `dcc-ui-qt-actions` for clicks, text entry, screenshots, and other UI
mutations.

## Compatibility

The skill requires `dcc-mcp-core 0.20+` and a host-provided Qt binding
(qtpy, PySide6, PySide2, PyQt6, or PyQt5). This is a pure skill package and
does not declare a Python dependency list. Do not remove Python 3.7
compatibility from the host environment when using this package.
