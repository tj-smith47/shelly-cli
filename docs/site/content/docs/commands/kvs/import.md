---
title: "shelly kvs import"
description: "shelly kvs import"
---

## shelly kvs import

Import KVS data from file

### Synopsis

Import key-value pairs from a file to the device.

By default, existing keys are skipped. Use --overwrite to replace them.
Use --dry-run to see what would be imported without making changes.

```
shelly kvs import <device> <file> [flags]
```

### Examples

```
  # Import from JSON file
  shelly kvs import living-room kvs-backup.json

  # Import with overwrite
  shelly kvs import living-room kvs-backup.json --overwrite

  # Dry run to see what would be imported
  shelly kvs import living-room kvs-backup.json --dry-run

  # Import without confirmation
  shelly kvs import living-room kvs-backup.json --yes
```

### Options

```
      --dry-run[=true|false]     Show what would be imported without making changes
  -h, --help[=true|false]        help for import
      --overwrite[=true|false]   Overwrite existing keys
  -y, --yes[=true|false]         Skip confirmation prompt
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

* [shelly kvs](shelly_kvs.md)	 - Manage device key-value storage

