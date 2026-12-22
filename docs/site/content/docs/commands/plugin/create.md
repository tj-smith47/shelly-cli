---
title: "shelly plugin create"
description: "shelly plugin create"
---

## shelly plugin create

Create a new extension scaffold

### Synopsis

Create a new extension scaffold with boilerplate code.

Supported languages:
  - bash (default): Shell script extension
  - go: Go language extension
  - python: Python extension

The extension will be created in the current directory or the directory
specified with --output.

```
shelly plugin create <name> [flags]
```

### Examples

```
  # Create a bash extension
  shelly extension create myext

  # Create a Go extension
  shelly extension create myext --lang go

  # Create in specific directory
  shelly extension create myext --output ~/projects
```

### Options

```
  -h, --help[=true|false]   help for create
  -l, --lang string         Extension language (bash, go, python) (default "bash")
  -o, --output string       Output directory (default ".")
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
      --plain[=true|false]        Disable borders and colors (machine-readable output)
  -q, --quiet[=true|false]        Suppress non-essential output
      --raw[=true|false]          Print the exact device response(s) as a JSON array and suppress normal output
      --refresh[=true|false]      Bypass cache and fetch fresh data from device
      --template string           Go template string for output (use with -o template)
  -v, --verbose count             Increase verbosity (-v=info, -vv=debug, -vvv=trace)
```

### SEE ALSO

* [shelly plugin](shelly_plugin.md)	 - Manage CLI plugins

