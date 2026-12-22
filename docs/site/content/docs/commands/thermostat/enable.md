---
title: "shelly thermostat enable"
description: "shelly thermostat enable"
---

## shelly thermostat enable

Enable thermostat

### Synopsis

Enable a thermostat component.

Optionally set the operating mode when enabling:
- heat: Heating mode (opens valve when below target)
- cool: Cooling mode (opens valve when above target)
- auto: Automatic mode (device decides based on conditions)

```
shelly thermostat enable <device> [flags]
```

### Examples

```
  # Enable thermostat with current settings
  shelly thermostat enable gateway

  # Enable in heat mode
  shelly thermostat enable gateway --mode heat

  # Enable specific thermostat in auto mode
  shelly thermostat enable gateway --id 1 --mode auto
```

### Options

```
  -h, --help[=true|false]   help for enable
  -i, --id int              Thermostat component ID (default 0)
      --mode string         Operating mode (heat, cool, auto)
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

