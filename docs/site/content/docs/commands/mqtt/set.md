---
title: "shelly mqtt set"
description: "shelly mqtt set"
---

## shelly mqtt set

Configure MQTT

### Synopsis

Configure MQTT settings for a device.

Set the MQTT broker address, credentials, and topic prefix for
integration with home automation systems.

```
shelly mqtt set <device> [flags]
```

### Examples

```
  # Configure MQTT with server and credentials
  shelly mqtt set living-room --server "mqtt://broker:1883" --user user --password pass

  # Read the MQTT password from stdin, keeping it out of shell history
  shelly mqtt set living-room --server "mqtt://broker:1883" --user user --password-stdin < ~/.mqtt-password

  # Configure with custom topic prefix
  shelly mqtt set living-room --server "mqtt://broker:1883" --topic-prefix "home/shelly"

  # Enable MQTT with existing configuration
  shelly mqtt set living-room --enable
```

### Options

```
      --enable[=true|false]           Enable MQTT
  -h, --help[=true|false]             help for set
      --password string               MQTT password
      --password-stdin[=true|false]   Read the MQTT password from stdin
      --server string                 MQTT broker URL (e.g., mqtt://broker:1883)
      --topic-prefix string           MQTT topic prefix
      --user string                   MQTT username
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

* [shelly mqtt](shelly_mqtt.md)	 - Manage device MQTT configuration

