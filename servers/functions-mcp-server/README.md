# Yandex Cloud Functions MCP Server (Preview)

> The server is running in preview mode, some features may be unstable

MCP server for managing Yandex Cloud Serverless Functions - create, deploy, configure, and manage serverless functions
and their versions, tags, scaling policies, and network connectivity.

## Table of Contents

- [Yandex Cloud Functions MCP Server (Preview)](#yandex-cloud-functions-mcp-server-preview)
  - [Table of Contents](#table-of-contents)
  - [Use Cases](#use-cases)
  - [Installation and Usage](#installation-and-usage)
    - [Configuration](#configuration)
      - [NPM Client (recommended)](#1-npm-client-recommended)
      - [Streamable HTTP](#2-streamable-http)
    - [Headers](#headers)
  - [Tools](#tools)

## Use Cases

Prompts examples:

- List all serverless functions in my folder
- Create a new function called 'data-processor' in folder xyz
- Get details of function version abc123
- Create a new version of my function with Go 1.23 runtime
- Set tag 'production' to function version xyz
- Configure scaling policy for my function to have 2 provisioned instances

## Installation and Usage

### Configuration

To start working with Yandex Cloud Functions MCP Server, you have to update your assistant's configuration (e.g. Cline,
Roo Code or Claude Desktop) by adding `yandex-cloud-functions` server.

There are two available ways:

#### 1. NPM Client (recommended)

Provides authentication via OAuth (browser-based, default) or Yandex Cloud CLI (`yc`).

> See the [npm package documentation](https://www.npmjs.com/package/@yandex-cloud/mcp) for more details.

**Prerequisites:**

- Roles. Account to perform operations with this MCP Server must have the necessary
  [roles](https://yandex.cloud/en/docs/functions/security/#roles-list) (e.g., `editor` or `functions.admin`).
- Node.js 18.0.0 or higher
- (Optional) [Yandex Cloud CLI](https://yandex.cloud/en/docs/cli/quickstart) (`yc`) - required only when using CLI
  authentication

**Authentication Options:**

- **OAuth (default, recommended)**: Run the package without authentication flags. Browser-based authentication is used
  automatically.
- **OAuth with explicit account selection**: Use `-S <user or service account ID>` or `-u <email>`
- **CLI**: Use `-p <profile>` to authenticate via Yandex Cloud CLI (requires CLI installation)

**Configuration:**

```json
{
  "mcpServers": {
    "yandex-cloud-functions": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y", "@yandex-cloud/mcp",
        "-s", "functions",
        "-H", "Folder-Id:<Folder ID (optional)>"
      ]
    }
  }
}
```

#### 2. Streamable HTTP

**Prerequisites:**

- Roles. Account to perform operations with this MCP Server must have the necessary
  [roles](https://yandex.cloud/en/docs/functions/security/#roles-list) (e.g., `editor` or `functions.admin`).

- [IAM token](https://yandex.cloud/en/docs/iam/concepts/authorization/iam-token). You can get it using
  [Yandex Cloud CLI](https://yandex.cloud/en/docs/cli/quickstart):

  - `yc iam create-token` for user account
  - `yc iam create-token --impersonate-service-account-id <service-account-id>` for
    [service account](https://yandex.cloud/en/docs/iam/concepts/users/service-accounts)

  > The IAM token has a maximum lifespan of **12 hours**. After expiration, it must be rotated.

**Configuration:**

```json
{
  "mcpServers": {
    "yandex-cloud-functions": {
      "type": "streamableHttp",
      "url": "https://functions.mcp.cloud.yandex.net/mcp",
      "headers": {
        "Authorization": "Bearer <YC IAM Token>",
        "Folder-Id": "<Folder ID (optional)>"
      }
    }
  }
}
```

### Headers

| Header        | Description                                                                 | Requireness                  |
| ------------- | --------------------------------------------------------------------------- | ---------------------------- |
| Folder-Id     | Yandex Cloud folder as default value for MCP tool's input field `folder_id` | Optional                     |
| Authorization | Yandex Cloud IAM Token for Streamable HTTP authorization                    | Required for Streamable HTTP |

## Tools

Yandex Cloud Functions MCP Server currently consists of 23 tools listed below:

<table>
  <tr>
    <th> Tool </th>
    <th> Description </th>
  </tr>

<tr>
    <td> function_get </td>
    <td> Get Yandex Cloud Serverless Function </td>
  </tr>
  <tr>
    <td> functions_list </td>
    <td> List Yandex Cloud Serverless Functions in the folder </td>
  </tr>
  <tr>
    <td> function_create </td>
    <td> Create Yandex Cloud Serverless Function </td>
  </tr>
  <tr>
    <td> function_update </td>
    <td> Update Yandex Cloud Serverless Function </td>
  </tr>
  <tr>
    <td> function_delete </td>
    <td> Delete Yandex Cloud Serverless Function </td>
  </tr>
  <tr>
    <td> runtimes_list </td>
    <td> List Yandex Cloud Serverless Function runtimes </td>
  </tr>
  <tr>
    <td> function_version_get </td>
    <td> Get Yandex Cloud Serverless Function version </td>
  </tr>
  <tr>
    <td> function_version_get_by_tag </td>
    <td> Get Yandex Cloud Serverless Function version by tag </td>
  </tr>
  <tr>
    <td> function_versions_list </td>
    <td> List Yandex Cloud Serverless Function versions </td>
  </tr>
  <tr>
    <td> function_version_create </td>
    <td> Create Yandex Cloud Serverless Function version </td>
  </tr>
  <tr>
    <td> function_version_delete </td>
    <td> Delete Yandex Cloud Serverless Function version. Old untagged function versions are deleted automatically </td>
  </tr>
  <tr>
    <td> function_tags_list </td>
    <td> List Yandex Cloud Serverless Function tag history </td>
  </tr>
  <tr>
    <td> function_tag_set </td>
    <td> Set tag to Yandex Cloud Serverless Function version </td>
  </tr>
  <tr>
    <td> function_tag_remove </td>
    <td> Remove tag of Yandex Cloud Serverless Function version </td>
  </tr>
  <tr>
    <td> function_scaling_policies_list </td>
    <td> List Yandex Cloud Serverless Function scaling policies </td>
  </tr>
  <tr>
    <td> function_scaling_policy_set </td>
    <td> Set Yandex Cloud Serverless Function scaling policy </td>
  </tr>
  <tr>
    <td> function_scaling_policy_remove </td>
    <td> Remove Yandex Cloud Serverless Function scaling policy </td>
  </tr>
  <tr>
    <td> function_operations_list </td>
    <td> List Yandex Cloud Serverless Function operations </td>
  </tr>
  <tr>
    <td> function_accesses_list </td>
    <td> List access bindings for Yandex Cloud Serverless Function </td>
  </tr>
  <tr>
    <td> function_accesses_update </td>
    <td> Update access bindings for Yandex Cloud Serverless Function </td>
  </tr>
  <tr>
    <td> network_connected_resources_list </td>
    <td> List Yandex Cloud Serverless resources connected to any network from the specified scope </td>
  </tr>
  <tr>
    <td> network_get </td>
    <td> Get Yandex Cloud VPC network connected to Serverless resources </td>
  </tr>
  <tr>
    <td> networks_list </td>
    <td> List Yandex Cloud VPC networks connected to Serverless resources </td>
  </tr>
</table>
