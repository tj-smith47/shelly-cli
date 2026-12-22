---
title: "shelly provision bulk"
description: "shelly provision bulk"
---

## shelly provision bulk

Bulk provision from config file

### Synopsis

Provision multiple devices from a YAML configuration file.

The config file specifies WiFi credentials and device-specific settings.
Provisioning is performed in parallel for efficiency.

Config file format:
  wifi:
    ssid: "MyNetwork"
    password: "secret"
  devices:
    - name: living-room
      address: 192.168.1.100  # optional, uses registered device if omitted
      device_name: "Living Room Light"  # optional device name to set
    - name: bedroom
      wifi:  # optional per-device WiFi override
        ssid: "OtherNetwork"
        password: "other-secret"
    - name: porch
      wifi:
        ssid: "GuestNet"
        open: true  # a network that has no password

Without a password, a device that stays on the same network keeps the password
it has, and a different network takes the password this host has stored for
it; with none, that device is refused. Set open: true for a network that has
no password.

```
shelly provision bulk <config-file> [flags]
```

### Examples

```
  # Provision devices from config file
  shelly provision bulk devices.yaml

  # Dry run to validate config
  shelly provision bulk devices.yaml --dry-run

  # Limit parallel operations
  shelly provision bulk devices.yaml --parallel 2
```

### Options

```
      --dry-run[=true|false]   Preview actions without executing
  -h, --help[=true|false]      help for bulk
      --parallel int           Maximum parallel provisioning operations (default 5)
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

* [shelly provision](shelly_provision.md)	 - Discover and provision new Shelly devices

