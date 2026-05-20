# `build-definition`

[README](../README.md) › `build-definition`

Commands for managing builds definitnions.

## Subcommands

- [export](#command-build-definition-export) — Show BuildDefinition details.
- [import](#command-build-definition-import) — Imports a BuildDefinition.
- [list](#command-build-definition-list) — Get a list of build definitions.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-build-definition-export"></a>
## `build-definition export`

Show BuildDefinition details.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --build-definition-id | -bdid | <BUILD_DEFINITION_ID> | No | No | Declared | — | Build definition id Default value is: 0. | BUILD_DEFINITION_ID · optional · arity 0..1 |
| --build-definition-name | -bdn | <BUILD_DEFINITION_NAME> | No | No | Declared | — | Build definition name | BUILD_DEFINITION_NAME · optional · arity 0..1 |
| --output-file | — | <OUTPUT_FILE> | No | No | Declared | — | File to export the release definition details. If this value is not provided the output will be the console. | OUTPUT_FILE · optional · arity 0..1 |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-build-definition-import"></a>
## `build-definition import`

Imports a BuildDefinition.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --build-definition-id | -bdid | <BUILD_DEFINITION_ID> | No | No | Declared | — | Build definition id. if this value is not provided the import command will create a new build definition group otherwise it will attempt to update the build definition with the provided identifier. Default value is: 0. | BUILD_DEFINITION_ID · optional · arity 0..1 |
| --input-file | — | <INPUT_FILE> | No | No | Declared | — | File containing the variable group details to add or update on the target project. | INPUT_FILE · optional · arity 0..1 |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-build-definition-list"></a>
## `build-definition list`

Get a list of build definitions.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |
