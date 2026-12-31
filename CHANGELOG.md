# Changelog

## 1.29

- **New: Unchained Camera.** The mouse turns the driving camera smoothly and in every direction at once, in the cab and outside. Mouse speed can be set for both. As an option, the cab view goes back to straight ahead while you drive.
- **Walk Around:** you can jump, with Space or A on a controller. New option Field of view, 60 to 120 degrees.
- Walk Around: the driver is no longer seen in the truck you left.
- Walk Around: pushing the right stick up looks up. An option turns it over.
- Walk Around: poles, rails and thin walls are solid too, and the "Get in" line is gone.
- The newest loader (Sideloader 1.31).

## 1.28

- New: Walk Around is part of the pack. Get out of the truck and walk, with Numpad 9. If you had it as a mod of its own, its settings are kept.
- Fixed: on 21:9 screens a new map note was beside the mouse, not under it.
- MODS has a tab for each kind of mod instead of one long list, with each mod's keys under its options.
- The newest loader (Sideloader 1.30).

## 1.27

- In the list of controller buttons, High and Low are now High gear and Low gear.
- Small fixes in the translations.
- The newest loader (Sideloader 1.28).

## 1.26

- Installs through Spotter Launcher too. Add Sideloader there as well.
- The newest loader (Sideloader 1.27).

## 1.25

- `srloader.log` says more, which helps with reports: the game's version, the other plugins, the mods that are switched off.
- The newest loader (Sideloader 1.26).

## 1.24

- Fixed: with some ASI loaders the mod didn't start, or only on some starts of the game.
- The newest loader (Sideloader 1.24).

## 1.23

- New: the keys can go on steering wheel buttons too.
- The newest loader (Sideloader 1.23). Weather Effects Overhaul needs it.

## 1.22

- Speedometer fix is grayed out when Gauges Overhaul does the same.
- Speedometer fix: the Freightliner M916A1's needle rests lower when the truck stands still. It showed about 15 mph.

## 1.21

- New: the pack follows the game's language, with 11 translations next to English. They're made by AI, and corrections are welcome.
- New: Speedometer fix. The needle in the cab shows the right speed on 75 of the game's trucks that had it wrong. It can be switched off, from
  the next start of the game.

## 1.19

- New: Trucks through gates. When you take a gate or tunnel to another map, it asks to bring your other trucks parked beside it, with their
  trailers and cargo.
- Saddle swap: Change saddle in the V menu, next to Attach trailer, and a key for it (P). Each has an option, and so does the swap in the
  trailer store.
- Trailer store: the filters clear each time it opens, so the trailer you came with is selected to sell. Filtering or searching selects the
  first trailer in the list.
- The Repair key works with Shared Repair, also with parts on a truck nearby.
- Recover all: no longer takes trucks from the garage's slots, and works with storage that only takes scouts.
- The V menu, garage and saddle keys do nothing while a menu, the map or a cutscene is open.
- A pair of controller buttons no longer blocks its second button in the crane.
- Fixed: the mods didn't load with some versions of `initial.pak` rebuilt by other mods, with the message "not back to back with the entry
  before it". Next Gen Graphics is likely one of them.
- If one mod fails or two clash, the others keep working.
- Truck names and notes can have <, > and &.
- The README has the launch options for Linux and Steam Deck.

## 1.18

- Truck names: Show only the name. A truck you've named shows its name without the model. Off by default.
- Compass and Inclinometer: a size option for each, from 100% to 200%.
- In MODS, a key can have almost any controller button, or two pressed together, B, X, View and the triggers too. The message that the game
  uses a button is gone. On a key's row, hold left for the original button or right for none.
- V menu keys: the Repair key also works when the truck has no repair parts on it but the V menu offers a repair, as other mods can. Not
  tested with Shared Repair yet.
- Fixed: "Game saved" could stay on the screen if you left the map right after saving.

## 1.17

- Controller buttons: choose your own controller buttons, one or two pressed together, and keep them as presets. Each preset is based on one
  of the game's control schemes. Off by default: turn on Custom buttons in Settings > Controller, then open Change buttons.

## 1.16

- Fixed: with another plugin that gives the game its own `initial.pak`, such as Every Log Counts, that plugin's changes were lost, and a save
  that needs them could crash. The mods now go on top of them.
- Fixed: Truck contents was cut off after one line. Each cargo now has a line of its own under the truck's name.

## 1.14

- Fixed: the mods didn't load ("the game's way of opening files wasn't found") with a second ASI loader or another plugin that opens files.
- Hide winch circle: hides the green circle on the ground that shows the winch's reach. The reach and the winch points stay. Off by default.
- No visual damage: new hits leave no dents, scrapes or broken lights. Trucks still take damage. Off by default.

## 1.11

- Inclinometer: two dials beside the compass that show how steeply the truck points up or down and how far it leans. It can go anywhere on
  the screen, or show only one of the two.
- The MODS tab in the in-game Settings also lists the options that need a restart, greyed out. Change them in the main menu.

## 1.10

- A MODS tab in the in-game Settings: change options and keys while you play. MODS in the main menu is still there.
- Moving the compass takes effect right away.
- Photo mode's Wider zoom and the Logging guide's switch need a restart, so they're only in the main menu.

## 1.8

- V menu keys: a key that goes straight into the crane and back out, and one that restores the crane.

## 1.7.1

- New name: Overdue Maintenance. It was SnowRunner QoL mods. The files and your settings carry over.

## 1.6

- Truck storage has a search box.
- The map's truck list has trucks first, then trailers.
- Fixed: the V menu keys left the functions menu on screen.
- Fixed: two compasses after the pause menu.
- Fixed: Winch let out worked in crane mode.

## 1.4

- Fixed: with some modded `initial.pak` files every mod with keys was switched off.
- If you've edited a file in `initial.pak` that a mod also replaces, yours is kept and the rest of the mod still loads.

## 1.3

- Fixed: mods with keys were switched off if you had given Reverse gear its own key in `keymap_mr.sso`.
- `srloader.log` says which release is installed.

## 1.2

- The compass can go anywhere on the screen, and can turn with the truck in place of the camera.

## 1.1

- Controller support for the buttons, keys, search boxes and typing.
- The MODS screen shows each key's controller buttons, and you can change either.
- Recover all has a key.
- Two mods on the same key are marked in the MODS screen.
- A key can be left unset.
