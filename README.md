# Overdue Maintenance

![Overdue Maintenance](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

QoL and bugfix pack for SnowRunner: 31 small mods. Each can be switched off by itself in the game. Your game files are not changed.

## Mods in the pack

**On the map**

![Truck names and the sorted map list, recover all, a map note and the garage button](images/map.png)

- **Recover all:** a button that recovers every truck on the map to the garage for their recovery costs, after asking.
- **Garage button:** go into the garage from the map. The same key while driving opens this map's garage without moving the truck.
- **Truck names:** name a truck. The name shows on the map, the HUD, in the garage and in storage, beside the model or in
  place of it.
- **Map notes:** leave a note on a spot. Notes stay in their own file and never touch the save.
- **Task briefs:** lists tasks you haven't activated yet, so you can read them first.
- **Better mission info:** contracts and tasks show each cargo's slots and mass, and the pickup places you've found.
- **Map list order:** the garage first, then trucks by name, then trailers by name.
- **Truck status:** a damaged truck's condition as a percentage when you hover over it.
- **Truck contents:** a truck's and its trailer's cargo when you hover over it.
- **Map rotation:** turning the map with the right mouse button is much less sensitive.

**While driving**

![The compass and inclinometer, a damage popup and letting the winch out](images/driving.png)

- **Compass:** beside the fuel panel or anywhere on the screen, turned by the camera or the truck. Its size goes up to 200%.
- **Inclinometer:** two dials beside the compass or anywhere on the screen, with how steeply the truck points up or down and how far it
  leans, in degrees. The number is yellow from 30, orange from 35 and red from 40. Its size goes up to 200%.
- **V menu keys:** direct keys for the V menu's actions, and for getting in and out of the crane. Each works only when the menu would offer
  it.
- **Winch let out:** let the winch's rope out slowly, to lower a truck down a steep hill under control.
- **Hide winch circle:** hides the green circle on the ground that shows the winch's reach. Off by default.
- **Trucks through gates:** when you take a gate or tunnel to another map, it asks to bring your other trucks parked within 25 m of it. Their
  trailers and cargo come too. Winches between them come off. Single player only.
- **Save now:** a key that saves the game on the spot.
- **Damage popups:** the damage number is coloured by how big it is, and 1 to 2 point hits don't show.
- **Unchained Camera:** the mouse turns the driving camera smoothly and in every direction at once, in the cab and outside. The game's own
  camera lags behind the mouse and turns one way at a time. Mouse speed can be set for the cab and outside. As an option, the cab view goes
  back to straight ahead while you drive.
- **Photo mode keeps its settings:** and has a wider zoom. Its reset button restores the game's.

**On foot**

![Getting out of a truck, walking around it and getting back in](images/walking.gif)

- **Walk Around:** get out of the truck and walk around in first person. There is no character model. Trucks, buildings and rocks are solid,
  steep slopes can't be climbed and deep water stops you. Stand by the cab of any truck you've unlocked to get in. The truck you left stays
  where it is, with the handbrake on. You can jump, and set the field of view from 60 to 120 degrees. You can't winch, repair or load
  cargo on foot. Buildings and rocks are only solid within about 10 m of a truck.

**Controller**

![The list of controls, with a preset based on one of the game's control schemes](images/controls.png)

- **Controller buttons:** choose your own button for each driving, truck, winch, crane and addon control. It can be one button, or two
  pressed together. Keep several sets as presets, each based on one of the game's control schemes. Off by default: turn on Custom buttons in
  Settings > Controller, then open Change buttons. The map, garage, shops and photo mode keep the game's buttons.

**Garage and shops**

![Search in the truck and trailer shops, and the trailer filters](images/shops.png)

- **Shop search:** a search box in the truck shop, the trailer shop and truck storage. The trailer shop also has filters.
- **Saddle swap:** Change saddle, next to Attach trailer in the V menu, switches between the saddles that fit the truck. Its key works
  anywhere (P). The trailer store puts the right one on by itself. Both have an option. Saddles are free.

**Fixes and balance**
- **Speedometer fix:** the needle in the cab shows the right speed. On 75 of the game's trucks it's wrong, by 20 km/h or more on half of them,
  often because the dial is in mph. Works with Gearbox Overhaul. Takes a restart to change.
  Gauges Overhaul 1.2 has the same fix. With both installed that one does it, and this option is grayed out.
- **Excluded addons fix:** the game no longer offers trailers and addons that its designers ruled out for a truck.
- **Fair damage:** wheel hits scale with mass and impact, and roots stop counting as boulders.
- **No visual damage:** hits leave no dents, scrapes or broken lights. Trucks still take damage. Marks a truck already has stay until it's
  repaired in the garage. Off by default.
- **JAT tyres at rank 7:** in place of open from the start.
- **Hard mode trailer fuel:** on hard mode, a fuel trailer you deliver for a job must be at least 80% full. Originally the game asks
  for 10%.
- **Logging guide:** a codex page on logs and log loads, under cargo operations.

## Requirements

- SnowRunner on PC, Steam or Epic. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has a switch and the keys for each mod. While you play, they're in Settings > MODS. The three
   options that need a restart are greyed out there.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one, also over SnowRunner QoL mods (the old name). Your settings, truck names and
notes are kept.

If you had Walk Around as a mod of its own, its settings are kept too. You can delete `scripts\walk_around.asi`, `scripts\walk_around.modinfo.json`
and `scripts\walk_around.banner.png`: they aren't needed any more.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

To uninstall, delete `scripts\srloader.asi`, `scripts\sr_winch_circle.asi`, `scripts\sr_walk_around.asi`, `scripts\sr_mouse.asi` and `scripts\srmods`. If you use other Sideloader mods, switch these off in MODS instead.

## Keys

All of them can be changed in MODS, in the main menu or the in-game Settings. Controller buttons (Xbox names) are pressed together: hold the first, press the second.

To change one, pick the key's row, go to its controller side with right, press A and then the new button. For two together, hold the first and
press the second. A button on its own stops doing what the game uses it for while you drive. Hold left on the row for the original or right
for none.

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
| Change the saddle | P | none |
| Pack or unpack cargo | I | D-pad right + RB |
| Unload cargo on and off | O | none |
| Repair | K | D-pad right + X |
| Refuel | N | D-pad right + B |
| Crane on or off | = | D-pad right + LB |
| Restore the crane | End | D-pad right + left stick press |
| Recover | ] | none |
| Change truck | ` | none |
| Suspension mode | ; | none |
| Strap or unstrap trucks on a carrier | ' | none |
| Flare beacon on or off | [ | none |

**On foot**

| What | Keyboard and mouse | Controller |
|---|---|---|
| Get out | Numpad 9 | D-pad left + left stick press |
| Get in by a cab | Numpad 9 | Y |
| Go back to the truck you left | Hold Numpad 9 | Hold Y |
| Walk | The driving keys | Left stick |
| Look around | Mouse | Right stick |
| Jump | Space | A |
| Sprint | Hold Ctrl | Left stick press, until you stand still |
| Show the cursor | Hold Shift | none |

On foot, the other controller buttons do nothing but open the map and the pause menu. On a PlayStation controller, D-pad left is the game's
engine button, so getting out has no button at first. Choose one in MODS.

On a controller, the crane uses every button, so leave it with B. Restoring it works while driving.

In the shops on a controller, the left stick opens the search. In the trailer shop, the right stick opens the filters.

## Languages

The pack follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **The game's Mod Browser says it failed to install the mod:** it can't install this kind of mod. Unsubscribe on mod.io and install it by hand.
- **A mod is missing:** the message at startup says why. After a game update, some may need an update too.

Report problems in Issues and attach `srloader.log` from `Documents\My Games\SnowRunner`, and `sr_mouse.log` if it's about the camera.

## My other mods

- [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul): real gear shifters
- [Gauges Overhaul](https://github.com/skoinks/exterior-gauges): the truck's own dials in the outside view
- [Weather and Effects Overhaul](https://github.com/skoinks/weather-effects-overhaul): weather, wipers, smoke, mud and headlights
- [Immersive Minimap and GPS](https://github.com/skoinks/immersive-minimap-and-gps): a minimap in the corner and a GPS on the dash
- [Paint Shop Overhaul](https://github.com/skoinks/paint-shop-overhaul): paint for addons, rims and trailers
- [Seat and Mirror Adjustment](https://github.com/skoinks/seat-and-mirror-adjustment): move the driver's seat and turn the mirrors
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.

Not affiliated with Saber Interactive or Focus Entertainment.
