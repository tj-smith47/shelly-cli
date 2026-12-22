---
title: "shelly rgbw off"
description: "shelly rgbw off"
---

## shelly rgbw off

Turn rgbw off

### Synopsis

Turn off an rgbw component on the specified device.

```
shelly rgbw off <device> [flags]
```

### Examples

```
  # Turn off rgbw
  shelly rgbw off <device>

  # Turn off specific rgbw by ID
  shelly rgbw off <device> --id 1

  # Turn off rgbw by name
  shelly rgbw off <device> --name "Kitchen Light"
```

### Options

```
  -h, --help[=true|false]   help for off
  -i, --id int              RGBW component ID (default 0)
  -n, --name string         RGBW name (alternative to --id)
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

* [shelly rgbw](shelly_rgbw.md)	 - Control RGBW LED outputs

