---
title: "shelly profile list"
description: "shelly profile list"
---

## shelly profile list

List device profiles

### Synopsis

List all known Shelly device profiles.

Optionally filter by generation or series.

```
shelly profile list [flags]
```

### Examples

```
  # List all profiles
  shelly profile list

  # List Gen2 devices
  shelly profile list --gen gen2

  # List Pro series devices
  shelly profile list --series pro

  # JSON output
  shelly profile list -o json
```

### Options

```
      --gen string          Filter by generation (gen1, gen2, gen3, gen4)
  -h, --help[=true|false]   help for list
      --series string       Filter by series (classic, plus, pro, mini, blu, wave)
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

* [shelly profile](shelly_profile.md)	 - Device profile information

