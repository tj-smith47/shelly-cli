---
title: "shelly plugin exec"
description: "shelly plugin exec"
---

## shelly plugin exec

Execute an extension

### Synopsis

Execute an extension explicitly with the given arguments.

This is useful when the extension name conflicts with a built-in command
or when you want to explicitly invoke an extension.

```
shelly plugin exec <name> [args...] [flags]
```

### Examples

```
  # Run an extension
  shelly extension exec myext --some-flag

  # Run with arguments
  shelly extension exec myext arg1 arg2
```

### Options

```
  -h, --help[=true|false]   help for exec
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

* [shelly plugin](shelly_plugin.md)	 - Manage CLI plugins

