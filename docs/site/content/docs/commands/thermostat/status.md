---
title: "shelly thermostat status"
description: "shelly thermostat status"
---

## shelly thermostat status

Show thermostat status

### Synopsis

Show detailed status of a thermostat component.

Displays:
- Current temperature
- Target temperature
- Valve position (0-100%)
- Operating mode
- Boost/Override status
- Errors and flags

```
shelly thermostat status <device> [flags]
```

### Examples

```
  # Show thermostat status (default ID 0)
  shelly thermostat status gateway

  # Show specific thermostat
  shelly thermostat status gateway --id 1

  # Output as JSON
  shelly thermostat status gateway -o json
```

### Options

```
  -f, --format string       Output format: text, json, yaml (default "text")
  -h, --help[=true|false]   help for status
  -i, --id int              Thermostat component ID (default 0)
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

* [shelly thermostat](shelly_thermostat.md)	 - Manage thermostats

