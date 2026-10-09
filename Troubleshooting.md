# Troubleshooting

## Common problems

**My panels make nothing.**
- Is the array under open sky? Under a roof it makes nothing; its **Info** says "Under a roof".
- Is it wired? A loose part says "Not wired to anything. Makes nothing."
- Is the controller switched on, and not tripped?
- Is it covered in snow, or night? See [Making power](Making-power#solar-arrays).

**The lights go out at night.**
The batteries reached their floor and the low-voltage disconnect cut the load. It comes back by itself once they recharge. Add batteries, add a source that works at night, or switch things off. See [Batteries and banks](Batteries-and-banks#the-floor-and-the-low-voltage-disconnect).

**The bank holds less than it should.**
It's cold where it stands, its batteries are worn, or they aged. Open **Batteries** on the rack: a line under a health bar is a worn cell. See [Batteries and banks](Batteries-and-banks).

**I can't connect a cable.**
- "Too far for one run of cable": the parts are more than 12 tiles apart (30 for a transformer line).
- "Not enough Electric Wire": carry more wire.
- "This controller manages at most 8 parts": the controller is full. A Workshop controller manages 24.
- No **Connect** row: the two kinds don't connect (an array to a bank, for example), or the other part isn't in a system yet. See [Wiring and buildings](Wiring-and-buildings#what-connects-to-what).
- A greyed row with "Placed by somebody else": the server's pick-up lock. See [Multiplayer](Multiplayer).

**I can't place a part.**
- Only one part of each kind fits on a square.
- A Large Solar Array must stand in the open with nothing overhead.
- A heavy part needs all its numbered parts in your inventory.
- Each placement writes a console line: `DazedPower: place <sprite> at x,y,z -> placed` or `NOT placed`.

**I can't pick a part up.**
- A running controller: "Switch it off first".
- A running generator: switch it off. A hot boiler: put the fire out and let it cool.
- "Needs a screwdriver" or "Placed by somebody else": the server's **Who may pick up solar parts** option.
- A Workshop Battery Cabinet the cursor won't select: use **Dazed Power** > **Pick up** from its right-click menu.

**The breaker keeps tripping.**
Lightning. Reset it from the controller and put a **Grounding Rod** within 6 tiles of it. See [Hazards](Hazards).

**My generator won't start.**
It may have no fuel, a seized engine ("Its engine is seized. Repair it first."), or it's too cold: "Too cold. The engine would not start." Try again, or keep it warmer. See [Making power](Making-power#condition-cold-and-fumes).

**My windmill makes nothing.**
It's indoors, the wind is under its starting speed, or it's broken. A Makeshift windmill may be facing the wrong way: **Turn the rotor to face**. A windsock tells you which windmills the wind would turn. See [Reading the weather](Reading-the-weather).

**My controller only powers the tiles right beside it.**
LG Extended Electricity is taking over the generator range. See [Working with other mods](Working-with-other-mods#lg-extended-electricity).

**The room cooler does nothing.**
It must hang on a wall inside a room: "Not inside a room, so it cools nothing". Check its menu line for the reason it's off.

## Console lines

Lines from the mod start with `DazedPower:`. They're in **console.txt** (see below).

| Line | Meaning |
|---|---|
| `DazedCore: ready -- <version>, ... mods: DazedPower <version>, ...` | Dazed Core loaded and sees Dazed Power |
| `DazedPower: ready -- N/N tiles, N/N items` | Dazed Power loaded every tile and item |
| `DazedPower: INCOMPLETE -- ... (first missing: ...)` | Something didn't load. See the tiledef note below |
| `DazedPower: place ... -> placed` / `NOT placed` | One line per placement |
| `DazedPower: load shed at x,y,z, bank at N% under N W, back at N%` | The low-voltage disconnect cut the load, and the charge it comes back at |
| `DazedPower: load back on at x,y,z, bank at N%` | The load came back |
| `DazedPower: refused a connection, <reason>` | The server refused a cable: `too far`, `not enough wire`, `controller is full`, `system is full`, `kinds do not connect`, `target is not in a system`, `already in a system` or `locked` |
| `DazedPower: refused a cut, <reason>` | The server refused to cut a cable |
| `DazedPower: refused an admin command, not staff` | Someone without staff rights tried an admin row |
| `DazedPower: stats -- ...` | Every 10 in-game minutes: systems, parts and how long the tick takes |
| `DazedPower: seeded N loot entries` | The loot tables were filled. `(absent: ...)` lists any loot list the game doesn't have |
| `DazedPower: amplifier loot in N lists (...)` | Where the amplifier can spawn |
| `DazedPower: stored N surplus parts in the barn at x,y` | Barn stock was placed |
| `DazedPower: healed N item(s) carrying an old tile name for <player>` | Items made before 0.3.1 were fixed so they can be placed |
| `DazedPower: registered N keys with LG Extended Electricity ...` | Dazed Power told LG Extended Electricity its controllers aren't petrol generators |
| `DazedPower: WARNING -- LG Extended Electricity still restricts controller reach. ...` | See [Working with other mods](Working-with-other-mods#lg-extended-electricity) |
| `DazedPower: ... failed: ...` | Something threw an error. Please report it |

## Adding and removing the mod

- **Adding** Dazed Power to an existing save: found rigs and barn stock only appear on ground explored for the first time after that, so areas you've already been through won't have them.
- **Removing** it: back up the save first. Placed parts, batteries in racks and the systems all need the mod.
- **Coming from Off-Grid**: Off-Grid saves don't carry over. Don't run both.
- **The tiledef.** Dazed Power's tiles use tiledef number **6340**. Another mod claiming the same number stops Dazed Power's tiles from loading: the ready line then reads `INCOMPLETE`, or shows fewer tiles than it wants, and parts can't be placed. The console also suggests checking that `mod.info` carries `tiledef=dazedpower_tiles 6340` and `pack=dazedpower`. Dazed Plumbing uses 6330 and doesn't clash.

## Reporting a bug

Post in the Workshop page's **Discussions** with:

1. What you did, step by step.
2. What happened, and what you expected.
3. Single player or multiplayer, and if multiplayer, whether it's a dedicated server.
4. Your **console.txt**, from your Zomboid folder (on Windows, `C:\Users\<you>\Zomboid\console.txt`). Send the one from the session where it happened: it's overwritten each time the game starts. On a dedicated server, send the server's console too.
5. Your other mods, and the Dazed Core preset you use.

If you run the **Error Magnifier** mod, its report has a Dazed section worth including.

## Debug mode

In single player, with the game in debug mode (launch option `-debug`), the controller's **Admin** submenu is available: **Inspect system**, **Repair whole system**, **Reset system** and **Fill batteries**. See [Multiplayer](Multiplayer#admin-tools).
