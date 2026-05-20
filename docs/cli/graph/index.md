# `graph`

[README](../README.md) › `graph`

Commands for managing users, groups, and group
memberships.

## Subcommands

- [descriptor](descriptor/index.md) — Commands for managing descriptors.
- [group](group/index.md) — Commands for managing groups.
- [membership](membership/index.md) — Commands for managing membership.
- [service-principal](service-principal/index.md) — Commands for managing Service Principals.
- [user](user/index.md) — Commands for managing users.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |
