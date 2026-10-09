# Multiplayer

Dazed Power is built for multiplayer, with the server in charge of every system. It's designed for dedicated servers, **but it has not been tested on a dedicated server yet.** If you run it on one, please tell me how it went, good or bad, in the Workshop page's **Discussions** (see [Troubleshooting](Troubleshooting#reporting-a-bug) for what to include).

## Setting up a server

Add the mods to the server's settings. Mod IDs are case-sensitive, and Dazed Core must come first:

```
Mods=DazedCore;DazedPower
WorkshopItems=<Workshop IDs>
```

Put the Workshop IDs of both Dazed Core and Dazed Power in `WorkshopItems`. Dazed Plumbing, Dazed Dank and Dazed Climate are optional; add them the same way.

The sandbox options are set by the host. See [Sandbox options](Sandbox-options).

## How it works

- **The server runs the systems.** Every controller, bank, panel, source and lamp lives on the server, and its one-minute clock does all the charging, drawing, wear and weather. Players ask; the server checks and answers.
- **The server checks every command.** Switching, wiring, fitting batteries, priorities, equalising and the generator card are all checked on the server, including who's allowed and whether you're close enough.
- **Who may touch a rig.** The **Who may pick up solar parts** option decides who may pick up parts and who may use a rig's controls. At the default, that's whoever placed it, their safehouse, admins and moderators. Anyone nearby may still read the monitor, clean panels and repair. See [Sandbox options](Sandbox-options#world-and-multiplayer).
- **Pedalling.** While you ride a pedal generator, your game sends the server a heartbeat about once a second. The bike stops making power a couple of seconds after the beats stop.
- **The almanac.** Sky readings are taken on the server, because only the server knows the real forecast.
- **Found rigs and barn stock** are placed by the server as new ground is explored.
- **Batteries carry their own data.** A battery's charge, condition and wear travel with the item, so trading and dropping batteries works normally.

## Away from a base

When nobody is near a system, its area unloads and the system pauses. When someone comes back, it catches up on the time it missed: the sun it would have seen, and the household's demand. Lightning and hydrogen are never rolled during a catch-up. Solar lamps replay up to two weeks of absence.

A controller and its parts in different areas can load at different times. When a part's area unloads, the system relinks at once instead of counting a part that isn't there.

## Admin tools

Right-click a controller, **Dazed Power** > **Admin**. Shown to admins and moderators, and in single player when the game runs in debug mode.

| Row | What it does |
|---|---|
| **Inspect system** | A read-only window: online, breaker, low-voltage disconnect, charge, capacity, parts by kind, sources, loads and wired buildings |
| **Repair whole system** | Sets every part in the system to full condition, and each battery to the best its wear allows |
| **Reset system** | Clears the breaker trip and the low-voltage disconnect, switches the system on, stops any equalisation and relinks its wiring |
| **Fill batteries** | Fills every battery rack in the system to its capacity |

The last three need you to stand next to the controller. The server refuses them from anyone else and logs `DazedPower: refused an admin command, not staff`.

Every 10 in-game minutes the server writes a stats line to its console:

```
DazedPower: stats -- <systems> systems, <parts> parts, last tick <ms> ms (avg <ms> ms, max <ms> ms over <ticks> ticks)
```
