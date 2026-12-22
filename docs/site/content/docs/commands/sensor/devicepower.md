---
title: "shelly sensor devicepower"
description: "shelly sensor devicepower"
---

## shelly sensor devicepower

Manage device power sensors

### Synopsis

Manage device power sensors on Shelly devices.

Device power sensors provide battery and external power status for
battery-powered Shelly devices (Plus HT, H&T, etc.).

### Examples

```
  # List device power sensors
  shelly sensor devicepower list sensor1

  # Get battery status
  shelly sensor devicepower status sensor1
```

### Options

```
  -h, --help[=true|false]   help for devicepower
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

* [shelly sensor](shelly_sensor.md)	 - Manage device sensors
* [shelly sensor devicepower list](shelly_sensor_devicepower_list.md)	 - List devicepower sensors
* [shelly sensor devicepower status](shelly_sensor_devicepower_status.md)	 - Get devicepower sensor status

