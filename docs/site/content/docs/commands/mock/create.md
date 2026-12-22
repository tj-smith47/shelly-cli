---
title: "shelly mock create"
description: "shelly mock create"
---

## shelly mock create

Create a mock device

### Synopsis

Create a new mock device for testing.

```
shelly mock create <name> [flags]
```

### Examples

```
  # Create a mock Plus 1PM
  shelly mock create kitchen --model "Plus 1PM"

  # Create with specific firmware
  shelly mock create bedroom --model "Plus 2PM" --firmware "1.0.8"
```

### Options

```
      --firmware string     Firmware version (default "1.0.0")
  -h, --help[=true|false]   help for create
      --model string        Device model (default "Plus 1PM")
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

* [shelly mock](shelly_mock.md)	 - Mock device mode for testing

