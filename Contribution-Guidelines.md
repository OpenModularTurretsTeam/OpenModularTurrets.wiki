## Contribution Guidelines

The mod repositories have one branch per Minecraft version: `1.12` for 1.12.2, and `1.20.1`, `1.21.1` and `1.21.11` (each built for Fabric and one other loader with Stonecutter); each branch has its own development setup.
- **Minecraft 1.20.1, 1.21.1 and 1.21.11:** follow the CONTRIBUTING.md of Open Modular Turrets on the branch of your Minecraft version ([1.20.1](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/blob/1.20.1/CONTRIBUTING.md), [1.21.1](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/blob/1.21.1/CONTRIBUTING.md), [1.21.11](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/blob/1.21.11/CONTRIBUTING.md)): development setup, building both loaders with Stonecutter, code layout, code style and the pull request checklist.
  Open Modular Lighting has its own ([1.20.1](https://github.com/OpenModularTurretsTeam/OpenModularLighting/blob/1.20.1/CONTRIBUTING.md), [1.21.1](https://github.com/OpenModularTurretsTeam/OpenModularLighting/blob/1.21.1/CONTRIBUTING.md), [1.21.11](https://github.com/OpenModularTurretsTeam/OpenModularLighting/blob/1.21.11/CONTRIBUTING.md)); for the library, see the Building section of the README of OMLib ([1.20.1](https://github.com/OpenModularTurretsTeam/OMLib/blob/1.20.1/README.md#building), [1.21.1](https://github.com/OpenModularTurretsTeam/OMLib/blob/1.21.1/README.md#building), [1.21.11](https://github.com/OpenModularTurretsTeam/OMLib/blob/1.21.11/README.md#building)).
  A change for one of these versions is ported to the other two, so all three stay at the same feature level.
- **Minecraft 1.12.2:** follow the CONTRIBUTING.md on branch `1.12` of the repository you work on: [OpenModularTurrets](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/blob/1.12/CONTRIBUTING.md), [OMLib](https://github.com/OpenModularTurretsTeam/OMLib/blob/1.12/CONTRIBUTING.md), [OpenModularPassiveDefense](https://github.com/OpenModularTurretsTeam/OpenModularPassiveDefense/blob/1.12/CONTRIBUTING.md), [OpenModularLighting](https://github.com/OpenModularTurretsTeam/OpenModularLighting/blob/1.12/CONTRIBUTING.md).
- **Game rules shared by all versions** (targeting, security, energy, light beams and the like) live in [OpenModularCore](https://github.com/OpenModularTurretsTeam/OpenModularCore), plain Java without Minecraft; see its README for building and testing it.

To try a core change in a mod, clone OpenModularCore into the folder that holds your mod clones (on 1.12.2 your OMLib clone too): each build looks for an `OpenModularCore/` folder in its own folder and every folder above it, and builds against the first one it finds instead of the released core.
On 1.12.2 the mods get OMLib's part of the core from the OMLib build in your local Maven repository, and OpenModularPassiveDefense, which has no core module of its own, gets all of its core that way.
So after a core change on 1.12.2, run `./gradlew publishToMavenLocal` in your OMLib clone (with the core checkout in place) before you build the mod against it, as its CONTRIBUTING.md describes.
Set `OMM_NO_LOCAL_CORE=1` to build against the released core again.

On 1.12.2 the mods need OMLib loaded to run in game.
The test runs of OpenModularLighting load it, but in the standalone builds of OpenModularTurrets and OpenModularPassiveDefense OMLib is only on the compile and test classpath, so for their `runClient` and `runServer` you copy OMLib's jar into the run's `mods` folder, as their CONTRIBUTING.md describes.
Ask on [Discord](https://discord.gg/SEG695u) if you need help testing in game.

By contributing you agree to the license terms and the [CLA](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/blob/1.21.11/CLA.md): code is MIT, art (textures, models, sounds) is CC BY-NC-SA 4.0.

### Art

For artistic contribution, please adhere to the following definitions:
* The style for textures should range from primitive (as in the tier 1 base, for example) to military with dark colors, preferably gray.
  That of course doesn't prohibit lighter details, like "glowing" parts.
* Textures, block models, blockstates, lang files and sounds live in `src/main/resources/assets/openmodularturrets` and are written by hand.

### Turret models

* On 1.20.1, 1.21.1 and 1.21.11, turret models are entity-style models (`LayerDefinition`s in Java), see [TurretModelDefinitions.java](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/blob/1.21.11/src/client/java/omtteam/openmodularturrets/client/model/TurretModelDefinitions.java).
  Blockbench can export this format ("Modded Entity", Mojang mappings).
* On 1.12.2, they are `ModelBase` classes in [client/model](https://github.com/OpenModularTurretsTeam/OpenModularTurrets/tree/1.12/src/main/java/omtteam/openmodularturrets/client/model) (`ModelMachineGun.java` and so on), with the same parts.
* Models are Y-down, with the base plate at the bottom; the renderer turns them to the face of the base they are mounted on.
* Turrets are 1 block big (except the rail gun, whose model is a bit bigger) and consist of a few parts, grouped by how they are animated.

Model structure (animated parts only on some turrets), assuming the turret is on top of a turret base:
 - `base`: non-animated socket (kind of like a base plate attached to the turret base) on top of the turret base
 - `base/holder`: clamp/holder for the turret's core, rotates around the axis perpendicular to the base plate (yaw)
 - `base/holder/weapon`: the core of the turret, rotates with the holder plus an additional rotation up/down (pitch), sandwiched in the holder

### Translations

All user-facing text goes through translation keys in `assets/openmodularturrets/lang/`.
English is the reference (`en_us.json` on 1.20.1, 1.21.1 and 1.21.11, `en_US.lang` on 1.12.2); new or completed translations are very welcome.

If you have more questions, feel free to contact us here, or better via CurseForge or [Discord](https://discord.gg/SEG695u).
