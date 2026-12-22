---
title: "shelly bthome status"
description: "shelly bthome status"
---

## shelly bthome status

Show BTHome device status

### Synopsis

Show detailed status of BTHome devices.

Without an ID, shows the BTHome component status including any active
discovery scan. With an ID, shows detailed status of a specific
BTHomeDevice including signal strength, battery, and known objects.

```
shelly bthome status <device> [id] [flags]
```

### Examples

```
  # Show BTHome component status
  shelly bthome status living-room

  # Show specific device status
  shelly bthome status living-room 200

  # Output as JSON
  shelly bthome status living-room 200 -o json
```

### Options

```
  -f, --format string       Output format: text, json, yaml (default "text")
  -h, --help[=true|false]   help for status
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

* [shelly bthome](shelly_bthome.md)	 - Manage BTHome Bluetooth devices

