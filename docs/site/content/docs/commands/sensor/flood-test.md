---
title: "shelly sensor flood test"
description: "shelly sensor flood test"
---

## shelly sensor flood test

Test flood sensor

### Synopsis

Test the flood sensor on a Shelly device.

Note: The Flood component may not have a dedicated test method.
This command provides instructions for manual testing.

```
shelly sensor flood test <device> [flags]
```

### Examples

```
  # Test flood sensor
  shelly sensor flood test <device>
```

### Options

```
  -h, --help[=true|false]   help for test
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

* [shelly sensor flood](shelly_sensor_flood.md)	 - Manage flood sensors

