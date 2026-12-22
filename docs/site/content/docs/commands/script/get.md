---
title: "shelly script get"
description: "shelly script get"
---

## shelly script get

Get script code or status

### Synopsis

Get the source code or status of a script on a Gen2+ device.

By default, displays the script source code. Use --status to show
detailed status including memory usage and errors.

```
shelly script get <device> <id> [flags]
```

### Examples

```
  # Get script code
  shelly script get living-room 1

  # Get script status
  shelly script get living-room 1 --status
```

### Options

```
  -h, --help[=true|false]     help for get
      --status[=true|false]   Show script status instead of code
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

* [shelly script](shelly_script.md)	 - Manage device scripts

