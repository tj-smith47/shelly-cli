---
title: "shelly auth"
description: "shelly auth"
weight: 60
sidebar:
  collapsed: true
---

## shelly auth

Manage device authentication

### Synopsis

Manage device authentication settings.

Enable, configure, or disable authentication for local device access.
When authentication is enabled, the device requires a username and
password for its operations, and the CLI sends the credentials saved for
each device.

### Examples

```
  # Show authentication status
  shelly auth status living-room

  # Set authentication credentials
  shelly auth set living-room --user admin --password secret

  # Disable authentication
  shelly auth disable living-room
```

### Options

```
  -h, --help[=true|false]   help for auth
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
* [shelly auth disable](shelly_auth_disable.md)	 - Disable authentication
* [shelly auth export](shelly_auth_export.md)	 - Export device credentials
* [shelly auth import](shelly_auth_import.md)	 - Import device credentials
* [shelly auth rotate](shelly_auth_rotate.md)	 - Rotate device credentials
* [shelly auth set](shelly_auth_set.md)	 - Set authentication credentials
* [shelly auth status](shelly_auth_status.md)	 - Show authentication status
* [shelly auth test](shelly_auth_test.md)	 - Test authentication credentials

