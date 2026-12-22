---
title: "shelly firmware check"
description: "shelly firmware check"
---

## shelly firmware check

Check for firmware updates

### Synopsis

Check if firmware updates are available for a device.

Use --all to check all registered devices. With -o json each device is an
object with name, current_version, new_version, beta_version,
update_available, device_model, device_id, generation and platform, or name
and error when the check failed.

```
shelly firmware check [device] [flags]
```

### Examples

```
  # Check a specific device
  shelly firmware check living-room

  # Check all registered devices
  shelly firmware check --all

  # Names of the devices with an update available
  shelly firmware check --all -o json | jq -r '.[] | select(.update_available == true) | .name'
```

### Options

```
      --all[=true|false]    Check all registered devices
  -h, --help[=true|false]   help for check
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

* [shelly firmware](shelly_firmware.md)	 - Manage device firmware

