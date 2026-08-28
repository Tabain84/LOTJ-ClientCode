# LOTJ-ClientCode

MUSHclient plugin suite for Legends of the Jedi (LotJ) Mud. All of this was heavily made with AI and then tweaked while hand. While gone over and tested, buyer beware the slop.

---

### LotJShipDB.xml

Tracks ships you encounter in-game (owner, location, status, notes) by scanning landing pad and locate output, with a searchable, filterable UI for looking them up later.

**Functionality overview:**

- Scans ship data automatically from landing pad scans and locate output, storing owner, planet/room location, and status per ship.
- Filter bar with a dropdown of your last 10 searches for quick re-filtering.
- Pinned ships always sort to the top of the list (highlighted yellow) so you can keep priority ships visible.
- Per-ship notes via right-click, stored alongside the ship's tracked data.
- Watch list: mark a ship as watched and the plugin dynamically rebuilds a regex trigger to flag any line mentioning that ship's name, anywhere in the output.
- Owner name is overlaid inline on landing pad scan output so you don't have to cross-reference separately.
- Sort direction toggle on column headers, a scan-in-progress indicator in the title bar, and a `prunestale` command (with confirmation) to clear out old entries.
- Split Planet/Dock detail view with independently collapsible, clickable location groups.
- Per-character data isolation: all ship data is namespaced to the current character via MSDP `CHARACTERNAME`, and the in-memory ship table is unconditionally wiped on load before any character-specific data is loaded,  preventing one character's ship list from leaking into another's session on the same world file.

### LotJFlight.xml  

Automates flight from planet-side to destination, handling ship boarding, hyperspace routing, landing, and fuel/hatch logistics with saved ship profiles, a destination registry, and landing preferences.  Heavily modified from the LOTJ-Client version.

**Functionality overview:**

- `flyto <dest>` boards the ship, navigates to the cockpit, plots a course, jumps to hyperspace, and lands automatically at a single destination.
- `flyto <d1> <d2> ...` (space or comma separated) queues a multi-hop route and flies each leg in sequence without further input.
- `flyfinish <dest>` resumes an in-progress flight already underway toward a destination.
- `flystatus` reports current flight state, active ship, and remaining route queue.
- `flyauto on/off` manually toggles flight automation.
- `flyclear` resets all flight state (ship, dirs, route queue, timers) back to a clean slate.
- `flyreenter on/off` re-enters the ship automatically after landing instead of leaving the player standing outside.
- `flychecksale` toggles an automatic `ships sale` check after each landing.
- `flyship setup/save/load/list/info/delete <label>` manages saved ship profiles (hatch code, enter/leave dirs, pilot-to-nav/nav-to-pilot dirs), so a ship only needs to be configured once and reused across sessions.
- `flydest add planet <name> [system]` registers a planet destination, accepting a bare system name or a `system:` prefix when the system differs from the planet name.
- `flydest add sector <name> <x> <y>` registers a sector waypoint by system coordinates for routing through open space.
- `flydest add station <name> <x> <y> <lx> <ly> <lz>` registers a station destination, prompting for landing name, landing site, and approach speed.
- `flydest list/info/delete` manages the saved destination registry.
- `flyland <planet>,<landing>` saves a preferred landing site per planet so automatic landings choose it instead of an arbitrary pad; `flyland list/clear` manage the saved preferences.
- Ship commands (`refuel`, `openhatch`, `enter`, `closehatch`) quote the ship name so multi-word ship names work correctly.
- `flyhelp` displays a sectioned command reference.

### LotJCargo.xml

Automates buying and selling cargo while running trade routes, handling the sell/buy cycle at each stop along a configured route. Heavily modified from Johnson's plugin.

**Functionality overview:**

- Runs the cargo trading loop against a configured list of planets/resources, automatically selling and buying cargo as the ship lands at each stop.
- Uses the game's native `sellcargo`/`buycargo "<ship>" "<resource>" all` commands directly, rather than tracking pod contents and quantities manually.
- Delegates ship identity entirely to LotJFlight - reads the active ship name via `GetPluginVariable` instead of maintaining its own ship profile/database/manifest system (which was removed). This plugin requires LOTJFlight. 
- `cargoPlanets` setup wizard (input-box popups) for defining or loading a route, including a `best <n>` option to load a route from `cargobest` results.
- `cargoscan` builds a resource/price database across the galaxy over time; `cargobest` analyzes that data to surface the most profitable routes.
- Tracks per-leg profit (pairing purchase cost against the matching sale) rather than raw credits in/out, so the running efficiency figure reflects completed trades rather than swinging on partial legs.
- Guards against starting a session with pre-existing cargo already in the hold by selling it off before the first scripted buy.

