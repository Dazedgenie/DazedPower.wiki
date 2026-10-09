# Your first system

A system is a **charge controller**, at least one **battery bank** and something that makes power, joined by cables. This page walks a small solar system from parts to lit house.

## 1. Get the parts

You need three things:

| Part | Cheapest version | What it does |
|---|---|---|
| Solar array | **Makeshift Solar Array** | Makes power in daylight |
| Battery bank | **Makeshift Battery Crate** (3 car batteries) | Stores it |
| Charge controller | **Makeshift Charge Controller** | Ties it together and powers everything around it |

Plus some **car batteries** for the bank and **Electric Wire** for the cables.

There are three ways to get them:

- **Build them.** The recipes are taught by the **Dazed Power Handbook**. An **Electrician** starts knowing every Makeshift build. See [Tiers and recipes](Tiers-and-recipes).
- **Loot them.** Makeshift parts turn up worn in barns, garages, sheds and homesteads. Shops and generator rooms sometimes have better ones boxed. See [Finding gear](Finding-gear).
- **Find a rig.** About one house in 15 already has a solar rig in the yard, wired up and complete. Most have flat batteries. See [Finding gear](Finding-gear#found-solar-rigs).

## 2. Place them

Right-click a part in your inventory and choose **Place**, like furniture. Only one part of each kind fits on a square. Heavy parts (over 30 kg) are carried as numbered parts and need all of them on you to place. See [Tiers and recipes](Tiers-and-recipes#heavy-parts).

- **The array** goes outdoors with open sky above it. Under a roof it makes nothing. It faces east, south, west or north as you place it; point it **south** for the most power.
- **The bank** goes anywhere. Indoors keeps it out of the cold, which matters (see [Batteries and banks](Batteries-and-banks#cold)).
- **The controller** goes where you want the power. It powers everything in the game's generator range around it, like a silent generator.

## 3. Fill the bank

Right-click the bank, **Dazed Power** > **Batteries**. The window shows one bay per battery. Drag a car battery from your inventory onto an empty bay to fit it. Click a filled bay to take it back out.

A battery brings its own charge and condition with it. A worn battery is a smaller cell.

## 4. Run the cables

Cables are run from the loose part to the system:

1. Right-click the array, **Dazed Power** > **Run cable from here**.
2. Right-click the controller, **Dazed Power** > **Connect** (it names the part).
3. Do the same from the bank to the controller.

Each cable costs **Electric Wire**: one per 4 tiles by default, and never less than one. The tooltip on **Connect** shows the cost before you commit. One cable can run up to **12 tiles** (sandbox **Link radius**).

Arrays can chain to other arrays and banks to other banks, so a row of panels needs only one of them cabled to the controller.

## 5. Switch it on

Right-click the controller, **Dazed Power** > **Switch on**. Then **System monitor** opens the charge board: what's coming in, what's going out, and the battery charge. See [Controllers and the monitor](Controllers-and-the-monitor).

Switch the controller **off** before you add or cut cables later. Wiring a live system can burn your hand. See [Wiring and buildings](Wiring-and-buildings#shocks).

## 6. Use the power

Lights and appliances inside the controller's reach run off the system, and their draw comes out of the batteries. Right-click the controller, **Dazed Power** > **Show power coverage** to see the reach on your floor. Lit, switched-on appliances glow green.

To power a whole building, use **Wire up the building** on the controller, or add a transformer. See [Wiring and buildings](Wiring-and-buildings).

## What to expect

A Makeshift array is weak: about 350 W in full summer sun, before losses, and nothing at night. A Makeshift crate of three new batteries holds 1680 Wh, and only the part above its floor is usable. That runs a fridge and a few lights, not an oven. Bigger grades, more panels, more banks and other power sources come next. See [Making power](Making-power) and [Batteries and banks](Batteries-and-banks).

## Next steps

- Add a second power source that works at night: a windmill, a pedal generator, a water wheel or a generator. See [Making power](Making-power).
- Hang a **Wall Power Gauge** inside to see the charge at a glance. See [Controllers and the monitor](Controllers-and-the-monitor#wall-power-gauge).
- Put a **Grounding Rod** within 6 tiles of the controller before storm season. See [Hazards](Hazards).
