# `task-group`

[README](../README.md) › `task-group`

Commands for managing task Groups.

## Subcommands

- [export](#command-task-group-export) — Show task group details.
- [import](#command-task-group-import) — CReate or update task group.
- [list](#command-task-group-list) — Get a list of task groups.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-task-group-export"></a>
## `task-group export`

Show task group details.

<a id="command-task-group-import"></a>
## `task-group import`

CReate or update task group.

<a id="command-task-group-list"></a>
## `task-group list`

Get a list of task groups.
