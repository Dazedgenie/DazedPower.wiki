# Sandbox options

All 14 options are on the **Dazed Power** page of the sandbox settings. On a server they're set by the host. The **Dazed Core** page has one more, the **Difficulty preset**, which can set most of them at once (see [Presets](#presets)).

## Power and storage

| Option | Default | Range | What it does |
|---|---|---|---|
| **Array output (%)** | 100 | 10-400 | Scales everything the panels make. 100 is the physical model |
| **Bank capacity (%)** | 100 | 10-400 | Scales how much every battery stores |
| **Simulate appliance load** | On | | Counts what the lights, fridges and ovens in range are drawing. Off: the system only ever charges |

## Wear and weather

| Option | Default | Range | What it does |
|---|---|---|---|
| **Panel weathering (%)** | 100 | 0-300 | How fast snow and dust build up and cut output. 0: neither builds up. Rain washes panels either way |
| **Battery wear (%)** | 100 | 0-400 | How fast charge cycles and running batteries flat wear cells for good. 100 is about 600 full cycles to lose a third of a cell; cheap racks suffer far sooner than sealed ones. 0 turns all battery wear off |
| **Lightning strikes (%)** | 100 | 0-400 | How often a thunderstorm trips an unprotected system's isolator. A grounding rod near the controller stops it. 0 turns lightning off |
| **Hydrogen from Makeshift banks** | On | | A Makeshift bank charged hard in a closed room builds up gas. You're warned first; ignoring it can end in a fire |
| **Cold starts** | On | | Below -5 C at the engine, a propane or petrol generator can fail to start, up to a 60% chance at -25 C. Makeshift engines fail more often, Workshop ones less |

## Wiring

| Option | Default | Range | What it does |
|---|---|---|---|
| **Link radius (tiles)** | 12 | 4-30 | How far a cable between parts can run. Banks chain, so a run of them can lead away from the controller. A transformer's power line runs 2.5 times this far (30 tiles at the default) |
| **Transformer loss (W)** | 25 | 0-500 | What each transformer draws while the system has power, even with nothing switched on |
| **Tiles per Electric Wire** | 4 | 0-20 | How many tiles of cable one Electric Wire covers. Cutting a cable gives half back. 0 makes cables free |
| **Shock when wiring a live system** | On | | Running or cutting a cable while the controller is on can burn the player's hand. The chance grows with the system's load and falls with Electrical skill. Never lethal |

## World and multiplayer

| Option | Default | Range | What it does |
|---|---|---|---|
| **Found solar gear (one house in)** | 15 | 0-500 | On newly explored ground, one house in this many has a solar rig in the yard, and about one storage barn in an eighth as many holds a few spare panels and battery racks. 0: none |
| **Who may pick up solar parts** | Whoever placed it, their safehouse, admins and moderators | 3 choices | Who may pick up placed parts: **Anyone**, **Anyone carrying a screwdriver**, or **Whoever placed it, their safehouse, admins and moderators**. On a server this also decides who may use a rig's controls (see below) |

**Who may pick up solar parts** matters because panels and banks are expensive to build and easy to carry off, and mods that drop the tool requirement for moving furniture would otherwise make every rig free to take. On a server, the same people decide who may switch a controller, run and cut its cables, wire buildings, set load priority, start an equalisation charge and use the generator card. Anyone nearby may still read the monitor, clean panels and repair. A running controller or generator can't be picked up by anyone until it's switched off. In single player there's no ownership.

## Vanilla options that matter

- The game's **generator range** settings decide how far a controller and each transformer reach.
- The game's fridge and food rot settings decide how well a **Room Cooler** keeps food.

## Presets

The **Dazed Core** page of the sandbox settings has a **Difficulty preset**: **Custom (use the options below)**, **Easy**, **Standard**, **Realistic** or **Hardcore**. The default is Custom, which leaves every option as you set it. Any other choice overrides the options below for every Dazed mod at once, whatever their own pages say.

| Option | Easy | Standard | Realistic | Hardcore |
|---|---|---|---|---|
| Array output (%) | 150 | 100 | 80 | 60 |
| Bank capacity (%) | 150 | 100 | 100 | 75 |
| Simulate appliance load | Off | On | On | On |
| Panel weathering (%) | 50 | 100 | 100 | 150 |
| Battery wear (%) | 0 | 100 | 150 | 250 |
| Lightning strikes (%) | 50 | 100 | 100 | 160 |
| Hydrogen from Makeshift banks | Off | On | On | On |
| Cold starts | Off | On | On | On |
| Link radius (tiles) | 16 | 12 | 10 | 8 |
| Transformer loss (W) | 10 | 25 | 25 | 35 |
| Tiles per Electric Wire | 0 (free) | 4 | 3 | 2 |
| Shock when wiring a live system | Off | On | On | On |
| Found solar gear (one house in) | 5 | 15 | 20 | 25 |

Presets leave **Who may pick up solar parts** alone. The Realistic and Hardcore presets also switch on 1993-era panel output (a standard frame gives about 140 W in full sun, a quarter of the usual; Makeshift frames about half that); there is no separate tick box for it. Dazed Plumbing's own options follow the same preset. See [Working with other mods](Working-with-other-mods#dazed-core).
