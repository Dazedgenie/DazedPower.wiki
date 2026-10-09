# Controllers and the monitor

The **charge controller** is the heart of a system. Every array, bank, source and transformer is cabled back to it. To the game it's a generator, so it powers everything in the game's generator range around it. Unlike a generator it's silent and burns nothing.

## The two controllers

| Controller | Parts it manages | Panel harvest | Monitor |
|---|---|---|---|
| **Makeshift Charge Controller** | 8 | normal | TYPE 3 charge board |
| **Workshop Charge Controller** | 24 | 10% more from the same panels | TYPE 7 MPPT charge board |

The controller itself doesn't count toward its limit. Arrays, banks, transformers, power sources and Dazed Plumbing machines each take a slot. A **Wall Power Gauge**, **Battery Charger Bench**, **Electric Fence**, **Room Cooler** and **Electric Space Heater** take none. When it's full, connecting another part says "This controller manages at most 8 parts". No system can hold more than 96 parts in all.

The Workshop controller is built from a Makeshift one. See [Tiers and recipes](Tiers-and-recipes).

## The controller menu

Right-click the controller, **Dazed Power**:

| Row | What it does |
|---|---|
| **Info** | The controller's figures and what's wired to it |
| **System monitor** | Opens the charge board |
| **Show power coverage** | Draws the system's reach on your floor (see below) |
| **Wire up the building** / **Choose buildings...** / **Unwire the buildings** | See [Wiring and buildings](Wiring-and-buildings#wired-buildings) |
| **Switch on** / **Switch off** | The main switch |
| **Reset the breaker** | Shown instead of the switch after a trip |
| **Load Priority** | Shown once machines are wired to it (see below) |
| **Start an equalisation charge** | Shown when a bank can gain from it. See [Batteries and banks](Batteries-and-banks#equalising) |
| **Run cable from here**, **Cut a cable** | See [Wiring and buildings](Wiring-and-buildings) |
| **Pick up** | Only while it's switched off |

A running controller can't be picked up: "Switch it off first".

## Show power coverage

**Show power coverage** shades the system's reach on the floor you're standing on. Green is supplying power, amber has none. Lights and appliances in reach glow green when switched on and white when switched off. It includes transformer circles and wired buildings. Press **Esc** or use **Hide power coverage** to hide it. It works from a transformer too.

## The charge board

**System monitor** opens the analog charge board. Everything is on one face. Drag it to move it; the X closes it.

- **Status lamps** along the top: **BOOT** (starting up), **SOURCE** (something is feeding it), **CHARGE** (the batteries are charging), **LOAD** (something is drawing), **EQUAL** (equalising), **FAULT** (breaker tripped).
- **SOURCES IN** and **LOAD OUT** dials: what comes in from every source, and what goes out. Their scales grow to fit.
- **NET** on number wheels: in minus out.
- **The battery column**: the charge, with the floor as a red line.
- **BANK**: one tile per cell, with its charge. An amber lamp is a worn cell. Below it, how much an equalisation charge put in today.
- **RECEIVED TODAY**: today's history on chart paper.
- **SOURCES IN** list: each source, its kind and grade, its state and its watts. Scroll with the mouse wheel when there are many.
- **CIRCUITS**: each kind of light and appliance drawing power, with the **TOTAL**. Fridges and freezers are starred: their compressors are always on. A red line under the total says why nothing is drawing: **LOW BATT** (the low-voltage disconnect), **STARTING UP** or **OFFLINE**.
- **MAIN ISOLATOR**: the big red switch. Up is on, down is off. The line under it shows a breaker trip.
- **The generator card** (below).

### The generator card

Propane and petrol generators cabled to the controller show on its card, up to four at a time. Use **<** and **>** to page between them.

- **MASTER**: the master auto switch. Off holds every generator's auto start.
- **AUTO**: this generator's own auto. Makeshift engines have none: "A Makeshift generator has no standby controller: set it ON or OFF."
- **ON**: run it now.
- **START BELOW** and **STOP ABOVE**: the battery levels auto starts and stops at, set with **-** and **+** in steps of 5%.
- Each generator shows its state (**RUNNING**, **STANDBY**, **OFF**, **NO FUEL**, **FAULT**, **COLD**, **INDOORS**), its fuel and tank, its burn, the hours left, its condition and what it made today.

The levels are kept on the controller and apply to every generator on it:

| Level | Default | Range |
|---|---|---|
| **START BELOW** | 10 points over the bank's reconnect level (45% for Makeshift, 35% for Salvaged and Workshop) | 5 points over the reconnect level, up to 80% |
| **STOP ABOVE** | 90% | at least 10 points over the start, up to 95% |

In the cold the floor climbs the gauge, and the real start level climbs with it, so a generator still starts before the house goes dark.

## Load priority

Machines cabled into the system can be given a priority: Dazed Plumbing's pumps, purifier, fuel pump and well, and the electric fence, room cooler and space heater. Right-click the controller, **Dazed Power** > **Load Priority**, then pick each kind's level.

As the batteries run down:

1. **Low** machines are cut first, 24 points above the floor.
2. **Normal** machines are cut next, 12 points above the floor.
3. **Essential** machines run until the low-voltage disconnect.

A cut level comes back once the charge is 5 points above where it was cut. Lights and appliances in the controller's reach or in wired buildings are not affected: only the low-voltage disconnect cuts them.

Defaults:

| Machine | Default |
|---|---|
| Purifier (Dazed Plumbing) | Essential |
| Hydro pumps (Dazed Dank) | Essential |
| Water pump, drilled well (Dazed Plumbing) | Normal |
| Grow lights (Dazed Dank) | Normal |
| Room Cooler, Electric Fence | Normal |
| Fuel pump (Dazed Plumbing) | Low |
| Drying fans (Dazed Dank) | Low |
| Electric Space Heater | Low |

See [Working with other mods](Working-with-other-mods) for the Dazed Dank rows.

## Wall Power Gauge

Hang a **Wall Power Gauge** on a wall anywhere in the base and cable it to any part of a system. It takes no controller slot.

- Its lamp shows the charge band: dark with no power, then low (under 25%), middle (under 75%) and full.
- Right-click, **Read Gauge**, or click it, to open the system's charge board **read only**: "This is a gauge. Switch the system at its controller."
- Its menu line reads the battery charge and the watts in and out.

If its controller is out of range it says so: "Its controller is too far away to read."

## Info

**Dazed Power** > **Info** on any part opens its card: what it is, what it does (rating, efficiency, tilt, capacity, burn and so on, depending on the part), its condition, what it's wired to and which system it's on. A loose part says "Not wired to anything. Makes nothing."
