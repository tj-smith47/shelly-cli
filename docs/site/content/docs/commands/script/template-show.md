---
title: "shelly script template show"
description: "shelly script template show"
---

## shelly script template show

Show script template details

### Synopsis

Show details of a script template including its code.

Displays the template metadata, configurable variables, and the
JavaScript source code.

```
shelly script template show <name> [flags]
```

### Examples

```
  # Show template details
  shelly script template show motion-light

  # Show only the code (for piping)
  shelly script template show motion-light --code

  # Output as JSON
  shelly script template show motion-light -o json
```

### Options

```
      --code[=true|false]   Show only the code (for piping)
  -h, --help[=true|false]   help for show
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

* [shelly script template](shelly_script_template.md)	 - Manage script templates

