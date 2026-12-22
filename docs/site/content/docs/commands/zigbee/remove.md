---
title: "shelly zigbee remove"
description: "shelly zigbee remove"
---

## shelly zigbee remove

Leave Zigbee network

### Synopsis

Leave the current Zigbee network and disable Zigbee.

This causes the device to leave its Zigbee network and disables
Zigbee functionality. The device will no longer be controllable
through Zigbee coordinators.

Note: The device will still be accessible via WiFi/HTTP.

```
shelly zigbee remove <device> [flags]
```

### Examples

```
  # Leave Zigbee network
  shelly zigbee remove living-room

  # Leave without confirmation
  shelly zigbee remove living-room --yes
```

### Options

```
  -h, --help[=true|false]   help for remove
  -y, --yes[=true|false]    Skip confirmation prompt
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

