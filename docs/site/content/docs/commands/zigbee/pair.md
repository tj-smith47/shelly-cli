---
title: "shelly zigbee pair"
description: "shelly zigbee pair"
---

## shelly zigbee pair

Start Zigbee network pairing

### Synopsis

Start Zigbee network pairing on a Shelly device.

This initiates the network steering process, causing the device to
search for and attempt to join a Zigbee network. The coordinator
(e.g., Home Assistant ZHA, Zigbee2MQTT) must be in pairing mode.

The command enables Zigbee if not already enabled, then starts
network steering. Use --timeout to specify how long to wait for
the device to join a network.

```
shelly zigbee pair <device> [flags]
```

### Examples

```
  # Start pairing with default 180s timeout
  shelly zigbee pair living-room

  # Start pairing with custom timeout
  shelly zigbee pair living-room --timeout 60
```

### Options

```
  -h, --help[=true|false]   help for pair
      --timeout int         Pairing timeout in seconds (default 180)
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

