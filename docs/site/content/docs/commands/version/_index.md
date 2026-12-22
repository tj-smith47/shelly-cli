---
title: "shelly version"
description: "shelly version"
weight: 720
sidebar:
  collapsed: true
---

## shelly version

Print version information

### Synopsis

Print the version of shelly CLI.

By default, shows version, commit, and build date.
Use --short for just the version number.
Use -o json or -o yaml for machine-readable output.
Use --check to also check for available updates.

```
shelly version [flags]
```

### Examples

```
  # Show version info
  shelly version

  # Short version output
  shelly version --short

  # JSON output
  shelly version -o json

  # YAML output
  shelly version -o yaml

  # Check for updates
  shelly version --check
```

### Options

```
  -c, --check[=true|false]   Check for available updates
  -h, --help[=true|false]    help for version
  -s, --short[=true|false]   Print only the version number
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

