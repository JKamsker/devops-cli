# `git repository`

[README](../../README.md) › [git](../index.md) › `repository`

Command to manage git repositories

## Subcommands

- [export](#command-git-repository-export) — Retrieve a git repository.
- [list](#command-git-repository-list) — Get a list of git repositories.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-git-repository-export"></a>
## `git repository export`

Retrieve a git repository.

<a id="command-git-repository-list"></a>
## `git repository list`

Get a list of git repositories.
