---
title: "shelly firmware download"
description: "shelly firmware download"
---

## shelly firmware download

Download firmware file

### Synopsis

Download firmware file for a device.

Downloads the latest available firmware for the device.
The firmware URL is determined by querying the device.

```
shelly firmware download <device> [flags]
```

### Examples

```
  # Download latest firmware for a device
  shelly firmware download living-room

  # Download to specific file
  shelly firmware download living-room --output firmware.zip

  # Download beta firmware
  shelly firmware download living-room --beta
```

### Options

```
      --beta[=true|false]     Download beta version
  -h, --help[=true|false]     help for download
      --latest[=true|false]   Download latest version (default true)
  -o, --output string         Output file path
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
      --plain[=true|false]        Disable borders and colors (machine-readable output)
  -q, --quiet[=true|false]        Suppress non-essential output
      --raw[=true|false]          Print the exact device response(s) as a JSON array and suppress normal output
      --refresh[=true|false]      Bypass cache and fetch fresh data from device
      --template string           Go template string for output (use with -o template)
  -v, --verbose count             Increase verbosity (-v=info, -vv=debug, -vvv=trace)
```

### SEE ALSO

* [shelly firmware](shelly_firmware.md)	 - Manage device firmware

