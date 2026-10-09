# Working with other mods

Dazed Power is one of the Dazed mods. It needs **Dazed Core** and works with the others when they're installed. None of the others is required.

## Dazed Core

**Required.** Mod ID `DazedCore`, loaded before Dazed Power.

Dazed Core holds what the Dazed mods share:

- **Heavy parts**: anything over 30 kg carried as numbered parts. See [Tiers and recipes](Tiers-and-recipes#heavy-parts).
- **The Building Picker** used to wire buildings. See [Wiring and buildings](Wiring-and-buildings#wired-buildings).
- **The Difficulty preset** on its sandbox page, which sets the options of every Dazed mod at once. See [Sandbox options](Sandbox-options#presets).
- **The Dazed Core page in the Mods options**, where Dazed Power adds **Animate windmills**, **Ride pedal generators** and **Almanac button on the sidebar**.
- **The Dazed Mod Suite Guide**: a button at the foot of the left sidebar with a tab for each Dazed mod you have on.
- **The power registry** that lets other mods' machines plug into a Dazed Power system.
- **An Error Magnifier report**, if you run the Error Magnifier mod.

## Dazed Plumbing

Mod ID `DazedPlumbing`. It can load before or after Dazed Power.

**Fuel and water lines.** Right-click a Dazed Power machine, **Fuel line** / **Pipe to:** a tank (the menu is Dazed Plumbing's):

- A **propane generator** burns straight from a piped propane tank, then its own tank, then any hooked-up bottle. It draws exactly what it burns, even across a long time skip.
- A **petrol generator** burns from a piped gas tank the same way.
- A **steam engine** has its boiler topped up from a piped water tank.

Dazed Plumbing's **biogas digester** makes propane for a piped tank, which a propane generator can then burn.

**Wired machines.** These Dazed Plumbing machines can be cabled to a Dazed Power controller or a transformer. They draw from the system while they work and show on the circuits list:

| Machine | Draw while working | Circuits label | Default priority |
|---|---|---|---|
| Electric water pump | 400 W | WATER PUMP | Normal |
| Purifier | 150 W | PURIFIER | Essential |
| Electric fuel pump | 200 W | Fuel pump | Low |
| Drilled well | 400 W | WELL | Normal |

The electric fuel pump and the drilled well run only when wired to a powered Dazed Power controller. Each takes a controller slot. Set their priority under **Load Priority** on the controller. See [Controllers and the monitor](Controllers-and-the-monitor#load-priority).

**Presets.** Dazed Plumbing's wrench, water main reach and water main flow options follow the Dazed Core preset too.

## Dazed Dank

Mod ID `DazedDank`.

Dazed Dank's grow lamps, pumps and grow room panels need power on their square. A Dazed Power controller counts as a generator to the game, so anything inside its reach, a transformer's reach or a wired building has power. Their draw shows on the charge board like any appliance.

Dazed Power already has default load priorities for Dazed Dank's machines: hydro pumps **Essential**, grow lights **Normal** and drying fans **Low**. They take effect once Dazed Dank registers those machines with Dazed Core; that's planned. See [Planned features](Planned-features).

## Dazed Climate

With **Dazed Climate**:

- The **Electric Space Heater** warms the room it stands in, and the **Room Cooler** chills its room's air.
- Battery racks and gas engines read the real temperature of the room they stand in, so a heated battery room keeps more charge and an engine starts more easily.
- The outdoor temperature Dazed Power uses comes from Dazed Climate.

## Off-Grid

Dazed Power grew out of **Off-Grid: Solar Power** by cakcan and the Dazed add-on **Off-Grid: More Power**. Every name is new, so a world saved with Off-Grid doesn't carry over to Dazed Power. Don't run Off-Grid and Dazed Power together.

## LG Extended Electricity

LG Extended Electricity's **Mod sets generator range** and **Mod sets generator vertical range** options shrink a Dazed Power controller's reach to the tiles beside it. Dazed Power registers its controllers with LG Extended Electricity so it doesn't treat them as petrol generators, but the range takeover still applies.

When this happens, the controller's **Info** says so, and the console has a `DazedPower: WARNING -- LG Extended Electricity still restricts controller reach.` line. Turn both options off in the sandbox settings, then restart the server or reload your single-player save. Changing the options alone doesn't restore the range.
