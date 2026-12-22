---
title: "shelly thermostat list"
description: "shelly thermostat list"
---

## shelly thermostat list

List thermostats

### Synopsis

List all thermostat components on a Shelly device.

Thermostat components are typically found on Shelly BLU TRV (Thermostatic
Radiator Valve) devices connected via BLU Gateway. Each thermostat has
an ID, enabled state, and target temperature.

Use 'shelly thermostat status' for detailed readings including current
temperature. Use 'shelly thermostat set' to adjust target temperature.

Output is formatted as styled text by default. Use -o json for
structured output suitable for scripting.

```
shelly thermostat list <device> [flags]
```

### Examples

```
  # List thermostats
  shelly thermostat list gateway

  # Output as JSON
  shelly thermostat list gateway -o json

  # Get enabled thermostats only
  shelly thermostat list gateway -o json | jq '.[] | select(.enabled == true)'

  # Get target temperatures
  shelly thermostat list gateway -o json | jq '.[] | {id, target_c}'

  # Find thermostats set above 22°C
  shelly thermostat list gateway -o json | jq '.[] | select(.target_c > 22)'

  # Count active thermostats
  shelly thermostat list gateway -o json | jq '[.[] | select(.enabled)] | length'

  # Short form
  shelly thermostat ls gateway
```

### Options

```
  -f, --format string       Output format: text, json, yaml (default "text")
  -h, --help[=true|false]   help for list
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

* [shelly thermostat](shelly_thermostat.md)	 - Manage thermostats

