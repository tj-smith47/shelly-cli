---
title: "shelly kvs"
description: "shelly kvs"
weight: 320
sidebar:
  collapsed: true
---

## shelly kvs

Manage device key-value storage

### Synopsis

Manage the Key-Value Storage (KVS) on Shelly Gen2+ devices.

KVS provides persistent storage for scripts and external applications.
Values persist across device reboots and can store strings, numbers,
booleans, and null values.

Limits:
  - Maximum 50 key-value pairs (varies by device)
  - Key length: up to 42 bytes
  - Value size: up to 256 bytes (strings)

### Examples

```
  # List all KVS keys
  shelly kvs list living-room

  # Get a specific value
  shelly kvs get living-room my_key

  # Set a value
  shelly kvs set living-room my_key "my_value"

  # Set a numeric value
  shelly kvs set living-room counter 42

  # Delete a key
  shelly kvs delete living-room my_key

  # Export all KVS data to file
  shelly kvs export living-room backup.json

  # Import KVS data from file
  shelly kvs import living-room backup.json
```

### Options

```
  -h, --help[=true|false]   help for kvs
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
* [shelly kvs delete](shelly_kvs_delete.md)	 - Delete a KVS key
* [shelly kvs export](shelly_kvs_export.md)	 - Export KVS data to file
* [shelly kvs get](shelly_kvs_get.md)	 - Get a KVS value
* [shelly kvs import](shelly_kvs_import.md)	 - Import KVS data from file
* [shelly kvs list](shelly_kvs_list.md)	 - List KVS keys
* [shelly kvs set](shelly_kvs_set.md)	 - Set a KVS value

