---
title: "shelly backup restore"
description: "shelly backup restore"
---

## shelly backup restore

Restore a device from backup

### Synopsis

Restore a Shelly device from a backup file.

By default, everything from the backup is restored including network
and authentication settings. Use --skip-* flags to exclude specific
sections.

The restore overwrites the device's current configuration, so it asks for
confirmation first; pass --yes to skip the prompt (required when there is no
terminal, such as in a script). --dry-run never prompts.

```
shelly backup restore <device> <file> [flags]
```

### Examples

```
  # Full restore from backup
  shelly backup restore living-room backup.json

  # Dry run - show what would change
  shelly backup restore living-room backup.json --dry-run

  # Restore from a script (no confirmation prompt)
  shelly backup restore living-room backup.json --yes

  # Restore without network config (keep current WiFi)
  shelly backup restore living-room backup.json --skip-network

  # Restore without auth config
  shelly backup restore living-room backup.json --skip-auth

  # Restore encrypted backup
  shelly backup restore living-room backup.json --decrypt mysecret

  # Read the decryption password from stdin
  shelly backup restore living-room backup.json --decrypt-stdin < ~/.shelly-backup-password

  # Skip scripts during restore
  shelly backup restore living-room backup.json --skip-scripts

  # Give a clone of another bulb its own address; the gateway, netmask and DNS
  # are the backup's
  shelly backup restore new-bulb master-bath-1.json --static-ip 10.23.47.221

  # Restore onto a device that joins a network with no password
  shelly backup restore guest-plug plug.json --ssid GuestWiFi --open

  # Clone another bulb's backup onto this device with a different static IP
  # (identity — MAC, serial, device ID — is never overwritten by restore)
  shelly backup restore new-bulb master-bath-1.json \
    --static-ip 10.23.47.221 --gateway 10.23.47.1 --netmask 255.255.254.0 --dns 10.23.47.1

  # Preview a restore at the factory WiFi AP without hopping the host's WiFi
  shelly backup restore fr sr.json --to-ap ShellyBulbDuo-D0DCFF --dry-run

  # Restore a sibling's backup straight onto a brand-new device at its factory
  # WiFi AP: hops the host onto the AP, applies the config + static IP, and the
  # device joins the LAN — no separate provisioning step (target name = "fr")
  shelly backup restore fr sr.json --to-ap ShellyBulbDuo-D0DCFF \
    --static-ip 10.23.47.227 --gateway 10.23.47.1 --netmask 255.255.254.0 --dns 10.23.47.1

  # If the target runs older firmware than the backup, it is updated automatically
  # before the restore so the configuration lands on matched firmware and cannot
  # reboot-loop — no flag needed. With --to-ap the update runs AT the factory AP
  # (where the device is stable): the image is fetched before the hop and re-served
  # on the AP subnet, then the full restore proceeds once the device joins the LAN.
```

### Options

```
      --allow-firmware-downgrade[=true|false]   Force the older-firmware config write instead of the automatic firmware update (Gen1; the device is updated to matched firmware by default when the backup is newer — this skips that and accepts the reboot-loop risk)
      --ap-ip string                            Static host IP to use on the device's AP subnet during --to-ap (default 192.168.33.133)
  -d, --decrypt string                          Password to decrypt backup
      --decrypt-stdin[=true|false]              Read the password to decrypt the backup from stdin
      --dns string                              Static IPv4 nameserver (with --static-ip; default: the backup's)
      --dry-run[=true|false]                    Show what would be restored without applying
      --firmware-url string                     Firmware image for the automatic downgrade-recovery update (default: derived from the backup's device model)
      --gateway string                          Static IPv4 default gateway (with --static-ip; default: the backup's)
  -h, --help[=true|false]                       help for restore
      --name string                             Set the device name (default: a backup of this same device keeps the name it recorded; a backup of another device takes the target's alias)
      --netmask string                          Static IPv4 subnet mask (with --static-ip; default: the backup's)
      --open[=true|false]                       Join a network that has no password
      --password string                         WiFi password for the network (when omitted and one is needed, the passphrase stored on this host for it is used)
      --password-stdin[=true|false]             Read the WiFi password from stdin
      --skip-auth[=true|false]                  Skip authentication configuration
      --skip-meters[=true|false]                Skip restoring meter/energy-meter configuration (e.g. overpower limits)
      --skip-network[=true|false]               Skip network configuration (WiFi, Ethernet)
      --skip-schedules[=true|false]             Skip schedule restoration
      --skip-scripts[=true|false]               Skip script restoration
      --skip-state[=true|false]                 Skip restoring live component state (color temperature, brightness); apply configuration only
      --skip-webhooks[=true|false]              Skip webhook restoration
      --ssid string                             Override the WiFi SSID the device joins (defaults to the backup's network)
      --static-ip string                        Static IPv4 address for the device (default: the backup's own; a backup of another device keeps the target's current static address, and refuses a DHCP target without this flag; --gateway, --netmask and --dns default to the backup's)
      --to-ap string                            Restore onto a device at its factory WiFi AP with this SSID (hops host WiFi; the network override moves it onto the LAN)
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

* [shelly backup](shelly_backup.md)	 - Backup and restore device configurations

