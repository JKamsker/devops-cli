# `variable-group`

[README](../README.md) › `variable-group`

Commands for managing Variable Groups.

## Subcommands

- [export](#command-variable-group-export) — Show variable group details.
- [import](#command-variable-group-import) — Create or update variable group.
- [list](#command-variable-group-list) — Get a list of variable groups.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-variable-group-export"></a>
## `variable-group export`

Show variable group details.

<a id="command-variable-group-import"></a>
## `variable-group import`

Create or update variable group.

<a id="command-variable-group-list"></a>
## `variable-group list`

Get a list of variable groups.
