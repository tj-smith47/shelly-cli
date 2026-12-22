---
title: "shelly bthome"
description: "shelly bthome"
weight: 100
sidebar:
  collapsed: true
---

## shelly bthome

Manage BTHome Bluetooth devices

### Synopsis

Manage BTHome Bluetooth devices on Shelly gateways.

BTHome is a protocol for Bluetooth Low Energy (BLE) devices that enables
local communication without cloud dependency. Supported on Gen2 Pro*,
Gen3, and Gen4 devices with Bluetooth capability.

BTHome devices include sensors (temperature, humidity, door/window),
buttons, and other BLE peripherals that broadcast data in BTHome format.

### Examples

```
  # List BTHome devices on a gateway
  shelly bthome list living-room

  # Start discovery for new devices
  shelly bthome add living-room

  # Get status of a specific BTHome device
  shelly bthome status living-room 200

  # Remove a BTHome device
  shelly bthome remove living-room 200
```

### Options

```
  -h, --help[=true|false]   help for bthome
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

* [shelly](shelly.md)	 - CLI for controlling Shelly smart home devices
* [shelly bthome add](shelly_bthome_add.md)	 - Add a BTHome device
* [shelly bthome list](shelly_bthome_list.md)	 - List BTHome devices
* [shelly bthome remove](shelly_bthome_remove.md)	 - Remove a BTHome device
* [shelly bthome status](shelly_bthome_status.md)	 - Show BTHome device status

