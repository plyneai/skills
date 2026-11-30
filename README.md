# Plyne skills

Official workflow instructions for using [Plyne](https://plyne.ai) through its MCP connection.

## use-plyne

Find and save Leads, Accounts and Sources, select the right signals, preserve evidence,
enrich records and qualify against an ICP. Creating a Sheet alone does not complete
these workflows. The skill asks before creating a missing custom signal or ICP and
clarifies planned credit usage before paid work that is not already authorized.

An authenticated Plyne MCP connection is required. Installing this skill does not
connect your account, grant permissions, spend Plyne credits or start monitoring.
Current operation schemas and price plans remain authoritative.

## Install

The installable skill directory is [`skills/use-plyne`](skills/use-plyne).
Use your client's supported Agent Skills installation flow to install that directory
from this repository. Paths and activation support depend on the client.

For a manual user-level Codex installation, clone this repository to a temporary
location and copy `skills/use-plyne` to `~/.codex/skills/use-plyne`. Check for an
existing installation before replacing it. Start a new session after installation.
Other clients may use different directories; follow their installation documentation.

For a pinned version, use [`releases/1.0.0/use-plyne`](releases/1.0.0/use-plyne)
or download the [1.0.0 ZIP](packages/use-plyne-1.0.0.zip?raw=true). The ZIP contains
`use-plyne/SKILL.md` and its reference/example files; extract the entire directory.
Do not install only `SKILL.md`, since its relative references are part of the skill.

## Use with MCP

Local skill installation is optional. Plyne MCP also exposes the same versioned
instructions as resources and through these Plyne-specific tool calls:

```json
{"name":"search_tools","arguments":{"kind":"skill","query":"use-plyne"}}
```

Read the exact key returned by discovery using `describe_tool`. For version 1.0.0:

```json
{"name":"describe_tool","arguments":{"operation":"skill:use-plyne@1.0.0"}}
```

Supporting files can be read with `skill_file`, for example
`references/qualification-and-signals.md`. These are guidance reads, not executable
operations. MCP skill availability depends on the deployed server version; the
repository itself does not establish that the server has been upgraded.

Load only the relevant references. If the same skill version is already loaded,
reuse it instead of loading the same content through MCP again. A version mismatch
should be made explicit; do not silently replace instructions during a task.

## Versions and maintenance

This repository is a generated distribution. Published version directories and
packages are immutable; `skills/` contains the latest version for installation.
[`catalog.json`](catalog.json) lists versions, files and content digests. The
published files and ZIP are generated from the same source as the MCP resources.
Digests identify content; they are not signatures or permission grants.

Changes are maintained and tested with Plyne's tool contracts in the main product
repository, then synchronized here. Do not edit generated skill copies separately.
Use this repository's Issues to report problems. The synthetic local scenario is a
contract fixture, not a claim of real company research or general model reliability.
