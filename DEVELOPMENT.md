# The Walking Bread — Development Charter

**Project:** The Walking Bread  
**Studio:** Signal Ridge Systems  
**Engine baseline:** Godot 4.6.3 Standard, GDScript, Compatibility renderer  
**Last updated:** 2026-12-23  
**Status:** Initial development charter; requirements are not claims of tested compatibility.

## 1. Purpose

Build a small, complete, enjoyable, original 2D side-scrolling platformer that runs well on inexpensive and older hardware. Mortimer Muffin, the story, and the world are defined in [lore.md](lore.md).

The development philosophy is **Never Halfway**: deliver a polished, complete game rather than an ambitious but unfinished one. Simplicity is an intentional engineering and creative constraint.

This charter distinguishes:

- **Hardlines:** Release requirements and scope restrictions. Change only through an explicit project-owner decision, recorded in this document.
- **Engineering targets:** Internal budgets and implementation guidelines. Adjust after profiling if doing so does not violate a hardline.
- **Future work:** Ideas that must not delay the initial desktop release.

## 2. Scope hardlines

- One complete, self-contained single-player adventure.
- Strictly 2D side-scrolling run-and-jump gameplay, using approximately ten increasingly complex levels.
- One playable protagonist: Mortimer Muffin.
- A finite story with a definitive ending consistent with the lore; no cliffhanger, sequel bait, or deliberately incomplete release.
- No multiplayer, mandatory online services, open world, procedural level generation, or crafting system.
- No elaborate inventory system. Weapons and items remain straightforward and useful.
- New complexity should come from combining and refining existing mechanics, not continually introducing unrelated systems.

The initial milestone is a small test arena and a playable Mortimer, followed by a complete representative level before producing all remaining levels.

## 3. Platform and distribution hardlines

Release builds must be fully playable offline on the following supported targets, subject to actual hardware and operating-system testing.

| Platform | Minimum / scope | Intended architecture | Packaging approach |
| --- | --- | --- | --- |
| Windows | Windows 10 and newer | x86_64; ARM64 where validated | Standalone executable and/or installer |
| macOS | macOS Catalina 10.15 and newer | x86_64 and Apple Silicon on applicable OS versions | Universal application bundle; ZIP and/or DMG |
| Debian family | Tested Debian releases | x86_64; ARM64 where validated | .deb |
| Fedora | Tested Fedora releases | x86_64; ARM64 where validated | .rpm |
| openSUSE | Tested openSUSE releases | x86_64; ARM64 where validated | Separate compatible .rpm |
| Arch Linux | Tested Arch Linux releases | x86_64; Arch Linux ARM as applicable and validated | PKGBUILD / native package |
| Raspberry Pi | Raspberry Pi 4 with 2 GB RAM; compatible lightweight 64-bit OS | ARM64 | Native Linux build and appropriate package |

Linux distribution versions, precise graphics-driver baselines, and packaging tools must be selected and tested before release. The initial Windows target is Windows 10 or newer, not Windows 8. Compatibility with any OS version or CPU architecture is not advertised until validated. Runtime prerequisites must be documented; any required redistributable game libraries must be included where permitted so normal installation and gameplay do not depend on a network.

Use one common game codebase, with platform-specific packaging and export configurations. Separate distro-specific build branches are permissible when necessary, but they must not fork gameplay or story. Portable Linux archives may supplement native packages.

## 4. Runtime and resource hardlines

These limits apply to the exported retail game, not the Godot editor, art software, repository, or development caches.

| Requirement | Release hardline |
| --- | --- |
| System memory | Fully functional on a system with **2 GB RAM total**, using an appropriate supported OS configuration; not 2 GB merely available to the game |
| Graphics | No dedicated GPU required; use supported integrated graphics and Godot's Compatibility renderer |
| Minimum gameplay performance | Sustained **30 FPS** on the defined minimum-spec hardware at its supported low graphics preset |
| Maximum gameplay frame rate | **60 FPS** cap |
| Gameplay completeness | No missing levels, mechanics, content, or endings in low-spec mode |
| Total storage footprint | **6 GB maximum** for the game, required bundled libraries, installer, and installation overhead |
| Connectivity | No required internet connection for installation from a complete package or for normal gameplay |

The storage measurement includes the downloaded installer, installed game, bundled dependencies, and installation staging/unpacking files when present simultaneously. OS files and developer-only artifacts are excluded. Disk space needed for the game's ordinary saves and cache is included in the installed footprint.

The 30 FPS requirement is a gameplay performance floor, not a promise that all hardware or drivers meeting only a RAM or OS threshold will perform identically. Define and test the minimum GPU, CPU, resolution, and OS configuration for each advertised platform. Track frame pacing and unexpected gameplay hitches in addition to average FPS.

## 5. Initial engineering budgets

These are proposed internal targets designed to leave headroom below the hardlines. They are not measured results and may be revised after profiling.

| Resource | Initial target |
| --- | --- |
| Typical game process memory (resident memory) | 512 MB or less |
| Peak game process memory | 768 MB or less |
| Default internal rendering resolution | 1280 x 720 |
| Low-spec internal rendering resolution | 640 x 360 |
| Default gameplay frame cap | 60 FPS, with selectable 30 FPS mode |
| Physics update rate | 60 Hz, independent of display frame rate |
| Installed game | Under 1 GB, including bundled game libraries |
| Total distribution / installation footprint | Substantially below the 6 GB hard cap |

The game-process memory budget is distinct from overall system RAM; validate both. Integrated GPUs may share system memory, so profile the full system and graphics allocations, not only the game process. The game should not require sustained disk swapping to remain playable.

### Optimization principles

- Load and unload levels as needed rather than keeping the entire game resident.
- Reuse sprites, tilesets, textures, animations, audio, and gameplay components.
- Choose asset dimensions based on actual display needs; avoid unnecessary high-resolution textures.
- Prefer compressed audio such as Ogg Vorbis for music; stream longer tracks where appropriate.
- Limit work done by off-screen enemies, background objects, and particles where doing so preserves gameplay behavior.
- Use simple collision shapes, bounded particle counts, and lightweight effects.
- Scale purely decorative effects, lighting, and background detail with graphics settings.
- Keep gameplay, physics, timers, and inputs independent of the rendering rate.
- Profile bottlenecks before making speculative optimizations; fix inefficiencies rather than relying on the high-end workstation to hide them.

## 6. Tools, architecture, and source control

### Development tools

- Godot 4.6.3 Standard, with the Compatibility renderer.
- GDScript as the primary scripting language.
- VS Code, Git, and GitHub.
- Inkscape for vector art and Krita for raster art and animation.
- Blender only if necessary for auxiliary assets, preferably on the more capable workstation; no required 3D production pipeline.
- REAPER or suitable audio tools for original sound and music.

Use matching Godot versions and export templates on the Mac Mini and Linux workstation. Any engine version change requires validation that the platform baselines and performance hardlines remain attainable. Avoid unnecessary third-party plugins, services, and dependencies.

### Code and scene design

- Prefer small, reusable Godot scenes and focused scripts.
- Use one reusable combat/weapon foundation where practical.
- Establish named input actions rather than tying gameplay directly to individual keys or touch events.
- Support keyboard and controller input; keep UI and input adaptable to future touch controls.
- Keep platform-specific code isolated from gameplay.
- Save data locally and make the game robust when offline.
- Prefer readable, maintainable code appropriate for a beginning developer over premature architectural abstraction.

### Repository conventions

- GitHub is the shared source of truth between Machin-Shin and the Arch workstation.
- Pull before working; commit meaningful, coherent changes; push at the end of a session.
- Keep the game runnable on the main branch where practical; use feature branches for risky or unfinished work.
- Commit project.godot, scenes, GDScript files, resources, Godot resource UID/import metadata, documentation, and original game assets.
- Exclude generated .godot/ caches, OS metadata, temporary files, build products, and secrets.
- Keep editable graphics source files separate from in-game exports. Use .gdignore for a source-art directory if needed, allowing Git to track the art while preventing Godot from importing it.
- Consider Git LFS only when larger binary source assets warrant it; plan storage before committing very large assets.
- Never commit credentials, SSH private keys, signing certificates, or export signing passwords.

Maintain README.md, lore.md, and DEVELOPMENT.md as living repository documentation.

## 7. Art and animation standards

The approved Mortimer design is the visual benchmark: a round blueberry muffin with dark outlines, a denim-blue wrapper, brown work boots, and interchangeable facial expressions.

- Consistent, original cartoon artwork with clear silhouettes and a restrained palette.
- Modular cutout characters with individually animated limbs, facial features, weapons, and removable blueberry ammunition.
- Use simple rotation, position, scale, timing, and squash-and-stretch animation in Godot.
- Use limited frame-by-frame animation only where it improves readability, personality, or effects.
- Favor reusable sprite components, backgrounds, and tilesets.
- Keep editable Inkscape/Krita master artwork alongside exported PNG/SVG production assets.
- Avoid unnecessary photorealism, heavy 3D rendering, and elaborate cinematics.
- Establish final sprite sizes, pivot conventions, palette, and asset naming before mass production.
- Use original or appropriately licensed artwork, music, fonts, sound, code, and other assets; retain relevant attribution and license records.

## 8. Development workflow and scope control

The recommended sequence is:

1. Establish project architecture, named input actions, collision layers, and a test arena.
2. Build Mortimer's basic motion and modular animation.
3. Implement one weapon, Berry Bombs, damage, one enemy, and environmental interactions.
4. Build and test one complete representative level.
5. Profile the vertical slice on minimum-spec hardware; fix performance and usability issues.
6. Expand to the remaining levels using validated, reusable systems.
7. Complete story, audio, menus, accessibility options, balancing, and final polish.
8. Package, test, and release the complete game.

