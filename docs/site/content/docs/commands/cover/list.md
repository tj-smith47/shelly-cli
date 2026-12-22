---
title: "shelly cover list"
description: "shelly cover list"
---

## shelly cover list

List cover components

### Synopsis

List all cover/roller components on the specified device with their current status.

Cover components control motorized blinds, shutters, and garage doors. Each
cover has an ID, optional name, state (open/closed/opening/closing/stopped),
position (percentage), and power consumption if supported.

Output is formatted as a table by default. Use -o json or -o yaml for
structured output suitable for scripting.

Columns: ID, Name, State, Position (%), Power (watts)

```
shelly cover list <device> [flags]
```

### Examples

```
  # List all covers on a device
  shelly cover list bedroom

  # List covers with JSON output
  shelly cover list bedroom -o json

  # Get covers that are fully open
  shelly cover list bedroom -o json | jq '.[] | select(.current_pos == 100)'

  # Find covers currently in motion
  shelly cover list bedroom -o json | jq '.[] | select(.state == "opening" or .state == "closing")'

  # Get position of all covers
  shelly cover list bedroom -o json | jq '.[] | {id, position: .current_pos}'

  # Check cover positions across multiple devices
  for dev in bedroom living-room; do
    echo "=== $dev ==="
    shelly cover list "$dev" --no-color
  done

  # Short forms
  shelly cover ls bedroom
  shelly cv ls bedroom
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

* [shelly cover](shelly_cover.md)	 - Control cover/roller components

