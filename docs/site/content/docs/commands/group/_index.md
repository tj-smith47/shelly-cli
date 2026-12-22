---
title: "shelly group"
description: "shelly group"
weight: 290
sidebar:
  collapsed: true
---

## shelly group

Manage device groups

### Synopsis

Manage device groups for batch operations.

Groups allow you to organize devices and perform bulk operations on them.
Devices can belong to multiple groups.

### Examples

```
  # List all groups
  shelly group list

  # Create a new group
  shelly group create living-room

  # Add devices to a group
  shelly group add living-room light-1 switch-2

  # Show group members
  shelly group members living-room

  # Remove a device from a group
  shelly group remove living-room switch-2

  # Delete a group
  shelly group delete living-room

  # Set all members to 100% and turn on
  shelly group set guest-bath-bulbs -b 100 --on

  # Turn a group on, off, or toggle it
  shelly group on living-room
  shelly group off living-room
  shelly group toggle living-room
```

### Options

```
  -h, --help[=true|false]   help for group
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
* [shelly group add](shelly_group_add.md)	 - Add devices to a group
* [shelly group create](shelly_group_create.md)	 - Create a new device group
* [shelly group delete](shelly_group_delete.md)	 - Delete a group
* [shelly group list](shelly_group_list.md)	 - List groups
* [shelly group members](shelly_group_members.md)	 - List group members
* [shelly group off](shelly_group_off.md)	 - Turn off all group members
* [shelly group on](shelly_group_on.md)	 - Turn on all group members
* [shelly group remove](shelly_group_remove.md)	 - Remove devices from a group
* [shelly group set](shelly_group_set.md)	 - Set light parameters on all group members
* [shelly group toggle](shelly_group_toggle.md)	 - Toggle all group members

