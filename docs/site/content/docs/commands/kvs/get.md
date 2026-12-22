---
title: "shelly kvs get"
description: "shelly kvs get"
---

## shelly kvs get

Get a KVS value

### Synopsis

Retrieve a value from the device's Key-Value Storage.

Returns the value, its type, and the etag (version identifier).
Use --raw to output only the value without formatting.

```
shelly kvs get <device> <key> [flags]
```

### Examples

```
  # Get a value
  shelly kvs get living-room my_key

  # Get raw value only (for scripting)
  shelly kvs get living-room my_key --raw

  # Output as JSON
  shelly kvs get living-room my_key -o json
```

### Options

```
  -h, --help[=true|false]   help for get
  -r, --raw[=true|false]    Output raw value only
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
      --refresh[=true|false]      Bypass cache and fetch fresh data from device
      --template string           Go template string for output (use with -o template)
  -v, --verbose count             Increase verbosity (-v=info, -vv=debug, -vvv=trace)
```

### SEE ALSO

* [shelly kvs](shelly_kvs.md)	 - Manage device key-value storage

