---
title: "shelly group remove"
description: "shelly group remove"
---

## shelly group remove

Remove devices from a group

### Synopsis

Remove one or more devices from a group.

Devices can be specified by their registered name or IP address.
Removing a device from a group does not delete the device.

```
shelly group remove <group> <device>... [flags]
```

### Examples

```
  # Remove a single device from a group
  shelly group remove living-room light-1

  # Remove multiple devices
  shelly group remove living-room light-1 light-2 switch-1

  # Using alias
  shelly group rm bedroom lamp

  # Short form
  shelly grp rm office 192.168.1.100

  # Skip the confirmation prompt (scripts)
  shelly group remove living-room light-1 --yes
```

### Options

```
  -h, --help[=true|false]   help for remove
  -y, --yes[=true|false]    Skip confirmation prompt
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

* [shelly group](shelly_group.md)	 - Manage device groups

