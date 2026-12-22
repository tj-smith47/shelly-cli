---
title: "shelly ethernet set"
description: "shelly ethernet set"
---

## shelly ethernet set

Configure Ethernet connection

### Synopsis

Configure the Ethernet connection for a device.

By default, Ethernet uses DHCP for automatic IP configuration. Use static IP
options to configure a fixed IP address.

Only available on Shelly Pro devices with an Ethernet port.

```
shelly ethernet set <device> [flags]
```

### Examples

```
  # Enable Ethernet with DHCP
  shelly ethernet set living-room-pro --enable

  # Configure static IP
  shelly ethernet set living-room-pro --enable \
    --static-ip "192.168.1.50" --gateway "192.168.1.1" \
    --netmask "255.255.255.0" --dns "8.8.8.8"

  # Disable Ethernet
  shelly ethernet set living-room-pro --disable
```

### Options

```
      --disable[=true|false]   Disable Ethernet
      --dns string             DNS server address (for static IP)
      --enable[=true|false]    Enable Ethernet
      --gateway string         Gateway address (for static IP)
  -h, --help[=true|false]      help for set
      --netmask string         Network mask (for static IP)
      --static-ip string       Static IP address (uses DHCP if not set)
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

* [shelly ethernet](shelly_ethernet.md)	 - Manage device Ethernet configuration

