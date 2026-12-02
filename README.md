# DCC-MCP Objaverse Assets

<p align="center">
  <img src="docs/assets/dcc-asset-objaverse.svg" alt="DCC-MCP · OBJAVERSE-ASSETS" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents. The
`dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is missing,
ask the user before installing the latest official release:

On Linux/macOS, download and inspect the installer:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After completing the inspection and obtaining the user's permission to install:

```bash
sh ./install-cli.sh
```

On Windows PowerShell, download and inspect the installer:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After completing the inspection and obtaining the user's permission to install,
run the reviewed local installer under the current execution policy:

```powershell
& .\install-cli.ps1
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI for the next eligible
launch. Help, version, and read-only inspection commands do not apply a staged
update. This does not update a running `dcc-mcp-server`; update that server in
its own environment.

Use `--require-gateway` for task calls so Gateway audit/stats records them.
This fails closed instead of falling back to direct MCP. Choose one stable
`<task-id>` and pass it to every tool call with `--agent-session-id`. This sets
`_meta.agent_context.session_id`; reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the search result next_step before calling a tool.
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

Follow the search result `next_step` to load a skill, describe a tool, or call
it as directed. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


![Workflow showcase](docs/images/dcc-asset-objaverse-showcase.webp)

Objaverse discovery and GLB download tools for DCC-MCP.

This skill is a thin wrapper around the official `objaverse` Python package.
It does not import files into a DCC scene; host import belongs in host skills.

## Install

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-objaverse
dccmcp marketplace install dcc-asset-objaverse
```

## Requirements

```bash
python -m pip install objaverse
```

Downloads can replace an existing file with the same target name in `output_dir`.
Choose a separate output directory when retaining an existing file.

## Tools

- `sample_objaverse_uids`
- `get_objaverse_annotations`
- `download_objaverse_objects`

## License Notes

This wrapper is MIT licensed. Objaverse as a dataset is licensed separately;
individual objects carry their own Creative Commons licenses. Obtain each
object’s annotations separately and retain its license and attribution metadata;
the download result only includes a general license notice.
