---
title: "shelly template apply"
description: "shelly template apply"
---

## shelly template apply

Apply a template to a device

### Synopsis

Apply a saved configuration template to a device.

The template configuration will be merged with the device's current
settings. Use --dry-run to preview changes without applying them.

WiFi stations in the template: a station's address (ip, netmask, gw,
nameserver, ipv4mode) is never copied, since it belongs to the device the
template was captured from. A station on the network the device is already on
is not written. A station on another network is written with the password
stored on this host for it; with no stored password it is left out with a
warning, and the network can be set with 'shelly wifi set'. A device with a
static address keeps that address on the new network, with a warning.
--dry-run shows each station's planned write without its password.

Note: Only devices of the same model/generation are fully compatible.

```
shelly template apply <template> <device> [flags]
```

### Examples

```
  # Apply a template to a device
  shelly template apply my-config bedroom

  # Preview changes without applying
  shelly template apply my-config bedroom --dry-run

  # Apply without confirmation
  shelly template apply my-config bedroom --yes
```

### Options

```
      --dry-run[=true|false]   Preview changes without applying
  -h, --help[=true|false]      help for apply
  -y, --yes[=true|false]       Skip confirmation prompt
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

* [shelly template](shelly_template.md)	 - Manage device configuration templates

