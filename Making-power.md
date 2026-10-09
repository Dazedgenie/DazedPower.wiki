# Making power

Every power source wires to a charge controller and feeds its batteries. A source can cable straight to the controller, or chain to another source of the same kind that already is. The monitor's **SOURCES IN** list shows each one and what it makes now. See [Controllers and the monitor](Controllers-and-the-monitor).

Right-click any part, **Dazed Power** > **Info**, for its own figures: rating, condition, what it makes now and what it's wired to.

| Source | Needs | Works at night | Notes |
|---|---|---|---|
| Solar arrays | Open sky | No | Snow, dust and wear cut it |
| Windmills | Open air and wind | Yes | Storms damage the cheaper ones |
| Pedal generator | A rider | Yes | Costs Fatigue |
| Micro-Hydro Wheel | Water beside it | Yes | Steady, slowed by ice |
| Steam engine | Wood and water, open sky | Yes | Takes time to raise steam |
| Propane and petrol generators | Fuel | Yes | Loud, fumes under a roof |
| Car alternator | A parked car with its engine running | Yes | Up to 500 W |

## Solar arrays

An array stands on one square and faces east, south, west or north. South gives the most. It needs open sky: an array under a roof stays wired in but makes nothing, and its Info says so.

### Grades

What a frame makes in full sun (1000 W/m² on the glass), before the controller's and the weather's losses:

| Array | Full sun | Dust builds | Weather wear | Heat loss |
|---|---|---|---|---|
| **Makeshift Solar Array** | about 350 W | 1.6x | 1.7x | most |
| **Salvaged Solar Array** | about 575 W | 1x | 1x | middle |
| **Workshop Solar Array** | about 1160 W | 0.7x | 0.5x | least |

Real output follows the sun across the day and the seasons, the clouds and the temperature: hot cells make a little less. **Array output** in sandbox scales everything the panels make. The **Realistic** and **Hardcore** presets swap in 1993 panels: about 140 W in full sun for a Salvaged frame, about half that for Makeshift and a little more for Workshop. See [Sandbox options](Sandbox-options).

### Tracking arrays

A tracking array turns to follow the sun through the day: east in the morning, south at midday, west in the afternoon. You see the frame turn.

| Tracker | Extra energy over the same array standing still |
|---|---|
| **Makeshift Tracking Array** | about 8% |
| **Salvaged Tracking Array** | about 12% |
| **Workshop Tracking Array** | about 15%, and it tips itself to shed snow faster |

Each tracker is built from an array of its grade.

### Large solar arrays

A **Large Solar Array** is four arrays of one grade on a welded 2x2 frame. It covers 2x2 squares, takes one cable for the lot and makes four times one array. It must stand in the open with nothing overhead. It's heavy and comes apart into parts to carry. Right-click any of its four squares to reach its menu.

### Snow, dust and wear

- **Snow** settles on the glass and cuts output; a fully covered panel makes nothing. Right-click, **Dazed Power** > **Sweep the snow off**. **Panel weathering** in sandbox sets how fast it settles.
- **Dust** builds up and cuts up to 40% at its worst. Rain washes panels. To clean by hand: **Clean the panels**, with a rag and some water. **Panel weathering** in sandbox sets how fast it builds.
- **Condition** falls with the weather. A worn frame makes less: at 0 condition it still makes a quarter. At 35 or less it shows cracked. **Repair the frame** needs electronics scrap, screws and a screwdriver, and adds 30 condition each time.

## Windmills

A windmill makes power day and night whenever the wind blows. Power grows with the cube of the wind speed: double the wind gives eight times the power. A windmill needs to stand outdoors; indoors it makes nothing.

| Windmill | Rated | Starts turning at | Rotor height | Storms |
|---|---|---|---|---|
| **Makeshift Windmill** | 150 W | 3.5 m/s | 4 m | Damaged over 14 m/s |
| **Salvaged Windmill** | 600 W | 3.0 m/s | 6 m | Damaged over 20 m/s |
| **Workshop Wind Turbine** | 1800 W | 2.5 m/s | 9 m | Furls at 18 m/s and rides it out |

