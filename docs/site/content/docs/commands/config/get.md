---
title: "shelly config get"
description: "shelly config get"
---

## shelly config get

Get a CLI configuration value

### Synopsis

Get a configuration value from the Shelly CLI config file.

Use dot notation to access nested values (e.g., "discovery.timeout").
Without a key, shows all configuration values.

```
shelly config get [key] [flags]
```

### Examples

```
  # Get all settings
  shelly config get

  # Get the discovery timeout
  shelly config get discovery.timeout

  # Output as JSON
  shelly config get -o json
```

### Options

```
  -h, --help[=true|false]   help for get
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

* [shelly config](shelly_config.md)	 - Manage CLI configuration

