# `identity`

[README](../README.md) › `identity`

Resolve legacy identity information for use with older
APIs such as the Security APIs.

## Subcommands

- [list](#command-identity-list) — Resolve legacy identity information for use with older APIs
such as the Security APIs.

## Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |

<a id="command-identity-list"></a>
## `identity list`

Resolve legacy identity information for use with older APIs
such as the Security APIs.

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -h | flag | No | No | Declared | — | Show help information. | — |
| --identity-ids | — | <IDENTITY_IDS> | No | No | Declared | — | Specify a non-default scope (collection, project) to search for groups. | IDENTITY_IDS · optional · arity 0..1 |
| --query-membership | — | flag | No | No | Declared | — | The membership information to include with the identities. Values can be None for no membership data or Direct to include the groups that the identity is a member of and the identities that are a member of this identity (groups only). Allowed values are: None, Direct, Expanded, ExpandedDown, ExpandedUp. Default value is: None. | — |
| --search-filter | — | <SEARCH_FILTER> | No | No | Declared | — | The type of search to perform. Values can be AccountName (domainlias), DisplayName, MailAddress, General (display name, account name, or unique name), or LocalGroupName (only search Azure Devops groups). | SEARCH_FILTER · optional · arity 0..1 |
| --filter-value | — | <FILTER_VALUE> | No | No | Declared | — | The search value, as specified by the searchFilter. | FILTER_VALUE · optional · arity 0..1 |
| --service-url | -u | <SERVICE_URL> | No | No | Declared | — | URL to the service you will connect to, e.g. https://dev.azure.com/organization. | SERVICE_URL · optional · arity 0..1 |
| --token | -t | <TOKEN> | No | No | Declared | — | Personal access token. | TOKEN · optional · arity 0..1 |
| --non-interactive | — | flag | No | No | Declared | — | When set, the tool will run in non interactive mode. | — |
