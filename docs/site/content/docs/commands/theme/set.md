---
title: "shelly theme set"
description: "shelly theme set"
---

## shelly theme set

Set the current theme

### Synopsis

Set the current CLI color theme.

Use --save to persist the theme to your configuration file. Without --save,
the theme is only applied for the current session.

```
shelly theme set <theme> [flags]
```

### Examples

```
  # Set theme for current session
  shelly theme set dracula

  # Set and save to config
  shelly theme set nord --save
```

### Options

```
  -h, --help[=true|false]   help for set
      --save[=true|false]   Save theme to configuration file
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

* [shelly theme](shelly_theme.md)	 - Manage CLI color themes

