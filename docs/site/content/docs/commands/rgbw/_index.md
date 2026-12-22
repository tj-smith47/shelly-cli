---
title: "shelly rgbw"
description: "shelly rgbw"
weight: 560
sidebar:
  collapsed: true
---

## shelly rgbw

Control RGBW LED outputs

### Synopsis

Control RGBW LED outputs on Shelly devices.

RGBW components support RGB color channels plus a separate white channel,
providing more control than RGB-only outputs.

### Examples

```
  # Turn on RGBW with warm white
  shelly rgbw set kitchen --red 255 --green 200 --blue 150 --white 128 --on

  # Set color and brightness
  shelly rgbw set kitchen --red 255 --green 0 --blue 0 --brightness 75

  # Toggle RGBW state
  shelly rgbw toggle kitchen
```

### Options

```
  -h, --help[=true|false]   help for rgbw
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
* [shelly rgbw list](shelly_rgbw_list.md)	 - List rgbw components
* [shelly rgbw off](shelly_rgbw_off.md)	 - Turn rgbw off
* [shelly rgbw on](shelly_rgbw_on.md)	 - Turn rgbw on
* [shelly rgbw set](shelly_rgbw_set.md)	 - Set RGBW parameters
* [shelly rgbw status](shelly_rgbw_status.md)	 - Show rgbw status
* [shelly rgbw toggle](shelly_rgbw_toggle.md)	 - Toggle rgbw on/off