In a fresh breeze (36 km/h weather wind) at ground level, they make roughly 100 W, 460 W and 1570 W. In a gentle breeze (18 km/h), about an eighth of that.

- **Facing.** The Makeshift windmill has no tail fin: it faces the way you set it down. Right-click, **Turn the rotor to face** to point it where the wind usually comes from. A weather vane tells you which way that is (see [Reading the weather](Reading-the-weather)). The Salvaged and Workshop ones turn to face the wind on their own.
- **Height.** The rotor sits lower than the 10 m the weather wind is measured at, so it sees less wind. Placing it on a higher floor raises it.
- **Wear.** Bearings wear while the rotor turns: twice as fast for Makeshift, half as fast for Workshop. Overspeeding in a storm does real damage to the Makeshift and Salvaged ones.
- **Furling.** Past 18 m/s the Workshop turbine turns edge-on to the wind and makes about a fifth of its rating until the storm passes.

Windmills spin on your screen, faster in stronger wind. Untick **Animate windmills** on the Dazed Core page of the Mods options to turn that off.

## Pedal generators

A pedal generator makes power while someone rides it. It needs no sun, wind or water, so it works at 3 AM in a blizzard, indoors.

Right-click, **Dazed Power** > **Pedal**. You sit on the saddle and pedal. Untick **Ride pedal generators** on the Dazed Core page of the Mods options to pedal from beside it instead.

What you put in depends on your **Fitness**: from 50 W at Fitness 0 to 150 W at Fitness 10. The machine and its gearing decide how much of that reaches the wire:

| Machine | Share that reaches the wire |
|---|---|
| **Makeshift Pedal Generator** | 60% |
| **Salvaged Pedal Generator** | 85% |
| **Workshop Pedal Generator** | 100% |

| Gear kit | Power | Fatigue |
|---|---|---|
| **Low-Ratio Gear Kit** | x0.75 | x0.75 |
| **Standard Gear Kit** (fitted when built) | x1 | x1 |
| **Racing Gear Kit** | x1.35 | x1.45 |

Fit a kit with **Install ... Gear Kit** from the generator's menu. Pedalling costs about 15 points of Fatigue an hour on standard gearing. You can't start when you're too exhausted ("Too exhausted to pedal").

## Micro-Hydro Wheel

Set the **Micro-Hydro Wheel** at the edge of a river, stream or lake: there must be water on its square or a square next to it. It gives a steady **350 W** at full condition, in any weather.

- Below 0 C it slows to 70%, and below -5 C to 30%, as ice forms.
- Rain adds a little: +15%.
- Its condition wears slowly while it turns, and at 35 condition or less it stops. Right-click it, **Dazed Power** > **Repair it**: electronics scrap, screws and a screwdriver add 30 condition each time.

## Steam engines

A boiler burns fuel and boils water to drive an engine. It has to be fed, it takes time to raise steam, and it needs open sky to draw its fire and clear its smoke. A boiler under a roof won't light.

| Engine | Rated | Firebox | Boiler | Raising steam | Heard from |
|---|---|---|---|---|---|
| **Makeshift Steam Engine** | 400 W | 12 fire-h | 40 L | 45 min | 22 tiles |
| **Salvaged Steam Engine** | 900 W | 18 fire-h | 80 L | 1 h | 16 tiles |
| **Workshop Steam Plant** | 2000 W | 24 fire-h | 120 L | 1 h 15 min | 10 tiles |

**Fuel** is counted in fire-hours, the way a campfire burns it: a log is 6, a plank 2, and charcoal twice its weight in wood. Right-click, **Add fuel**: you can add **All the wood that fits** or pick by type. A log gives roughly 1.5 kWh in the Makeshift engine, 2.3 kWh in the Salvaged and 3.4 kWh in the Workshop plant.

**Water**: **Pour in water** from a bottle, pot or bucket. At full output the Makeshift engine boils off about 7 L an hour and the Salvaged about 12.5 L. The Workshop plant has a condenser and uses only about 3 L an hour.