### LotJPlayerDescs.xml

Auto-captures full colored player "look" descriptions and stores them per character for later recall.

**Functionality overview:**

- Automatically captures a player's complete description every time you `look` at them. 
- Preserves original in-game coloring on capture and recall, using a custom `renderColourString` function built on top of the shared color-conversion pipeline.
- Stores captured worn-item lines exactly as they appeared (full colored line replayed on recall), rather than reconstructing them from plain text.
- Filters out ungreeted/generic targets (e.g. "A Human female") so anonymous look targets don't overwrite or collide with a real character's stored entry.
- Passive two-line capture also runs in the background to catch short health/one-line info from considers, glances, and greets.
- Single `pdesc` command dispatcher with subcommands: `check`, `full`, `rename`, `remove`, `clear`, `note`, `toggle`, `debug`, `help`.
- Mid-capture preemption: if you look at a second person while a capture is still in progress for the first, the first capture is salvaged and saved (if a valid anchor was already found) before starting fresh on the new target.
- 4-second capture timeout with an 80-line safety cap on both the pre- and post-anchor phases; timeouts finalize (save) rather than discard if a valid anchor was already captured, so self-looks with no terminating line still save correctly.
- Data is namespaced per character via MSDP `CHARACTERNAME`.

### LotJArmorForge.xml

Automates the full armor crafting pipeline: fetch materials, craft a piece, apply an underlay, check its rating, then either discard and retry or finish and deposit it, repeating until a batch target is met.

**Functionality overview:**

- Automated sequence: gather materials -> `makearmor` to create a piece -> `enhancearmor` with a bacta underlay -> `exam` the item to read its HP rating -> discard and restart if below a configurable threshold, or apply a coating and stitch it to completion if at or above threshold -> deposit -> repeat until the batch count is reached.
- Underlay is hardcoded to bacta; coating type is chosen automatically based on wear location (e.g. `about` -> ablative, `head` -> plating), both configurable.
- Setup commands cover material, wear location, cover option, description text, item keyword, underlay, HP threshold, per-location coating, get/put commands (pipe-separated for multiple MUD commands), discard command (with `%s` keyword substitution), and batch size. A `forge setup` wizard walks through the core fields using input-box popups.
- Botting mode (`forge setbot on/off`) proactively sends `bot start`, tracks AFK state via triggers, and automatically resumes crafting when the game reports botting is available again. No manual intervention needed after an AFK cooldown.

### LotJDualLog.xml

Writes an independent plain-text log of MUD output per character, running in parallel with MUSHclient's built-in HTML logger.

**Functionality overview:**

- Captures output via `OnPluginLineReceived`, which MUSHclient already delivers as plain text with colour/style codes stripped, so no conversion work is needed.
- Writes to a per-character file (`duallog_<charactername>.txt`) in MUSHclient's log files folder, keyed off MSDP `CHARACTERNAME`. Before the character name arrives (e.g. briefly on connect), it logs under a placeholder `unknown` filename and reopens under the correct name once MSDP resolves.
- Only MUD output is logged,typed commands are never captured.
- Does not touch or replace MUSHclient's native logger at all; the two run independently, letting you keep an HTML log (via World Properties) and a plain-text log simultaneously, which MUSHclient's built-in logger can't do on its own (one file/format at a time). While it doesn't require you to run Mushclients logger as HTML, this is meant for it to be set to HTML so you can have both a color html log and a plaintext one.
- `duallog on/off` toggles logging; `duallog timestamps on/off` toggles a time-stamp prefix on each logged line; both settings persist across reloads via `SetVariable`/`GetVariable`.
- `duallog` with no arguments shows current status (enabled state, timestamp setting, active character, current log file path); `duallog help` lists all commands.

### LotJMedpac.xml

Automates medpac crafting from start to finish, handling the ingredient-empty step and repeating across a configurable batch size.

**Functionality overview:**

