---
title: "shelly discover"
description: "shelly discover"
weight: 210
sidebar:
  collapsed: true
---

## shelly discover

Discover Shelly devices on the network

### Synopsis

Discover Shelly devices using various protocols.

By default, uses HTTP subnet scanning which works reliably even when
multicast is blocked. Automatically detects the local subnet.

Available discovery methods (--method):
  http   - HTTP subnet scanning (default, works everywhere)
  mdns   - mDNS/Zeroconf discovery (Gen2+ devices)
  ble    - Bluetooth Low Energy discovery (provisioning mode)
  coiot  - CoIoT/CoAP discovery (Gen1 devices)

Plugin-managed devices (e.g., Tasmota, ESPHome) can also be discovered
if the corresponding plugin is installed. Use --skip-plugins to disable
plugin detection, or --platform to filter by specific platform.

With -o json, -o yaml or -o template the discovered devices are written to
stdout as a list (empty when nothing is found) and progress goes to stderr.

```
shelly discover [flags]
```

### Examples

```
  # Discover devices via HTTP scan (default, auto-detects subnet)
  shelly discover

  # Specify subnet for HTTP scan
  shelly discover --network 192.168.1.0/24

  # Scan multiple subnets
  shelly discover --network 192.168.1.0/24 --network 10.0.0.0/24

  # Scan all detected subnets without prompting
  shelly discover --all-networks

  # Use mDNS instead of HTTP scan
  shelly discover --method mdns

  # Use BLE discovery
  shelly discover --method ble

  # Auto-register discovered devices
  shelly discover --register

  # Skip plugin detection (Shelly-only)
  shelly discover --skip-plugins

  # Discover only Tasmota devices
  shelly discover --platform tasmota

  # Machine-readable output
  shelly discover --method mdns -o json
```

### Options

```
      --all-networks[=true|false]    Scan all detected subnets without prompting
  -h, --help[=true|false]            help for discover
  -m, --method string                Discovery method: http, mdns, ble, coiot (default "http")
      --network stringArray          Subnet(s) to scan (repeatable, auto-detected if not specified)
  -p, --platform string              Only discover devices of this platform (e.g., tasmota)
      --register[=true|false]        Auto-register discovered devices
      --skip-existing[=true|false]   Skip devices already registered (default true)
      --skip-plugins[=true|false]    Skip plugin detection (Shelly-only discovery)
  -t, --timeout duration             Discovery timeout (default 2m0s)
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
* [shelly discover ble](shelly_discover_ble.md)	 - Discover devices using Bluetooth Low Energy
* [shelly discover coiot](shelly_discover_coiot.md)	 - Discover devices via CoIoT
* [shelly discover http](shelly_discover_http.md)	 - Discover devices via HTTP subnet scanning
* [shelly discover mdns](shelly_discover_mdns.md)	 - Discover devices using mDNS/Zeroconf

