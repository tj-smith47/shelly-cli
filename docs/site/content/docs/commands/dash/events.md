---
title: "shelly dash events"
description: "shelly dash events"
---

## shelly dash events

Launch dashboard in events view

### Synopsis

Launch the TUI dashboard directly in the events view.

The events view shows a real-time stream of device events including
button presses, state changes, errors, and other notifications.

```
shelly dash events [flags]
```

### Examples

```
  # Launch events view
  shelly dash events

  # With filter
  shelly dash events --filter switch
```

### Options

```
      --filter string       Filter devices by name pattern
  -h, --help[=true|false]   help for events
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

* [shelly dash](shelly_dash.md)	 - Launch interactive TUI dashboard

