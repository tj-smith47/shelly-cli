---
title: "shelly light set"
description: "shelly light set"
---

## shelly light set

Set light parameters

### Synopsis

Set parameters of a light component on the specified device.

You can set brightness, white color temperature (Gen1 white-temp bulbs such as
the Duo), and on/off state. Values not specified are left unchanged.

```
shelly light set <device> [flags]
```

### Examples

```
  # Set brightness to 50%
  shelly light set kitchen --brightness 50

  # Set white color temperature to 4200K (Gen1 Duo)
  shelly light set master-bath --temp 4200

  # Turn on and set brightness
  shelly light br kitchen -b 75 --on
```

### Options

```
  -b, --brightness int      Brightness (0-100) (default -1)
  -h, --help[=true|false]   help for set
  -i, --id int              Light component ID (default 0)
      --on[=true|false]     Turn on
  -t, --temp int            White color temperature in Kelvin (Gen1 Duo: 2700-6500) (default -1)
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

