---
title: "shelly fleet"
description: "shelly fleet"
weight: 280
sidebar:
  collapsed: true
---

## shelly fleet

Cloud-based fleet management

### Synopsis

Manage devices through Shelly Cloud using the integrator API.

Fleet commands use WebSocket connections to the Shelly Cloud for
real-time device monitoring and control across your entire fleet.

Configuration:
  Set SHELLY_INTEGRATOR_TAG and SHELLY_INTEGRATOR_TOKEN environment variables,
  or configure them in the config file.

Note: This differs from local batch commands. Fleet operations go through
the cloud, while batch commands communicate directly with devices on your LAN.

### Examples

```
  # Connect to cloud hosts
  shelly fleet connect

  # View fleet status
  shelly fleet status

  # View fleet statistics
  shelly fleet stats

  # Check device health
  shelly fleet health

  # Control devices via cloud
  shelly fleet on --group living-room
  shelly fleet off --all
```

### Options

```
  -h, --help[=true|false]   help for fleet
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
* [shelly fleet connect](shelly_fleet_connect.md)	 - Connect to Shelly Cloud hosts
* [shelly fleet disconnect](shelly_fleet_disconnect.md)	 - Disconnect from Shelly Cloud hosts
* [shelly fleet health](shelly_fleet_health.md)	 - Check device health
* [shelly fleet off](shelly_fleet_off.md)	 - Turn off devices via cloud
* [shelly fleet on](shelly_fleet_on.md)	 - Turn on devices via cloud
* [shelly fleet stats](shelly_fleet_stats.md)	 - View fleet statistics
* [shelly fleet status](shelly_fleet_status.md)	 - View fleet device status
* [shelly fleet toggle](shelly_fleet_toggle.md)	 - Toggle devices via cloud

