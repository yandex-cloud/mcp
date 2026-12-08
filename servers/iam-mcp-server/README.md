# Yandex Cloud IAM MCP Server

Manage identities, access bindings, credentials, and workload identity federation in Yandex Cloud.

## Table of Contents

- [Yandex Cloud IAM MCP Server](#yandex-cloud-iam-mcp-server)
  - [Table of Contents](#table-of-contents)
  - [Use Cases](#use-cases)
  - [Installation and Usage](#installation-and-usage)
    - [Configuration](#configuration)
      - [NPM Client (recommended)](#1-npm-client-recommended)
      - [Streamable HTTP](#2-streamable-http)
    - [Headers](#headers)
  - [Tools](#tools)

## Use Cases

- Find a service account in a folder and show who can use it.
- Update a service account's description or labels.
- Grant or revoke a role on a service account to manage who can use it.
- List the access bindings for a subject in an organization.
- List the API keys for a service account and show their scopes.
- Inspect an OIDC workload identity federation and list the federated credentials for a service account.

## Installation and Usage

### Configuration

Use an account that has permission to perform the requested IAM operation on the target resource.
For example, `iam.serviceAccounts.apiKeyAdmin` allows API key management for service accounts, and
`iam.workloadIdentityFederations.viewer` allows viewing workload identity federation details.
See the [Yandex Cloud role reference](https://yandex.cloud/en/docs/iam/roles-reference) for the permissions each role grants.

#### 1. NPM Client (recommended)

With Node.js 18 or later, add this entry to your assistant's MCP configuration.
The client uses browser-based OAuth by default. To use a Yandex Cloud CLI profile, append `"-p", "<profile>"` to `args`.
See the [npm client documentation](https://www.npmjs.com/package/@yandex-cloud/mcp) for other options.

```json
{
  "mcpServers": {
    "yandex-cloud-iam": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@yandex-cloud/mcp", "-s", "iam", "-H", "Folder-Id:<folder-id>"]
    }
  }
}
```

Replace `<folder-id>` with your default folder ID. You can omit the `-H` option and pass `folderId` to each tool that needs it.

#### 2. Streamable HTTP

Pass a [Yandex Cloud IAM token](https://yandex.cloud/en/docs/iam/concepts/authorization/iam-token) in the `Authorization` header.
You can get one with `yc iam create-token`. Replace the token when it expires.

```json
{
  "mcpServers": {
    "yandex-cloud-iam": {
      "type": "streamableHttp",
      "url": "https://iam.mcp.cloud.yandex.net/mcp",
      "headers": {
        "Authorization": "Bearer <IAM token>",
        "Folder-Id": "<folder-id>"
      }
    }
  }
}
```

### Headers

| Header          | Purpose                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `Authorization` | Required for direct HTTP tool calls. The npm client supplies the bearer token automatically.                                         |
| `Folder-Id`     | Optional default for `folderId` in the list and create tools for service accounts, OAuth clients, and workload identity federations. |

## Tools

The standalone IAM MCP server provides 64 tools. Use the connected server's `tools/list` response for input schemas.
For access bindings on a folder itself, use the [Toolkit MCP server](../toolkit-mcp-server/README.md).

<table>
  <tr>
    <th> Category </th>
    <th> Tool </th>
    <th> Description </th>
  </tr>
  <tr>
    <td rowspan="4"> Roles and Access Analysis </td>
    <td> role_get </td>
    <td> Get a role by ID. </td>
  </tr>
  <tr>
    <td> roles_list </td>
    <td> List available IAM roles. </td>
  </tr>
  <tr>
    <td> subject_accesses_list </td>
    <td> List access bindings for a subject in an organization. </td>
  </tr>
  <tr>
    <td> access_policy_templates_list </td>
    <td> List access policy templates. </td>
  </tr>
  <tr>
    <td rowspan="10"> Service Accounts and Users </td>
    <td> service_account_get </td>
    <td> Get a service account by ID. </td>
  </tr>
  <tr>
    <td> service_accounts_list </td>
    <td> List service accounts in a folder, with an optional name filter. </td>
  </tr>
  <tr>
    <td> service_account_create </td>
    <td> Create a service account in a folder. </td>
  </tr>
  <tr>
    <td> service_account_update </td>
    <td> Update a service account. </td>
  </tr>
  <tr>
    <td> service_account_delete </td>
    <td> Delete a service account. </td>
  </tr>
  <tr>
    <td> service_account_accesses_list </td>
    <td> List role bindings on a service account. </td>
  </tr>
  <tr>
    <td> service_account_accesses_update </td>
    <td> Add or remove role bindings on a service account. </td>
  </tr>
  <tr>
    <td> service_account_operations_list </td>
    <td> List operations on a service account. </td>
  </tr>
  <tr>
    <td> user_account_get </td>
    <td> Get a user account by ID. </td>
  </tr>
  <tr>
    <td> yandex_user_account_get_by_login </td>
    <td> Look up a Yandex Passport user account by login. </td>
  </tr>
  <tr>
    <td rowspan="20"> Service Account Keys </td>
    <td> access_key_get </td>
    <td> Get a static access key by ID. </td>
  </tr>
  <tr>
    <td> access_keys_list </td>
    <td> List static access keys for a service account. </td>
  </tr>
  <tr>
    <td> access_key_create </td>
    <td> Create a static access key for S3-compatible APIs. </td>
  </tr>
  <tr>
    <td> access_key_update </td>
    <td> Update a static access key. </td>
  </tr>
  <tr>
    <td> access_key_delete </td>
    <td> Delete a static access key. </td>
  </tr>
  <tr>
    <td> access_key_operations_list </td>
    <td> List operations on a static access key. </td>
  </tr>
  <tr>
    <td> access_key_temporary_create_ephemeral </td>
    <td> Create a short-lived access key for S3-compatible APIs. </td>
  </tr>
  <tr>
    <td> api_key_get </td>
    <td> Get an API key by ID. </td>
  </tr>
  <tr>
    <td> api_keys_list </td>
    <td> List API keys for a service account. </td>
  </tr>
  <tr>
    <td> api_key_create </td>
    <td> Create an API key for a service account. </td>
  </tr>
  <tr>
    <td> api_key_update </td>
    <td> Update an API key. </td>
  </tr>
  <tr>
    <td> api_key_delete </td>
    <td> Delete an API key. </td>
  </tr>
  <tr>
    <td> api_key_operations_list </td>
    <td> List operations on an API key. </td>
  </tr>
  <tr>
    <td> api_key_scopes_list </td>
    <td> List scopes that can be assigned to API keys. </td>
  </tr>
  <tr>
    <td> key_get </td>
    <td> Get an authorized key by ID. </td>
  </tr>
  <tr>
    <td> keys_list </td>
    <td> List authorized keys for a service account. </td>
  </tr>
  <tr>
    <td> key_create </td>
    <td> Create an authorized public and private key pair for a service account. </td>
  </tr>
  <tr>
    <td> key_update </td>
    <td> Update an authorized key. </td>
  </tr>
  <tr>
    <td> key_delete </td>
    <td> Delete an authorized key. </td>
  </tr>
  <tr>
    <td> key_operations_list </td>
    <td> List operations on an authorized key. </td>
  </tr>
  <tr>
    <td rowspan="3"> IAM Tokens </td>
    <td> iam_token_create </td>
    <td> Exchange a service account JWT or a Yandex account OAuth token for an IAM token. </td>
  </tr>
  <tr>
    <td> iam_token_create_for_service_account </td>
    <td> Create an IAM token for a specified service account. </td>
  </tr>
  <tr>
    <td> iam_token_revoke </td>
    <td> Revoke an IAM token. </td>
  </tr>
  <tr>
    <td rowspan="11"> Workload Identity Federation </td>
    <td> federation_get </td>
    <td> Get an OIDC workload identity federation by ID. </td>
  </tr>
  <tr>
    <td> federations_list </td>
    <td> List OIDC workload identity federations in a folder. </td>
  </tr>
  <tr>
    <td> federation_create </td>
    <td> Create an OIDC workload identity federation. </td>
  </tr>
  <tr>
    <td> federation_update </td>
    <td> Update an OIDC workload identity federation. </td>
  </tr>
  <tr>
    <td> federation_delete </td>
    <td> Delete an OIDC workload identity federation. </td>
  </tr>
  <tr>
    <td> federation_accesses_list </td>
    <td> List role bindings on a workload identity federation. </td>
  </tr>
  <tr>
    <td> federation_accesses_update </td>
    <td> Add or remove role bindings on a workload identity federation. </td>
  </tr>
  <tr>
    <td> federated_credential_get </td>
    <td> Get a federated credential by ID. </td>
  </tr>
  <tr>
    <td> federated_credentials_list </td>
    <td> List federated credentials for a service account. </td>
  </tr>
  <tr>
    <td> federated_credential_create </td>
    <td> Link an external subject to a service account through a workload identity federation. </td>
  </tr>
  <tr>
    <td> federated_credential_delete </td>
    <td> Delete a federated credential. </td>
  </tr>
  <tr>
    <td rowspan="11"> OAuth Clients and Refresh Tokens </td>
    <td> oauth_client_get </td>
    <td> Get an OAuth client by ID. </td>
  </tr>
  <tr>
    <td> oauth_clients_list </td>
    <td> List OAuth clients in a folder. </td>
  </tr>
  <tr>
    <td> oauth_client_create </td>
    <td> Create an OAuth client in a folder. </td>
  </tr>
  <tr>
    <td> oauth_client_update </td>
    <td> Update an OAuth client. </td>
  </tr>
  <tr>
    <td> oauth_client_delete </td>
    <td> Delete an OAuth client. </td>
  </tr>
  <tr>
    <td> oauth_client_secret_get </td>
    <td> Get details for an OAuth client secret by ID. </td>
  </tr>
  <tr>
    <td> oauth_client_secrets_list </td>
    <td> List secrets for an OAuth client. </td>
  </tr>
  <tr>
    <td> oauth_client_secret_create </td>
    <td> Create a secret for an OAuth client. </td>
  </tr>
  <tr>
    <td> oauth_client_secret_delete </td>
    <td> Delete an OAuth client secret. </td>
  </tr>
  <tr>
    <td> refresh_tokens_list </td>
    <td> List refresh tokens for a subject. </td>
  </tr>
  <tr>
    <td> refresh_token_revoke </td>
    <td> Revoke a refresh token by ID or value, or revoke tokens matching a filter. </td>
  </tr>
  <tr>
    <td rowspan="5"> Service Control </td>
    <td> service_get </td>
    <td> Get a service's information for a given resource scope. </td>
  </tr>
  <tr>
    <td> services_list </td>
    <td> List services for a given resource scope. </td>
  </tr>
  <tr>
    <td> service_enable </td>
    <td> Enable a service for a given resource scope. </td>
  </tr>
  <tr>
    <td> service_disable </td>
    <td> Disable a service for a given resource scope. </td>
  </tr>
  <tr>
    <td> service_resolve_agent </td>
    <td> Resolve the service agent account for a service and resource scope. </td>
  </tr>
</table>
