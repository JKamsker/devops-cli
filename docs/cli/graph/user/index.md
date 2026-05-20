# `graph user`

[README](../../README.md) › [graph](../index.md) › `user`

Commands for managing users.

## Subcommands

- [export](#command-graph-user-export) — Get a User by its descriptor.
- [list](#command-graph-user-list) — Gets a list of all Users in the current scope (usually
organization or account).

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-graph-user-export"></a>
## `graph user export`

Get a User by its descriptor.

<a id="command-graph-user-list"></a>
## `graph user list`

Gets a list of all Users in the current scope (usually
organization or account).
