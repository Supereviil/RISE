# RISE 1.0 User Guide

**Radiation Island Save Editor | Windows | Steam edition**

RISE is a standalone graphical utility for inspecting and editing Radiation Island save files. This guide covers version 1.0.0.0.

> Always exit Radiation Island before editing and keep a separate backup of your entire save-slot folder. RISE checks save integrity, but no save editor can guarantee that every possible edit will work in the game.

## Contents

1. [Installation and getting started](#1-installation-and-getting-started)
2. [Save files and island regions](#2-save-files-and-island-regions)
3. [Overview](#3-overview)
4. [Inventory and Hotbar](#4-inventory-and-hotbar)
5. [Character](#5-character)
6. [World / Containers](#6-world--containers)
7. [Interactive maps and teleportation](#7-interactive-maps-and-teleportation)
8. [Settings and game launcher](#8-settings-and-game-launcher)
9. [Saving and safety checks](#9-saving-and-safety-checks)
10. [Troubleshooting and recovery](#10-troubleshooting-and-recovery)
11. [Frequently asked questions](#11-frequently-asked-questions)
12. [Documentation, support and credits](#12-documentation-support-and-credits)

## 1. Installation and getting started

RISE supports 64-bit Windows and the Steam edition of Radiation Island using save format version 6. Other editions and save-format versions have not been confirmed.

1. Download the release from the [RISE GitHub releases page](https://github.com/Supereviil/RISE/releases).
2. Extract the downloaded archive to a folder of your choice.
3. Exit Radiation Island completely.
4. Copy your entire game save-slot folder to a separate backup location.
5. Launch `RISE.exe`.
6. Click **Open** and select the island save you want to edit.
7. Review the reported round-trip and structural validation results.
8. Make a small set of changes, click **Save**, and test them in the game.

No installer, Delphi installation, separate artwork folder or application-specific runtime package is required. Application artwork and map resources are embedded in the executable. RISE stores preferences in an INI file beside the executable when possible, with a local application-data fallback.

The five main editing areas are Overview, Inventory, Character, World / Containers and Map. Selecting a tab or inspecting an item does not itself modify the save.

## 2. Save files and island regions

### Finding your saves

A typical Steam installation uses:

```text
<SteamLibrary>\steamapps\common\RadiationIsland\save\<user-id>\000\
```

`<user-id>` is a numeric account folder; `000` is a save-slot folder. Your Steam library may be on another drive. The game may also create `_BKP` copies.

Each unlocked island has its own full save file, including its own player snapshot and world objects.

| Save file | Map region | Buried treasures | Tesla Towers | Fast Travel Huts |
| --- | --- | ---: | ---: | ---: |
| `svr_state_0.stt` | Island 1 (Bottom) | 85 | 6 | 12 |
| `svr_state_2.stt` | Island 2 (Left) | 77 | 6 | 11 |
| `svr_state_1.stt` | Island 3 (Right) | 62 | 6 | 15 |
| `svr_state_4.stt` | Island 4 (Central) | 0 | 1 | 3 |
| **Total** | | **224** | **19** | **41** |

### Primary and linked saves

The file you open is the **primary** document. RISE can also load canonical sibling island files from the same directory for World / Containers browsing and editing.

- Inventory, Character and player-position edits apply to the primary document.
- Container additions apply to the document that owns the selected container.
- Normal Save writes the primary and modified linked documents, subject to safety checks.
- Save As exports only the primary document; it does not export or clear pending linked edits.
- RISE does not synchronize inventory, health, position or other character data between islands.

Backup files and renamed experimental copies are not automatically substituted for canonical sibling files. Map progression is read from the corresponding canonical island data, not inferred from an arbitrary renamed snapshot.

## 3. Overview

Use Overview as your starting point after opening a save. It provides a summary of the loaded document, player and progression information. Check the active filename and validation status before making changes.

A successful original-load round trip means RISE can reproduce the untouched file byte-for-byte. Structural validation checks known format constraints. Neither result guarantees that every edited item, value or destination will be accepted by the game.

## 4. Inventory and Hotbar

The Inventory tab provides a visual backpack grid, item details and controls for managing the six hotbar slots (0–5).

### Selecting and editing items

Select an existing backpack stack to inspect its friendly name, internal item ID, quantity and condition. Use the available quantity and repair controls to modify it. Selection alone does not change the save.

- **Set** changes the selected stack's quantity in place.
- **Add** adds the selected catalogue item, merging into compatible stacks with available room and creating additional records where supported.
- **Remove** removes a selected stack when its layout and record structure permit removal.
- **Max stacks** raises eligible stacks to verified natural maxima without reducing existing oversized stacks.
- **Repair** repairs the selected eligible item. **Repair all** applies the supported bulk repair operation.

The hotbar is separate from the backpack. Use the hotbar controls to assign backpack items or configure supported slots. Do not assume a backpack edit automatically changes a matching hotbar item. Avoid forcing additional hotbar records beyond the supported layout.

### Item catalogue and stack limits

Production injection selectors offer eligible confirmed items only. Research candidates and rejected IDs are not available for ordinary injection. Unknown items already present in a save are preserved rather than automatically removed.

Verified stack ceilings are based on in-game observations. Some items have explicitly labelled assumed editor ceilings; these are not measured game limits. Items without an established ceiling are not given an invented maximum. Existing oversized stacks remain unchanged until edited; Max stacks does not reduce them.

Condition is meaningful for many tools and other equipment, but some items do not use durability in the same way. A displayed N/A is not a damaged item. Repair is available only where supported.

### Backpack layouts and record-count changes

RISE displays a six-column backpack with one to six rows, based on the stored layout. The raw capacity field is not necessarily the number of visible cells.

| Operation | Supported scope |
| --- | --- |
| Quantity and condition edits | Existing records, subject to item eligibility |
| Append a backpack stack | Supported 6×1 through 6×6 layouts, subject to structural and space checks |
| Remove a backpack stack | Supported 6×2 and 6×3 layouts with valid row links, placements and terminal structure; additional eligibility checks apply |
| Remove from other layouts | Blocked |
| Arbitrary record-count or layout manipulation | Not supported as a general-purpose operation |

Native research established that backpack records contain row links and a terminal marker that must be preserved. RISE uses those rules rather than treating the backpack as a simple flat array. Native evidence includes 6×2 append and 6×2/6×3 removal research; support for other append layouts does not imply every layout and item combination has been tested in-game.

Changing record counts remains more sensitive than editing existing records. RISE retains count-change warnings and restrictions. Read any confirmation carefully, keep a backup, and test changes in the game before continuing normal play.

## 5. Character

The Character tab manages Health, Hunger, supported status conditions and equipped clothing. Player position is managed on the Map tab.

### Health and Hunger

Click the relevant **Edit** control and enter a numeric value using a period as the decimal separator (for example, `0.75`). These are stored game values, not percentages. Larger Hunger values indicate more hunger. Native Health values can exceed 1.0.

RISE rejects invalid text, blank input, comma decimals, nonfinite values and values outside the supported floating-point range, including nonzero values that underflow to zero. An explicitly entered zero is accepted. There is no arbitrary 0–1 clamp. Acceptance of a number does not mean it is a sensible gameplay value.

Cancel, rejected input and unchanged values do not introduce a new modification or discard existing pending edits.

### Status conditions

The five condition rows show active/inactive state, severity and a color-coded meter. Available controls depend on the condition and recognized save layout.

| Condition | Edit | Clear | Apply |
| --- | --- | --- | --- |
| Bleeding | Existing matching effect | Yes, when present | No |
| Broken Bone | Existing matching effect | Yes, when present | No |
| Cold | Existing matching effect | Yes, when present | No |
| Infection | Recognized infection block | Yes, when supported | Only compatible layouts without infection or radiation |
| Radiation | Existing radiation block | Yes, when present | No |

Severity is displayed as a percentage where applicable. Setting severity to 0% does not remove the underlying condition; use **Clear** to remove it. Infection controls are restricted while a radiation block is present. Unknown effect records and unrecognized layouts are preserved.

### Equipment

The illustrated equipment panel contains Head, Torso, Legs, Feet and Suit slots. Select a row to view the equipped item and its condition. Empty or unknown slots may use neutral artwork.

- Choose an eligible clothing item for the selected slot and click **Equip**.
- Click **Unequip** to clear the selected slot.
- Use **Repair all** to repair worn equipment without changing clothing choices.

The condition meter is a visual representation of the stored value. Selecting equipment or resizing the window does not change the save. Extra equipment records outside the five standard slots are preserved.

Raw effect lists, unidentified scalar fields and arbitrary progression-byte editing are not exposed in the production GUI. See [FORMAT.md](FORMAT.md) for research details.

## 6. World / Containers

The World / Containers tab provides a searchable browser of world objects in the primary and linked island documents.

1. Select the desired document from the document selector.
2. Use the filter and search controls to narrow the object list.
3. Select an object to inspect its identity and available details.
4. For a supported inventory container, inspect the contents list.
5. Choose an eligible item and quantity in the injection controls, then use **Add**.
6. Save when ready to commit the changes to the owning island file.

Chests, furnaces, sleeping beds and campfires have dedicated illustrations where applicable. Ground pickups and other objects can be inspected without necessarily having an editable inventory. An object with no supported inventory does not offer container injection controls.

The contents list shows item names, IDs, quantities, slots and condition where available. The quantity controls use the applicable catalogue limits. An addition affects the selected container, not the player's backpack.

### Inspection-only linked documents

A linked document that parses but fails original-load round-trip verification remains available for inspection. Its injection controls are disabled and the reason is displayed. Switching to an eligible document restores the applicable controls.

An untouched ineligible sibling does not prevent saving eligible documents. Normal Save refuses the entire operation before filesystem changes if any intended write target fails the required preflight checks.

## 7. Interactive maps and teleportation

RISE includes interactive maps for all four island regions, with 284 mapped locations: 224 buried treasures, 19 Tesla Towers and 41 Fast Travel Huts.

### Navigating the map

Select an island using the map selector. Use the zoom slider, Fit and panning controls to inspect the map. Toggle the available treasure, tower, hut and player visibility controls to reduce clutter. Loading a recognized canonical save automatically selects its corresponding island.

The **Active save** line identifies the document being edited. The displayed island can be different for browsing purposes.

### Buried treasures

The three outer islands contain 224 catalogued buried locations. Markers and counters display excavation progress from the corresponding canonical save when available. Missing or unavailable progression data is not treated as confirmed completion. Central Island has no buried-treasure catalogue.

Selecting a marker displays its details and destination coordinates. Teleporting to a treasure does not excavate it.

### Tesla Towers

Each outer island has six towers; Central Island has one final tower. Select a tower to view its details, completion status and access code. The Central final keypad uses code `161803`; its completion flag was confirmed by controlled before/after research.

| Island 1 (Bottom) | Island 2 (Left) | Island 3 (Right) |
| --- | --- | --- |
| `teslatower_001` — `314159` | `teslatower_012` — `628620` | `doom_tower_1` — `419716` |
| `teslatower_002` — `265358` | `teslatower_013` — `899862` | `doom_tower_2` — `939937` |
| `teslatower_003` — `979323` | `teslatower_014` — `803482` | `doom_tower_3` — `510582` |
| `teslatower_004` — `846264` | `teslatower_015` — `534211` | `doom_tower_4` — `097494` |
| `teslatower_005` — `338327` | `teslatower_016` — `706798` | `doom_tower_5` — `459230` |
| `teslatower_006` — `950288` | `teslatower_017` — `214808` | `doom_tower_6` — `781640` |

A green check indicates completion according to the mapped progression data; a plain pin indicates incomplete status, and an unknown indicator means the required data is unavailable. Outer tower mappings are based on controlled progression research. The Central destination is the researched final keypad location rather than the original coil object's origin.

Tower coordinates are not universally verified standing positions. Some outer tower elevations are below zero and require an additional warning. Teleportation does not complete a tower or enter its code for you.

### Fast Travel Huts

Hut markers distinguish locked, unlocked and unknown states. The map counter reports progress and identifies unavailable or unexpected progression values. Select or hover over a hut for its details and mapping confidence.

Confidence labels describe the evidence linking a progression byte to a hut, not whether a teleport is safe. Inferred mappings may have correct catalog coordinates while the associated unlock flag remains uncertain. The three Central Island hut destinations (South, West and East) were verified in-game.

Locked huts can still be selected as destinations. Teleporting does not unlock them. RISE does not provide arbitrary hut unlock editing.

### Moving the player

1. Open the canonical save for the island you want to explore.
2. Select that island on the Map tab.
3. Click a marker to populate Destination X, Y and Z, or click an empty map location to populate X and Z.
4. Review the coordinates and elevation warning, if present.
5. Click **Move player**, or right-click a marker and choose **Teleport player here...**.
6. Read and accept the confirmation if you want to proceed.
7. Click **Save** to commit the move, then launch the game to test it.

**Copy coordinates** copies the marker's coordinates without editing the save. Selecting a destination or canceling a move does not dirty the document.

X and Z describe the horizontal location; Y is elevation. The game's journal horizontal coordinates correspond to RISE X and Z. The outer maps use an approximately ±3000 coordinate extent; Central uses approximately ±1600. Map registration and marker placement are based on research, not a guarantee of exact terrain clearance.

### Y unverified

Clicking empty map space retains the previous Y value because RISE cannot determine the terrain height at an arbitrary location. **Y unverified** appears beside the Restore previous position control (or near the Y field in a narrow layout). A confirmation warns before using that elevation.

A marker with catalog elevation data clears the free-click warning, but that does not establish that the elevation is a safe standing height. Nonfinite coordinates are rejected.

### Island identity safeguards

Map-based movement requires the displayed island to match the recognized canonical primary save. Browsing another island and copying its coordinates is allowed, but map movement and player-centering controls are unavailable while the islands differ. Editing coordinates after a map selection does not bypass the identity restriction.

Renamed snapshots cannot use map-sourced destinations; genuine manual coordinate entry remains available. RISE does not automatically switch the primary document or transfer the player between island files.

### Player marker and restore point

**Show Player** displays the current in-memory player position when the displayed island matches the primary save. **Center on Player** pans to that location without changing zoom. The marker is not a live connection to the running game.

**Restore previous position** restores the position before the last successful map-sourced move on the same open document. Only one restore point is retained. Opening, replacing or unloading a document clears it; a manually typed move also clears it. Save the restored position if you want it written to disk.

### Landing safety and out-of-bounds exploration

Map destinations can place the player inside trees, rocks or structures, below terrain or in other unsuitable locations. A known example is Island 1 buried treasure `burried_010`, where a test landed inside a tree and chopping it down freed the player.

RISE intentionally does not impose a geographic playable-area boundary on arbitrary coordinates within the active map. The Central Island map includes surrounding landmasses. Testing showed that one such landmass contained terrain and vegetation but no interactive gameplay objects, and the game eventually returned the player to Central Island.

Other out-of-bounds destinations may behave differently, including falling through geometry, getting stuck or failing to load. Keep a backup and experiment at your own risk. Restore the previous position while available, enter a different destination, or recover the save from backup.

## 8. Settings and game launcher

Settings stores application preferences, including map defaults and game-launch configuration. Preferences persist in the INI file; changing them does not edit game saves.

RISE can launch Radiation Island through Steam (application ID `307940`) or a configured direct executable path. Use the available game-launch control after saving your changes. Review any unsaved-change or running-game warning before proceeding.

Always exit the game before further edits. RISE is not a trainer and does not edit the running game's memory. The game can overwrite changes when it saves, including on exit. Be mindful of Steam Cloud synchronization and retain an independent backup; RISE does not manage Cloud conflicts.

## 9. Saving and safety checks

### Round-trip verification

On load, RISE parses and serializes the untouched document in memory and compares the result byte-for-byte with the original. Unknown and opaque data is preserved rather than guessed at or discarded.

A failed original-load round trip blocks normal overwrite of that document. This is separate from structural validation. A successful round trip is evidence of original-file fidelity, not proof that every possible edit is compatible with the game.

### Normal Save

Normal Save performs preflight on the primary document and every dirty linked document scheduled for writing:

1. Check each intended target's retained original-load round-trip eligibility.
2. Validate the current edited models.
3. Complete applicable backpack/hotbar count-change confirmations.
4. Only after all checks and confirmations succeed, create backups and write the intended documents.

A refused or canceled preflight leaves destination files and existing backups untouched and preserves pending edits. Unmodified ineligible linked documents are not write targets. RISE does not compare intentionally edited bytes to the original as though every legitimate edit were a round-trip failure.

Use **Verify** to inspect the current model's validation status. Structural validation cannot detect every invalid gameplay value, unsupported item combination or unsafe teleport destination.

### Automatic backups

When normal Save overwrites an existing file, RISE creates a sibling backup, for example:

```text
svr_state_0.stt.rise-bak
```

RISE first copies the existing on-disk save into a uniquely named temporary file in the same directory, verifies the copy byte-for-byte, flushes it and publishes the replacement backup. It does not delete the previous backup before copying. A failed backup operation aborts the affected destination write.

Only one rotating backup is retained per destination. A subsequent successful save replaces it with the previous on-disk state. Keep your own full-folder backup before editing; the automatic backup is not a version history.

### Save As

**Save As** exports the primary document to a chosen path. Linked documents are not written, and their pending edits are retained. The existing explicitly warned expert override is intended for research copies when normal safety checks refuse an overwrite. Do not use it to force an unsupported original save back into the game.

Save As does not automatically create the normal Save backup. Choose a new filename and avoid overwriting your only recovery copy.

### Remaining limitations

Destination writes are not atomic, and multi-document writes are sequential rather than transactional. A filesystem failure after preflight can leave earlier documents written while later ones fail. An interrupted destination write may leave an incomplete file. Verified backups improve recovery but do not guarantee protection against every filesystem, hardware or power-loss failure.

If a save operation fails, do not immediately retry repeatedly: doing so may rotate backups of documents that were already written. Preserve the current files and backups separately, inspect the error, and recover as needed.

## 10. Troubleshooting and recovery

| Symptom | Recommended action |
| --- | --- |
| Round-trip verification failed | Do not overwrite the original. Inspect it or report the failure with an unmodified sample. |
| Structural validation failed | Review the reported problem; do not force normal saving. Restore a known-good copy if necessary. |
| Count-change warning | Review the intended inventory operation. Cancel if uncertain; use a disposable copy for experiments. |
| Linked container Add disabled | Check document eligibility, selected object's inventory support, item selection and quantity. |
| Map movement disabled | Check that the active canonical save matches the displayed island. |
| Y unverified | Review elevation before moving; use a known marker or a researched height if possible. |
| Unknown progression status | Check that the corresponding canonical save exists and its progression data is readable. |
| Backup or write error | Check file locks, permissions, available space and whether the game is running. Preserve existing recovery files. |
| Item missing in-game | Restore the previous save and report the item ID and operation. Confirmed injection eligibility does not guarantee every gameplay context. |
| Game fails to load or player is stuck | Restore a known-good save or correct the position using RISE. |

### Restoring a backup

1. Exit Radiation Island and close or unload the document in RISE.
2. Copy the current save-slot folder and its backups to a separate recovery location before replacing anything.
3. Identify the affected island file using the table in section 2.
4. Copy its `.rise-bak` file over the corresponding `.stt` filename (remove the `.rise-bak` suffix from the restored copy).
5. If multiple island files were affected, restore a consistent set from your full-folder backup where possible.
6. Reopen the restored save in RISE to inspect its validation status, then test it in the game.

Do not delete your only backup. If the automatic backup already contains an unwanted edit, use your independent folder backup instead.

## 11. Frequently asked questions

**Does RISE need to be running while I play?** No. It edits save files while the game is closed.

**Can I edit every island without opening each file?** World container editing supports linked island documents. Character, backpack and position edits apply to the primary document only.

**Can I teleport to another island?** Map-based movement is restricted to the matching active island save. Open the appropriate canonical file to edit that island's position. Exploring surrounding terrain within the active map is intentionally permitted, but may be outside playable boundaries.

**Can I unlock towers or huts directly?** The Map tab displays researched progression and tower codes. Teleporting does not alter completion or unlock flags.

**Can I add unconfirmed item IDs?** Not through the production injection selectors. Research candidates remain separate from eligible items.

**Why is Remove unavailable?** Backpack removal is restricted to researched layouts and valid record structures. Other layouts or unsupported record states are intentionally blocked.

**Does a successful Verify mean the game will load my changes?** No. It checks known structural constraints, not every gameplay rule.

**Does RISE support other editions of Radiation Island?** Only the Steam version using save format version 6 is confirmed.

## 12. Documentation, support and credits

- [README.md](README.md) — project introduction, features and screenshots.
- [FORMAT.md](FORMAT.md) — reverse-engineered save format, technical research and confidence classifications.
- [CHANGELOG.md](CHANGELOG.md) — release history.
- [GitHub Issues](https://github.com/Supereviil/RISE/issues) — bug reports and compatibility feedback.

The companion `RISECmd` research utility provides verification, dumps and field comparisons when built or obtained separately. It is not required for the standalone GUI.

When reporting a problem, include the RISE version, island filename, exact operation, error message and whether the original file passed round-trip verification. An unmodified reproducing save and controlled before/after samples are particularly useful. Do not publicly upload files or paths containing information you wish to keep private.

### Artwork and disclaimer

The two original Radiation Island map images (shared outer-island map and Central Island map) belong to Atypical Games and their respective copyright holders. They are used to provide coordinate mapping and teleportation references. Other application artwork was independently created for RISE.

RISE is an unofficial community utility and is not affiliated with, sponsored or endorsed by Atypical Games. Editing saves carries risk. Keep backups and test changes before continuing normal gameplay.

**RISE — Radiation Island Save Editor**  
Created by **Superevil Enterprises**  
Reverse engineering, development, testing and documentation by **Superevil**  
© 2026 Superevil Enterprises

Support the project: [Superevil on Ko-fi](https://ko-fi.com/superevil).
