---
title: "shelly profile search"
description: "shelly profile search"
---

## shelly profile search

Search device profiles

### Synopsis

Search for device profiles by name, model, or feature.

Search by text query, or filter by capability or protocol.

```
shelly profile search <query> [flags]
```

### Examples

```
  # Search by name
  shelly profile search "plug"

  # Find devices with dimming
  shelly profile search --capability dimming

  # Find Z-Wave devices
  shelly profile search --protocol zwave

  # Combine filters
  shelly profile search --capability power_metering --protocol mqtt

  # JSON output
  shelly profile search plug -o json
```

### Options

```
      --capability string   Filter by capability (e.g., dimming, scripting, power_metering)
  -h, --help[=true|false]   help for search
      --protocol string     Filter by protocol (e.g., mqtt, ble, zwave, matter)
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

* [shelly profile](shelly_profile.md)	 - Device profile information

