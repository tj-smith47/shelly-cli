---
title: "shelly debug log"
description: "shelly debug log"
---

## shelly debug log

Get device debug log (Gen1)

### Synopsis

Get the debug log from a Gen1 Shelly device.

This command only works with Gen1 devices. Gen2+ devices use a
different logging mechanism via WebSocket or RPC.

Gen1 debug logs can help diagnose connectivity issues, action URL problems,
and other device behavior.

```
shelly debug log <device> [flags]
```

### Examples

```
  # Get debug log from a Gen1 device
  shelly debug log living-room-gen1

  # For Gen2+ devices, call the RPC API instead
  shelly api living-room Sys.GetStatus
```

### Options

```
  -h, --help[=true|false]   help for log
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

* [shelly debug](shelly_debug.md)	 - Debug and diagnostic commands

