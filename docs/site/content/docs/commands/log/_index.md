---
title: "shelly log"
description: "shelly log"
weight: 350
sidebar:
  collapsed: true
---

## shelly log

Manage CLI logs

### Synopsis

Manage Shelly CLI log files.

Log files are stored in the CLI config directory and contain
debug information about CLI operations.

### Examples

```
  # Show recent log entries
  shelly log show

  # Follow log in real-time
  shelly log tail

  # Show log file path
  shelly log path

  # Clear log file
  shelly log clear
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

* [shelly](shelly.md)	 - CLI for controlling Shelly smart home devices
* [shelly log clear](shelly_log_clear.md)	 - Clear log file
* [shelly log export](shelly_log_export.md)	 - Export log file
* [shelly log path](shelly_log_path.md)	 - Show log file path
* [shelly log show](shelly_log_show.md)	 - Show recent log entries
* [shelly log tail](shelly_log_tail.md)	 - Tail log file

