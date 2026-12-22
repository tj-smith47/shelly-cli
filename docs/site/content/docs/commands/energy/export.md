---
title: "shelly energy export"
description: "shelly energy export"
---

## shelly energy export

Export energy data to file

### Synopsis

Export historical energy consumption data to a file.

Supports multiple output formats:
  - CSV: Comma-separated values (default)
  - JSON: Structured JSON format
  - YAML: Human-readable YAML format

The exported data includes timestamp, voltage, current, power, and energy
measurements for the specified time range.

Only EM and EM1 energy monitors (such as the Pro 3EM and Pro EM) store
this history, in their EMData or EM1Data component. Switches, covers,
lights and PM meters (Plus 1PM, Plus 2PM, Plug), and Gen1 devices, keep
only a running energy total: read it, with the live power, using
'shelly energy status <device>'.

```
shelly energy export <device> [id] [flags]
```

### Examples

```
  # Export last 24 hours as CSV
  shelly energy export shelly-3em-pro > data.csv

  # Export specific time range as JSON
  shelly energy export shelly-em --format json --from "2025-01-01" --to "2025-01-07" --output energy.json

  # Export last week as YAML
  shelly energy export shelly-3em-pro 0 --format yaml --period week --output weekly.yaml
```

### Options

```
  -f, --format string       Output format: csv, json, yaml (default "csv")
      --from string         Start time (RFC3339 or YYYY-MM-DD)
  -h, --help[=true|false]   help for export
  -o, --output string       Output file (default: stdout)
  -p, --period string       Time period (hour, day, week, month)
      --to string           End time (RFC3339 or YYYY-MM-DD)
      --type string         Component type (auto, em, em1) (default "auto")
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
      --plain[=true|false]        Disable borders and colors (machine-readable output)
  -q, --quiet[=true|false]        Suppress non-essential output
      --raw[=true|false]          Print the exact device response(s) as a JSON array and suppress normal output
      --refresh[=true|false]      Bypass cache and fetch fresh data from device
      --template string           Go template string for output (use with -o template)
  -v, --verbose count             Increase verbosity (-v=info, -vv=debug, -vvv=trace)
```

### SEE ALSO

* [shelly energy](shelly_energy.md)	 - Energy monitoring operations (EM/EM1 components)

