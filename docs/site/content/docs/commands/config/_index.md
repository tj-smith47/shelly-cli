---
title: "shelly config"
description: "shelly config"
weight: 150
sidebar:
  collapsed: true
---

## shelly config

Manage CLI configuration

### Synopsis

Manage Shelly CLI configuration settings.

Get, set, and edit CLI preferences like default timeout, output format,
and theme settings.

For device configuration, use: shelly device config <subcommand>

### Examples

```
  # View all CLI settings
  shelly config get

  # Get specific setting
  shelly config get discovery.timeout

  # Set a value
  shelly config set output=json

  # Delete a setting
  shelly config delete discovery.timeout

  # Open config in editor
  shelly config edit

  # Reset to defaults
  shelly config reset
```

### Options

```
  -h, --help[=true|false]   help for config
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
* [shelly config delete](shelly_config_delete.md)	 - Delete CLI configuration values
* [shelly config edit](shelly_config_edit.md)	 - Open CLI config in editor
* [shelly config get](shelly_config_get.md)	 - Get a CLI configuration value
* [shelly config path](shelly_config_path.md)	 - Show configuration file path
* [shelly config reset](shelly_config_reset.md)	 - Reset CLI configuration to defaults
* [shelly config set](shelly_config_set.md)	 - Set CLI configuration values
* [shelly config show](shelly_config_show.md)	 - Display current CLI configuration

