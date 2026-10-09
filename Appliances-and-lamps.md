# Appliances and lamps

Dazed Power has three wired appliances of its own (the electric fence, the room cooler and the space heater) and four solar lamps that are never wired at all.

## Wired appliances

The **Electric Fence**, **Room Cooler** and **Electric Space Heater** cable to any part of a system, like the wall gauge. They take no controller slot, show on the charge board's circuits list, and follow [load priority](Controllers-and-the-monitor#load-priority).

Each one runs only while its system can carry it. Its menu line says **On**, or **Off** with the reason:

| Reason | Meaning |
|---|---|
| not wired | No cable to a system |
| its controller is out of reach | The controller's area isn't loaded |
| the controller is switched off | Switch it on |
| the isolator has tripped | Reset the breaker |
| low-voltage cut-out | The low-voltage disconnect has cut the load |
| the batteries are at their discharge floor | Nothing left above the floor |
| cut by load priority | Its priority level has been shed |

### Electric Fence

A solid fence section. While its system is on and above its floor, a zombie that comes up against it, on its square or any square around it, is knocked down and stunned.

- Each zap takes **5 Wh** from the racks. The same zombie can be zapped again after 3 seconds. One section gives at most 4 zaps per check, so a horde can't drain the bank in an instant.
- While live it draws **5 W** standing.
- A zap also takes a little health off the zombie as well as knocking it down.
- People are not hurt.
- Its menu shows **Zaps today**.
- Default priority: Normal.

Built from **Workshop Power Systems** (Electrical 3, Welding 2).

### Room Cooler

Hang it on a wall inside a room. While powered, food in **every container in that room** keeps like it does in a fridge. Fridges themselves aren't counted.

- It draws **100 W plus 10 W for each container** it keeps cold.
- Outside a room it does nothing: "Not inside a room, so it cools nothing".
- Its menu shows **Containers cooled**.
- With Dazed Climate, it also chills the room's air.
- Default priority: Normal.

Built from **Workshop Power Systems** (Electrical 4).

### Electric Space Heater

Stand it on the floor, cable it to a system, then right-click it, **Dazed Power** > **Switch on**. A new one starts switched off.

- It draws **1500 W** while it runs. That's a lot for a battery bank.
- With Dazed Climate, it warms the room it stands in. Without Dazed Climate it only draws power.
- Default priority: Low, so it's the first thing cut as the batteries drain.

Built from the **Dazed Power Handbook** (Electrical 3). Electronics stores and tool stores sometimes have one boxed.

## Ordinary lights and appliances

Vanilla lights and appliances inside the controller's reach, a transformer's reach or a wired building run off the system. What they draw:

| Appliance | Watts while running |
|---|---|
| Light | 55 |
| Fridge | 120 |
| Freezer | 150 |
| Fridge-freezer | 200 |
| Radio | 22 |
| TV | 95 |
| Charger | 250 |
| Washer | 480 |
| Fuel pump | 500 |
| Toaster | 800 |
| Microwave | 900 |
| Coffee maker | 1000 |
| Washer-dryer | 1200 |
| Stove | 1400 |
| Dryer | 1800 |

Fridges and freezers run their compressors all the time. Something the mod doesn't recognise still bills an estimate under **OTHER**. Sandbox **Simulate appliance load** off means appliances draw nothing and the system only ever charges.

## Solar lamps

Each solar lamp has its own small panel and battery. It is **never wired**. It charges in the sun where it stands, lights at dusk and goes out at dawn, in the same minute as the town's street lights.

| Lamp | Panel | Battery | Hours of light when full |
|---|---|---|---|
| **Makeshift Solar Garden Lamp** | 5 W | 24 Wh | about 12, so it goes out before dawn in winter |
| **Workshop Solar Garden Lamp** | 10 W | 60 Wh | about 20, brighter with a wider pool of light |
| **Makeshift Solar Street Lamp** | 80 W | 300 Wh | about 12 |
| **Workshop Solar Street Lamp** | 160 W | 720 Wh | about 20, with the widest pool of light |

- A lamp fresh from the workbench comes half charged.
- It needs a light bulb. The recipes include one, and bulbs burn out like any vanilla bulb.
- Its panel needs open sky: "Under a roof: its panel gets no sun." Snow on the panel stops it charging.
- A dull week runs it down.
- The switch and the bulb are vanilla's own rows (**Turn On**, **Turn Off**, **Remove Light Bulb**). Put a lamp out at midnight and it stays out until the next dusk.
- **Dazed Power** on its menu shows its charge and what it'll do next: "Lit until dawn.", "Lights at dusk.", "Battery empty. It charges in the sun." or "No light bulb."

The Makeshift lamps need no book to build. The Workshop lamps are in **Workshop Power Systems**. See [Tiers and recipes](Tiers-and-recipes).
