# devops CLI

- Version: generated from source
- OpenCLI: `0.1-draft`

Command-line reference for `devops CLI`. Available command areas include graph, release, git, build definition, pipeline, release definition, and more.

<a id="overview"></a>
## Overview

### CLI Scope

- Top-level command groups: `16`
- Documented commands: `71`
- Leaf commands: `47`

### Available Commands

- [agent-queue](agent-queue/index.md) — Commands for managing Agent Queues.
- [build](build/index.md) — Commands for managing Builds.
- [build-definition](build-definition/index.md) — Commands for managing builds definitnions.
- [configure](configure/index.md) — Configure the DevOps CLI or view the configuration.
- [git](git/index.md) — Commands for work with git repositories is Azure DevOps.
- [graph](graph/index.md) — Commands for managing users, groups, and group
memberships.
- [identity](identity/index.md) — Resolve legacy identity information for use with older
APIs such as the Security APIs.
- [login](#command-login) — Set the credential (PAT) to use for a particular
organization
- [logout](#command-logout) — Clear the credential for all or a particular organization
- [pipeline](pipeline/index.md) — Commands for managing Pipelines.
- [project](project/index.md) — Commands for managing TeamProject.
- [release](release/index.md) — Commands for managing Releases.
- [release-definition](release-definition/index.md) — Commands for managing Release Definitions.
- [task-group](task-group/index.md) — Commands for managing task Groups.
- [team](team/index.md) — Commands for managing Teams.
- [variable-group](variable-group/index.md) — Commands for managing Variable Groups.


## Root Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --version | -v | <VERSION> | No | No | Declared | — | Gets the version of the devops cli tool. | VERSION · optional · arity 0..1 |


## Commands

<a id="command-login"></a>
### `login`

Set the credential (PAT) to use for a particular
organization

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | Personal access token. | — |
| --help | -?, -h | flag | No | No | Declared | — | Show help information. | — |

<a id="command-logout"></a>
### `logout`

Clear the credential for all or a particular organization

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help information. | — |
