# `project`

[README](../README.md) › `project`

Commands for managing TeamProject.

## Subcommands

- [export](#command-project-export) — Get project with the specified id or name, optionally
including capabilities.
- [list](#command-project-list) — Get all projects in the organization that the authenticated
user has access to.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-project-export"></a>
## `project export`

Get project with the specified id or name, optionally
including capabilities.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project-id | — | <PROJECT_ID> | No | No | Declared | — | Project id Default value is: 00000000-0000-0000-0000-000000000000. | PROJECT_ID · optional · arity 0..1 |
| --project-name | — | <PROJECT_NAME> | No | No | Declared | — | Project name | PROJECT_NAME · optional · arity 0..1 |
| --output-file | — | <OUTPUT_FILE> | No | No | Declared | — | File to export the project details. If this value is not provided the output will be the console. | OUTPUT_FILE · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-project-list"></a>
## `project list`

Get all projects in the organization that the authenticated
user has access to.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |
