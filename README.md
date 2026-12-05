# Unreal Engine 5.4 — C++ Gameplay and Visual Effects Experiments

**Public gameplay programming portfolio project**

A collection of Unreal Engine 5.4 coursework experiments involving C++ gameplay systems, projectile impact effects, dynamic materials, procedural meshes, and portal mechanics. These are **technical demonstrations**, not a completed commercial game.

## Highlights

- **Projectile impact and splatter effects:** C++ projectile logic generates a random color, applies it to a dynamic material, and reuses the color for decals and Niagara effects on impact.
- **Dynamic material interaction:** A C++ actor responds to overlaps by changing material parameters and spawning a colored Niagara effect.
- **Procedural terrain:** Perlin noise creates terrain vertices; projectile impacts can modify mesh vertices in an impact radius.
- **Portal experiment:** C++ overlap detection teleports the player between linked portals, with a brief cooldown and scene-capture updates.
- **Additional mesh experiments:** C++ procedural plane generation and static-to-procedural mesh conversion.

## GAM-495 gameplay refinements

The projectile demonstration was expanded with three additional gameplay features:

- **Muzzle flash:** A custom one-shot Niagara system (`MuzzleFlash_P`) is spawned from the C++ weapon firing function. Particle size, lifetime, and position were adjusted during in-editor testing.
- **Live minimap:** An overhead orthographic Scene Capture Component 2D follows the player and renders the surrounding level to a texture displayed in a bottom-right UMG widget.
- **Interactive target puzzle:** Three separate targets detect projectile collisions and retain their hit state. A reusable door Blueprint checks all three assigned target references and removes the door once every target has been hit. Repeated hits on a single target do not substitute for hitting the others.

### Refined gameplay demonstration

[Watch the updated gameplay demonstration (MP4)](Newest%20Gameplay.mp4)

The recording predates the final rifle component repair. The muzzle flash was not visible during the instructor's review; its asset assignment and the weapon skeletal mesh were subsequently restored, and the author confirmed firing and the flash in editor.

### Three-target puzzle

![Three circular targets mounted on a wall](Screenshot%202026-11-28%20185053.png)

### Puzzle-controlled door

![Blue door controlled by the three targets](Screenshot%202026-11-28%20185106.png)

### Live minimap

![Overhead minimap displayed during gameplay](Screenshot%202026-11-28%20185329.png)

## Gameplay gallery — original experiments

Screenshots captured from the tested Unreal Engine 5.4 portfolio copy. These show prototype systems and technical experiments rather than a finished game.

### Dynamic material and particle interaction

**Before interaction**

![Dynamic material demonstration before interaction](01-dynamic-material-before.png)

**Particle response**

![Colored particle response during the dynamic material demonstration](02-dynamic-material-particles.png)

### Color-synchronized projectile impacts

The C++ projectile logic coordinates randomized impact colors across splatter decals and Niagara effects.

![Multiple colored projectile splatter decals on a test wall](03-projectile-splatter-decals.png)

### Linked portal experiment

![Portal displaying the connected scene](04-portal-view.png)

![View into the linked portal area](05-linked-portal-area.png)

### Procedural terrain demonstration

[Watch the procedural terrain demonstration (MP4, approximately 17.7 MB)](Demonstration.mp4)

The accompanying video demonstrates the procedural terrain experiment in motion.

## Implementation details

| System | Representative source |
| --- | --- |
| Projectiles, decals, Niagara color synchronization | [`FirstPerson415Projectile.cpp`](Source/FirstPerson415/FirstPerson415Projectile.cpp) |
| Muzzle flash and weapon firing | [`TP_WeaponComponent.cpp`](Source/FirstPerson415/TP_WeaponComponent.cpp) and [`TP_WeaponComponent.h`](Source/FirstPerson415/TP_WeaponComponent.h) |
| Dynamic material parameter changes | [`CubeDMIMod.cpp`](Source/FirstPerson415/CubeDMIMod.cpp) |
| Perlin terrain generation and impact deformation | [`PerlinProcTerrain.cpp`](Source/FirstPerson415/PerlinProcTerrain.cpp) |
| Portal overlap and scene capture | [`Portal.cpp`](Source/FirstPerson415/Portal.cpp) |
| Procedural mesh generation | [`ProcPlane.cpp`](Source/FirstPerson415/ProcPlane.cpp) and [`ProcMeshFromStatic.cpp`](Source/FirstPerson415/ProcMeshFromStatic.cpp) |

## Technology

- Unreal Engine **5.4**
- **C++**, Unreal gameplay framework, Blueprints
- Niagara visual effects, dynamic material instances, decals
- Scene Capture 2D, render targets, and UMG
- Procedural Mesh Component
- Git and **Git LFS** for Unreal binary assets

## Setup and testing

1. Install Unreal Engine **5.4**, including the C++ development toolchain for your platform.
2. Clone the repository with **Git LFS** enabled and run `git lfs pull` to download binary Unreal assets.
3. Open `FirstPerson415.uproject` and allow Unreal to generate/build project files if prompted.
4. Inspect the available maps (`FirstPersonMap`, `PortalMAP`, and `ProcTerrainMAP`) and test their relevant mechanics.

**Local verification completed:** The author opened and compiled this clean portfolio copy in Unreal Engine 5.4, confirmed that FirstPersonMap loads and shooting works, verified projectile colors, decals and splatter effects, tested linked portals in PortalMAP, and confirmed procedural terrain generation and projectile-driven deformation in ProcTerrainMAP.

## GAM-495 ePortfolio artifact details

- **Artifact name:** C++ Gameplay and Visual Effects Experiments
- **Artifact description:** A collection of first-person Unreal Engine prototypes demonstrating projectile effects, dynamic materials, portals, procedural terrain, a live minimap, and a three-target door puzzle.
- **Tools used:** Unreal Engine 5.4, C++, Visual Studio, Blueprints, Niagara, UMG, Scene Capture 2D, render targets, Git, and Git LFS.
- **Highlighted skills:** Gameplay programming, event-driven logic, collision handling, visual effects integration, procedural geometry, interface design, debugging, and version control.

## Artifact reflection

**Creating and polishing the artifact.** I originally created these experiments for GAM-415 to explore how C++ and Unreal Engine could be used to develop gameplay and graphical effects. For GAM-495, I returned to the projectile demonstration and added a custom Niagara muzzle flash, a live overhead minimap, and a puzzle that requires the player to hit three separate targets before a door disappears.

**What I learned.** I gained more experience integrating Niagara systems with C++ and exposing asset references to Blueprints. Creating the minimap taught me how to connect a scene capture to a render target, UI material, and widget. The target puzzle also gave me more practice with collision events, reusable actors, object references, and checking multiple gameplay conditions.

**Challenges.** Getting the muzzle flash to look right required adjusting particle size, lifetime, and spawn position. I also encountered a Blueprint component-template warning after modifying the native weapon class. For the puzzle, I needed to ensure that repeated hits on one target would not count toward the other targets and that missing actor references would not cause runtime errors.

**How I incorporated feedback.** My instructor awarded the artifact 87.5% and reported that the muzzle flash was not visible during his review, noting that its asset reference was set to None in the rifle Blueprint. I rebuilt the C++ project and investigated the weapon component. After encountering a pickup error, I restored the skeletal mesh and muzzle flash assignments and confirmed that the rifle could be picked up and the flash was visible again in editor. I committed the repaired Blueprint to the portfolio repository. This experience reinforced the importance of checking saved asset references and testing the version that other people will actually receive, rather than relying only on an earlier successful test.

**How the artifact improved.** The refined project now demonstrates firing feedback, a live navigation aid, and a small interactive puzzle in addition to the original graphical experiments. The muzzle flash positioning and minimap presentation could still be polished further, but the additions demonstrate how I can integrate C++ systems, Blueprints, visual effects, and UI into an existing project. The final repair also addresses the specific issue identified during instructor review.

## Origin, asset provenance, and attribution

This is an independently prepared portfolio copy of work completed for SNHU GAM-415, using the Unreal Engine 5.4 first-person project template as a starting point. The C++ gameplay experiments and coursework-specific materials, particles, portal assets, procedural assets, and replacement splat texture were created by the student. The student confirms that no Fab, Marketplace, Quixel, or other downloaded third-party asset packs were imported.

**Epic Games template assets:** `Content/FPWeapon/`, `Content/FirstPerson/`, `Content/FirstPersonArms/`, and `Content/LevelPrototyping/` include Epic-provided template content or template-derived assets. The project also contains template-based maps and C++ foundations. These are not claimed as original student creations. Unreal Engine and associated Epic content remain subject to Epic's applicable terms.

**Splat texture:** `Content/Splat/Splats.uasset` is the student's original replacement atlas. The instructor-provided splatter image was replaced before this separate repository's fresh initial commit. No standalone copy of the instructor's PNG was found in the current repository tree; embedded texture provenance has not been independently verified.

**License distinction:** Epic's Unreal Engine EULA defines *Examples* as material from Samples and Templates in the engine installation and permits redistribution of Examples in source or object form (Section 5(b)). *Starter Content* is defined separately, and Fab/Marketplace Licensed Content may carry additional source-redistribution restrictions. The template-looking assets in this repository have **not** been individually traced to their original installation or licensing category. Do not assume that every binary asset is cleared for public source distribution.

Official references:
- [Unreal Engine EULA](https://www.unrealengine.com/en-US/eula/unreal), particularly Sections 1, 4, and 5(b)
- [Epic Content License Agreement](https://www.unrealengine.com/en-US/eula/content)
- [Unreal Engine Templates Reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-templates-reference)

### Public repository and rights review

This clean-history portfolio repository is **public**. Public visibility does not itself establish license or academic redistribution clearance. The provenance of ambiguous template or Starter Content assets and any school-specific restrictions should still be confirmed. If an asset is found to be unsuitable for public source distribution, replace or remove it safely in a tested revision, or publish a source-only showcase instead of deleting dependencies blindly.

## Publication checklist

- [x] Confirm that Git LFS-managed assets are available in the tested clean private copy
- [x] Verify UE 5.4 C++ build and test the projectile, portal, and terrain showcase systems
- [ ] Confirm the origin and rights of any included non-original assets
- [x] Capture screenshots and a short demonstration video of working mechanics
- [x] Create a separate clean-history portfolio repository
- [x] Repository made public by the owner
- [ ] Confirm school-assignment timing and any applicable academic publication permissions (still unverified)

**Status:** Public portfolio repository; outstanding rights and academic checks are documented above.
