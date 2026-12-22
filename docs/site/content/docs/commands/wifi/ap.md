---
title: "shelly wifi ap"
description: "shelly wifi ap"
---

## shelly wifi ap

Configure WiFi access point

### Synopsis

Configure the WiFi access point (AP) mode for a device.

When enabled, the device creates its own WiFi network that other devices
can connect to. Use --clients to list connected clients.

```
shelly wifi ap <device> [flags]
```

### Examples

```
  # Enable access point with custom SSID
  shelly wifi ap living-room --enable --ssid "ShellyAP" --password "secret"

  # Read the access point password from stdin
  shelly wifi ap living-room --enable --ssid "ShellyAP" --password-stdin < ~/.shelly-ap-password

  # Disable access point
  shelly wifi ap living-room --disable

  # List connected clients
  shelly wifi ap living-room --clients
```

### Options

```
      --clients[=true|false]          List connected clients
      --disable[=true|false]          Disable access point
      --enable[=true|false]           Enable access point
  -h, --help[=true|false]             help for ap
      --password string               Access point password
      --password-stdin[=true|false]   Read the access point password from stdin
      --ssid string                   Access point SSID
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

* [shelly wifi](shelly_wifi.md)	 - Manage device WiFi configuration

