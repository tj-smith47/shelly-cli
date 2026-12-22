---
title: "shelly discover ble"
description: "shelly discover ble"
---

## shelly discover ble

Discover devices using Bluetooth Low Energy

### Synopsis

Discover Shelly devices using Bluetooth Low Energy (BLE).

This method finds Shelly devices that are in provisioning mode or
BLU devices broadcasting BTHome sensor data.

Requirements:
  - Bluetooth adapter on the host machine
  - Bluetooth must be enabled
  - May require elevated privileges on some systems

With -o json, -o yaml or -o template the devices are written to stdout as a
list (empty when nothing is found).

```
shelly discover ble [flags]
```

### Examples

```
  # Basic BLE discovery
  shelly discover ble

  # With longer timeout
  shelly discover ble --timeout 30s

  # Include BTHome sensor data
  shelly discover ble --bthome

  # Filter by device name prefix
  shelly discover ble --filter "Shelly"

  # Machine-readable output
  shelly discover ble -o json
```

### Options

```
      --bthome[=true|false]   Include BTHome sensor broadcasts
  -f, --filter string         Filter by device name prefix
  -h, --help[=true|false]     help for ble
  -t, --timeout duration      Discovery timeout (default 15s)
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

* [shelly discover](shelly_discover.md)	 - Discover Shelly devices on the network

