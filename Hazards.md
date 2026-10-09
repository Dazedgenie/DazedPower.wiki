# Hazards

Power has its risks. Most of them are on this page; shocks from wiring are on [Wiring and buildings](Wiring-and-buildings#shocks).

## Lightning

During a thunderstorm, lightning can strike a system whose controller is switched on.

- Most strikes **trip the isolator**: "Lightning! The isolator tripped." The system switches off and the board's **FAULT** lamp lights. Right-click the controller, **Dazed Power** > **Reset the breaker**.
- About 1 strike in 20 also **damages the controller**: "A lightning strike fried the controller!" It loses 40 condition and trips as well.

At the default rate a system has about a 0.2% chance of a strike for every in-game minute of thunder. Sandbox **Lightning strikes (%)** scales it; 0 turns lightning off.

### Grounding Rod

A **Grounding Rod** within **6 tiles** of the controller, on the same floor, takes every strike instead: "The grounding rod took a strike." Nothing trips and nothing is damaged. It's never wired and takes no slot.

It's cheap: Electrical 2 from the **Dazed Power Handbook**, and it turns up in electricians' tool boxes and tool stores.

## Hydrogen

A **Makeshift** battery rack charged hard in a closed room builds up gas.

- It only happens to Makeshift racks, charging at 120 W or more each.
- It doesn't happen outdoors, or with an open or broken window within 4 tiles.
- After about 10 minutes you get a warning: "It smells sharp in here. Open a window."
- If it goes on past 40 minutes, the gas can catch fire, and the rack loses 30 condition.

Open a window, move the rack outdoors, or use a Salvaged or Workshop rack. Sandbox **Hydrogen from Makeshift banks** turns it off.

## Fumes

A propane or petrol generator running under a roof poisons the building, like a vanilla generator. Run gas generators outdoors. A steam engine won't even light under a roof.

## Fire

- **Gas leaks.** A propane or petrol generator below 40 condition leaks gas while it runs, more the more worn it is, and the gas can catch fire. Repair it. See [Making power](Making-power#condition-cold-and-fumes).
- **The amplifier.** A machine carrying a Generator Amplifier can spark and start a fire below 50 condition. See [Making power](Making-power#generator-amplifier).
- **Hydrogen**, above.

## Boilers running dry

Firing a steam engine with an empty boiler costs it 30 condition an hour. Keep it topped up, or pipe it to a water tank with Dazed Plumbing.

## Storms and windmills

Wind past a windmill's safe speed damages it: over 14 m/s at the rotor for a Makeshift windmill, over 20 m/s for a Salvaged one. The Workshop turbine furls and rides storms out. A windsock tells you when the wind is strong enough to hurt them. See [Reading the weather](Reading-the-weather#windsock).

## Noise

Every machine with an engine is heard by zombies. A Makeshift petrol generator is heard 32 tiles away; the quietest, the Workshop steam plant, 10. The tables on [Making power](Making-power) list each one. An amplified machine also whines, heard 12 tiles away.
