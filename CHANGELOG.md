# RISE 1.0.0.0

## Changes since 0.8.5 Beta

RISE 1.0 expands the Windows editor into an island-aware inventory, Character, world-object, and map workspace. This changelog compares the final production source with the published 0.8.5 Beta documentation and executable, supported by four local development snapshots. The exact beta Pascal source was not available.

Inventory, six-slot hotbar and equipment editing, repair, container editing across island files, backups, structural validation, and byte-identical round-trip checks already existed in the beta. The entries below describe additions or refinements, not a claim that those capabilities are entirely new.

## Major New Features

- **Overview dashboard.** A graphical Overview replaces the earlier text summary, bringing together the active save, play time, inventory, equipment, world-object totals, and safety information.
- **Island-aware Overview.** Island illustrations and linked-file information help identify which island and character snapshot is open.

## Inventory and Hotbar

- **Backpack grid.** See the reconstructed six-column backpack grid, including layouts from 6x1 through 6x6, alongside the item list. Repeated column numbers are handled as separate grid rows.
- **Choose an empty cell.** Select an empty backpack cell before adding an item, or let Add choose the first available cell. Existing stacks remain in their reconstructed positions.
- **Backpack insertion safeguards.** Adding records now preserves the researched backpack row links and final marker, with preflight checks and restoration if the resulting grid is inconsistent. Empty or unsupported layouts are refused.
- **Restricted record removal.** Removal preserves the remaining row links and terminal marker. It is available for supported 6x2 and 6x3 backpacks; taller layouts and removal of the last remaining record are blocked. Count-change warnings still apply.
- **Set a selected quantity.** Set Qty changes the selected stack in place, separately from Add and its merge/new-stack behavior.
- **Per-item stack knowledge.** Quantity handling distinguishes verified per-item maxima, assumed editor limits, and unknown limits. The current table contains 39 verified maxima, including arrows at 30 and rifle/machinegun bullets at 100.
- **Conservative Max stacks.** Max stacks uses verified maxima rather than applying a blanket quantity. It skips unverified items and preserves stacks already above a known maximum.
- **Catalogue refinements.** The catalogue includes additional observed spellings such as food.fishingbait, food.mushroom, and med.antiviral. Candidate or rejected IDs remain distinct from production injection choices.
- **Confirmed injection choices.** Production item selectors and editor checks restrict injection to eligible confirmed IDs. Loading an unknown ID does not automatically make it a confirmed spawn option.
- **Repair selected items.** Repair a selected backpack or hotbar item without repairing everything else. Existing known-maximum, never-lower, and special-condition protections are retained.
- **Quantity feedback.** Quantity controls show whether a ceiling is verified, assumed, or unknown, and keep selection and quantity editing synchronized.

## Character

- **Unified Character tab.** Equipment and named player information are brought together in one Character tab instead of separate Equipment and Player pages.
- **Equipment illustrations.** Seventeen embedded equipment thumbnails support the head, torso, legs, feet, and suit rows, with condition readouts and wear meters. Empty slots remain explicit.
- **Health and hunger controls.** Health and hunger have named readouts, meters, and focused edit controls. The display retains the stored value rather than silently normalizing it when a meter reaches its visual limit.
- **Cold identification.** The previously ambiguous list-3 condition is presented as Cold, following the controlled condition research.
- **Radiation support.** Recognized radiation blocks are decoded separately from infection. Existing radiation severity can be edited or cleared; the interface does not manufacture radiation in a clean save.
- **Guarded condition controls.** Bleeding, Broken Bone, Cold, Infection, and Radiation have focused status controls. Supported edits and clears preserve unrelated records; unrecognized layouts and unverified combined infection/radiation states are refused.

## World / Containers

- **Two-pane object browser.** A searchable object list and a separate detail pane replace the older container tree. Inspect an object without expanding a deep hierarchy.
- **Explicit owning document.** Choose the primary save or a linked island document directly. Island names, filenames, and primary/linked labels identify the actual owner of each displayed object.
- **Friendly object identification.** Recognized world, safehouse, reward, and storage chests, furnaces, beds, campfires, and evidence-supported ground pickups receive useful names. Numbering stays stable while filtering or searching.
- **Object filters.** Filter recorded objects by supported categories, including containers, ground pickups, furnaces, sleeping beds, and Camp Fires.
- **Search stored items.** Search friendly names and raw identifiers as well as the items stored in containers.
- **Physical-object previews.** Embedded chest, sleeping-bed, exterior-furnace, and Camp Fire previews identify supported physical objects. Ground pickups and unknown objects use text details instead of generic item artwork.
- **Adaptive details.** The detail pane adapts to artwork and inventory availability. Empty inventories remain visible and potentially editable; objects with no inventory show a concise message instead of an empty table or injection controls.
- **Self-contained injection controls.** Choose the item and quantity beside the selected container, with eligibility, stack-limit, and target-save feedback. The browser resolves the owning document before applying the existing guarded insertion behavior.

## Interactive Maps and Teleportation

- **Notebook map viewer.** Browse the three outer-island map selections with panning, point selection, and save-linked progress overlays. Interactive maps were not documented or exposed in the public beta binary.
- **224 treasure sites.** Track 224 catalogued outer-island dig sites: 85 on Island 1, 77 on Island 2, and 62 on Island 3. Completed and undug filters use the excavation ledger rather than requiring a persistent chest container.
- **Tesla locations and progress.** View 19 Tesla locations, including the Central Island final keypad, with save-derived state where the mapped evidence is available.
- **Fast-travel huts.** View 41 fast-travel locations: 38 outer-island huts plus three Central Island travel locations. Details retain their research confidence and show unknown progress when no suitable reference save is available.
- **Central Island map.** The fourth map selection has dedicated corrected Central Island artwork and its own coordinate scale, rather than reusing the outer-island scale. Central calibration retains the qualifications recorded in the project research.
- **Tower access codes.** The selected Tesla location displays its six-digit access code, including leading zeros. This is information for the player, not an operation that unlocks a tower.
- **Player position marker.** Show the loaded character position with a player marker and glow, and center the map on that player when the active island matches.
- **Zoom and navigation.** A live zoom slider, percentage display, Fit, and mouse-wheel zoom make navigation easier. Manual zoom is limited to 5%-250%, with the default set to 50%; controls stay synchronized.
- **Choose coordinates on the map.** Inspect cursor world coordinates, choose a destination from the calibrated map, and review or adjust XYZ before applying a move.
- **Teleportation controls.** Move to a selected supported marker or entered position after confirmation. The destination preview and elevation warnings help review a move; marker height is not a guaranteed safe standing height.
- **Island-aware movement safeguards.** Map-driven moves require the matching canonical island save. Browsing another island does not copy the player to it or edit a sibling character. Renamed saves retain the separately guarded manual-coordinate path.
- **Restore a previous position.** Restore the position retained for the most recent supported map move in the current open document. This is a limited position restore, not a general undo history.

## Interface and Usability

- **Persistent settings.** Configure the game-launch method, default map zoom, and window settings. RISE.ini uses the executable folder when writable, with a per-user fallback.
- **Launch Radiation Island.** Launch through Steam or a configured game executable from the toolbar. Launching does not silently save or discard pending editor changes.
- **Drag-and-drop opening.** Drop one .stt file onto the application to use the same guarded open workflow as Open, including unsaved-change handling.
- **Focused production navigation.** The final interface has five tabs: Overview, Inventory, Character, World / Containers, and Map. Raw progression-byte, scalar, and generic effect-list editors have been removed from the production GUI; unknown data is still preserved.

## Performance and Resource Optimization

- **Compact artwork.** Equipment previews use aspect-preserving, transparent derivatives rather than full-resolution source artwork. The measured equipment resource bundle shrank from 38,711,120 to 1,186,864 bytes during development; decoded map/marker artwork is reused during redraws.

## Distribution and Application Changes

- **Embedded feature resources.** Required map images, treasure catalogues, equipment/world previews, markers, and application artwork are compiled into the GUI executable. No loose images, icons, map JSON, or resources directory is required beside a correctly built Release executable.
- **Final application identity.** The GUI project and release executable are now named RISE and RISE.exe, with file/product version 1.0.0.0. Existing RISE.ini and backup conventions are retained; RISECmd keeps its separate identity.

## Save Compatibility and Safety

- The existing Skyline version-6 save engine remains the basis of the editor. Later research covers treasure-heavy spawner boundaries, backpack row-link reconstruction, guarded container ordering, and distinct infection/radiation layouts. This is not a promise to support every possible save variation.
- Normal Save retains the original-file round-trip gate, validation of the current edited model before backups/writes, and the separate backpack/hotbar record-count warning. Passing structural checks does not guarantee that every edit will be accepted by the game.
- Save writes the primary document and modified linked world documents, with .rise-bak backups. Save As writes only the primary copy and retains an explicitly warned expert override for invalid models; it is not a safe substitute for a failed normal Save.
- Each island keeps its own player snapshot. Inventory and stat changes are not synchronized to sibling island files. Linked-container edits target the document that owns that container.
- Oversized loaded stacks are not silently normalized. Repair uses known maxima and does not lower condition or overwrite recognized special-variant values.

## Bug Fixes and Release Stability

- Backpack additions and permitted removals use the researched grid links instead of treating repeated column values as unique whole-backpack slots. Supported operations remain subject to layout checks and count-change warnings.
- Max stacks no longer applies a blanket editor target to items without a verified maximum. Unknown and already-oversized stacks are preserved.
- Recognized radiation state is handled independently from infection instead of exposing it as an undifferentiated extension.
- First-load, layout, artwork, and shutdown corrections made during 1.0 development are included in the final source. They are recorded in the internal development history rather than attributed to the public beta without evidence.

## Limitations and Safe Use

- Close Radiation Island before editing and keep an independent backup of important saves.
- Adding/removing backpack or hotbar records still triggers the separate count-safety warning. Backpack insertion is implemented for structurally supported 6x1-6x6 layouts, but game-level evidence is narrower than that structural coverage. Removal is limited to supported 6x2/6x3 layouts and cannot remove the last record.
- Item injection is not arbitrary object spawning. Campfires, beds, furnaces, and other non-inventory objects do not become editable containers merely because they have a preview.
- Map progress and codes are informational. The map does not unlock islands, towers, or huts. Inferred mappings and Central Island calibration retain their documented confidence limits.
- Teleport elevation is not universally verified; review coordinates and warnings before saving. No cross-island character transfer or general-purpose undo is provided.
- The final GUI intentionally omits the former raw progression-byte and generic effect-list editors. It exposes the supported Character controls instead.

Release binary inspected: Win64 RISE.exe, 17,668,096 bytes (16.85 MiB), file/product version 1.0.0.0. Runtime behavior was not re-tested and the application was not rebuilt while preparing this documentation.
