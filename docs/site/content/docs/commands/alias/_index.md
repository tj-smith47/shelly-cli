---
title: "shelly alias"
description: "shelly alias"
weight: 30
sidebar:
  collapsed: true
---

## shelly alias

Manage command aliases

### Synopsis

Create, list, and manage command aliases.

Aliases allow you to create shortcuts for frequently used commands.
They support argument interpolation with $1, $2, etc., and $@ for all arguments.

Shell command aliases are prefixed with ! and execute in your shell.

### Examples

```
  # List all aliases
  shelly alias list

  # Create a simple alias
  shelly alias set lights "batch on living-room kitchen bedroom"

  # Create an alias with arguments
  shelly alias set sw "switch $1 $2"
  # Usage: shelly sw on kitchen

  # Create a shell alias
  shelly alias set backup '!tar -czf shelly-backup.tar.gz ~/.config/shelly'

  # Delete an alias
  shelly alias delete lights

  # Export aliases to file
  shelly alias export aliases.yaml

  # Import aliases from file
  shelly alias import aliases.yaml
```

### Options

```
  -h, --help[=true|false]   help for alias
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
* [shelly alias delete](shelly_alias_delete.md)	 - Delete an alias
* [shelly alias export](shelly_alias_export.md)	 - Export aliases to a YAML file
* [shelly alias import](shelly_alias_import.md)	 - Import aliases from a YAML file
* [shelly alias list](shelly_alias_list.md)	 - List aliases
* [shelly alias set](shelly_alias_set.md)	 - Create or update a command alias

