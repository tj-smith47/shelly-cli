---
title: "shelly zwave reset"
description: "shelly zwave reset"
---

## shelly zwave reset

Show factory reset instructions

### Synopsis

Show factory reset instructions for a Z-Wave device.

WARNING: Factory reset should only be used when the gateway is missing
or inoperable. All custom parameters, associations, and routing
information will be lost.

```
shelly zwave reset <model> [flags]
```

### Examples

```
  # Show factory reset instructions
  shelly zwave reset SNSW-001P16ZW
```

### Options

```
  -h, --help[=true|false]   help for reset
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

* [shelly zwave](shelly_zwave.md)	 - Z-Wave device utilities

