# Insta Mine

## Introduction

Insta Mine publishes its active mining settings through [Gothic Inter-Mod Protocol (GIMP)](https://github.com/g1r-modcommunity/GIMP).

### Source

- [Nexus Mods](https://www.nexusmods.com/gothic1remake/mods/751)
- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3852866416)

### Changelog

- [`1.1.0-16`](#im-1-1-0-16) - Initial GIMP contract.
- [`1.1.0-18`](#im-1-1-0-16) - Native settings changes now drive value updates and notifications.

<a name="im-1-1-0-16"></a>

## Moddataversion 1.0.0 [Mod Version 1.1.0-16 to LATEST]

### Provider identification

| Field | Native type | Value |
|---|---|---|
| Discovery actor tag | Name | `GIMP` |
| `protocol` | String | `GIMP` |
| `protocolversion` | Int | `2` |
| `modid` | String | `gregory1985.insta-mine` |
| `moddataversion` | Int | `1` |
| `moddataversionminor` | Int | `0` |
| `moddataversionpatch` | Int | `0` |
| `generation` | String | GUID identifying the current endpoint instance |
| `values` | Object | Reference to the data Blackboard |

### Offered values

| Path under `values` | Native type | Meaning and allowed values | Changelog |
|---|---|---|---|
| `miningSpeed` | Int | 0 = Fast, 1 = Faster, 2 = Fastest | NEW |
| `isVeinInformationShown` | Bool | Show Vein Yield is enabled | NEW |
| `isDontMineEmptyVeinsActive` | Bool | Don't mine empty veins is enabled | NEW |

Starting with build `1.1.0-18`, the provider initializes values when it becomes
ready and updates a field when its native setting changes. Consumers can read
the current value on discovery and subscribe to the scene component on the
value Blackboard's owner whose name matches the field. Its
`OnComponentActivated` event receives a borrowed Blackboard snapshot with
`key` (String) and `value` (Int or Bool, as listed above).
