---
title: "shelly mcp cursor enable"
description: "shelly mcp cursor enable"
---

## shelly mcp cursor enable

Add server to Cursor config

### Synopsis

Add this application as an MCP server in Cursor

```
shelly mcp cursor enable [flags]
```

### Options

```
      --config-path string       Path to Cursor config file
  -e, --env stringToString       Environment variables (e.g., --env KEY1=value1 --env KEY2=value2) (default [])
  -h, --help[=true|false]        help for enable
      --log-level string         Log level (debug, info, warn, error)
      --server-name string       Name for the MCP server (default: derived from executable name)
      --workspace[=true|false]   Add to workspace settings (.cursor/mcp.json) instead of user settings
```

### Options inherited from parent commands

```
      --config string             Config file (default $HOME/.config/shelly/config.yaml)
  -F, --fields[=true|false]       Print available field names for use with --jq and --template
  -Q, --jq stringArray            Apply jq expression to filter output (repeatable, joined with |)
      --log-categories string     Filter logs by category (comma-separated: network,api,device,config,auth,plugin)
      --log-json[=true|false]     Output logs in JSON format
      --no-color[=true|false]     Disable colored output
      --no-headers[=true|false]   Hide table headers in output
      --offline[=true|false]      Only read from cache, error on cache miss
  -o, --output string             Output format (table, json, yaml, template) (default "table")
      --plain[=true|false]        Disable borders and colors (machine-readable output)
  -q, --quiet[=true|false]        Suppress non-essential output
      --raw[=true|false]          Print the exact device response(s) as a JSON array and suppress normal output
      --refresh[=true|false]      Bypass cache and fetch fresh data from device
      --template string           Go template string for output (use with -o template)
  -v, --verbose count             Increase verbosity (-v=info, -vv=debug, -vvv=trace)
```

### SEE ALSO

* [shelly mcp cursor](shelly_mcp_cursor.md)	 - Manage Cursor MCP servers

