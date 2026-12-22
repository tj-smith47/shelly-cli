---
title: "shelly scene"
description: "shelly scene"
weight: 570
sidebar:
  collapsed: true
---

## shelly scene

Manage device scenes

### Synopsis

Manage saved device state configurations (scenes).

Scenes allow you to save and recall specific device states with a single command.
Each scene contains one or more actions that are executed when the scene is activated.

### Examples

```
  # List all scenes
  shelly scene list

  # Create a new scene
  shelly scene create movie-night

  # Add an action to it
  shelly scene add-action movie-night lamp Light.Set '{"id":0,"on":true,"brightness":20}'

  # Show scene details
  shelly scene show movie-night

  # Activate a scene
  shelly scene activate movie-night

  # Export a scene to file
  shelly scene export movie-night scene.yaml

  # Import a scene from file
  shelly scene import scene.yaml

  # Delete a scene
  shelly scene delete movie-night
```

### Options

```
  -h, --help[=true|false]   help for scene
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
* [shelly scene activate](shelly_scene_activate.md)	 - Activate a scene
* [shelly scene add-action](shelly_scene_add-action.md)	 - Add a device action to a scene
* [shelly scene create](shelly_scene_create.md)	 - Create a new scene
* [shelly scene delete](shelly_scene_delete.md)	 - Delete a scene
* [shelly scene export](shelly_scene_export.md)	 - Export a scene to file
* [shelly scene import](shelly_scene_import.md)	 - Import a scene from file
* [shelly scene list](shelly_scene_list.md)	 - List scenes
* [shelly scene show](shelly_scene_show.md)	 - Show scene details

