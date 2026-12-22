---
title: "shelly thermostat schedule delete"
description: "shelly thermostat schedule delete"
---

## shelly thermostat schedule delete

Delete a thermostat schedule

### Synopsis

Delete a schedule from the device.

Use --id to specify the schedule ID to delete.
Use --all to delete all schedules (use with caution).

```
shelly thermostat schedule delete <device> [flags]
```

### Examples

```
  # Delete schedule by ID
  shelly thermostat schedule delete gateway --id 1

  # Delete all schedules
  shelly thermostat schedule delete gateway --all

  # Skip the confirmation prompt (scripts)
  shelly thermostat schedule delete gateway --id 1 --yes
```

### Options

```
      --all[=true|false]    Delete all schedules
  -h, --help[=true|false]   help for delete
      --id int              Schedule ID to delete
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

* [shelly thermostat schedule](shelly_thermostat_schedule.md)	 - Manage thermostat schedules

