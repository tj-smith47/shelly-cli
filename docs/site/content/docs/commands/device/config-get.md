---
title: "shelly device config get"
description: "shelly device config get"
---

## shelly device config get

Get device configuration

### Synopsis

Get configuration for a device or specific component.

Without a component argument, returns the full device configuration.
With a component argument (e.g., "switch:0", "sys", "wifi"), returns
only that component's configuration.

```
shelly device config get <device> [component] [flags]
```

### Examples

```
  # Get full device configuration
  shelly device config get living-room

  # Get switch:0 configuration
  shelly device config get living-room switch:0

  # Get system configuration
  shelly device config get living-room sys

  # Get WiFi configuration
  shelly device config get living-room wifi

  # Output as JSON
  shelly device config get living-room -o json

  # Output as YAML
  shelly device config get living-room -o yaml
```

### Options

```
  -h, --help[=true|false]   help for get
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

* [shelly device config](shelly_device_config.md)	 - Manage device configuration

