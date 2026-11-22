Turrets are the parts that actually act on things, most of the time by shooting them.
They are placed on the faces of a [[turret base|Turret Bases]], which supplies energy, ammo, targeting and upgrades; each turret needs a minimum base tier.

Most turrets need **ammo and energy** in the base to fire.
Hold **Shift** over a turret item to see what it does, the base tier it needs, its ammo and its energy per shot.

## The turrets

Values are the defaults from the [[Configuration]].
Fire rate is the number of ticks between shots (20 ticks = 1 second; lower is faster).
Inaccuracy is in percent (0 = perfectly accurate).

| Turret | Base tier | Ammo | Range | Fire rate (ticks) | Damage | RF per shot | Inaccuracy | Max per base |
|---|---|---|---|---|---|---|---|---|
| Disposable Item Turret | 1 | cobblestone, planks (config list) | 10 | 25 | 2 | 2 | 50 | 4 |
| Potato Cannon Turret | 1 | potato or poisonous potato | 15 | 35 | 3 | 10 | 30 | 4 |
| Crossbow Turret | 1 | Crossbow Bolt | 15 | 30 | 5 | 20 | 30 | 4 |
| Melee Turret | 1 | – | 1 | 20 | 8 | 2 | 0 | 4 |
| Gun Turret | 2 | Bullet | 18 | 8 | 2 | 100 | 30 | 4 |
| Incendiary Turret | 2 | Blazing Clay | 12 | 25 | 2 | 250 | 30 | 4 |
| Grenade Launcher Turret | 3 | Grenade | 18 | 40 | 8 | 3,000 | 30 | 3 |
| Slowing Turret | 3 | – | 20 | 25 | 0 | 5,000 | 0 | 4 |
| Rocket Launcher Turret | 4 | Rocket | 30 | 30 | 10 | 5,000 | 10 | 3 |
| Teleporter Turret | 4 | – | 20 | 100 | 0 | 15,000 | 0 | 1 |
| Arc Turret | 4 | – | 15 | 60 | 14 | 40,000 | 0 | 1 |
| Laser Turret | 5 | – | 25 | 10 | 4 | 8,000 | 10 | 4 |
| Rail Gun Turret | 5 | Ferro-Magnetic Slug | 30 | 100 | 25 | 25,000 | 3 | 2 |
| Plasma Launcher Turret | 5 | – | 20 | 60 | 20 | 50,000 | 8 | 1 |

## What they do

- **Disposable Item Turret**: throws blocks and items at its target. Which items count as ammo (and their damage bonus) is set in `general.ammoAllowList`.
- **Potato Cannon Turret**: shoots potatoes (poisonous potatoes work too).
- **Crossbow Turret**: shoots crossbow bolts (crafted from an iron ingot, a stick and a feather).
- **Melee Turret**: spinning blades hit everything in a 3×2×3 area around itself and its base. It does not need a target from the base and mounts only on top of or below a base.
- **Gun Turret**: fires bullets at a high rate.
- **Incendiary Turret**: shoots blazing clay that sets its target on fire.
- **Grenade Launcher Turret**: lobs grenades that explode after a short flight, or a moment after hitting a target.
- **Slowing Turret**: slows and weakens its target; it skips targets that are already slowed. (Called *Relativistic Turret* before 4.0.)
- **Rocket Launcher Turret**: fires rockets that explode on impact. Homing and block damage can be enabled in the config.
- **Teleporter Turret**: pulls its target onto the turret.
- **Arc Turret**: shoots lightning that jumps to up to two further targets nearby.
- **Laser Turret**: burns its target with an instant laser beam; weaker against armor.
- **Rail Gun Turret**: fires an instant, armor-piercing slug; stronger against armor.
- **Plasma Launcher Turret**: shoots plasma balls that burst on impact and hurt everything close by.

Projectile turrets lead moving targets and compensate for projectile drop.
Turrets need line of sight to the target and cannot aim into their own base.

## Range falloff and turn rate (next release)

> **Coming with the next release** of Open Modular Turrets for 1.12.2, 1.20.1, 1.21.1 and 1.21.11 ([#539](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/issues/539)); the released 4.0 versions do not have it yet.

**Range falloff:** a turret deals full damage up to a share of its range (`optimalRange`).
From there its damage falls linearly down to a share of the damage (`falloffDamage`) at the end of the range, and hits beyond the range deal that share too.
The range is the turret's range with its range upgrades, so range upgrades move the optimal range out as well.
The falloff applies to the whole damage of a hit, including the bonus of the Damage Boost addon and the item bonus of the Disposable Item Turret.
Projectile damage is no longer rounded down to whole points.

How the distance is measured:
- **Projectiles**: from where the projectile was launched to where it hits the entity.
- **Explosions and bursts** (Incendiary Turret, Grenade Launcher, Rocket Launcher, Plasma Launcher): from the launch point to where the projectile exploded, the same share for every entity it hits.
- **Rays** (Laser, Rail Gun, Arc): from the turret to where the ray enters the entity; the targets the arc jumps to take the share of its first hit.
- The distance is a straight line to this turret's own range, while targets are picked in a cube up to the range set in the base GUI (see [[Targeting System]]).
  So a target in a corner of that cube, or a target of a turret whose own range is shorter than the base's range, can be beyond the turret's range and take the damage at max range.

Not scaled by the falloff: how long the Incendiary Turret's fire burns, and the damage of the vanilla explosion that grenades and rockets set off besides their own damage.
The Slowing, Teleporter and Melee turrets have no falloff.

**Turn rate:** a turret turns towards its target at a limited speed (`turnRate`) and fires only once it points at the target, see [Aiming](Targeting-System#3-aiming).
A turn rate of 0 turns instantly, as in the released 4.0 versions.

### Defaults

Values are the defaults from the [[Configuration]].
"Full damage up to" is the optimal range at the base range, without range upgrades.
The turn rate is configured in degrees per tick; this table and the tooltips show it in degrees per second (× 20).

| Turret | Optimal range (share of range) | Full damage up to (blocks) | Damage at max range | Turn rate (°/s) |
|---|---|---|---|---|
| Disposable Item Turret | 50 % | 5 | 50 % | 200 |
| Potato Cannon Turret | 50 % | 7.5 | 50 % | 200 |
| Crossbow Turret | 70 % | 10.5 | 60 % | 240 |
| Melee Turret | no falloff | – | 100 % | instant |
| Gun Turret | 60 % | 10.8 | 50 % | 400 |
| Incendiary Turret | 60 % | 7.2 | 40 % | 300 |
| Grenade Launcher Turret | 100 % (no falloff) | 18 | 100 % | 160 |
| Slowing Turret | no falloff | – | – | instant |
| Rocket Launcher Turret | 100 % (no falloff) | 30 | 100 % | 160 |
| Teleporter Turret | no falloff | – | – | instant |
| Arc Turret | 50 % | 7.5 | 30 % | instant |
| Laser Turret | 50 % | 12.5 | 50 % | 300 |
| Rail Gun Turret | 100 % (no falloff) | 30 | 100 % | 60 |
| Plasma Launcher Turret | 70 % | 14 | 50 % | 120 |

Example: the Gun Turret (range 18) deals full damage up to 10.8 blocks, 75 % at 14.4 blocks and 50 % at 18 blocks and beyond.
With two range upgrades (range 22) it deals full damage up to 13.2 blocks.

### Tooltips

The Shift tooltip of a turret item shows two more lines: **Optimal Range**, e.g. "10.8 blocks (50% damage at 18)", or "Full damage up to 30 blocks" for a turret without falloff, and **Turn Rate**, e.g. "400°/s" or "Instant".
The item tooltip uses the base range without upgrades.
The block overlay of a mounted turret shows the same two lines with the range including its base's range upgrades, only to players who may open the base: Jade on 1.20.1, 1.21.1 and 1.21.11, Hwyla and The One Probe on 1.12.2.
The One Probe's text is put together on the server, so on a dedicated 1.12.2 server these two lines are in English.

## Gallery

| | | |
|---|---|---|
| ![Disposable Item Turret](images/disposable-item-turret.png)<br>Disposable Item | ![Potato Cannon Turret](images/potato-cannon-turret.png)<br>Potato Cannon | ![Crossbow Turret](images/crossbow-turret.png)<br>Crossbow |
| ![Melee Turret](images/melee-turret.png)<br>Melee (blades retracted) | ![Gun Turret](images/machine-gun-turret.png)<br>Gun | ![Incendiary Turret](images/incendiary-turret.png)<br>Incendiary |
| ![Grenade Launcher Turret](images/grenade-turret.png)<br>Grenade Launcher | ![Slowing Turret](images/slowing-turret.png)<br>Slowing | ![Rocket Launcher Turret](images/rocket-turret.png)<br>Rocket Launcher |
| ![Teleporter Turret](images/teleporter-turret.png)<br>Teleporter (has just pulled its target on top) | ![Arc Turret](images/arc-turret.png)<br>Arc | ![Rail Gun Turret](images/rail-gun-turret.png)<br>Rail Gun |
| ![Plasma Launcher Turret](images/plasma-turret.png)<br>Plasma Launcher | | |

## Upgrades that don't apply

The **Melee, Slowing, Teleporter and Rail Gun** turrets ignore Scatter Shot upgrades (no extra shots, ammo, energy or scatter).
See [[Upgrades and Addons]].

## Warnings

Players that are not trusted get a chat warning and an alarm sound when they come within the turret's range plus 5 blocks (`turrets.turretWarnMessage`, `turrets.turretAlarmSound`, `turrets.turretWarningDistance`).

## Loot

Mobs killed by turrets drop **no loot** unless the base has a [Fake Drops addon](Upgrades-and-Addons#addons).

Other mods can add more turrets, see [[Turret API]].
