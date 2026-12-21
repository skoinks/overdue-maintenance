# Overdue Maintenance

![Overdue Maintenance](images/banner.png)

QoL and bugfix pack for SnowRunner: 23 small mods for things the game should have had by now. Each one can be switched off by
itself in the game. Your game files are not changed.

It was called SnowRunner QoL mods up to version 1.7.

## What's in it

**On the map**
- **Recover all:** a button that recovers every truck on the map to the garage for their recovery costs, after asking.
- **Garage button:** go into the garage from the map. The same key while driving opens this map's garage without moving the truck.
- **Truck names:** name a truck. The name shows on the map, the HUD, in the garage and in storage.
- **Map notes:** leave a note on a spot. Notes stay in their own file and never touch the save.
- **Task briefs:** lists tasks you haven't activated yet, so you can read them first.
- **Better mission info:** contracts and tasks show each cargo's slots and mass, and the pickup places you've found.
- **Map list order:** the garage first, then trucks by name, then trailers by name.
- **Truck status:** a damaged truck's condition as a percentage when you hover over it.
- **Truck contents:** a truck's and its trailer's cargo when you hover over it.
- **Map rotation:** turning the map with the right mouse button is much less sensitive.

**While driving**
- **Compass:** beside the fuel panel or anywhere on the screen, turned by the camera or the truck.
- **V menu keys:** direct keys for the V menu's actions. Each works only when the menu would offer it.
- **Winch let out:** let the winch's rope out slowly, to lower a truck down a steep hill under control.
- **Save now:** a key that saves the game on the spot.
- **Damage popups:** the damage number is coloured by how big it is, and 1 to 2 point hits don't show.
- **Photo mode keeps its settings:** and has a wider zoom. Its reset button restores the game's.

**Garage and shops**
- **Shop search:** a search box in the truck shop, the trailer shop and truck storage.
- **Saddle swap:** swaps the truck's saddle when a trailer needs a different one. Saddles are free.

**Fixes and rules**
- **Excluded addons fix:** the game no longer offers trailers and addons that its designers ruled out for a truck.
- **Fair damage:** wheel hits scale with mass and impact, and roots stop counting as boulders.
- **JAT tyres at rank 7:** in place of open from the start.
- **Hard mode trailer fuel:** on hard mode, a fuel trailer you deliver for a job must be at least 80% full. The game asks for 10%.
- **Logging guide:** a codex page on logs and log loads, under cargo operations.

## What you need

- SnowRunner on PC. It's made for and tested on the Steam version.
- **Ultimate ASI Loader**, 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`, next to `SnowRunner.exe`. Many mod setups already
  have it. If yours doesn't, get it from https://github.com/ThirteenAG/Ultimate-ASI-Loader

Sideloader, the mod loader, is already in the zip.

## Install

1. Close the game.
2. Download the newest zip from the Releases page, on the right.
3. Copy the `scripts` folder from the zip into `SnowRunner\Sources\Bin`. You should have `Sources\Bin\scripts\srloader.asi` and a
   `Sources\Bin\scripts\srmods` folder next to it.
4. Start the game. The main menu has a **MODS** entry, where each mod can be switched off and its keys changed.

To update, copy the new `scripts` folder over the old one. This works over the old SnowRunner QoL mods too. Your settings, truck
names and notes are kept.

To remove it, delete `scripts\srloader.asi` and the `scripts\srmods` folder. If you have other mods for Sideloader, switch these off
in the MODS screen instead.

## Keys

All of them can be changed in the MODS screen, for the keyboard and for a controller. The controller buttons are pressed together:
hold the first and press the second. Names are for an Xbox controller.

**On the map**

| What | Keyboard | Controller |
|---|---|---|
| Go to the garage | J | Menu + X |
| Recover all trucks | L | Menu + Y |
| Name a truck | R | Menu + RB |
| Add or change a note | N | Menu + LB |

**While driving**

| What | Keyboard | Controller |
|---|---|---|
| Open this map's garage | J | none |
| Let the winch out (hold) | T | D-pad right + Y |
| Save the game | F5 | D-pad right + right stick press |
| Attach or detach the trailer | Y | D-pad right + A |
| Pack or unpack cargo | I | D-pad right + RB |
| Unload cargo on and off | O | none |
| Repair | K | D-pad right + X |
| Refuel | N | D-pad right + B |
| Recover | ] | none |
| Change truck | ` | none |
| Suspension mode | ; | none |
| Strap or unstrap trucks on a carrier | ' | none |
| Flare beacon on or off | [ | none |

In the shops, press the left stick to search. In the trailer shop, press the right stick for the filters: D-pad to move, A to tick,
B to leave.

For typing, a controller gets letters to pick from: A types, X deletes, Y is a space, LB is a capital, Menu is done and B cancels.

## If something's wrong

- **No MODS entry in the menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in `Sources\Bin\scripts`.
- **A mod is missing:** the message at startup says why. The rest still load.
- **After a game update:** a mod may switch itself off until it's updated.

The log is `Documents\My Games\SnowRunner\srloader.log`. Please attach it when you report a problem in Issues.

## More mods

- **Gearbox Overhaul**, real gear shifters: https://github.com/skoinks/gearbox-overhaul
- **Sideloader**, the mod loader by itself: https://github.com/skoinks/sideloader

## Source and terms

This repo has the downloads and the bug reports, not the source code.

Overdue Maintenance is free to use. Please don't reupload or modify it. Link here instead.

It's a fan project. It isn't made or endorsed by Saber Interactive or Focus Entertainment.
