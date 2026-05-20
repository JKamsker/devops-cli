# `graph membership`

[README](../../README.md) › [graph](../index.md) › `membership`

Commands for managing membership.

## Subcommands

- [list](#command-graph-membership-list) — Gets a list of all Memberships in the current scope
(usually organization or account).

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-graph-membership-list"></a>
## `graph membership list`

Gets a list of all Memberships in the current scope
(usually organization or account).
