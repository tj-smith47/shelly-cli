---
title: "shelly plugin install"
description: "shelly plugin install"
---

## shelly plugin install

Install an extension

### Synopsis

Install an extension from a local file, URL, or GitHub repository.

Supported sources:
  - Local file: ./path/to/shelly-myext
  - GitHub repo: gh:user/shelly-myext
  - HTTP URL: https://example.com/shelly-myext

The extension must be named with the shelly- prefix.

```
shelly plugin install <source> [flags]
```

### Examples

```
  # Install from local file
  shelly extension install ./shelly-myext

  # Install from GitHub (downloads latest release binary)
  shelly extension install gh:user/shelly-myext

  # Install from URL
  shelly extension install https://example.com/shelly-myext

  # Force reinstall
  shelly extension install ./shelly-myext --force
```

### Options

```
  -f, --force[=true|false]   Force reinstall even if already installed
  -h, --help[=true|false]    help for install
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

* [shelly plugin](shelly_plugin.md)	 - Manage CLI plugins

