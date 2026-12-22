---
title: "shelly group toggle"
description: "shelly group toggle"
---

## shelly group toggle

Toggle all group members

### Synopsis

Toggle every device in a group.

The action is fanned out to all members concurrently and a per-member result
summary is printed. Works across mixed Gen1 and Gen2+ members. Omit --id to
control every controllable component on each member.

```
shelly group toggle <group> [flags]
```

### Examples

```
  # Toggle every member of a group
  shelly group toggle guest-bath-bulbs

  # Toggle only component 1 on each member
  shelly group toggle living-room --id 1
```

### Options

```
  -c, --concurrent int      Max concurrent operations (default 5)
  -h, --help[=true|false]   help for toggle
      --id int              Component ID to control (omit to control all) (default -1)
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

