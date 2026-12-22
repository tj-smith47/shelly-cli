---
title: "shelly zwave info"
description: "shelly zwave info"
---

## shelly zwave info

Show Z-Wave device information

### Synopsis

Show Z-Wave device information for a Shelly Wave model.

Displays device capabilities, supported protocols, and network topology options.

```
shelly zwave info <model> [flags]
```

### Examples

```
  # Show info for Wave 1PM
  shelly zwave info SNSW-001P16ZW

  # JSON output
  shelly zwave info SNSW-001P16ZW -o json
```

### Options

```
  -h, --help[=true|false]   help for info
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

