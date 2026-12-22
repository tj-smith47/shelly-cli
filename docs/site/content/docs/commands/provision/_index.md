---
title: "shelly provision"
description: "shelly provision"
weight: 510
sidebar:
  collapsed: true
---

## shelly provision

Discover and provision new Shelly devices

### Synopsis

Discover and provision new Shelly devices on your network.

When run without a subcommand, provision scans for unprovisioned Shelly devices
using BLE (Gen2+) and WiFi AP (Gen1). Found devices are presented for
interactive selection and provisioned with WiFi credentials automatically.

WiFi credentials are resolved in this order:
  1. --ssid, --password and --open, which win over a --from-device source
  2. the --from-device source's network, password and open state
  3. with no network named: a registered Gen1 device's network, else the
     network this host is on, with its stored password
  4. a prompt for the network name
  5. with no password: this host's stored password for the network, else a
     prompt (without a terminal or with --yes, the stored password is looked up
     at onboarding and a network with none is refused)
A network with no password is joined only with --open, a source device whose
network has no password, or an empty password confirmed at the prompt.

Use --from-device to clone an existing device's full configuration (WiFi, MQTT,
cloud, light settings, schedules, etc.) onto newly provisioned devices. Use
--from-template to apply a saved device template instead.

Gen2+ devices are provisioned via BLE (parallel, no network disruption).
Gen1 devices are provisioned via their WiFi AP (sequential, requires temporary
network switch to the device's AP).

A Gen2+ device onboarded through its WiFi AP keeps that open access point on
after it joins the network. Use --disable-ap to turn it off once the device
answers on the LAN; a device that did not join keeps its access point, so it
can still be reached there. Gen1 devices leave access point mode by themselves
and BLE onboarding does not use the access point, so the flag changes nothing
for them.

Use the subcommands for targeted provisioning of specific devices:
  wifi   - Interactive WiFi provisioning for a single device
  ble    - BLE-based provisioning for a specific device
  bulk   - Bulk provisioning from a config file

To register already-networked devices, use: shelly discover --register

```
shelly provision [flags]
```

### Examples

```
  # Auto-discover and provision all new devices
  shelly provision

  # Clone config from an existing device onto new devices
  shelly provision --from-device living-room --ap-only

  # Apply a saved template to new devices
  shelly provision --from-template bulb-config --ap-only -y

  # Provide WiFi credentials via flags (non-interactive)
  shelly provision --ssid MyNetwork --password secret --yes

  # Provision every discovered device from a script (no selection, no prompt)
  shelly provision --ssid MyNetwork --password secret --all --yes

  # Join a network that has no password
  shelly provision --ssid GuestWiFi --open --yes

  # List discoverable APs as JSON (for scripted before/after scan-diff)
  shelly provision --ap-only --discover-only

  # Onboard one specific AP non-interactively with a static IP
  shelly provision --ap-only --target-ap shellycolorbulb-AABBCC --name master-bath \
    --static-ip 10.23.47.227 --gateway 10.23.47.1 --netmask 255.255.254.0 --dns 10.23.47.1 --yes

  # Onboard a Gen2+ device at its AP and turn that AP off once it is on the LAN
  shelly provision --ap-only --target-ap ShellyPlus1PM-AABBCC --disable-ap --yes

  # Only discover via BLE (Gen2+ devices)
  shelly provision --ble-only

  # Only discover via WiFi AP (Gen1 devices)
  shelly provision --ap-only

  # Interactive WiFi provisioning for a single device
  shelly provision wifi living-room

  # BLE-based provisioning for new device
  shelly provision ble 192.168.33.1
```

### Options

```
      --all[=true|false]              Provision every discovered device instead of choosing from a list
      --ap-only[=true|false]          Only discover via WiFi AP (Gen1 devices)
      --ble-only[=true|false]         Only discover via BLE (Gen2+ devices)
      --disable-ap[=true|false]       Turn off a Gen2+ device's access point once it answers on the LAN (WiFi AP onboarding)
      --discover-only[=true|false]    List discoverable unprovisioned devices as JSON and exit (no provisioning)
      --dns string                    DNS server for the static IP
      --from-device string            Clone config from existing device
      --from-template string          Apply saved template after provisioning
      --gateway string                Gateway for the static IP
  -h, --help[=true|false]             help for provision
      --name string                   Device name to assign after provisioning
      --netmask string                Netmask for the static IP (e.g. 255.255.254.0)
      --no-cloud[=true|false]         Disable cloud on provisioned devices
      --open[=true|false]             Join a network that has no password
      --password string               WiFi password for the network (when omitted and one is needed, the passphrase stored on this host for it is used)
      --password-stdin[=true|false]   Read the WiFi password from stdin
      --ssid string                   WiFi SSID for provisioning
      --static-ip string              Assign a static IP to the device (requires --gateway and --netmask)
      --target-ap string              Provision only the device whose AP SSID matches (non-interactive single device)
      --timeout duration              Discovery timeout (default 2m0s)
      --timezone string               Timezone to set on device
  -y, --yes[=true|false]              Skip confirmation prompt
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
* [shelly provision ble](shelly_provision_ble.md)	 - Provision a device via Bluetooth Low Energy
* [shelly provision bulk](shelly_provision_bulk.md)	 - Bulk provision from config file
* [shelly provision inspect](shelly_provision_inspect.md)	 - Read a device's persisted config at its factory WiFi AP
* [shelly provision wifi](shelly_provision_wifi.md)	 - Interactive WiFi provisioning

