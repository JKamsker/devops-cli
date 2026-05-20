# `agent-queue`

[README](../README.md) › `agent-queue`

Commands for managing Agent Queues.

## Subcommands

- [export](#command-agent-queue-export) — Show agent queue details.
- [list](#command-agent-queue-list) — Get a list of agent queues.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-agent-queue-export"></a>
## `agent-queue export`

Show agent queue details.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --agent-queue-id | — | <AGENT_QUEUE_ID> | No | No | Declared | — | Agent queue id Default value is: 0. | AGENT_QUEUE_ID · optional · arity 0..1 |
| --agent-queue-name | — | <AGENT_QUEUE_NAME> | No | No | Declared | — | Agent Queue Name | AGENT_QUEUE_NAME · optional · arity 0..1 |
| --output-file | — | <OUTPUT_FILE> | No | No | Declared | — | File to export the agent queue details. If this value is not provided the output will be the console. | OUTPUT_FILE · optional · arity 0..1 |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-agent-queue-list"></a>
## `agent-queue list`

Get a list of agent queues.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --search-text | — | <SEARCH_TEXT> | No | No | Declared | — | Get Agent Queues with names starting with searchText. | SEARCH_TEXT · optional · arity 0..1 |
| --project | -p | <PROJECT> | No | No | Declared | — | Tfs project name | PROJECT · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |
