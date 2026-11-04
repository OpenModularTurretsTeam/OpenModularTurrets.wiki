Turret bases are the core of the mod.
Turrets are mounted on the faces of a base, and the base handles everything they share: **targeting settings, energy, ammo, upgrades, addons and the trusted player list**.

![Turret bases, tier 1 to 5](images/turret-bases.png)

## Tiers

Bases come in 5 tiers. Every turret needs a minimum base tier (see [[Turret Heads]]); a turret on a base of a lower tier drops off.

| Tier | Energy capacity | Max input per tick | Turrets | Stacks per ammo slot | Addon slots | Upgrade slots |
|---|---|---|---|---|---|---|
| 1 | 5,000 | 50 | 1 | 1 | – | – |
| 2 | 500,000 | 100 | 1 | 1 | 2 | 1 |
| 3 | 1,500,000 | 1,000 | 2 | 1 | 2 | 1 |
| 4 | 10,000,000 | 2,500 | 3 | 2 | 2 | 1 |
| 5 | 100,000,000 | 50,000 | 4 | 2 | 2 | 2 |

All values are defaults and can be changed in the [[Configuration]] (`bases.tier_1` … `bases.tier_5`).
Every base has 9 ammo slots; [inventory expanders](Generator-and-Energy#inventory-expanders) placed against the base make each slot hold more stacks.
The same expanders also work on the [Generator](Generator-and-Energy#generator), where they enlarge its fuel slots.

## Placing turrets

Hold a turret and look at a block next to a base: an outline shows where it would go, **cyan** if it can be placed there, **red** with a short reason if not (tier too low, base full, type limit reached, wrong face, no permission, something in the way).

- Only players with the **admin** access level on the base can attach turrets (see [[Ownership and Trusted Players]]).
- Each turret type has a per-base limit (`maxSimultaneous` in the config).
- The melee turret can only be mounted on top of or below a base.

## Energy

Bases accept energy from any adjacent source (Team Reborn Energy on Fabric, the energy capability on NeoForge/Forge).
On tier 1 the **Basic Turret Base Crank** adds energy by hand, and the solar panel and redstone reactor addons generate energy inside the base.
See [[Generator and Energy]].

## GUI

![Turret base GUI](images/turret-base-gui.png)

Right-clicking a base (with at least the *open GUI* access level) opens its GUI: ammo slots, addon and upgrade slots, energy, range and kill counters.
The info panel to the left shows the current max stack size of the ammo slots.

- **Range** (`+` / `−`): the max range of all turrets on the base, capped at the longest range of its turrets (including range upgrades).
- **Sort Ammo**: merges equal ammo and sorts Minecraft items first, then OMT ammo.
- **Configure**: targeting options (attack mobs, neutrals, players; single or multi targeting), redstone mode, *Drop turrets* and *Drop base*. The owner can also *disown* the base here.
- **Trusted Players**: manage the trust list.
- **Camouflage**: see [[Camouflage]].

Hoppers and pipes can insert ammo into a base, but cannot take it out, so nobody can disarm someone else's base that way.

![Configure screen of a turret base](images/turret-base-configure.png)

### Redstone modes

| Mode | Active when |
|---|---|
| Always on | always |
| Always off | never |
| Inverted (default) | **not** powered by redstone |
| Noninverted | powered by redstone |

### Single and multi targeting

With **single** targeting all turrets of a base may shoot at the same target (focus fire).
With **multi** targeting every turret picks a target that no other turret on the base is shooting at.

## Breaking bases

By default bases are unbreakable (`bases.baseBreakable = false`); use the *Drop base* button in the configure screen instead.
Bases and generators keep their contents when they are moved by mods or contraptions.
Create contraptions (and Create Aeronautics on NeoForge 1.21.1) can move bases and their turrets unless `bases.allowContraptionMovement` is off; on Sable contraptions (1.21.1) turrets keep targeting and shooting while moving.
