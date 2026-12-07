# RISE - Radiation Island Save Editor

<img width="1080" height="600" alt="RISE - Radiation Island Save Editor" src="https://github.com/user-attachments/assets/8aabf1de-c11c-418e-a772-f877d0e86ec5" />

**RISE** is a free, standalone Windows save editor for the Steam version of **Radiation Island**.

Manage your inventory, repair equipment, edit character statistics, inspect world containers, track buried treasures, look up Tesla tower codes, and explore all four islands using interactive maps with teleportation controls.

Built through extensive reverse engineering of the game's `.stt` save format, RISE is designed to preserve original save data and provide safeguards against unsupported edits.

**Version 1.0 | Windows 64-bit | No installation required**

[Download RISE](https://github.com/Supereviil/RISE/releases) · [User Guide](USERGUIDE.md) · [Changelog](CHANGELOG.md) · [Save Format Documentation](FORMAT.md)

## What's New in RISE 1.0

RISE 1.0 represents a major expansion of the original 0.8.5 Beta, with a redesigned interface, improved inventory editing, a unified Character dashboard, a searchable World / Containers browser, and interactive maps for the entire archipelago.

| Map features | Locations |
| --- | ---: |
| Buried treasures | 224 |
| Tesla towers and final keypad | 19 |
| Fast-travel locations | 41 |
| **Total mapped locations** | **284** |

All required maps, catalogues, illustrations, and interface artwork are embedded in `RISE.exe`. No separate asset directories or additional application-specific runtime packages are required.

## Features

### Overview

The graphical Overview provides a summary of the loaded save, including the active island, play time, inventory, equipment, world objects, linked island files, and save verification information.

<img width="1285" height="943" alt="Capture" src="https://github.com/user-attachments/assets/85b1d09f-d0a2-451e-89f2-5c4b80bfdad5" />

### Inventory & Hotbar

- View your backpack as a reconstructed six-column inventory grid alongside the item list.
- Add confirmed items to supported backpack layouts and select an available cell.
- Edit stack quantities and remove items from supported layouts.
- Assign backpack items to the game's six hotbar slots.
- Maximize stacks using verified in-game limits where available.
- Repair individual backpack or hotbar items, or use Repair All.
- Browse friendly item names alongside their internal game IDs.
- Preserve existing oversized stacks until edited; Max stacks does not reduce them.

Production item injection is restricted to eligible confirmed IDs. Unknown items already present in a save are preserved rather than automatically treated as valid injection choices.

<img width="1285" height="943" alt="Capture2" src="https://github.com/user-attachments/assets/e7f34cdb-531c-49b0-8aba-0f7006ddaf57" />

### Character

View and manage your character from a single dashboard.

- Edit health and hunger with explicit numeric input validation.
- Inspect equipped clothing and equipment with illustrated previews and wear meters.
- Equip, unequip, and repair supported equipment in the head, torso, legs, feet, and suit slots.
- Inspect Bleeding, Broken Bone, Cold, Infection, and Radiation.
- Edit or clear supported conditions where the underlying save layout is understood.

Unsupported condition layouts are not edited blindly. Radiation editing operates on recognized existing radiation data rather than creating radiation in a clean save.

<img width="1285" height="943" alt="Capture3" src="https://github.com/user-attachments/assets/1699d388-b5a2-44a7-938c-f9059efb74c5" />
<img width="1285" height="943" alt="Capture3a" src="https://github.com/user-attachments/assets/3c98b4f8-f1ba-4144-991f-4a3edbbeaabf" />


### World / Containers

Browse recorded world objects and container inventories using a searchable two-pane interface.

- Inspect storage chests, safehouse containers, reward containers, furnaces, sleeping beds, campfires, ground pickups, and other recorded objects.
- Filter objects by category or search by friendly name, internal ID, or stored item.
- View illustrated previews of supported physical objects.
- Inspect container contents and add eligible items directly to supported inventories.
- Switch between the primary save and available linked island documents without opening each file separately.

RISE edits the save file that actually owns the selected container. Linked documents that fail original round-trip verification remain available for inspection but cannot be modified through the container editor.

<img width="1285" height="943" alt="Capture4" src="https://github.com/user-attachments/assets/b770620e-b1d3-47cd-94e9-e3d2a0509fec" />

### Interactive Maps & Teleportation

Explore the three outer islands and Central Island using interactive notebook maps.

- Locate **224 buried treasures**, with completed and undug filters based on recorded excavation progress.
- View **19 Tesla locations**, including the final Central Island keypad, and their six-digit access codes.
- Locate **41 fast-travel points**, with recorded progress and research confidence where available.
- Show your current player position and center the map on your character.
- Pan, zoom, and fit the map using the mouse or zoom slider.
- Select a mapped location or arbitrary map coordinates as a teleportation destination.
- Review and edit X, Y, and Z coordinates before moving the player.
- Restore the previous position retained for the most recent supported map move in the current document.

| Island | Treasure locations |
| --- | ---: |
| Island 1 (Bottom) | 85 |
| Island 2 (Left) | 77 |
| Island 3 (Right) | 62 |
| Island 4 (Central) | No buried treasure locations |

Map-driven movement requires the matching canonical island save. You can browse another island's map without accidentally moving the character in the active save to that island's coordinates.

Map progress and access codes are informational; viewing them does not unlock towers, huts, or islands.

> **Teleportation note:** Elevation is not verified for every destination. Arbitrary coordinates and out-of-bounds exploration are intentionally permitted, but may result in incomplete terrain, falling through geometry, or automatic relocation by the game. Keep a backup and test your destination before continuing normal gameplay.

<img width="1285" height="943" alt="Capture5" src="https://github.com/user-attachments/assets/82f3467b-2d6f-43ed-9470-6461dbdf6ab2" />
<img width="1285" height="943" alt="Capture6" src="https://github.com/user-attachments/assets/c0c0d30d-8d3e-46f0-aade-82203bab42ea" />


### Additional Features

- Drag-and-drop opening of `.stt` save files.
- Persistent application settings, including default map zoom and game-launch configuration.
- Launch Radiation Island directly through Steam or a configured game executable.
- Standalone distribution with embedded application resources.

## Save Protection

RISE was designed around one rule: **don't blindly write to a save file.**

- **Byte-exact round-trip verification:** Each loaded document is parsed and rebuilt in memory, then compared against its original bytes. Failed original-load verification blocks normal overwrite saving of that document.
- **Structural validation:** Normal Save validates the current model of every intended write target before any backup or save-file changes occur.
- **Unknown data preservation:** Unidentified and opaque save regions are preserved rather than discarded or assigned speculative meanings.
- **Automatic backups:** Normal Save creates a `.rise-bak` file alongside each existing save being written. A replacement backup is copied, verified byte-for-byte, and flushed before replacing the previous backup.
- **Inventory safeguards:** Backpack insertion and removal follow researched layout rules. Changes to backpack or hotbar record counts still require confirmation.

These safeguards reduce risk but cannot guarantee that every structurally valid edit will be accepted by the game. Destination writes are not atomic, and a filesystem failure during a multi-document save may leave earlier documents already written.

**Always keep an independent backup of your entire save-slot folder.** The automatic backup retains one previous on-disk version per file, not a complete history.

### Inventory Editing Limitations

Changing existing item quantities or repairing equipment is generally less disruptive than changing the number of inventory records.

RISE supports insertion into researched backpack layouts from 6x1 through 6x6, subject to layout and available-space checks. Removal is restricted to supported 6x2 and 6x3 layouts and cannot remove the last remaining record. Not every possible inventory configuration has been verified in-game.

## Getting Started

1. Exit Radiation Island completely.
2. Back up your entire save-slot folder.
3. Download the Windows release from the [GitHub Releases page](https://github.com/Supereviil/RISE/releases).
4. Extract the archive and run `RISE.exe`.
5. Click **Open...** or drag a `.stt` file into the application.
6. Review the save verification information and make your changes.
7. Use **Verify** to inspect the current model's validation state if needed.
8. Click **Save**, then launch Radiation Island and test your changes.

**Save** writes the primary document and modified linked island documents. **Save As** exports only the primary document; its explicitly warned expert override is not a substitute for a failed normal Save.

### Save Location

A typical Steam installation stores saves under:

```text
<SteamLibrary>\steamapps\common\RadiationIsland\save\<user-id>\000\
```

| Island | Save filename |
| --- | --- |
| Island 1 (Bottom) | `svr_state_0.stt` |
| Island 2 (Left) | `svr_state_2.stt` |
| Island 3 (Right) | `svr_state_1.stt` |
| Island 4 (Central) | `svr_state_4.stt` |

Each island maintains its own world and player snapshot. RISE does not synchronize character statistics or inventory between island files.

### Compatibility

- 64-bit Windows
- Steam version of Radiation Island
- Skyline save format version 6

Other game releases and save-format versions have not been confirmed. RISE does not require installation; `RISE.ini` is generated as needed to store application preferences.

## Documentation & Reverse Engineering

RISE exists because Radiation Island's save format was undocumented. The format was reverse engineered from raw save files and identified as a byte-packed, little-endian serialization containing variable-length records, strings, inventory structures, world objects, player state, progression data, and opaque regions.

The project distinguishes confirmed findings from experimental research. Not every field is understood, and raw experimental editors are not exposed in the 1.0 graphical interface.

- **[User Guide](USERGUIDE.md)** - Detailed instructions, features, and limitations.
- **[Changelog](CHANGELOG.md)** - Changes since the public 0.8.5 Beta.
- **[Save Format Documentation](FORMAT.md)** - Technical findings, binary structures, parser behavior, and working theories.

## Reporting Problems

If RISE fails to open or verify a save, an edit causes the game to reject a file, or you encounter incorrect item, container, or map behavior, please [open a GitHub issue](https://github.com/Supereviil/RISE/issues).

Include the RISE version, affected island, steps to reproduce the problem, and any relevant error messages. An original unmodified save or controlled before/after samples can be particularly useful when investigating compatibility issues.

Do not publicly upload saves containing information you do not wish to share.

## Artwork & Disclaimer

The two original Radiation Island map images used by RISE (the shared outer-island map and the Central Island map) belong to Atypical Games and their respective copyright holders. They are used as the basis for accurate map navigation and coordinate mapping. All other graphical artwork was independently created for the RISE project.

RISE is a free, unofficial community utility and is not affiliated with, endorsed by, or sponsored by Atypical Games. Thanks to Atypical Games for creating Radiation Island.

Editing save files carries risk. Keep backups and test modified saves before continuing normal gameplay.

## Support the Project

If you enjoy using RISE and would like to support my work, you can visit my Ko-fi page:

**[☕ Superevil on Ko-fi](https://ko-fi.com/superevil)**

## Credits

**RISE - Radiation Island Save Editor**

Created by **Superevil Enterprises**

Reverse engineering, development, testing, and documentation by **Superevil**

© 2026 Superevil Enterprises
