---
title: "shelly matter status"
description: "shelly matter status"
---

## shelly matter status

Show Matter status

### Synopsis

Show Matter connectivity status for a Shelly device.

Displays:
- Whether Matter is enabled
- Commissionable status (can be added to a fabric)
- Number of paired fabrics
- Network information when connected

```
shelly matter status <device> [flags]
```

### Examples

```
  # Show Matter status
  shelly matter status living-room

  # Output as JSON
  shelly matter status living-room -o json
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

* [shelly matter](shelly_matter.md)	 - Manage Matter connectivity