- Automates the full craft cycle: empties the drink container (`empty <keyword>`), then runs `makemedpac <name>` to craft each medpac, repeating up to a configurable batch size (default 25).
- Requires three ingredients per craft (drink container, fabric, durasteel), each with a configurable keyword.
- Configurable get/put commands, supporting multiple pipe-separated MUD commands for each.
- Detects all three out-of-material failure messages (empty container, no durasteel, no cloth) and stops automation cleanly, running the put command to deposit whatever was already finished rather than losing a partial batch.
- `medpac resume` recovers from interruptions (e.g. a comlink call) without resetting the craft counter or re-fetching ingredients from scratch.
- Verbose message toggle, persisted across reloads via `SetVariable`/`GetVariable`.
- `medpac help` for a full command reference.

### LotJVendorTracker.xml

Snapshots your own (or clan) vendor's inventory on every check and reports what's changed since the last snapshot such as new stock, sold items, restocks, and price/credit movement.

**Functionality overview:**

- Automatically captures a snapshot from `vendor inventory #` and `vendor clan inventory #` output, parsing name, credits, room, planet, and the full carried-item list with quantities.
- Compares each new snapshot against the previous one and reports differences: `[+NEW]` items added, `[-GONE]` items removed, `[SOLD]` quantity decreases, `[+STCK]` quantity increases, and `[--]` for unchanged items.
- Two display modes: verbose (full post-report listing every item with its tag) and compact (default — inline tags right-justified to column 80, only shown next to changed items).
- Keys entries by `name|room|planet` (lowercased) rather than slot number.
- Tracks lifetime credit earnings per vendor, correctly handling collection events (a sudden credit decrease is treated as a collection-to-zero plus new earnings afterward, not a loss).
- Preserves original in-game coloring on item names via `StylesToColoursOneLine` and a custom `renderColourString`.
- Ignores bare `vendor`/`vendor clan` commands (no number) so they don't interfere with an in-progress capture.

### LotJRepairArmor.xml

Automates sending damaged armor through the repair queue system.

**Functionality overview:**  
Base plugin manages a repair queue - items enter, get repaired one at a time through the game's repair process, and finished pieces are tracked for re-equipping.

**Changes from LOTJ-Client version:**

- Added a new `repairaeq` command that automatically scans all currently worn equipment via the `eq` command, identifies any piece with a condition below "superb," and queues it for repair.
- Added a `wearAfterRepair` tracking table so items pulled in via the auto-scan get automatically re-equipped once their repair finishes.
- Extracted an item keyword from each equipped item's description (last word of the noun phrase) to use in the `remove`/`wear` commands, since the scan only has descriptive text to work from.
- Skips wielded weapons during the auto-scan (not treated as repairable armor).
- Added a defensive end-of-list cleanup pass that re-equips any items whose repairs may have failed partway through the sequence, so a failed repair doesn't leave you missing a piece of equipment.

### LotJArmor.xml

Handles manual armor creation via `makearmor` and the stitching/finishing workflow for a piece in progress.

**Changes from LOTJ-Client version:**

- Fixed a bug where using the automated stitching feature and then starting a brand new piece of armor via `makearmor` would fail. The script kept targeting the previous armor item instead of the new one, even after clearing the list.
- Compounding bug: the `makeArmor` function's argument-count check only treated a _single_-argument call as a "start a new armor" passthrough. Multi-argument new-armor commands (`makearmor <material> <wearloc> <cover> <desc>`) fell into the stale `stitching` branch instead, silently resending the old stitching command rather than starting the new item.

### LotJShopDB.xml

Stores vendor item listings scanned from shop `list` output, building a searchable database of what's for sale where across the galaxy. Heavily modified from LOTJ-Client plugin.

**Functionality overview:**

- Scans `list` output at any shop and stores each item's name, price, category, location (planet/room), and vnum into a persistent database.
- `shopfind` searches across all scanned shops, with results grouped by planet/category and a location line for each group.
- `shoplist` gives a compact view with right-aligned price columns for quick scanning.
- `shopexamineall` auto-queues `list #N examine` for every item missing detailed stats, walking the full list without manual input.
- `shopexamineauto` toggle automatically examines new items every time a `list` scan picks them up, so the stat data stays current without a separate manual pass.
- Item names render with their original in-game colour codes intact via a custom colour-rendering function.
- `shopremove <term>` with a confirm step lets you clean out stale or incorrect entries.
- Tracks the lowest known price per item across locations, so `shopfind` surfaces the cheapest source.
- An overlay mode shows stat data inline on `shopfind` results when the item has been examined.
- Filters out invalid entries (unknown location, zero price) from search results automatically.

### Lotj_Mapper.xml

SQLite-backed room/exit mapper driven by MSDP, with a rendered map window.

