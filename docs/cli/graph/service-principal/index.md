# `graph service-principal`

[README](../../README.md) › [graph](../index.md) › `service-principal`

Commands for managing Service Principals.

## Subcommands

- [export](#command-graph-service-principal-export) — Get a service principal by its descriptor.
- [list](#command-graph-service-principal-list) — Gets a list of all service principals in the current scope
(usually organization or account).

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-graph-service-principal-export"></a>
## `graph service-principal export`

Get a service principal by its descriptor.

<a id="command-graph-service-principal-list"></a>
## `graph service-principal list`

Gets a list of all service principals in the current scope
(usually organization or account).
