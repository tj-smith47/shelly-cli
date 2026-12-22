---
title: "shelly sensor devicepower status"
description: "shelly sensor devicepower status"
---

## shelly sensor devicepower status

Get devicepower sensor status

### Synopsis

Get the current status of a devicepower sensor.

```
shelly sensor devicepower status <device> [flags]
```

### Examples

```
  # Get devicepower status
  shelly sensor devicepower status <device>

  # Get specific sensor
  shelly sensor devicepower status <device> --id 1

  # Output as JSON
  shelly sensor devicepower status <device> -o json
```

### Options

```
  -h, --help[=true|false]   help for status
      --id int              Sensor ID (default 0)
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

* [shelly sensor devicepower](shelly_sensor_devicepower.md)	 - Manage device power sensors

