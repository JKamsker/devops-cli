# `configure`

[README](../README.md) › `configure`

Configure the DevOps CLI or view the configuration.

## Subcommands

- [defaults](#command-configure-defaults) — Configure default values for common parameters (i.e. serviceUrl,
project).
- [list](#command-configure-list) — Lists the contents of the config file.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help information. | — |

<a id="command-configure-defaults"></a>
## `configure defaults`

Configure default values for common parameters (i.e. serviceUrl,
project).

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --service-url | — | <SERVICE_URL> | No | No | Declared | — | Set the default service url (Azure DevOps Organization) to use if none is provided. | SERVICE_URL · optional · arity 0..1 |
| --project | — | <PROJECT> | No | No | Declared | — | Set the default project name to use if none is provided. | PROJECT · optional · arity 0..1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help information. | — |

<a id="command-configure-list"></a>
## `configure list`

Lists the contents of the config file.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help information. | — |
