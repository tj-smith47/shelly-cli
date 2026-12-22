---
title: "shelly firmware"
description: "shelly firmware"
weight: 270
sidebar:
  collapsed: true
---

## shelly firmware

Manage device firmware

### Synopsis

Manage firmware for Shelly devices.

Check for updates, update to the latest version, or rollback to a previous version.

### Examples

```
  # Check for updates on a device
  shelly firmware check living-room

  # Check for updates on all registered devices
  shelly firmware check --all

  # Show firmware status
  shelly firmware status living-room

  # Update device firmware
  shelly firmware update living-room

  # Update to beta firmware
  shelly firmware update living-room --beta

  # Interactive update workflow
  shelly firmware updates

  # Update all devices (non-interactive)
  shelly firmware updates --all --yes

  # Rollback to previous firmware
  shelly firmware rollback living-room

  # Download firmware file
  shelly firmware download living-room --output firmware.zip
```

### Options

```
  -h, --help[=true|false]   help for firmware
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
* [shelly firmware check](shelly_firmware_check.md)	 - Check for firmware updates
* [shelly firmware download](shelly_firmware_download.md)	 - Download firmware file
* [shelly firmware rollback](shelly_firmware_rollback.md)	 - Rollback to previous firmware
* [shelly firmware status](shelly_firmware_status.md)	 - Show firmware status
* [shelly firmware update](shelly_firmware_update.md)	 - Update device firmware
* [shelly firmware updates](shelly_firmware_updates.md)	 - Interactive firmware update workflow

