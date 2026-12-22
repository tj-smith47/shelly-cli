---
title: "shelly export terraform"
description: "shelly export terraform"
---

## shelly export terraform

Export devices as Terraform configuration

### Synopsis

Export devices as Terraform local values configuration.

Creates a Terraform locals block with device information that can be
used as data source for infrastructure as code workflows.

```
shelly export terraform <devices...> [file] [flags]
```

### Examples

```
  # Export to stdout
  shelly export terraform @all

  # Export to file
  shelly export terraform @all shelly.tf

  # Export with custom resource name
  shelly export terraform @all --resource-name my_shelly_devices
```

### Options

```
  -h, --help[=true|false]      help for terraform
      --resource-name string   Terraform local variable name (default "shelly_devices")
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

* [shelly export](shelly_export.md)	 - Export fleet data for infrastructure tools

