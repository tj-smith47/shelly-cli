---
title: "shelly switch toggle"
description: "shelly switch toggle"
---

## shelly switch toggle

Toggle switch on/off

### Synopsis

Toggle a switch component on or off on the specified device.

```
shelly switch toggle <device> [flags]
```

### Examples

```
  # Toggle switch
  shelly switch toggle <device>

  # Toggle specific switch by ID
  shelly switch flip <device> --id 1

  # Toggle switch by name
  shelly switch toggle <device> --name "Kitchen Light"
```

### Options

```
  -h, --help[=true|false]   help for toggle
  -i, --id int              Switch component ID (default 0)
  -n, --name string         Switch name (alternative to --id)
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

* [shelly switch](shelly_switch.md)	 - Control switch components

