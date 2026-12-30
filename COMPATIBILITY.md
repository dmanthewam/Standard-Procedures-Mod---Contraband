# Contraband 0.12.1 • Setup and compatibility guide

[Downloads and complete controls](README.md) · [Nexus Files](https://www.nexusmods.com/standardprocedures/mods/147?tab=files) · [Mod discussion](https://discord.com/channels/1358576354735689890/1586938974226751579)

**Coming from 0.12.0?** Close the game and keep your existing `override.cfg` and `mods\Contraband\config.ini`. Update using one of the three methods below. Manual users should replace **all 20 scripts and mod.json**. The previous package had 19 scripts and no loader manifest.

This release addresses reports that installing one mod could make others disappear. Several packages include a complete game startup file. Copying a new one over the old one can erase another mod's startup line even though the mod's files are still on disk. Contraband now supports three ways to start and protects shared settings during installation.

## Downloads and scans

Pick one ZIP. Both contain the same Contraband gameplay files. The ten add-ons discussed below are optional and are distributed by their own authors.

| Package | Best for | VirusTotal at release |
| --- | --- | --- |
| [01 — Windows installer and uninstaller](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/raw/refs/heads/main/01-Windows-Installer-and-Uninstaller-Contraband-0.12.1.zip) | Automatic startup entry, backups, updates and removal | [0 of 66 detections](https://www.virustotal.com/gui/file/c0a117818381394a287e2793e5911418c1868ed85a271eef784efd7c437e01b1) |
| [02 — Drag and drop or Vortex](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/raw/refs/heads/main/02-Drag-and-Drop-Contraband-0.12.1.zip) | Manual installation or deployment with the Standard Procedures extension | [0 of 64 detections](https://www.virustotal.com/gui/file/ce6b9835dacb50108dfd11e25e2aa9f621f7b60bf068f42d1b9252262af4dc5e) |

The scans cover these exact ZIPs. They do not cover other mods, a merged game folder or future releases. The Windows installer is unsigned.

## Loader settings

- Keep mod.gd and mod.json together in mods/Contraband.
- Check for a mods_disabled file or a disabled manifest if your kit is missing.
- If you remove your last loader, add the direct startup line shown below.

## Ten optional mods and what to keep

The following notes distinguish inspected startup files, documented requirements and general precautions. **Startup tests used simulated add-ons. Live compatibility with all ten together remains unverified.** Use the installation instructions for the versions you actually have.

### 1. SP Heavy Procedures 1.0.9

The inspected package includes `mods/modloader.gd`, `mods/SP_Arsenal/mod.gd` and weapon assets. Keep the arsenal folder and its resources. Its startup file uses the shared `ModLoader` entry shown below and includes `run/flush_stdout_on_print=true` under `[application]`. Keep that setting when merging. Heavy Procedures requires matching installations for participating players. A local Contraband kit does not change that requirement.

### 2. Vanilla Expanded / Revised Procedures 1.0.4 (Extended Arsenal)

The reviewed loader setup uses the same `ModLoader` name and `mods/modloader.gd` path. Keep the package's own mod files. Different releases can ship different loader builds under that identical name. Having the same filename does not establish that the builds are interchangeable. Check the authors' version requirements before replacing a working copy. Contraband does not select a winner between conflicting weapon packs.

### 3. BetterEffects 1.1.0

Keep the effect files and any loader configuration its author supplies. No extra BetterEffects line is required by Contraband. If the combined view is hard to read, compare a stationary scene with each effect enabled separately. Contraband's `[VisualEffects]` settings let you adjust `MushroomIntensity` and disable `MotionTrails`. These settings only affect Contraband. Visual interactions with BetterEffects remain unverified.

### 4. Emote Wheel

The documented startup entry is `EmoteWheelMod="*res://emote_wheel_mod.gd"`. Keep the script beside the executable if that is the version you installed. Emote Wheel starts independently. If the wheel and the buy menu both respond to **B**, set a different wheel binding. The shop still uses the game's buy-menu controls.

### 5. Flumples Replay Editor 0.5.1

The inspected archive includes `SPModLoader/loader.gd` and starts it with `SPModLoader="*res://SPModLoader/loader.gd"`. Keep that folder beside the game executable. This loader uses a different path from Neolime's loader. Contraband now includes a manifest for discovery. The startup tests do not establish that replays capture local props or personal screen effects.

### 6. FeneoM custom sounds 1.0.3

Keep the sound package's files, sound settings and any dependencies its author lists. Contraband has no required FeneoM startup entry. The published file list includes mod.gd and a loader. Keep one compatible shared loader. Check its instructions before adding any startup line. Audio mixing with this package has not been tested live.

### 7. Custom Map Loader (CustomMapLoader) 2.3.0

The inspected package includes `mods/CustomMapLoader/mod.gd`, `mods/CustomMapLoader/pack_loader.gd` and `mods/modloader.gd`. Keep the loader, individual map-loader folder and installed maps. Its startup file uses the same shared `ModLoader` path as Heavy Procedures. Contraband now cleans up its own shop listings when the map manager changes and handles game modes without a shop.

### 8. Bot Procedures

Keep the bot package's configuration, scripts and host requirements. Contraband does not install bots or turn them into modded clients. Check a normal player spawn first, then enable the bot mode you use and check respawning again. The automated inventory tests simulate replacement inventories. They do not verify Bot Procedures' AI or its equipment handling.

### 9. Chechnya — Battle of Grozny

Keep the map, its assets and the loader required by its author. A map package does not automatically require its own autoload line. Test the map separately, then check **Tab → Pouch** after spawning and after changing levels. Shop availability depends on the game mode. No live run of this map is claimed.

### 10. Heist 1.12.0

The inspected startup file uses `Heist="*res://mods/heist/heist.gd"`. Keep the Heist folder and startup entry. Heist alone does not start Contraband. Use the direct Contraband line if you have no compatible loader. Follow Heist's host and guest version requirements. Shop integration tests used simulated game modes.

## Merging the startup file

Open **Steam → Standard Procedures → Manage → Browse local files**. Back up the existing `override.cfg` outside the game folder. The file belongs beside `Standard_Procedures.exe`.

**Contraband alone, or no compatible loader running**

```ini
[autoload]
Contraband="*res://mods/Contraband/start.gd"
```

If the heading already exists, add only the missing line before the next section. Save as UTF-8 without a byte order mark. Keep the exact lowercase spelling of `[autoload]` and check the filename has no extra `.txt` suffix.

**Quick reference for installed add-ons**

| Installed component | Entry to preserve under `[autoload]` |
| --- | --- |
| Shared folder loader for Heavy, Revised or Custom Map Loader | `ModLoader="*res://mods/modloader.gd"` |
| SPModLoader for Replay Editor | `SPModLoader="*res://SPModLoader/loader.gd"` |
| Emote Wheel | `EmoteWheelMod="*res://emote_wheel_mod.gd"` |
| Heist | `Heist="*res://mods/heist/heist.gd"` |

**Only keep entries that point to installed files.** One shared loader needs one startup line, even if three mods depend on it. Never assign two paths to the same startup name. Keep existing settings in other sections. If a previous installation overwrote the file, compare it with your backup and restore the missing lines individually.

## Installation and upgrade changes

### Windows setup

1. Close the game, extract ZIP 01 outside the game folder and keep the MSI, launchers and payload together. Run **Install.cmd**. Windows Installer upgrades from 0.7 through 0.12.0 are supported.
2. The launcher backs up an existing startup file under `Contraband-backups` before changing it. Later backups have timestamps. It checks the section spelling, removes a leading UTF-8 byte order mark and consolidates duplicate Contraband entries. A conflicting script using the Contraband name stops setup for review.
3. If another package overwrites your startup file, rerun **Install.cmd** to restore Contraband's entry. Restore missing lines for other mods from their own instructions. Running the MSI directly skips the launcher checks.

### Manual installation

1. Extract ZIP 02 outside the game. Merge the **mods** folder beside the executable. Keep your edited `config.ini`. The guides are under **Contraband Guides**.
2. With a compatible loader active, check discovery first. Otherwise use the direct entry above. If no startup file exists, copy `First install only\override.cfg.txt` beside the executable and remove the final `.txt` from the copy.
3. On first launch Contraband creates its personal settings file if the directory is writable. The optional `config.ini.txt` template is for a missing file only.

### Vortex

1. Manage Standard Procedures with its [game support extension](https://www.nexusmods.com/site/mods/2765). Install ZIP 02, enable Contraband and deploy. Use one installation method per game.
2. The extension can place any file named `override.cfg` at the game root, even from a subfolder. This release packages starter files with `.txt` suffixes so deployment cannot substitute them for an existing startup file or kit configuration.
3. Check `mods\Contraband\start.gd`, `mod.gd` and `mod.json`. Follow the same loader or direct-entry steps as manual users. Check the deployed startup file again after switching profiles. If a different package owns that file, keep a merged copy in the active profile.

## Inventory, weapons and shop fixes

- Switching to a replacement inventory rebinds the local kit without refilling used portions or retaining duplicate icons.
- Other mods' weapon listeners stay attached. Contraband preserves deferred and one-shot handlers and avoids adding a firearm observer when no tabletop interaction is present.
- Shop cleanup removes Contraband's own entries. It preserves third-party listings, replacement registrations and layout changes, including scrolling layouts.
- Map-manager changes clear outdated Contraband listings. Modes without a shop can still use the kit.

## After installing

Spawn in Offline Freeplay and hold **Tab**. **Gear** shows normal equipment. **Pouch** shows stored Contraband items. If you chose an empty kit, use **Edit Kit → Save**, then respawn. Test a second spawn and the other mods you use before joining an online session.

**Local Kit** still works in mixed lobbies that allow client mods. **Full Sync** requires the host to enable Modded and everyone to run the matching Contraband version. Only full mode supports trading physical items, shop purchases and stat bonuses. Other mods can have their own multiplayer requirements.

## Removal

- **Windows** — Close the game and run **Uninstall.cmd** from ZIP 01. The launcher backs up the current startup file. Windows Settings can remove the installation too, but skips that backup.
- **Manual** — Remove only the direct Contraband entry if present, then move `mods\Contraband` outside the game. Removing only the entry can leave the loader-discovered mod active.
- **Vortex** — Remove the direct entry if present, disable or remove Contraband and deploy. Check that its scripts and manifest are gone after the profile updates.
- Keep your personal `config.ini` if you plan to reinstall. Leave the parent `mods` folder, other startup entries and any loader still used by another mod in place.

## Test coverage and limits

| Checked | Result |
| --- | --- |
| Godot startup simulations | 1,024 combinations of optional startup fixtures plus eight overlap cases. All 1,032 created exactly one Contraband runtime with 13 items. |
| Configuration parsing | 1,024 simulated profiles covering shared loader entries, separate startup names and optional data-only packages passed. |
| Runtime regression tests | 553 full-mode, 1,009 client-mode, 57 inventory, 27 menu, 21 compatibility and 32 loader checks passed. |
| Installer tests | Isolated upgrade, reinstall, fresh installation, removal, startup-file preservation and conflict checks passed. |
| Vortex package layout | File destinations were modeled against the Standard Procedures extension 1.0.0. No live startup file or personal config is deployed by ZIP 02. |

These tests use real Contraband code and simulated third-party components. Configuration inspection confirms startup paths where noted. **Live Vortex deployment, all ten add-ons running together and live multiplayer on two PCs remain unverified.** An earlier offline exit crash also occurred without Contraband. Its cause remains unknown.
