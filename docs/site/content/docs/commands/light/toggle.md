---
title: "shelly light toggle"
description: "shelly light toggle"
---

## shelly light toggle

Toggle light on/off

### Synopsis

Toggle a light component on or off on the specified device.

```
shelly light toggle <device> [flags]
```

### Examples

```
  # Toggle light
  shelly light toggle <device>

  # Toggle specific light by ID
  shelly light flip <device> --id 1

  # Toggle light by name
  shelly light toggle <device> --name "Kitchen Light"
```

### Options

```
  -h, --help[=true|false]   help for toggle
  -i, --id int              Light component ID (default 0)
  -n, --name string         Light name (alternative to --id)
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

* [shelly light](shelly_light.md)	 - Control light components

