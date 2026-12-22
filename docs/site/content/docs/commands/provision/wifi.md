---
title: "shelly provision wifi"
description: "shelly provision wifi"
---

## shelly provision wifi

Interactive WiFi provisioning

### Synopsis

Provision WiFi settings interactively for a device.

By default, this command scans for available networks and prompts you to select one.
You can also provide SSID and password directly via flags.

When no password is given and none is typed at the prompt, a device that stays
on the same network keeps the password it has, and a different network takes
the password this host has stored for it; with none, the command is refused.
Use --open for a network that has no password.

```
shelly provision wifi <device> [flags]
```

### Examples

```
  # Interactive provisioning with network scan
  shelly provision wifi living-room

  # Direct provisioning with credentials
  shelly provision wifi living-room --ssid "MyNetwork" --password "secret"

  # Join a network that has no password
  shelly provision wifi living-room --ssid "GuestNet" --open

  # Skip scan and prompt for SSID
  shelly provision wifi living-room --no-scan
```

### Options

```
  -h, --help[=true|false]             help for wifi
      --no-scan[=true|false]          Skip network scan, prompt for SSID
      --open[=true|false]             Join a network that has no password
      --password string               WiFi password for the network (when omitted and one is needed, the passphrase stored on this host for it is used)
      --password-stdin[=true|false]   Read the WiFi password from stdin
      --ssid string                   WiFi network name (skip selection)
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

