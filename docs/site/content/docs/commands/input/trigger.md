---
title: "shelly input trigger"
description: "shelly input trigger"
---

## shelly input trigger

Trigger input event

### Synopsis

Trigger an input event on a Shelly device.

Event types:
  single_push - Single button press
  double_push - Double button press
  long_push   - Long button press

```
shelly input trigger <device> [flags]
```

### Examples

```
  # Trigger single push event
  shelly input trigger living-room

  # Trigger double push event
  shelly input trigger living-room --event double_push

  # Trigger long push on specific input
  shelly input trigger living-room --id 1 --event long_push
```

### Options

```
  -e, --event string        Event type (single_push, double_push, long_push) (default "single_push")
  -h, --help[=true|false]   help for trigger
  -i, --id int              Input component ID (default 0)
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

* [shelly input](shelly_input.md)	 - Manage input components

