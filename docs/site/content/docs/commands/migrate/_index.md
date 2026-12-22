---
title: "shelly migrate"
description: "shelly migrate"
weight: 400
sidebar:
  collapsed: true
---

## shelly migrate

Migrate configuration between devices

### Synopsis

Migrate configuration from one Shelly device to another.

Reads the current configuration from the source device and applies it to
the target device. By default, everything is migrated including network
and authentication settings.

When network settings are migrated, the source device is factory reset
after a successful migration to prevent IP conflicts on the network.
Use --skip-network to keep both devices online with their current
network settings, or --reset-source=false to skip the factory reset
(warning: this may cause IP conflicts).

The target's WiFi address: without --static-ip the target takes the source's
addressing as the source has it. A source with a static address hands that
address to the target; the source is then factory reset (the default), and
with --reset-source=false both devices hold the same address. --static-ip
gives the target its own address, with any of --gateway, --netmask and --dns
left off taken from the source. The WiFi station line printed before the
migration (and by --dry-run) names the address that will be written.

Use --dry-run to preview what would change without applying.

```
shelly migrate <source-device> <target-device> [flags]
```

### Examples

```
  # Preview migration (dry run)
  shelly migrate living-room bedroom --dry-run

  # Full migration (factory resets source after)
  shelly migrate living-room bedroom --yes

  # Migrate without network config (no factory reset needed)
  shelly migrate living-room bedroom --skip-network

  # Migrate network but skip factory reset (may cause IP conflict)
  shelly migrate living-room bedroom --reset-source=false

  # Force migration between different device types
  shelly migrate living-room bedroom --force --yes

  # Give the target its own address; the gateway, netmask and DNS are the
  # source's
  shelly migrate master-bath-1 new-bulb --static-ip 10.23.47.221

  # Migrate onto a target that joins a network with no password
  shelly migrate guest-plug new-plug --ssid GuestWiFi --open

  # Clone config onto a new bulb with a distinct static IP (keeps both online,
  # source is not reset since there is no IP conflict)
  shelly migrate master-bath-1 new-bulb \
    --static-ip 10.23.47.221 --gateway 10.23.47.1 --netmask 255.255.254.0

  # Clone a live sibling straight onto a brand-new device at its factory WiFi AP:
  # hops the host onto the AP, applies the config + static IP, the device joins
  # the LAN, and the source is left untouched (target name = "fr")
  shelly migrate sr fr --to-ap ShellyBulbDuo-D0DCFF \
    --static-ip 10.23.47.227 --gateway 10.23.47.1 --netmask 255.255.254.0 --dns 10.23.47.1

  # Preview that migration without hopping the host's WiFi
  shelly migrate sr fr --to-ap ShellyBulbDuo-D0DCFF --dry-run
```

### Options

```
      --allow-firmware-downgrade[=true|false]   Force the older-firmware config write instead of the automatic firmware update (Gen1; the target is updated to matched firmware by default when the source is newer — this skips that and accepts the reboot-loop risk)
      --ap-ip string                            Static host IP to use on the target's AP subnet during --to-ap (default 192.168.33.133)
      --dns string                              Static IPv4 nameserver (with --static-ip; default: the source device's)
      --dry-run[=true|false]                    Show what would be changed without applying
      --firmware-url string                     Firmware image for the automatic downgrade-recovery update (default: derived from the source device model)
      --force[=true|false]                      Force migration between different device types
      --gateway string                          Static IPv4 default gateway (with --static-ip; default: the source device's)
  -h, --help[=true|false]                       help for migrate
      --name string                             Set the target device name (default: the target's alias when the source is another device; a target migrated from its own backup keeps the name it recorded)
      --netmask string                          Static IPv4 subnet mask (with --static-ip; default: the source device's)
      --open[=true|false]                       Join a network that has no password
      --password string                         WiFi password for the network (when omitted and one is needed, the passphrase stored on this host for it is used)
      --password-stdin[=true|false]             Read the WiFi password from stdin
      --reset-source[=true|false]               Factory reset source device after migration (default true)
      --skip-auth[=true|false]                  Skip authentication configuration
      --skip-meters[=true|false]                Skip migrating meter/energy-meter configuration (e.g. overpower limits)
      --skip-network[=true|false]               Skip network configuration (WiFi, Ethernet)
      --skip-schedules[=true|false]             Skip schedule migration
      --skip-scripts[=true|false]               Skip script migration
      --skip-state[=true|false]                 Skip migrating live component state (color temperature, brightness); apply configuration only
      --skip-webhooks[=true|false]              Skip webhook migration
      --ssid string                             Override the WiFi SSID the target joins (defaults to the source's network)
      --static-ip string                        Assign this static IPv4 to the target instead of copying the source's IP (--gateway, --netmask and --dns default to the source device's)
      --to-ap string                            Migrate onto a target at its factory WiFi AP with this SSID (hops host WiFi; source is never reset)
  -y, --yes[=true|false]                        Skip confirmation prompt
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
* [shelly migrate diff](shelly_migrate_diff.md)	 - Show differences between device and backup
* [shelly migrate validate](shelly_migrate_validate.md)	 - Validate a backup file

