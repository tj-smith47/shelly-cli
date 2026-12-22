---
title: "shelly metrics"
description: "shelly metrics"
weight: 390
sidebar:
  collapsed: true
---

## shelly metrics

Export device metrics

### Synopsis

Export metrics from Shelly devices in various formats.

Supports multiple output formats for integration with monitoring systems:
  - Prometheus: Start an HTTP exporter for Prometheus scraping
  - JSON: Output metrics in JSON format for custom integrations
  - InfluxDB: Output in InfluxDB line protocol for time-series databases

All formats export: power, voltage, current, energy, temperature, and device status.

### Examples

```
  # Start Prometheus exporter
  shelly metrics prometheus --devices kitchen,bedroom

  # Export metrics as JSON
  shelly metric json kitchen

  # Export in InfluxDB line protocol
  shelly metrics influxdb kitchen
```

### Options

```
  -h, --help[=true|false]   help for metrics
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
* [shelly metrics influxdb](shelly_metrics_influxdb.md)	 - Output metrics in InfluxDB line protocol
* [shelly metrics json](shelly_metrics_json.md)	 - Output metrics as JSON
* [shelly metrics prometheus](shelly_metrics_prometheus.md)	 - Start Prometheus metrics exporter

