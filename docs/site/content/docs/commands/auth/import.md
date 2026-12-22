---
title: "shelly auth import"
description: "shelly auth import"
---

## shelly auth import

Import device credentials

### Synopsis

Import device authentication credentials from a file.

Imports credentials that were previously exported with auth export into
the config of the devices named in the file. No device is contacted, so the
credentials are not checked; use auth test to check them.

```
shelly auth import <file> [flags]
```

### Examples

```
  # Import credentials
  shelly auth import credentials.json

  # Preview without applying
  shelly auth import credentials.json --dry-run

  # From a script (no prompt)
  shelly auth import credentials.json --yes
```

### Options

```
      --dry-run[=true|false]   Preview actions without executing
  -h, --help[=true|false]      help for import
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

* [shelly auth](shelly_auth.md)	 - Manage device authentication

