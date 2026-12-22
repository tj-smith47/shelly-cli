---
title: "shelly cert"
description: "shelly cert"
weight: 120
sidebar:
  collapsed: true
---

## shelly cert

Manage device TLS certificates

### Synopsis

Manage TLS certificates for Gen2+ Shelly devices.

Devices support custom CA certificates for secure MQTT and cloud connections.
Use these commands to view or install certificates on devices.

### Examples

```
  # Show TLS configuration
  shelly cert show kitchen

  # Install a CA certificate
  shelly cert install kitchen --ca /path/to/ca.pem
```

### Options

```
  -h, --help[=true|false]   help for cert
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
* [shelly cert install](shelly_cert_install.md)	 - Install a certificate on a device
* [shelly cert show](shelly_cert_show.md)	 - Show device TLS configuration