**Running it**: **Light the fire** (needs matches or a lighter) and **Damp down the fire** to stop. The Makeshift engine burns flat out whatever the batteries need. The Salvaged and Workshop engines have a governor: when the batteries are full they ease the fire down to what the house is using.

- **Never let it run dry.** Firing an empty boiler costs 30 condition an hour.
- A hot boiler can't be picked up: put the fire out and let it cool first. It takes about 3 hours to go cold.

With Dazed Plumbing, a boiler can be piped to a water tank and topped up from it. See [Working with other mods](Working-with-other-mods#dazed-plumbing).

## Propane and petrol generators

Gas generators make power from fuel when the batteries need it. They are loud and they burn fuel even with no load.

### Propane

| Generator | Rated | Built-in tank | Tank ports | Auto start | Heard from |
|---|---|---|---|---|---|
| **Makeshift Propane Generator** | 800 W | 4 kg | 1 | No, pull-cord | 24 tiles |
| **Salvaged Standby Generator** | 2000 W | 9 kg | 1 | Yes | 18 tiles |
| **Workshop Standby Generator** | 3500 W | 18 kg | 2 | Yes | 12 tiles |

Fill its own tank from a propane tank (**Fill its tank**), or hook a propane tank to a port (**Hook up a propane tank**). A full vanilla propane tank holds 9 kg. It burns from the hooked-up tanks first, then its own tank.

At full output they burn about 0.48, 0.91 and 1.29 kg an hour. With no load at all they still burn 35%, 30% and 25% of that.

### Petrol

| Generator | Rated | Built-in tank | Auto start | Heard from |
|---|---|---|---|---|
| **Makeshift Petrol Generator** | 800 W | 10 L | No, pull-cord | 32 tiles |
| **Salvaged Petrol Generator** | 2000 W | 20 L | Yes | 26 tiles |
| **Workshop Petrol Generator** | 3500 W | 40 L | Yes | 20 tiles |

Fill it from a petrol can (**Fill its tank**). At full output they burn about 0.75, 1.4 and 2 L an hour, and with no load 35%, 30% and 25% of that.

### Starting and stopping

- **Makeshift** engines are pull-cord: **Pull-start** to run, **Switch off** to stop. They have no auto mode.
- **Salvaged** and **Workshop** engines have **Start**, **Switch off** and **Set to auto**. On auto they start when the batteries fall to a set level and stop when they're charged. The levels are set on the controller's charge board. See [Controllers and the monitor](Controllers-and-the-monitor#the-generator-card).

### Condition, cold and fumes

- A worn engine makes less. At 35 condition or less it shows **FAULT**. Below 40 condition its fittings leak gas while it runs, and leaking gas can catch fire. **Repair it** needs electronics scrap, screws and a screwdriver, and adds 30 condition.
- **Cold starts.** Below -5 C at the engine a start can fail, up to a 60% chance at -25 C. Makeshift engines fail more often and Workshop ones less. On auto it tries again an hour later. Sandbox **Cold starts**.
- **Fumes.** A generator running under a roof poisons the building, like a vanilla generator. Run it outdoors.
- A running generator can't be picked up. Switch it off first.

With Dazed Plumbing, a propane or petrol generator can burn straight from a piped tank. See [Working with other mods](Working-with-other-mods#dazed-plumbing).

## Car alternator

Park a car within 10 tiles of a wired part, right-click the car from outside, **Hook alternator to Dazed Power**. While its engine runs it feeds the system: up to **500 W**, less with a worn engine, nothing below 10% engine condition. It unhooks itself if the car drives off. **Unhook alternator** stops it.

## Generator Amplifier

The **Generator Amplifier** is a rare loot-only part. Fit one to an array, pedal generator, windmill, steam engine or gas generator: **Fit generator amplifier** (needs a screwdriver).

- **+50%** power, but the machine wears **twice as fast**. Fuel use doesn't change.
- An amplified machine whines while it works, and zombies hear it 12 tiles away.
- Below 50 condition it can spark and start a fire. Repair it or take the amplifier off.

**Remove generator amplifier** gives it back.
