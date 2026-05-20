# `team`

[README](../README.md) › `team`

Commands for managing Teams.

## Subcommands

- [create](#command-team-create) — Create a Team.
- [export](#command-team-export) — Get a Team.
- [list](#command-team-list) — Get a list of Teams.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-team-create"></a>
## `team create`

Create a Team.

<a id="command-team-export"></a>
## `team export`

Get a Team.

<a id="command-team-list"></a>
## `team list`

Get a list of Teams.
