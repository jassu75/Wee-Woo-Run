# Wee Woo Run

**Steal a device. Switch the world. Lose the police.**

Wee Woo Run is a stylized 3D arcade driving game built in Unity. After stealing a device that switches between Day and Night, you race through city streets, mountain passes, coastal roads, black ice and desert storms with the police on your tail. The car drives forward automatically; you steer, read the road and switch worlds to create a way through.

![City level artwork: a maroon getaway car pursued by police through illuminated streets](Assets/Resources/WorldShiftLevelCards/City.png)

*Illustrated City destination card used in the game.*

## Run locally

1. Install Unity **6000.3.23f1** through Unity Hub and add this repository as a project.
2. Open `Assets/Scenes/WorldShift_Menu.unity`, or choose **The Outlaws > Levels > Play From Home Screen**.
3. Enter Play mode and pick a level.

## How it plays

- The home screen lists the levels: **0 Training, 1 City, 2 Mountain, 3 Ocean, 4 Snow, 5 Desert**. Every level is open from the start.
- Still obstacles belong to Day or Night. The other world's obstacles show as dashed outlines (Day yellow, Night black): you can drive through dashes, but switching while inside one is a crash. Oncoming traffic belongs to one world too.
- Anything that slides sideways or rolls toward you exists in both worlds, stays orange, moves in Day and freezes in Night.
- Mountain starts with a short, skippable close-up of its first rocket crate: collect it in Day to automatically attack the police drones. Checkpoint retries skip the introduction.
- Ocean adds an optional police helicopter: collect Day ammunition to auto-fire; Night freezes attack preparation. Hits weaken the helicopter and 6 bring it down. Missing ammo never fails the level.
- Training teaches each rule with green highway signs before the real levels.
- One hit and the police catch you (BUSTED); you restart at the last checkpoint.
- Beating a level saves your completion and plays a themed getaway scene. Completed levels remain replayable; Desert closes the campaign with a story finale.
- Every regular level section ends with a big ramp: launch in one world, switch in the air, land in the other. After a successful landing, the recovery deck exists in both worlds and Space responds immediately. Landings normally save a checkpoint; Desert places checkpoints before its toughest challenges.

The following in-game Training graphics illustrate switching and jumping:

| Switch worlds | Switch during a jump |
| --- | --- |
| ![Training sign showing Space switching a Day barrier into an open Night road](Assets/Resources/WorldShiftTrainingSigns/Switch.png) | ![Training sign showing a car launching in Day and switching to Night before landing](Assets/Resources/WorldShiftTrainingSigns/Ramp.png) |

## Explore the levels

Start with **0 — Training** to learn steering, world switching, freezing hazards and jumping. Then choose any destination. The images below are the game's illustrated destination cards.

| Destination | What to expect |
| --- | --- |
| ![City destination artwork](Assets/Resources/WorldShiftLevelCards/City.png) | **1 — City:** the stolen-device story begins with a police chase through city streets. Weave through traffic and switch past roadblocks. |
| ![Mountain destination artwork](Assets/Resources/WorldShiftLevelCards/Mountain.png) | **2 — Mountain / Rockslide Pass:** rolling boulders, crossing goats, exposed guardrail gaps, police drones and eagles over deep gorges. |
| ![Ocean destination artwork](Assets/Resources/WorldShiftLevelCards/Ocean.png) | **3 — Ocean:** coastal roads, helicopter missiles, optional homing rockets and giant dolphins crossing your jumps. Reach the ferry to escape. |
| ![Snow destination artwork](Assets/Resources/WorldShiftLevelCards/Snow.png) | **4 — Snow:** black ice carries your slide until you countersteer, while barriers and traffic demand quick world switches. |
| ![Desert destination artwork](Assets/Resources/WorldShiftLevelCards/Desert.png) | **5 — Desert:** canyon bends, camel caravans, tumbleweeds, airborne vultures and a sandstorm lead into the final getaway. |

**Reset Level Progress** in the Editor clears saved completion.

## Controls

| Action | Input |
| --- | --- |
| Steer | A/D or left/right arrow keys |
| Switch Day/Night | Space |
| Pause/resume | Esc or the on-screen pause button |
| Continue (Training signs, results) | Enter |

On touch devices, use the left/right buttons to steer and the sun/moon button to switch worlds. Tap anywhere to continue past a Training signboard. The original landscape view fits inside the screen's safe area, with margins where needed to keep the game and UI fully visible. You can preview this in Unity's Device Simulator.

## Adding or tuning a level

All layouts live in `Assets/Scripts/WorldShift/WorldShiftLevelCourse.cs`. Each level is a chain like
`.Day(50f, Middle).Night(100f, All).Slider(150f, 1f).Ramp(250f, D)`: offsets are metres from the section start, and `Ramp` ends the section. Every level shares the `City_WorldShift` scene, so you do not need a new scene. `WorldShiftLevelTests` checks that ramps stay clear and that walls leave room to switch.

The older endless escape (cash, garage, fuel, shooting, forks) is still in the code but is no longer reachable from the menu; its rules are [archived](Docs/Archive/LEGACY_ENDLESS_ESCAPE.md).

## Development documentation

- [Documentation index](Docs/README.md)
- [Level 5 Desert](Docs/LEVEL2_DESERT.md) and [Level 3 Ocean](Docs/LEVEL3_OCEAN.md)
- [Architecture and code map](Docs/ARCHITECTURE.md)
- [Road geometry and tuning](Docs/CURVED_ROADS.md)
- [Current game scenes](Docs/SCENES.md)
- [Working conventions](AGENTS.md)

For missing scenes, use **The Outlaws > Levels > Create Missing Game Scenes**. It preserves existing scenes and registers only the menu and shared gameplay scene.

Obsolete campaign, environment and validation scenes have been removed. Their scene-dependent tests and editor tools are preserved outside Unity in [the retired-scene archive](Docs/Archive/RetiredScenes/README.md). Shared driving code, prefabs, materials and mechanic implementations remain available.

The project builds on Team 19's Money Heist and Team 21's Redline Run; [integration history](Docs/INTEGRATION.md) and [contribution records](Docs/TeamContribution.md) preserve that provenance. See also [legacy references](Docs/Legacy/README.md) and [historical notes](Docs/Archive/README.md).

**Contributors:** Drew Carroll, Khalid (Data-Driven-Motors), Lydia Chatziioannou, Tejas Vinayaka Rao Kangod and Tianyu He.
