---
title: "shelly sync"
description: "shelly sync"
weight: 660
sidebar:
  collapsed: true
---

## shelly sync

Synchronize device configurations

### Synopsis

Synchronize device configurations between local storage and devices.

Operations:
  --pull  Download device configs to local storage
  --push  Upload local configs to devices

Configurations are stored in the CLI config directory.

WiFi stations on --push: each saved config goes back to the device it was
pulled from, so a station keeps its saved address. A station on the network
the device is already on is written without a password, and the device keeps
its own. A station on another network is written with the password stored on
this host for it; with no stored password it is left out with a warning, and
the network can be set with 'shelly wifi set'.

--push overwrites device configuration, so it asks for confirmation first;
pass --yes to skip the prompt (required when there is no terminal, such as in
a script). --dry-run never prompts.

```
shelly sync [flags]
```

### Examples

```
  # Pull all device configs to local storage
  shelly sync --pull

  # Push local config to specific device
  shelly sync --push --device kitchen-light

  # Preview sync without making changes
  shelly sync --pull --dry-run

  # Push from a script (no confirmation prompt)
  shelly sync --push --yes
```

### Options

```
      --device strings         Specific devices to sync (default: all)
      --dry-run[=true|false]   Preview actions without executing
  -h, --help[=true|false]      help for sync
      --pull[=true|false]      Pull device configs to local storage
      --push[=true|false]      Push local configs to devices
  -y, --yes[=true|false]       Skip confirmation prompt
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

