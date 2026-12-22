---
title: "shelly sensoraddon scan"
description: "shelly sensoraddon scan"
---

## shelly sensoraddon scan

Scan for OneWire devices

### Synopsis

Scan for OneWire devices on the Sensor Add-on bus.

Currently only DS18B20 OneWire temperature sensors are supported.

Note: This will fail if a DHT22 sensor is in use, as DHT22 shares
the same GPIOs as the OneWire bus.

```
shelly sensoraddon scan <device> [flags]
```

### Examples

```
  # Scan for OneWire devices
  shelly sensoraddon scan kitchen

  # JSON output
  shelly sensoraddon scan kitchen -o json
```

### Options

```
  -h, --help[=true|false]   help for scan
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

