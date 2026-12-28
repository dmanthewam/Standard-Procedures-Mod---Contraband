# Contraband 0.11.1 for Standard Procedures

## [01 — Download Windows installer and uninstaller (.zip)](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/releases/download/v0.11.1/01-Windows-Installer-and-Uninstaller-Contraband-0.11.1.zip)

Close Standard Procedures and extract the entire ZIP outside the game folder. Keep the files together. Double-click **Install.cmd** to install or update. Close the game and double-click **Uninstall.cmd** to remove this version. The installer is unsigned. Its build script is included. Uninstall keeps **config.ini** so you can reuse your selections. Delete that file after removal to reset them.

## [02 — Download drag-and-drop version (.zip)](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/releases/download/v0.11.1/02-Drag-and-Drop-Contraband-0.11.1.zip)

Choose one method. If switching from Windows setup, uninstall it first. Open Steam → Standard Procedures → Manage → Browse local files. Extract the ZIP and copy **mods** and **override.cfg** beside **Standard_Procedures.exe**. If you already have **override.cfg**, keep it and follow **INSTALL.txt** to merge the autoload entry. Replace all 17 scripts and keep your edited **config.ini** when upgrading manually. See **UNINSTALL.txt** for removal.

**VirusTotal scan reports** · [Windows setup](https://www.virustotal.com/gui/file/c6709f4c42ca209664dcba3c9aa2e408cd13b9bd47caee47d726cd3db98224fc) · [Drag and drop](https://www.virustotal.com/gui/file/d49e48154b4a98cd00605cd3fe7337d2f7325f5bed8b3ae00a6ad6960bc2a938)

**Discord** · [Join the Standard Procedures server](https://discord.gg/xSkqGugYyY) · [Open the Contraband mod post](https://discordapp.com/channels/1358576354735689890/1586938974226751579)

## What changed in 0.11.1

Mushrooms and Acid Tab now move and recolor the scenery itself. Wall textures flow upward, corners bend and the floor rolls in waves. Acid Tab creates faster, stronger swirls. The center of your view stays steady. Both effects last two minutes. You can keep your config.ini. The old MushroomEyes setting is ignored.

## Choose your own starting kit

Both downloads give you the same 13 items by default. Close the game, open **mods/Contraband/config.ini** in Notepad, and change the entries under **[SpawnItems]**. Save and restart. For example, these two lines keep mushrooms in your kit and leave the tab out.

```ini
Mushrooms=Yes
Acid=No
```

Set all 13 to **No** for an empty starting kit. Your choices apply to you alone in local and full mode. In full mode, extras still cost **5P ($5)** under **B → Equipment** where a buy menu is available.

## Mushrooms · four per bag

- **Tab** — Double-click **MUSHROOMS**, free your other hand, remove your gas mask, then close chat and release Tab.
- **Left click** — Eat one from the bag in your **right hand**.
- **Right click** — Eat one from the bag in your **left hand**.

Wait for your hand to return before clicking again. Each bite lasts **two minutes**, including six clear seconds at the start. It builds to full strength by 0:30 and fades from 1:45 to 2:00. Each bite has its own timer, so the levels overlap and wear off in stages.

1. The room appears to breathe and colors drift.
2. Textures stream up the walls.
3. Wall edges curl and colors drift across the room.
4. The floor and walls bend into deeper, slower swirls.

## Acid Tab · one use

- **Tab** — Double-click **ACID TAB**. Remove your gas mask, close chat and release Tab. Your other hand can stay occupied.
- **Left click** — Use the tab in your **right hand**.
- **Right click** — Use the tab in your **left hand**.

The printed tab lifts to your mouth and leaves an empty sleeve. Over nine seconds the scenery twists in opposing directions and its colors shift faster than they do with mushrooms. The effect lasts **two minutes**, including a 15-second fade. Another tab restarts the timer.

Both effects are local and leave aim and movement unchanged. Under **[VisualEffects]**, set **MushroomIntensity** from 0 to 200 (100 by default) and **MotionTrails=No** to disable trails on both trips. Stop if the motion makes you uncomfortable.

## Multiplayer and controls

In mixed lobbies that allow client mods, your kit stays local. Other 0.11.1 players can see your animations when Steam shares lobby data. For shared items and full sync, the host must enable **Modded** and everyone must run **0.11.1**.

Both ZIPs include **CONTROLS.txt**. [Full controls for all 13 items on Nexus Mods](https://www.nexusmods.com/standardprocedures/mods/147)

The 0.11.1 shader was tested in Godot 4.8 using a scene captured from Standard Procedures 1.0.9. All 1,619 automated checks passed, including simulated multiplayer. Live two-PC play remains unverified. An earlier isolated game test crashed on exit after leaving a level. This also happened in a previous unmodded test.

[View release files and SHA-256 checksums](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/releases/tag/v0.11.1)
