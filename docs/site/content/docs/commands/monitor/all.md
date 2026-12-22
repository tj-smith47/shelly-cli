---
title: "shelly monitor all"
description: "shelly monitor all"
---

## shelly monitor all

Monitor all registered devices

### Synopsis

Monitor all devices in the registry.

Shows a summary of power consumption and status for all registered devices.
Press Ctrl+C to stop monitoring.

```
shelly monitor all [flags]
```

### Examples

```
  # Monitor all devices
  shelly monitor all

  # Monitor with custom interval
  shelly monitor all --interval 5s
```

### Options

```
  -h, --help[=true|false]   help for all
  -i, --interval duration   Refresh interval (default 5s)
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

* [shelly monitor](shelly_monitor.md)	 - Real-time device monitoring

