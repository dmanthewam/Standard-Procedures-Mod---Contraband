# Contraband 0.12.1 for Standard Procedures

**[01 — Windows installer and uninstaller](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/raw/refs/heads/main/01-Windows-Installer-and-Uninstaller-Contraband-0.12.1.zip)**  
**[02 — Drag and drop or Vortex](https://github.com/dmanthewam/Standard-Procedures-Mod---Contraband/raw/refs/heads/main/02-Drag-and-Drop-Contraband-0.12.1.zip)**

**[0.12.1 changelog and 10 optional mods](CHANGELOG.md)** · [Detailed setup guide](COMPATIBILITY.md)

Mushrooms make the room breathe and send textures up walls in four stages. LSD twists the scenery into faster swirls. Both last two minutes and leave your aim steady.

Pick one download. Both include the same 13 items, animations, personal settings and multiplayer support. The Windows installer can merge your existing mod startup file. The manual ZIP also supports Mod Manager Download on [Nexus Mods](https://www.nexusmods.com/standardprocedures/mods/147).

VirusTotal reports for 0.12.1 · [Windows ZIP](https://www.virustotal.com/gui/file/c0a117818381394a287e2793e5911418c1868ed85a271eef784efd7c437e01b1) · [Manual ZIP](https://www.virustotal.com/gui/file/ce6b9835dacb50108dfd11e25e2aa9f621f7b60bf068f42d1b9252262af4dc5e)  
Discord · [Join the Standard Procedures server](https://discord.gg/xSkqGugYyY) · [Open the Contraband discussion](https://discordapp.com/channels/1358576354735689890/1586938974226751579)

## Start here

Spawn and hold **Tab**. Your weapons and medical supplies appear under **Gear**. Click **Pouch** for Contraband. The number shows how many items are stowed there. Double-click an item to equip it or drag it to an empty hand. Equipped items and quick slots stay visible on both pages. Click **Gear** to switch back.

Release **Tab** and close chat before using an item. Watch the bottom of your screen for the next action. If the hint says you need a lighter or a free hand, hold **Tab** again to change your setup.

## New in 0.12.1

- Added Vortex support to the manual ZIP.
- Added mod.gd and mod.json support. No extra loader required.
- Prevented duplicate kits when multiple loaders start Contraband.
- Windows setup backs up override.cfg and keeps your kit settings.
- Manual updates replace 20 scripts and mod.json. Keep config.ini.

## Inventory and controls

- **Edit your free kit in-game.** Hold **Tab → Edit kit**. Choose the highlighted items you want to keep and click **Save** before releasing Tab. Use **All** or **None** to start over. Your selection arrives on your next spawn and leaves the current kit alone.
- **Find bandages faster.** Tab opens on Gear. Contraband gets a separate Pouch page. If you select no items and have none with you, the pouch controls stay hidden. Edit kit is still available.
- **See controls and connection status.** The badge above your inventory shows the current mode. Toggle **Action prompts** in Edit kit and save to turn the on-screen hints on or off.
- **Vodka has separate drinking and pouring animations.** The bottle follows the hand you equipped it in. The liquid level changes as the bottle tips.
- **Keep other mods installed.** The manual ZIP separates first-install files from upgrades. The Windows launchers back up your startup file before merging or removing Contraband.

## Install on Windows

Close Standard Procedures. Extract the entire ZIP to a folder outside the game. In Steam, right-click **Standard Procedures → Manage → Browse local files**. Look for `Standard_Procedures.exe`. Back up any personal changes before upgrading.

### Option 1 — Windows installer

Double-click **Install.cmd** in the extracted folder. Keep its MSI and mods folder together. Setup finds your Steam installation, preserves your personal configuration and adds Contraband to the existing startup file. Windows may ask you to confirm because the installer is unsigned. The installer supports upgrades from Windows Installer versions 0.7 through 0.12.0.

### Option 2 — Drag and drop

To switch from Windows setup, uninstall that copy first. Drag only **mods** next to the game executable. Merge folders, replace all 20 Contraband scripts and mod.json, and keep your edited config.ini. Read **Contraband Guides/INSTALL.txt** and check startup below.

### Option 3 — Vortex

Install the [Standard Procedures extension](https://www.nexusmods.com/site/mods/2765) in Vortex, manage the game, choose **Mod Manager Download** on [Nexus](https://www.nexusmods.com/standardprocedures/mods/147?tab=files), enable and deploy. You can also import ZIP 02 from a local file. Use one installation method per game. The extension does not merge startup files.

### Startup for manual or Vortex

- **Already running a compatible loader?** A loader that scans mod.gd or SPModLoader manifests can discover Contraband automatically. Keep your active loader and shared override.cfg. An existing direct entry can stay. Contraband starts once.
- **No loader and no override.cfg?** Copy `First install only\override.cfg.txt` beside Standard_Procedures.exe. Rename the copy to `override.cfg`. For Vortex the templates are under `mods\First install only`.
- **Existing override.cfg without a compatible loader?** Back it up. Add only the Contraband line under the existing [autoload] section. If missing, append both lines. Save as UTF-8 without BOM. Check the deployed file after profile changes.

```ini
[autoload]
Contraband="*res://mods/Contraband/start.gd"
```

### Using other mods

Keep one working copy of the shared loader for Heavy Procedures, Revised Procedures (Extended Arsenal) and Custom Map Loader. Replay Editor uses a separate SPModLoader. Keep any required startup entries for Emote Wheel and Heist. If the wheel overlaps the buy menu, rebind its B key. Keep each author's files and dependencies for BetterEffects, FeneoM sound, Bot Procedures and Chechnya. See COMPATIBILITY.txt for examples. Never add paths for absent mods. Heavy Procedures and Heist can still require matching versions across players.

**Check your installation.** Start Offline Freeplay, spawn and hold **Tab**. Look for **Edit kit** at the top and **Pouch** on the left if you have items. Check that your other mods still load. The included CONTROLS.txt is an offline copy of the item guide.

## Play solo or with friends

**LOCAL KIT** — You can use your personal kit in regular or mixed lobbies that allow client mods, even when the host has no copy. You can see your own props and animations. Other 0.12.1 players can also see held items, animations and tabletop changes when Steam lobby updates are available. Players without Contraband cannot see them. The mod uses Steam lobby member data to share version, action, hand contents and tabletop positions. If updates are unavailable your kit still works locally.

Local items weigh nothing and stay with you. Other players cannot use your local supplies or table. Standard game pickups take priority over local props. Buying extras, sharing physical items and receiving stat bonuses require full mode.

**OFFLINE** — Offline Freeplay runs full mode with your own kit. Use Freeplay’s free spawn menu for extras.

**FULL SYNC** — The host checks **Modded** when creating the lobby. Everyone, including the host, needs 0.12.1. Wait for everyone to connect and check the badge before sharing. In modes with a shop, finish kit selection, press **B** and open **Equipment**. Each of the 13 items costs **5P**. Your kit choices only affect what you receive for free.

If the lobby cannot confirm a player’s version, it can switch to Local Kit and clear physical Contraband items. Purchases are not refunded. Free kits return when everyone is compatible again.

## Default controls

- **Tab** — Hold to open inventory. Click **Pouch** to find Contraband. Hover over an item for its condition or remaining portions.
- **Double-click** — Equip or stow an item. Drag to an empty hand for precise placement.
- **Left click** — Use the item in your **right** hand.
- **Right click** — Use the item in your **left** hand.
- **F** — Use the alternate action on the priority item.
- **R** — Load a matching pair or use an equipped tool at a tabletop target.
- **Y** — Play the rolled $100 bill animation on the selected row.
- **Ctrl** — Crouch to bring a tabletop within reach.
- **Q / E** — Drop or pick up physical items in full mode.
- **B** — Open the buy menu in supported full-mode games.

## How to use all 13 items

Remove your gas mask before smoking, eating or drinking. Let each animation finish before starting the next one. The examples below use the main item in your right hand unless noted.

### 1–3 • Cigarette, joint and lighter

**Tab → Pouch** — Equip the cigarette or joint on the right and the reusable lighter on the left. Release Tab.  
**Left click** — Light the item. Wait for the flame to go out and both hands to lower. Lighting uses no draws.  
**Left click again** — Take a draw. The cigarette has eight draws and the joint has six. You can stow the lighter while the tip stays lit.  
**F** — Put it out. Equip the lighter again to relight it.

If the cigarette or joint is in your left hand, use **right click** instead.

### 4–9 • Bong, nug, meth pipe, meth, crack pipe and crack

**Tab → Pouch** — Equip one matching pair.

- **Bong** in the right hand and **nug** in the left.
- **Meth pipe** in the right hand and **meth** in the left.
- **Crack pipe** in the right hand and **crack** in the left.

**R** — Release Tab and press once to load. Each matching refill has three portions. Wait for the refill to return to the pouch.  
**Tab → Pouch** — Equip the lighter in your left hand. Keep the loaded device on the right. Release Tab.  
**Left click** — Start the animation. The bong bubbles, the bowl lifts out and the character clears the chamber and exhales. Each pipe has its own heating animation. Wait for the device to return to your pouch before reloading.

### 10 • Vodka

**Tab → Pouch** — Equip the bottle in either hand. Each bottle contains six measures.  
**Left click / Right click** — Drink from the right or left hand. The first sip opens a sealed bottle. Wait for it to lower before using it again.  
**F while sealed** — Uncap without taking a sip.  
**F while open** — Pour out one measure without applying the drinking effect.

### 11 • Cocaine bag

**Tab → Pouch** — Equip the bag. You get four portions. The gun and knife are separate game items, available in Freeplay.  
**F** — Toggle the bag seal.  
**Left click / Right click** — Aim at a clear, flat tabletop within reach and use the hand holding the bag. Stow it afterward.  
**R with a gun equipped** — Aim at the placed rock to break it up.  
**R with a knife or bayonet equipped** — Aim at the powder to make three rows.  
**Y** — Remove your gas mask, free one hand and aim at a row. Tap Y once. The rolled $100 bill appears automatically and costs no P.

### 12 • Mushrooms (shrooms)

**Tab → Pouch** — Equip the bag and leave your other hand empty.  
**Left click / Right click** — Eat one from the right-hand or left-hand bag. Wait for your hand to return. A bag holds four mushrooms.

Each bite lasts **two minutes**, including a six-second delay. It builds to full strength by 30 seconds and fades during the final 15 seconds. Overlapping bites build through four visual levels.

1. The room breathes and colors drift.
2. Wall textures flow upward.
3. Surfaces curl as the colors shift.
4. The walls and floor bend in deeper swirls.

### 13 • Acid tab (LSD)

**Tab → Pouch** — Equip the single-use sleeve.  
**Left click / Right click** — Use the tab from the right or left hand.

The scenery twists in faster, opposing swirls as colors shift. The effect builds over nine seconds and fades during the last 15 seconds of its **two minutes**. Another tab restarts the timer. Both trips affect only your view and leave your aim steady.

## Visual effects and full-mode bonuses

Cocaine adds silver mist at the edges, meth adds cool blue haze at the top and crack adds amber haze in the lower corners. Repeated use during the one-minute effect increases the haze up to 2.5×. The latest item determines the color.

In full mode the 60-second boost speeds recovery from kicks and flinching, reduces injury slowdown and increases normal ground running speed by up to 7% unless you are the VIP or carrying too much. Reuse refreshes the timer. The movement bonuses do not stack. Injuries and blood loss still need treatment.

The joint and bong have a milder haze. Reusing them refreshes the effect without increasing it. The game’s beer keeps its wobble and dizziness with up to 70% less blur. Beer is separate from the kit.

## Optional file settings

Close the game and open `mods\Contraband\config.ini` in Notepad. The mod creates this file on first run if the folder is writable. The manual ZIP includes a spare template under **First install only**. Keep an existing personal copy.

- **[SpawnItems]** — Set each item to Yes or No. For example, `Mushrooms=Yes` and `Acid=No` keep the bag and leave out the tab.
- **[Interface]** — Set `Prompts=No` to hide action hints.
- **[VisualEffects]** — Use `MushroomIntensity=100` for normal strength or a whole number from 0 to 200. Zero disables mushroom visuals. Set `MotionTrails=No` to disable trails for both trips.

Save as config.ini and restart. If saving in-game fails, check write access to that file.

## Uninstall

Close the game first.

**Windows setup** — Double-click **Uninstall.cmd** from the 0.12.1 package, or use **Settings → Apps → Installed apps → Contraband → Uninstall**. Your config.ini and backups remain. Remove just that configuration file after uninstalling if you want to reset preferences.

**Vortex** — Remove the direct Contraband entry only if present. Disable Contraband, deploy and remove it in Vortex. Keep shared loaders and your settings.

**Manual copy** — Back up override.cfg outside the game folder. Delete only the Contraband line under [autoload]. Save the file and move only `mods\Contraband` outside the game. Keep the parent mods folder and any shared configuration. Keep your config.ini if you plan to reinstall.

Start the game to confirm the kit is gone and the other mods still load.

## Troubleshooting

- **Other mods stopped loading** — Compare override.cfg with your backup or each mod’s installation instructions. Restore only missing entries. The Windows launchers keep timestamped backups after the first install and removal snapshots in **Contraband-backups**. Running the MSI directly or uninstalling through Windows Settings skips those backups.
- **Missing kit** — Check for `mods\Contraband\start.gd` under the game folder. Avoid a second mods folder inside the first. Check your selections in Edit kit and respawn.
- **Clicking draws a weapon** — Check the game’s inventory slot keybinds for conflicts with the mouse buttons.
- **An action won’t start** — Release Tab, close chat, check both hands and wait for the last animation to finish. Hover over each item to check remaining portions.

This mod depicts tobacco, alcohol and drug use. Intense motion and color shifts may cause discomfort. Stop if you feel unwell. Loader tests used simulated add-ons. The Vortex file layout was checked against extension 1.0.0. Live Vortex deployment, all ten mods running together and two-PC multiplayer remain unverified. Earlier offline testing found an exit crash both with and without Contraband. Its cause is unknown.

OpenAI Codex generated the code and wrote the mod page text.
