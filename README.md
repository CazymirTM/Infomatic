![Looking at a chest shows its free slots and what is inside](docs/chest.jpg)

# Infomatic

See useful details in **Scrap Mechanic Survival** without opening inventories,
machine menus or other screens. Built on
[SMLoader](https://github.com/CazymirTM/SMLoader). The panels use the game's own fonts, icons,
colours and plates.

> Requires **SMLoader 1.6.2+** · Scrap Mechanic **1.1** (Steam, Windows x64) · Survival

## What it shows

**Navigation.** Day, clock, time until dawn or night, heading, coordinates, speed.

**Inventory and storage.** Look at a chest for its free slots, total amounts and
the contents as grouped icons (4, 8 or 12 kinds). Hold an item to see how many
you carry, how many shots are left, or what a meal gives.

**Combat.** Health of the robot or animal you look at, damage of your last hit
and in total, your own health in numbers on the game's bar, names of your perks.

![A Haybot with its health and the damage dealt](docs/combat.jpg)

**Farming and raids.** Growth, water and fertilizer of crops and growbeds. When a
raid is on its way: countdown, level, expected robots and warnings at 30 and 10
seconds. During it: robots left, and a note that planting is blocked.

![Growth, water and fertilizer of a tomato](docs/crops.jpg)

![A raid on its way: countdown, level and expected robots](docs/raid.jpg)

**Harvesting and production.** Durability of trees, rocks and logs with the hits
they still need, what refining by hand gives, jobs of craftbots and workbenches
with time left, the Refinery Bot's work.

![Jobs of a Craftbot with the time left](docs/craftbot.jpg)

**Vehicles.** A strip above the hotbar while you sit in a seat: speed, gasoline or
batteries, charge, driving time left, trip, top speed, engines and bodies, and
warnings for low fuel, the lift or lying upside down.

![The strip above the hotbar while driving](docs/vehicle.jpg)

## The window (key N)

- **Waypoints:** up to 30 places per world with your own names, 24 of the game's
  beacon icons and eight colours, in the world and on the compass. A message
  tells you when you arrive.
- **Raid calculator:** add crops, or count the farm you stand on, to see the raid
  level and the robots that would come.
- **Statistics:** off until you turn them on. Session and lifetime totals for
  travel, time, robot kills, refined blocks, respawns, crafting output, crops and
  wild plants.
- **Settings:** 51 settings, each with a "?" that explains it. Seven profiles
  (Everything, Essentials, Explorer, Farmer, Fighter, Maker, Driver) and eight
  screen layouts.

![The waypoints page](docs/waypoints.jpg)

![The raid calculator](docs/raid_calculator.jpg)

![The settings page](docs/settings.jpg)

Change the key, or add keys for "show or hide" and "mark this place", in the
pause menu under **MODS > Infomatic**.

## Install

1. Install [SMLoader](https://github.com/CazymirTM/SMLoader/releases) 1.6.2 or newer.
2. Download the Infomatic zip from **Releases**.
3. Copy its `SMLoader` folder into your game folder and let it merge.
4. Load a Survival world.

**Uninstall:** delete `SMLoader\mods\Infomatic.dll`. Settings are in
`SMLoader\data\infomatic`. Waypoints and statistics are stored with your world.

## Good to know

- The enemy estimate is the lowest and highest result of 40 rolls with the game's
  own raid tables. The real raid is rolled when it lands.
- Driving time left is measured from your fuel use while moving, so it needs a few
  seconds of driving first.
- **Co-op hasn't been tested yet.** The host needs Infomatic too: robot health, waypoints,
  statistics and raid details come from the host. Reports are welcome.
- Infomatic only reads the game. It changes no items, damage, crops or raids.
- The window is used with the mouse. N opens it, Esc closes it.
- After a game update the mod may stop working until it's updated (see
  `SMLoader\loader.log`).
- Back up your world before trying any mod.

## Bugs and suggestions

Open an [issue](https://github.com/CazymirTM/Infomatic/issues). Please include your
`SMLoader\loader.log`.

## License

Infomatic is **closed-source freeware**: free to use, but no re-uploads, modified
versions or reverse engineering. See [LICENSE](LICENSE). Please share the link to
this page instead of the zip.

Made with the help of AI (Claude Code for the code and texts). The pictures are real
in-game screenshots.

*Not affiliated with or endorsed by Axolot Games.*
