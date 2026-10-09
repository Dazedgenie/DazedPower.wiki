# Batteries and banks

A battery bank is a rack that holds **car batteries**. Every battery in a rack is one cell. The racks in a system share one charge, and the controller decides how far it may be drawn down.

## The racks

| Rack | Cells | Per cell | Full rack (new cells) | Kept when charging |
|---|---|---|---|---|
| **Makeshift Battery Crate** | 3 | 560 Wh | 1680 Wh | 72% |
| **Makeshift Wall Cells** | 2 | 560 Wh | 1120 Wh | 72% |
| **Salvaged Battery Bank** | 6 | 720 Wh | 4320 Wh | 86% |
| **Salvaged Wall Battery Box** | 3 | 720 Wh | 2160 Wh | 86% |
| **Workshop Battery Cabinet** | 8 | 920 Wh | 7360 Wh | 94% |
| **Workshop Wall Cabinet** | 4 | 920 Wh | 3680 Wh | 94% |

The rack's grade decides what each cell is worth, not the battery. Wall racks hang on a wall and take no floor space. **Bank capacity** in sandbox scales how much every battery stores.

Racks chain: a bank can cable to another bank, so a whole row needs only one cable to the controller. See [Wiring and buildings](Wiring-and-buildings).

The Workshop Battery Cabinet is a solid block. If one ends up somewhere you can't reach with the pick-up cursor, use **Dazed Power** > **Pick up** from its right-click menu.

## Fitting batteries

Right-click the rack, **Dazed Power** > **Batteries**. Drag a car battery from any open inventory onto an empty bay to fit it. Click a filled bay to take that battery back.

- A battery's **condition** is the cell's health. A battery at 55% condition is 55% of a cell.
- A battery brings its **charge** in with it, and leaves holding the rack's charge.
- Picking up a rack puts its batteries on the floor beside it.

## Cold

Lead-acid holds less in the cold. Each rack reads the air where it stands, so a rack in a heated room, or beside a fire, keeps more.

| Grade | Holds at -10 C or colder |
|---|---|
| Makeshift | 42% |
| Salvaged | 55% |
| Workshop | 74% |

Capacity climbs back to full at 15 C. A rack's Info shows what it **Takes charge up to** in this cold.

## The floor and the low-voltage disconnect

Each grade has a **floor**: the charge it can be drawn down to without harm.

| Grade | Floor | Load comes back at |
|---|---|---|
| Makeshift | 30% | 35% or later |
| Salvaged | 15% | 25% or later |
| Workshop | 8% | 25% or later |

A system with mixed grades uses a blend.

When the charge reaches the floor, the controller's **low-voltage disconnect** cuts the load to save the batteries. The lights go out and the charge board shows **LOW BATT** under the circuits list. It reconnects on its own once the batteries hold enough to run what's switched on for at least half an hour, never needing more than 95% of what the bank can take. Switching things off in the dark brings that point down.

The charge on the monitor is against what the bank can take now, cold included, so the floor sits higher on the gauge on a cold night.

Before the disconnect, **load priority** cuts the machines you marked Low, then Normal. See [Controllers and the monitor](Controllers-and-the-monitor#load-priority).

## Deep discharge

A rack under its floor loses capacity for good while it stays there. This only happens when the load can't take it there: flat batteries fitted, or a bank run empty some other way. It wears fastest on cheap racks:

| Grade | Health lost per hour under the floor |
|---|---|
| Makeshift | 2.2% |
| Salvaged | 1% |
| Workshop | 0.35% |

Health never drops below 25% this way. Sandbox **Battery wear** at 0 turns it off.

## Ageing

Every charge cycle wears a cell a little, for good. At default settings a Salvaged cell loses about a third of its capacity over 600 full cycles. Makeshift cells wear 1.6 times as fast and Workshop cells half as fast. A cell never wears below 30% of what it held new.

- In the **Batteries** window a worn cell shows a line under its health bar: the most it can ever recover to.
- On the charge board, a worn cell's lamp is amber.
- The wear travels with the battery. Take it out and put it in another rack, and it's still worn.

When a cell is worn out, swap it for a fresh battery. Sandbox **Battery wear** sets the rate; 0 turns it off.

## Equalising

An **equalisation charge** nurses lost health back into Makeshift and Salvaged cells, using only power that would otherwise go to waste once the batteries are full. Sealed Workshop cells can't be equalised.

Right-click the controller, **Dazed Power** > **Start an equalisation charge**. The row only appears when a rack in the system can gain something. You need to stand near the controller.

- It recovers at most 2% health an hour, and only from spare power. A full trip from 25% health takes days of sunny surplus.
- It can't lift a cell past its wear line. Ageing is permanent.
- The charge board shows how much went into the plates today. **Stop the equalisation charge** ends it.

## Charging loose batteries

Build a **Battery Charger Bench** and cable it to any part of a system. Right-click it, **Dazed Power** > **Charge ...**, to charge a car battery or a small battery you're carrying from the system's racks.

- It charges at 600 W, and 85% of what leaves the racks reaches the battery.
- It only takes charge that sits above the floor.
- It takes no controller slot.

## Charging a car

Park the car within 10 tiles of a wired part. Right-click the car from outside, **Charge car battery from Dazed Power**. The same 85% and the same floor apply.

To go the other way and run the system off a car's engine, see [Making power](Making-power#car-alternator).
