# Yandex Cloud StoreDoc MCP Server

Manage Yandex StoreDoc (MongoDB-compatible) clusters, databases, and users through the Yandex Cloud management API.

## Table of Contents

- [Yandex Cloud StoreDoc MCP Server](#yandex-cloud-storedoc-mcp-server)
  - [Table of Contents](#table-of-contents)
  - [Use Cases](#use-cases)
  - [Installation and Usage](#installation-and-usage)
    - [Configuration](#configuration)
      - [NPM Client (recommended)](#1-npm-client-recommended)
      - [Streamable HTTP](#2-streamable-http)
    - [Headers](#headers)
  - [Tools](#tools)

## Use Cases

Try these prompts.

- List the StoreDoc clusters in my folder.
- Show the databases and users in my StoreDoc cluster.
- List the backups for my cluster and show the latest one.
- Show which StoreDoc versions I can upgrade to from my current version.
- Check whether my cluster restore has finished.

## Installation and Usage

### Configuration

Add the `yandex-cloud-storedoc` server to your assistant's MCP configuration using one of the methods below.

#### 1. NPM Client (recommended)

The npm client supports browser-based OAuth and Yandex Cloud CLI (`yc`) authentication.
See the [npm package documentation](https://www.npmjs.com/package/@yandex-cloud/mcp).

**Check the prerequisites.**

- Use a Yandex Cloud account with the [required StoreDoc roles](https://yandex.cloud/en/docs/storedoc/security/#required-roles).
  Creating a cluster requires `managed-mongodb.editor` or higher and `vpc.user`.
- Node.js 18.0.0 or later.
- Install the [Yandex Cloud CLI](https://yandex.cloud/en/docs/cli/quickstart) to authenticate with a CLI profile.

**Choose an authentication method.**

- **OAuth (default, recommended).** Start the client without authentication flags to sign in through your browser.
- **OAuth with account selection.** Use `-S <user or service account ID>` or `-u <email>`.
- **CLI.** Use `-p <profile>` to authenticate with a Yandex Cloud CLI profile.

**Add this configuration.**

```json
{
  "mcpServers": {
    "yandex-cloud-storedoc": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y", "@yandex-cloud/mcp",
        "-s", "storedoc",
        "-H", "Folder-Id:<Folder ID (optional)>"
      ]
    }
  }
}
```

#### 2. Streamable HTTP

**Check the prerequisites.**

- Use a Yandex Cloud account with the [required StoreDoc roles](https://yandex.cloud/en/docs/storedoc/security/#required-roles).
  Creating a cluster requires `managed-mongodb.editor` or higher and `vpc.user`.
- A Yandex Cloud [IAM token](https://yandex.cloud/en/docs/iam/concepts/authorization/iam-token).
  If you use the CLI, run `yc iam create-token` for your user account or
  `yc iam create-token --impersonate-service-account-id <service-account-id>` for a service account.
  Replace the token when it expires. IAM tokens are valid for up to 12 hours.

**Add this configuration.**

```json
{
  "mcpServers": {
    "yandex-cloud-storedoc": {
      "type": "streamableHttp",
      "url": "https://storedoc.mcp.cloud.yandex.net/mcp",
      "headers": {
        "Authorization": "Bearer <YC IAM Token>",
        "Folder-Id": "<Folder ID (optional)>"
      }
    }
  }
}
```

### Headers

| Header          | Description                                                                               | Required             |
| --------------- | ----------------------------------------------------------------------------------------- | -------------------- |
| `Folder-Id`     | Default folder for tools that accept `folderId`. An explicit `folderId` takes precedence. | No                   |
| `Authorization` | Yandex Cloud IAM token as `Bearer <YC IAM Token>`.                                        | Streamable HTTP only |

## Tools

The server provides 39 tools. Use `tools/list` for their request schemas.

<table>
  <tr>
    <th> Tool </th>
    <th> Description </th>
  </tr>
  <tr>
    <td> storedoc_clusters_list </td>
    <td> List the clusters in a folder. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_get </td>
    <td> Get the configuration, status, and health of a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_create </td>
    <td> Create a cluster in a folder. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_update </td>
    <td> Update selected cluster settings. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_start </td>
    <td> Start a stopped cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_stop </td>
    <td> Stop a running cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_move </td>
    <td> Move a cluster to another folder. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_operations_list </td>
    <td> List cluster operations and check their progress. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_maintenance_reschedule </td>
    <td> Reschedule planned cluster maintenance. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_logs_list </td>
    <td> Read cluster logs for a time range, optionally filtering the entries. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_backups_list </td>
    <td> List backups of one cluster. </td>
  </tr>
  <tr>
    <td> storedoc_backups_list </td>
    <td> List cluster backups across a folder. </td>
  </tr>
  <tr>
    <td> storedoc_backup_get </td>
    <td> Get details of a backup by ID. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_backup </td>
    <td> Create an on-demand backup of a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_restore </td>
    <td> Create a new cluster from a backup. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_hosts_list </td>
    <td> List the hosts in a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_hosts_add </td>
    <td> Add hosts to a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_hosts_update </td>
    <td> Update the settings of selected hosts. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_hosts_restart </td>
    <td> Restart selected hosts. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_hosts_resetup </td>
    <td> Rebuild selected hosts from a backup. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_hosts_stepdown </td>
    <td> Make a replica set primary step down so another host can become primary. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_sharding_enable </td>
    <td> Enable sharding on a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_shards_list </td>
    <td> List the shards in a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_shard_get </td>
    <td> Get details of a shard by name. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_shard_add </td>
    <td> Add a shard to a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_databases_list </td>
    <td> List databases in a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_database_get </td>
    <td> Get details of a database by name. </td>
  </tr>
  <tr>
    <td> storedoc_database_create </td>
    <td> Create a database in a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_users_list </td>
    <td> List users in a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_user_get </td>
    <td> Get details of a cluster user by name. </td>
  </tr>
  <tr>
    <td> storedoc_user_create </td>
    <td> Create a user in a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_user_update </td>
    <td> Update a cluster user’s credentials or permissions. </td>
  </tr>
  <tr>
    <td> storedoc_user_permission_grant </td>
    <td> Grant a user roles on a database. </td>
  </tr>
  <tr>
    <td> storedoc_user_permission_revoke </td>
    <td> Revoke a user’s access to a database. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_accesses_list </td>
    <td> List IAM access bindings for a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_cluster_accesses_update </td>
    <td> Add or remove IAM access bindings for a cluster. </td>
  </tr>
  <tr>
    <td> storedoc_resource_presets_list </td>
    <td> List the available host resource presets. </td>
  </tr>
  <tr>
    <td> storedoc_resource_preset_get </td>
    <td> Get the CPU, memory, and availability zones for a resource preset. </td>
  </tr>
  <tr>
    <td> storedoc_versions_list </td>
    <td> List available database versions and supported upgrade targets. </td>
  </tr>
</table>
