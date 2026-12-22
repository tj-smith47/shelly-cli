---
title: "shelly alias import"
description: "shelly alias import"
---

## shelly alias import

Import aliases from a YAML file

### Synopsis

Import command aliases from a YAML file.

By default, existing aliases with the same name are overwritten after a
confirmation prompt; pass --yes to skip the prompt in scripts. Use --merge to
skip existing aliases instead of overwriting them.

The file format is:
  aliases:
    name1: "command1"
    name2: "command2"
    shellalias: "!shell command"

```
shelly alias import <file> [flags]
```

### Examples

```
  # Import aliases (overwrite existing)
  shelly alias import aliases.yaml

  # Import without overwriting existing aliases
  shelly alias import aliases.yaml --merge

  # Overwrite existing aliases without the prompt (scripts)
  shelly alias import aliases.yaml --yes
```

### Options

```
  -h, --help[=true|false]    help for import
  -m, --merge[=true|false]   Merge with existing aliases (skip conflicts)
  -y, --yes[=true|false]     Skip confirmation prompt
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

* [shelly alias](shelly_alias.md)	 - Manage command aliases

