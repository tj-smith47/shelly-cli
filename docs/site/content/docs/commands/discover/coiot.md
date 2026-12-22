---
title: "shelly discover coiot"
description: "shelly discover coiot"
---

## shelly discover coiot

Discover devices via CoIoT

### Synopsis

Discover Shelly devices on the network using CoIoT multicast.

CoIoT is a protocol used by Gen1 Shelly devices to announce their presence
on the local network. This command listens for CoAP announcements on the
multicast group 224.0.1.187:5683.

Gen1-specific information displayed:
  - Device type and firmware
  - Number of relays and meters
  - CoIoT status values

With -o json, -o yaml or -o template the devices are written to stdout as a
list (empty when nothing is found).

```
shelly discover coiot [flags]
```

### Examples

```
  # Basic CoIoT discovery
  shelly discover coiot

  # With longer timeout
  shelly discover coiot --timeout 30s

  # Show only Gen1 devices (filter out Gen2+)
  shelly discover coiot --gen1-only

  # Show detailed Gen1 info
  shelly discover coiot --verbose

  # Auto-register discovered devices
  shelly discover coiot --register

  # Machine-readable output
  shelly discover coiot -o json
```

### Options

```
      --gen1-only[=true|false]       Show only Gen1 devices
  -h, --help[=true|false]            help for coiot
      --register[=true|false]        Automatically register discovered devices
      --skip-existing[=true|false]   Skip devices already registered (default true)
  -t, --timeout duration             Discovery timeout (default 10s)
  -v, --verbose[=true|false]         Show detailed Gen1-specific information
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
```

### SEE ALSO

* [shelly discover](shelly_discover.md)	 - Discover Shelly devices on the network

