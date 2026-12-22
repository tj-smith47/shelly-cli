---
title: "shelly script list"
description: "shelly script list"
---

## shelly script list

List scripts on a device

### Synopsis

List all scripts on a Gen2+ Shelly device.

Shows script ID, name, enabled status, and running status. Scripts are
user-programmable JavaScript code that runs directly on the device for
automation and custom logic.

Output is formatted as a table by default. Use -o json or -o yaml for
structured output suitable for scripting.

Columns: ID, Name, Enabled (yes/no), Running (running/stopped)

```
shelly script list <device> [flags]
```

### Examples

```
  # List all scripts
  shelly script list living-room

  # Output as JSON
  shelly script list living-room -o json

  # Get IDs of running scripts
  shelly script list living-room -o json | jq -r '.[] | select(.running) | .id'

  # Check if any script is running
  shelly script list living-room -o json | jq -e 'any(.running)' > /dev/null && echo "Scripts running"

  # Short form
  shelly script ls living-room
```

### Options

```
  -h, --help[=true|false]   help for list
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

* [shelly script](shelly_script.md)	 - Manage device scripts

