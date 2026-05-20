# `release-definition`

[README](../README.md) › `release-definition`

Commands for managing Release Definitions.

## Subcommands

- [export](#command-release-definition-export) — Show ReleaseDefinition details.
- [import](#command-release-definition-import) — Create or update release definition.
- [list](#command-release-definition-list) — Get a list of release definitions.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-release-definition-export"></a>
## `release-definition export`

Show ReleaseDefinition details.

<a id="command-release-definition-import"></a>
## `release-definition import`

Create or update release definition.

<a id="command-release-definition-list"></a>
## `release-definition list`

Get a list of release definitions.
