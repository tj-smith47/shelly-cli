---
title: "shelly schedule update"
description: "shelly schedule update"
---

## shelly schedule update

Update a schedule

### Synopsis

Update an existing schedule on a Gen2+ Shelly device.

You can update the timespec, calls, or enabled status.

```
shelly schedule update <device> <id> [flags]
```

### Examples

```
  # Update timespec
  shelly schedule update living-room 1 --timespec "0 0 9 * *"

  # Update calls
  shelly schedule update living-room 1 \
    --calls '[{"method":"Switch.Set","params":{"id":0,"on":false}}]'

  # Enable/disable
  shelly schedule update living-room 1 --enable
  shelly schedule update living-room 1 --disable
```

### Options

```
      --calls string           JSON array of RPC calls to execute
      --disable[=true|false]   Disable the schedule
      --enable[=true|false]    Enable the schedule
  -h, --help[=true|false]      help for update
      --timespec string        Cron-like time specification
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

* [shelly schedule](shelly_schedule.md)	 - Manage device schedules

