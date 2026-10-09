# Wiring and buildings

Parts join a system with cables. A cable is a straight run between two parts; you don't see it in the world, but each end's menu lists it.

## Running a cable

1. Right-click the loose part, **Dazed Power** > **Run cable from here**.
2. Right-click a part that's already in a system (or the controller), **Dazed Power** > **Connect** (it names the loose part).

**Cancel the cable** drops the loose end. To remove a cable, right-click either end, **Dazed Power** > **Cut a cable**, and pick it from the list. Each row says where the other end is.

Switch the controller off first (see [Shocks](#shocks)).

## What connects to what

| Part | Can cable to |
|---|---|
| Solar array | The controller, or another array |
| Battery bank | The controller, or another bank |
| Power source (pedal, windmill, steam, propane, petrol, water wheel) | The controller, or another source of the same kind |
| Transformer | The controller, or another transformer |
| Dazed Plumbing pump, purifier, fuel pump or well | The controller or a transformer |
| Wall Power Gauge, Battery Charger Bench, Electric Fence, Room Cooler, Electric Space Heater | Any wired part |

An array never cables to a bank: the controller sits between them. Nothing can cable to a gauge, bench or appliance. The windsock, weather vane and grounding rod are never wired.

## Length and cost

| | Default | Sandbox option |
|---|---|---|
| Longest cable between parts | 12 tiles | **Link radius (tiles)** |
| Longest line to or from a transformer | 30 tiles | 2.5 times **Link radius (tiles)** |
| Electric Wire per cable | 1 per 4 tiles, at least 1 | **Tiles per Electric Wire** |

The tooltip on **Connect** shows the cost and how much wire you carry. "Too far for one run of cable" means the parts are out of reach. A 6-tile cable at the default costs 2 wire.

**Cutting** a cable gives back half of what it cost, rounded down. Cables on found rigs, or run while cables were free, give nothing back. Running a cable trains Electrical: one point of experience per wire it uses.

Set **Tiles per Electric Wire** to 0 to make cables free.

## Shocks

Running or cutting a cable while the system is live can burn your hand. A system is live while its controller is switched on, not tripped, and has power.

- The chance starts at 8% on a live system carrying nothing, and grows by 12% for every kW it carries (load or generation, whichever is larger), up to 45%.
- Each Electrical level takes 8% of that risk off, down to a fifth of it at best.
- A shock burns one hand and adds pain. It's never lethal, and it does nothing if your health is already under 25.

"Zapped! The system was live. Switch the controller off before wiring." Switching the controller off first makes wiring safe. Sandbox **Shock when wiring a live system** turns shocks off.

## Transformers

A **Transformer** carries the controller's power across town.

- Cable it to the controller, or to another transformer, up to 30 tiles away. A chain of transformers can run a long way.
- While the system has power, each transformer lights everything around it as far as the controller itself reaches.
- Each powered transformer draws **25 W** doing nothing (sandbox **Transformer loss (W)**), so a sprawling grid costs something to keep running. The circuits list shows it as **TRANSFORMERS**.
- It takes a controller slot.
- It can wire buildings of its own (below). Connect it to the controller first: "Connect this transformer to the controller first."

## Wired buildings

A controller or transformer can power whole buildings, every floor, as if the town supply were still on. Whatever runs in there draws on the batteries.

- **Wire up the building**: powers the building the part stands in or next to. Power can reach a few tiles past its walls.
- **Choose buildings...**: opens the **Building Picker**. Click a building, or a structure you built, to add it or take it away. Anything the part reaches can be chosen.
- **Unwire the buildings**: stops powering the buildings this part wired. Its own reach stays.

In the picker: green is wired, yellow adds on a click, blue removes on a click, red is out of reach or powered by another system. One part can wire up to 8 buildings.

Why a building may be refused:

| Message | Meaning |
|---|---|
| "No building in reach." | Nothing to wire near the part |
| "This part does not reach that building." | It's outside the part's reach |
| "Not a closed building with a roof." | It isn't an enclosed building |
| "Too big to wire." | It's larger than a part can serve |
| "Another system already powers that building." | One building, one system |
| "This part already wires all it can." | The part has 8 already |

A wired player-built structure is re-read every half hour, so an extension is lit to its new walls.

## Who may wire

In multiplayer, the sandbox option **Who may pick up solar parts** also decides who may run and cut cables and wire buildings. At the default, only whoever placed the part, their safehouse, admins and moderators can. See [Multiplayer](Multiplayer).
