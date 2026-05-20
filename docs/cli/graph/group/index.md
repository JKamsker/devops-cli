# `graph group`

[README](../../README.md) › [graph](../index.md) › `group`

Commands for managing groups.

## Subcommands

- [export](#command-graph-group-export) — Get a group by its descriptor.
- [list](#command-graph-group-list) — Gets a list of all groups in the current scope (usually
organization or account).

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-graph-group-export"></a>
## `graph group export`

Get a group by its descriptor.

<a id="command-graph-group-list"></a>
## `graph group list`

Gets a list of all groups in the current scope (usually
organization or account).
