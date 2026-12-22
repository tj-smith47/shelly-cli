---
title: "shelly energy dashboard"
description: "shelly energy dashboard"
---

## shelly energy dashboard

Show energy dashboard for all devices

### Synopsis

Display an aggregated energy dashboard showing power consumption across all devices.

Shows total power consumption, per-device breakdown, and optional cost estimation.
Every component that meters power counts: EM and EM1 energy monitors, PM and
PM1 power meters, switches, covers and lights that meter their load, and the
meters of Gen1 devices. By default, queries all registered devices. Use
--devices to specify a subset.

```
shelly energy dashboard [flags]
```

### Examples

```
  # Show dashboard for all registered devices
  shelly energy dashboard

  # Show dashboard for specific devices
  shelly energy dashboard --devices kitchen,living-room

  # Include cost estimation
  shelly energy dashboard --cost 0.15 --currency EUR

  # Output as JSON
  shelly energy dashboard -o json
```

### Options

```
      --cost float          Cost per kWh for estimation
      --currency string     Currency for cost display (default "USD")
      --devices strings     Devices to include (default: all registered)
  -h, --help[=true|false]   help for dashboard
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

* [shelly energy](shelly_energy.md)	 - Energy monitoring operations (EM/EM1 components)