**Changes changes from LOTJ-Client:**

- Added automatic detection and marking of special room types (Hotel, Locker, Bank, Library, Workshop, Trainer, Shop, Landing Pad, Command, Turbolift, Turbolift Landing, Bacta, Hospital, Broadcast).
- Added multi-flag support so a single room can carry a comma-separated flag list (e.g. `hotel,locker`), with `has_room_flag`, `add_room_flag`, and `remove_room_flag` helpers so manual toggles add/remove one flag at a time instead of overwriting the whole field.
- Added `mapper findflag <flag>` to search rooms by flag, since the existing `mapper find` only searches room titles via full-text search, not the column where flags are stored.
- Fixed a three-part bug in the exit-linking state machine:
    - Silent no-op `UPDATE` statements that never wrote to disk when no prior row existed for a room+direction. Fixed with an upsert helper.
    - Unknown exits being incorrectly discarded as rapid double-movement. Fixed to only clear state on genuine previous-direction pile-up.
    - Backtrack exits only being written when a destination room's reverse exit was already recorded as `"0"`. Fixed to also handle the `nil` case for genuinely new connections.

## LotJ_Bank.xml

Manages banking: splits deposits/withdrawals evenly across all known
accounts and equalizes balances across accounts.

**Changes changes from LOTJ-Client:**
- Combined two separate plugins (LotJ_bank_management.xml and
  LotJ_BankRebalance.xml) into one.
- Fixed the rebalance feature, which was non-functional: the account-line
  trigger required an exact 5-digit account number and trailing space,
  which did not reliably match; replaced with token-based parsing.
- Fixed a tonumber/gsub bug where gsub's second return value (a match count)
  was being passed as tonumber's base argument, causing a run-time error.

## LotJComlinks.xml

Tracks comlink channel/encryption settings and lets you attach notes to
individual comlinks, overlaying that data onto inventory listings.

**Changes changes from LOTJ-Client:**
- Fixed notes being stored under an inconsistent key when captured from a
  "Current comlink:" line.
- Added comlinkcopy, which sends real tune/setencryption commands to copy
  one comlink's settings onto another (an earlier version only copied data
  internally without touching the destination comlink).
- Added per-character data namespacing (keyed on MSDP CHARACTERNAME), so
  comlink notes no longer bleed between characters sharing a world file.

### LotJSessionTimer.xml

Tracks cumulative lifetime login time and active (non-AFK) time per character, persisting across sessions rather than resetting on disconnect.

**Functionality overview:**

- Tracks total login time and active (non-AFK) time separately, using the existing AFK detection triggers (`You are now afk.` / `You are no longer afk.`) already present in the client setup.
- Data is cumulative across all sessions, not per-session.
- Namespaced per character via MSDP `CHARACTERNAME`, so each character's totals are tracked independently.
- `sessiontime` shows the current character's totals; `sessiontime <name>` looks up any tracked character by name.
- `sessionlist` shows totals for every tracked character in a stacked, per-character layout; flushes the active character's live session time first so the currently-playing character's numbers are always current.
- `sessionreset` clears tracked time, with a two-step confirmation to prevent accidental resets.
- Time is displayed as a human-readable breakdown (months, weeks, days, hours) with a total-hours figure in parentheses.

## lotj_repaint_buffer.xml

Coalesces miniwindow repaints to reduce redraw overhead.

**Changes changes from LOTJ-Client:**
- Removed an OnPluginTick-based repaint loop, which fired 20+ times per
  second and was found to be the primary cause of choppy miniwindow
  dragging.
- Replaced it with a one-shot DoAfterSpecial timer that only fires when a
  repaint is actually pending, plus a drag-suspend broadcast (message 998)
  so repaints pause during an active drag.

## lotj_channels_ic.xml / lotj_channels_ooc.xml

Capture in-game broadcast/chat lines into IC and OOC miniwindows, with
control over which lines also echo to the main output window.

**Changes changes from LOTJ-Client:**
- Added dedicated capture triggers for GNI Report / Political Update lines
  and Invisible Market lines, previously lumped into a generic broadcast
  trigger.
- Fixed trigger sequencing conflicts where gag triggers were blocking
  capture triggers from firing, and inverted enable/disable logic on the
  echo-suppression toggles.
- Added a selection-redraw throttle and a drag-suspend listener (same
  mechanism as lotj_repaint_buffer) to reduce miniwindow drag lag.