Every proposed feature must answer four questions:

- Does it make the game more enjoyable or improve a necessary requirement?
- Does it fit the established scope and lore?
- Can we build, test, and maintain it?
- Is its development cost justified?

If not, put it in a backlog rather than the active roadmap. A proposed feature cannot violate a hardline without the project owner's explicit approval and a charter revision.

Functionality before polish; prove the core mechanic before expanding it. Work in small, testable increments.

## 9. Release validation and acceptance

### Reference hardware

| Device / configuration | Validation purpose |
| --- | --- |
| Raspberry Pi 4, 2 GB RAM, ARM64, lightweight desktop | Minimum-spec RAM, integrated graphics, ARM64, and 30 FPS performance |
| Machin-Shin, 2012 Intel Mac Mini, macOS Catalina 10.15, Intel HD 4000 | Legacy macOS, Intel graphics, and compatibility baseline |
| Legacy Windows 10 x86_64 PC with supported integrated graphics | Windows, CPU/GPU baseline, memory, installer and offline validation |
| Arch workstation | Development, high-spec behavior, 60 FPS cap, and native Linux testing |
| Tested Debian, Fedora, openSUSE, Arch environments | Native package installation, dependency, update, and removal validation |

Use actual hardware for minimum-spec performance results; a VM or container may supplement compatibility and packaging tests but cannot establish real GPU performance. Test Apple Silicon separately. Where a reference machine cannot run its OS comfortably with 2 GB total RAM, the supported configuration must be explicitly qualified rather than assumed.

### Release checklist

- [ ] Complete start-to-finish playthrough, including the definitive ending.
- [ ] Clean installations from each intended distribution package.
- [ ] Launch and complete gameplay without internet access.
- [ ] Correct keyboard and controller input; responsive menu and HUD at supported resolutions.
- [ ] No missing content or mechanics at lowest graphics settings.
- [ ] Sustained 30 FPS on minimum hardware during demanding representative gameplay, with acceptable frame pacing.
- [ ] Enforced 60 FPS maximum during gameplay on capable hardware.
- [ ] Stable operation on a 2 GB total-RAM reference system; measure system usage, peak process memory, and swapping.
- [ ] Complete installation footprint at or below 6 GB, measured according to Section 4.
- [ ] No progressive memory leaks or crashes across repeated level transitions and extended play.
- [ ] Saves and restored progress work correctly, including after restart.
- [ ] Licenses, attributions, platform prerequisites, and tested configurations documented.
- [ ] Every advertised platform and architecture verified; disclose any untested configurations.

Record results, game version, OS/driver versions, hardware, resolution, graphics preset, and test procedure before declaring platform support.

## 10. Player ownership and commercial hardlines

- A complete offline-capable game at purchase.
- No subscriptions, mandatory game accounts, mandatory online authentication, or internet-dependent gameplay.
- No microtransactions, loot boxes, advertising, energy timers, or intentionally withheld base-game content.
- No intrusive telemetry or intrusive DRM.
- Community-created mods hosted by the project remain free, subject to appropriate licenses and safety considerations.
- Respect players' ownership and their ability to play the version they purchased; optional updates must not be required for normal offline play.
- Optional physical distribution is compatible with this philosophy, but final packaging, terms, and pricing are separate decisions.

The current release is a commercial product, not a live-service platform.

## 11. Future mobile ports

Mobile development is conditional on successful completion and performance validation of the desktop game. It must not increase the scope of the first release.

Proposed release phases:

1. Desktop: Windows, macOS, and Linux, including the Raspberry Pi target.
2. Android phones and tablets.
3. iPhone and iPad.

Prepare for the future by using input actions, responsive UI, local saves, portable gameplay logic, and efficient assets. Future mobile ports must provide the same complete game with suitable touch and controller input, device-safe layouts, and scalable rendering; no advertising, subscriptions, energy timers, or reduced gameplay content.

Final mobile OS baselines, device testing, distribution, and signing/toolchain requirements will be decided when the ports are undertaken. The iOS/iPadOS release will require a suitable current Apple build environment; the Catalina Mac Mini is not assumed to meet future App Store submission requirements.

## 12. Technical references

- Godot 4.6 system requirements: https://docs.godotengine.org/en/4.6/about/system_requirements.html
- Godot 4.6 project exports: https://docs.godotengine.org/en/4.6/tutorials/export/exporting_projects.html
- Godot 4.6 Linux exports: https://docs.godotengine.org/en/4.6/tutorials/export/exporting_for_linux.html
- Godot 4.6 Android exports: https://docs.godotengine.org/en/4.6/tutorials/export/exporting_for_android.html
- Apple distribution requirements (review again before porting): https://developer.apple.com/support/upcoming-requirements/

---

**Never Halfway.**

Build a complete game. Keep it simple. Respect the player. Optimize for the weakest supported hardware and let newer hardware run it effortlessly.
