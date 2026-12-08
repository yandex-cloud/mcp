# Yandex Cloud Monium MCP Server

Use 11 read-only tools to query metrics, search application logs, and inspect distributed traces in Yandex Cloud Monium.

## Table of Contents

- [Yandex Cloud Monium MCP Server](#yandex-cloud-monium-mcp-server)
  - [Table of Contents](#table-of-contents)
  - [Use Cases](#use-cases)
  - [Installation and Usage](#installation-and-usage)
    - [Configuration](#configuration)
      - [NPM Client (recommended)](#1-npm-client-recommended)
      - [Streamable HTTP](#2-streamable-http)
    - [Headers](#headers)
  - [Tools](#tools)

## Use Cases

- Show CPU utilization for my virtual machines over the past hour.
- Find error logs from the `checkout` service that contain `timeout`.
- Open the trace referenced by a log entry and show the spans that failed.

## Installation and Usage

### Configuration

Use an account with permission to read the telemetry you want to inspect.
The `monium.telemetry.reader` role covers all three types.
For access to one type, use `monium.metrics.reader`, `monium.logs.reader`, or `monium.traces.reader`.
See [Monium access management](https://yandex.cloud/en/docs/monium/security/index).

#### 1. NPM Client (recommended)

With Node.js 18 or later, add this entry to your assistant's MCP configuration.
The client uses browser-based OAuth by default.
To use a Yandex Cloud CLI profile, append `"-p", "<profile>"` to `args`.

```json
{
  "mcpServers": {
    "yandex-cloud-monium": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@yandex-cloud/mcp", "-s", "monium", "-H", "Folder-Id:<folder-id>"]
    }
  }
}
```

Replace `<folder-id>` with your default folder ID.
You can omit `"-H", "Folder-Id:<folder-id>"` and pass a scope on each call.

#### 2. Streamable HTTP

Use a Yandex Cloud IAM token in the `Authorization` header.
You can get one with `yc iam create-token` and replace it when it expires.

```json
{
  "mcpServers": {
    "yandex-cloud-monium": {
      "type": "streamableHttp",
      "url": "https://monium.mcp.cloud.yandex.net/mcp",
      "headers": {
        "Authorization": "Bearer <IAM token>",
        "Folder-Id": "<folder-id>"
      }
    }
  }
}
```

### Headers

| Header          | Purpose                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------- |
| `Authorization` | Required for direct HTTP access. The npm client supplies the bearer token automatically. |
| `Folder-Id`     | Default folder when both scope arguments are omitted.                                    |

## Tools

The server provides 11 read-only tools. Use `tools/list` for their request schemas.

<table>
  <tr>
    <th> Category </th>
    <th> Tool </th>
    <th> Description </th>
  </tr>
  <tr>
    <td rowspan="4"> Metrics </td>
    <td> monium_metrics_search </td>
    <td> Evaluate a metric query and return the matching time series. </td>
  </tr>
  <tr>
    <td> monium_metrics_autocomplete_names_search </td>
    <td> Find metric names, optionally filtering by a substring. </td>
  </tr>
  <tr>
    <td> monium_metrics_autocomplete_keys_list </td>
    <td> Discover label keys on matching time series. </td>
  </tr>
  <tr>
    <td> monium_metrics_autocomplete_values_list </td>
    <td> Find values for a metric label, optionally filtering by a substring. </td>
  </tr>
  <tr>
    <td rowspan="3"> Logs </td>
    <td> monium_logs_search </td>
    <td> Search a service's logs and page through the results. </td>
  </tr>
  <tr>
    <td> monium_logs_autocomplete_keys_list </td>
    <td> Discover log field names, optionally matching a prefix. </td>
  </tr>
  <tr>
    <td> monium_logs_autocomplete_values_list </td>
    <td> Find values recorded for a log field. </td>
  </tr>
  <tr>
    <td rowspan="4"> Traces </td>
    <td> monium_traces_list </td>
    <td> Find trace summaries with a matching span. </td>
  </tr>
  <tr>
    <td> monium_trace_get </td>
    <td> Read a trace by ID, optionally filtering its spans. </td>
  </tr>
  <tr>
    <td> monium_traces_autocomplete_keys_list </td>
    <td> Suggest tracing field names. </td>
  </tr>
  <tr>
    <td> monium_traces_autocomplete_values_list </td>
    <td> Suggest values for a tracing field. </td>
  </tr>
</table>
