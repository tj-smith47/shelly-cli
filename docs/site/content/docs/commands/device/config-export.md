---
title: "shelly device config export"
description: "shelly device config export"
---

## shelly device config export

Export device configuration to a file

### Synopsis

Export the complete device configuration to a file.

The configuration is saved in JSON format by default. Use --format=yaml
for YAML output.

```
shelly device config export <device> <file> [flags]
```

### Examples

```
  # Export to JSON file
  shelly device config export living-room config-backup.json

  # Export to YAML file
  shelly device config export living-room config-backup.yaml --format=yaml

  # Export to stdout
  shelly device config export living-room -
```

### Options

```
  -f, --format string       Output format: json, yaml, yml (default "json")
  -h, --help[=true|false]   help for export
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

* [shelly device config](shelly_device_config.md)	 - Manage device configuration

