# No Intros & Auto Resume

## Introduction

No Intros & Auto Resume exposes its saved settings and this launch's input bypass to GIMP consumers.

### Source

- [Nexus Mods](https://www.nexusmods.com/gothic1remake/mods/690)
- [Steam Workshop]([https://www.nexusmods.com/gothic1remake/mods/690](https://steamcommunity.com/sharedfiles/filedetails/?id=3854135784))

### Changelog

- [`3.0.0-49`](#niar-3-0-0-49) · First build using the hyphenated provider ID documented here.

<a name="niar-3-0-0-49"></a>

## Moddataversion 1.0.0 [Mod Version 3.0.0-49 to LATEST]

### Provider identification

| Field | Native type | Value |
|---|---|---|
| Discovery actor tag | Name | `GIMP` |
| `protocol` | String | `GIMP` |
| `protocolversion` | Int | `2` |
| `modid` | String | `gregory1985.no-intros-and-auto-resume` |
| `moddataversion` | Int | `1` |
| `moddataversionminor` | Int | `0` |
| `moddataversionpatch` | Int | `0` |
| `generation` | String | GUID identifying the current endpoint instance |
| `values` | Object | Reference to the data Blackboard |

### Offered values

| Path under `values` | Native type | Meaning and allowed values | Changelog |
|---|---|---|---|
| `autoResumeEnabled` | Bool | Saved Enable Auto-Resume preference. Default: true. | NEW |
| `autoResumeTimerSeconds` | Int | Saved countdown in whole seconds, from 0 to 10. Default: 5. | NEW |
| `skipPressAnyKey` | Bool | Saved Skip Press Any Key preference. Default: false. | NEW |
| `launchBypass` | Bool | Starts false and stays true for the rest of the process once Shift, LB, or L1 triggers the launch bypass. Manual menu selection leaves it unchanged. | NEW |

The provider initializes the endpoint when gameplay becomes ready. Consumers can read
the initial values and subscribe to the scene component on the value Blackboard's
owner that matches each key. `OnComponentActivated` passes a borrowed Blackboard
snapshot with `key` (String) and `value` (Bool or Int, as listed above).
Notifications are sent only when the exposed value changes. The settings fields
reflect applied preferences, and the provider uses no periodic publication timer.
