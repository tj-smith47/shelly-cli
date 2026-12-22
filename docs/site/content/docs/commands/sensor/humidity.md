---
title: "shelly sensor humidity"
description: "shelly sensor humidity"
---

## shelly sensor humidity

Manage humidity sensors

### Synopsis

Manage humidity sensors on Shelly devices.

Humidity sensors (DHT22, HTU21D, or similar) provide relative humidity readings.

### Examples

```
  # List humidity sensors
  shelly sensor humidity list living-room

  # Get humidity reading
  shelly sensor humidity status living-room
```

### Options

```
  -h, --help[=true|false]   help for humidity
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
* [shelly sensor humidity list](shelly_sensor_humidity_list.md)	 - List humidity sensors
* [shelly sensor humidity status](shelly_sensor_humidity_status.md)	 - Get humidity sensor status

