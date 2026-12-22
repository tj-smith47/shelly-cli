---
title: "shelly script template install"
description: "shelly script template install"
---

## shelly script template install

Install a script template on a device

### Synopsis

Install a script template on a Shelly device.

Creates a new script on the device with the template code. Template
variables are substituted with their default values, or you can use
--configure for interactive configuration.

```
shelly script template install <device> <template> [flags]
```

### Examples

```
  # Install with default values
  shelly script template install living-room motion-light

  # Install with interactive configuration
  shelly script template install living-room motion-light --configure

  # Install and enable immediately
  shelly script template install living-room motion-light --enable

  # Install with custom script name
  shelly script template install living-room motion-light --name "Motion Sensor"
```

### Options

```
      --configure[=true|false]   Interactive variable configuration
      --enable[=true|false]      Enable script after installation
  -h, --help[=true|false]        help for install
      --name string              Custom script name (defaults to template name)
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

* [shelly script template](shelly_script_template.md)	 - Manage script templates

