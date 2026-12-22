---
title: "shelly sensoraddon remove"
description: "shelly sensoraddon remove"
---

## shelly sensoraddon remove

Remove a peripheral

### Synopsis

Remove a Sensor Add-on peripheral from a device.

The component key format is "type:id", for example "temperature:100" or "input:101".

Note: Changes require a device reboot to take effect.

```
shelly sensoraddon remove <device> <component> [flags]
```

### Examples

```
  # Remove a peripheral
  shelly sensoraddon remove kitchen temperature:100

  # Skip confirmation
  shelly sensoraddon remove kitchen input:101 --yes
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

* [shelly sensoraddon](shelly_sensoraddon.md)	 - Manage Sensor Add-on peripherals

