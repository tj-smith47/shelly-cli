---
title: "shelly discover mdns"
description: "shelly discover mdns"
---

## shelly discover mdns

Discover devices using mDNS/Zeroconf

### Synopsis

Discover Shelly devices using mDNS/Zeroconf.

mDNS (Multicast DNS) is the fastest discovery method. Devices broadcast
their presence on the local network using the _shelly._tcp.local service.
This works best for Gen2+ devices.

Note: mDNS requires multicast support on your network. If devices aren't
found, try 'shelly discover scan' which probes addresses directly.

Output is formatted as a table showing: ID, Address, Model, Generation,
Protocol, and Auth status. With -o json, -o yaml or -o template the devices
are written to stdout as a list (empty when nothing is found).

```
shelly discover mdns [flags]
```

### Examples

```
  # Basic mDNS discovery
  shelly discover mdns

  # With longer timeout for slow networks
  shelly discover mdns --timeout 30s

  # Auto-register discovered devices
  shelly discover mdns --register

  # Register but skip devices already in registry
  shelly discover mdns --register --skip-existing

  # Force re-register all discovered devices
  shelly discover mdns --register --skip-existing=false

  # Machine-readable output
  shelly discover mdns -o json

  # Using aliases
  shelly discover zeroconf --timeout 20s
  shelly discover bonjour --register
```

### Options

```
  -h, --help[=true|false]            help for mdns
      --register[=true|false]        Auto-register discovered devices
      --skip-existing[=true|false]   Skip devices already registered (default true)
  -t, --timeout duration             Discovery timeout (default 10s)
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

* [shelly discover](shelly_discover.md)	 - Discover Shelly devices on the network

