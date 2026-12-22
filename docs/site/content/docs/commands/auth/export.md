---
title: "shelly auth export"
description: "shelly auth export"
---

## shelly auth export

Export device credentials

### Synopsis

Export device authentication credentials to a file.

Exports credentials from the CLI config for backup or transfer.
Use with auth import to restore credentials on another system.

```
shelly auth export [device...] [flags]
```

### Examples

```
  # Export all credentials
  shelly auth export --all -o credentials.json

  # Export specific devices
  shelly auth export kitchen bedroom -o creds.json
```

### Options

```
  -a, --all[=true|false]    Target all registered devices
  -h, --help[=true|false]   help for export
  -o, --output string       Output file path (default "credentials.json")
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

* [shelly auth](shelly_auth.md)	 - Manage device authentication

