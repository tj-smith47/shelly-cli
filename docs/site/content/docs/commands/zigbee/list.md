---
title: "shelly zigbee list"
description: "shelly zigbee list"
---

## shelly zigbee list

List Zigbee-capable devices

### Synopsis

List all Zigbee-capable Shelly devices on the network.

Scans configured devices to find those with Zigbee support
and shows their current Zigbee status.

Note: This only shows devices in your Shelly CLI config, not
devices paired to Zigbee coordinators.

```
shelly zigbee list [flags]
```

### Examples

```
  # List Zigbee-capable devices
  shelly zigbee list

  # Output as JSON
  shelly zigbee list -o json
```

### Options

```
  -f, --format string       Output format: text, json, yaml (default "text")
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

* [shelly zigbee](shelly_zigbee.md)	 - Manage Zigbee connectivity

