# Wee Woo Run

**Steal a device. Switch the world. Lose the police.**

**[Play in your browser](https://jassu75.github.io/Wee-Woo-Run/)** · **[Download the WebGL build](https://github.com/jassu75/Wee-Woo-Run/releases/latest)**

Wee Woo Run is a single-player 3D arcade driving game built in Unity. A stolen device lets you switch between Day and Night, turning a police chase into a moving puzzle: the road stays the same, but the obstacles ahead change with the world. Your car drives forward automatically. You steer, choose when to switch and launch across gaps while the police stay on your tail.

The getaway spans five destinations, each with its own scenery, hazards, music and escape sequence. Learn the rules in Training, then take on any level from the start.

![Actual City gameplay with the player car and road obstacles](Docs/Images/City.png)

*All screenshots in this README were captured from the actual game running in Unity.*

## At a glance

- **One button changes the road.** Switch between Day and Night to pass through obstacles that belong to the other world.
- **Time your escape.** Shared moving hazards advance in Day and freeze in Night, creating openings you can hold in place.
- **Take the leap.** Launch in one world, switch in midair and land in the other.
- **Five distinct destinations.** Navigate urban traffic, mountain rockslides, helicopter attacks, black ice and a desert sandstorm.
- **Quick checkpoint retries.** One hit means a crash, but you restart at the last checkpoint rather than replaying the whole level.
- **A chase with a story.** Illustrated story panels introduce the stolen device, themed escapes close each destination, and Desert brings the campaign to its finale.
- **Replay at your own pace.** Every destination is available immediately, and completed levels remain playable with completion saved locally.

## How to play

Your goal is to reach the end of the course and lose the police. Forward movement is automatic, so focus on steering and reading both worlds.

**Read the outlines.** Stationary obstacles and oncoming traffic belong to either Day or Night. In the other world, they appear as dashed outlines that you can drive through. Day outlines are yellow; Night outlines are black. Switch before entering a blocker: changing worlds while inside an obstacle that becomes solid causes a crash.

**Freeze an opening.** Shared hazards such as rolling boulders, crossing animals and airborne dolphins remain solid in both worlds. They move in Day and stop in Night. Wait for a clear route, freeze it, then drive through. Oncoming traffic follows its own world-specific rule; it does not freeze like shared movers.

**Switch during jumps.** Each regular level section ends with a large ramp. Take off in the ramp's world and switch before touching down in the opposite world. After a successful landing, the short recovery deck supports both worlds. Landings normally save a checkpoint; Desert places its saves before difficult ramps and the storm.

**Recover and try again.** A collision lets the police catch you and triggers an automatic checkpoint retry. Falling off the road or missing a landing also sends you back. Finishing a level saves its completion before the getaway cinematic begins.

## Explore the levels

All destinations are open from the start. Follow the numbered route for the full journey, or replay a favorite challenge directly from level select.

### 0 — Training

A practice depot introduces the controls one step at a time before the chase begins. Learn to steer around obstacles, switch through a blocked road, pass world-specific traffic and freeze a moving hazard. Short demonstrations lead into stretches where you put each rule into practice.

The final jump brings those lessons together: launch in one world, switch in the air and land in the other. Training has checkpoints and a quiet setting so you can get comfortable with the timing before taking on the five destinations.

### 1 — City

The getaway begins with a short, skippable comic about the stolen Day/Night device, the alarm and the police chase. From there, you head through lively streets lined with shops, pedestrians and warm streetlights that come on after dark.

City establishes the rhythm of the game: steer around traffic, read the sun and moon markings, and switch worlds to turn solid roadblocks into passable outlines. Ramps punctuate the chase with jumps that demand a switch before landing. Reach the end to slip through a closing service passage and leave the cruiser behind.

![City gameplay at Night](Docs/Images/CityNight.png)

### 2 — Mountain / Rockslide Pass

Rockslide Pass takes the chase onto winding alpine roads above a misty valley. The route climbs and descends between cliffs, waterfalls and cable cars, while rolling boulders and crossing goats make the road itself a timing challenge. Night freezes these hazards, but switching back to Day starts them moving again.

Alternating rockslide walls force repeated world changes, and broken stretches of guardrail leave exposed drops on the outside of selected bends. Collect Day rocket crates to automatically attack police drones overhead, then watch for eagles gliding across the gorge jumps. The escape ends at a stone tunnel, where an avalanche gate cuts off pursuit.

![Mountain gameplay with rockslide hazards](Docs/Images/Mountain.png)

### 3 — Ocean

Ocean follows elevated coastal roads past islands, docks and open water, with a police helicopter adding pressure from above. Its attacks leave warning markers before missiles hit the road. Switching to Night freezes incoming missile clocks, giving you time to find an opening, but debris that has already landed remains dangerous.

Optional Day rocket pickups automatically fire homing rockets at the helicopter. Six hits bring it down and stop the bombing; collecting every rocket is not required to finish. On the road, traffic and moving spike platforms compete for space, while giant dolphins cross the long jumps. Time their movement, freeze a safe passage and make it to the departing ferry.

![Ocean coastal gameplay](Docs/Images/Ocean.png)

### 4 — Snow

Snow changes how the car handles. Long stretches of black ice make steering build into a slide, and releasing the controls does not immediately straighten the car. Countersteer to slow the sideways drift, especially when a bend threatens to carry you toward the road edge.

Barricades, oncoming cars and alternating Day/Night closures demand careful positioning while you manage that momentum. Some sequences leave just one lane open, then change which world blocks it farther ahead. Snow rewards looking ahead and making controlled corrections beneath snowy peaks and a bright Night aurora, before the final passage escape.

![Snow gameplay on an icy road](Docs/Images/Snow.png)

### 5 — Desert

The final destination stretches across six sections of canyon bends, dunes and oases, including a dedicated sandstorm field. Sandstone formations and cactus stands block different worlds, while camel caravans and tumbleweeds cross the road. These shared movers keep moving in Day and freeze wherever they are when you switch to Night.

The airborne challenges grow more demanding too: vultures and flocks sweep across the jumps, building toward a final crossing with two waves of flying hazards. Checkpoints sit before the toughest stretches so you can refine each attempt. Survive the storm and final ramps to reach the campaign's extended escape, dawn overlook and closing comic.

![Desert gameplay on a canyon road](Docs/Images/Desert.png)

## Controls

| Action | Keyboard |
| --- | --- |
| Steer left / right | A / D or left / right arrow keys |
| Switch Day / Night | Space |
| Pause / resume | Esc or the on-screen pause button |
| Continue past Training prompts or results | Enter |
| Skip a level introduction | Enter, Esc or the on-screen Skip button |

On touch devices, use the left/right buttons to steer and the sun/moon button to switch worlds. Tap to continue past a Training prompt. The landscape interface fits within the screen's safe area.

Rocket pickups fire automatically. Music and effects have separate volume sliders in the pause menu, and those settings are saved.

## Tech stack

| Technology | Role in the project |
| --- | --- |
| **Unity 6 — 6000.3.23f1** | Game engine, Editor, scenes and builds |
| **C#** | Driving simulation, world switching, level layouts, hazards, UI and progression |
| **Universal Render Pipeline — 17.3.0** | Rendering, with custom shaders for stylized surfaces, lighting and environment effects |
| **Unity UI / uGUI — 2.0.0 and TextMesh Pro** | Level select, HUD, pause menus, story panels and readable text |
| **Unity Input System — 1.20.0** | Installed input package; the game provides keyboard and on-screen touch controls |
| **Unity audio / AudioSource** | Music and effects playback, volume controls and world-dependent audio treatment |
| **PlayerPrefs** | Local level completion and audio preferences |
| **Unity Test Framework — 1.6.0 / NUnit** | Automated checks for course rules, driving behavior, presentation and scene flow |
| **Git and Git LFS** | Source control and storage for large game assets |
| **Python, Swift and PowerShell tools** | Supporting artwork and audio generation scripts under `Tools/` |

Exact package declarations are in [Packages/manifest.json](Packages/manifest.json). The project includes a [WebGL build helper](Assets/Editor/WebGLPlaytestBuild.cs) for browser playtests.

## Getting started

### Requirements

- Unity Hub and **Unity 6000.3.23f1**.
- Git and Git LFS to download the complete asset files.
- The Unity **WebGL Build Support** module if you want to build a browser version.

### Clone and open

```sh
git lfs install
git clone https://github.com/jassu75/Wee-Woo-Run.git
cd Wee-Woo-Run
git lfs pull
```

1. In Unity Hub, add the cloned folder and open it with **6000.3.23f1**.
2. Allow Unity to import assets and resolve packages on the first launch.
3. Open `Assets/Scenes/WorldShift_Menu.unity`, or choose **The Outlaws > Levels > Play From Home Screen**.
4. Enter Play mode and choose Training or any destination.

If either current scene is missing, use **The Outlaws > Levels > Create Missing Game Scenes**. This preserves existing scenes and registers the menu and shared gameplay scene. Use **Reset Level Progress** in the Editor to clear saved completion.

### Build for WebGL

Install WebGL Build Support for the project's Unity version. Close the project in the Editor before launching a command-line build against the same checkout.

From the repository root, run this PowerShell command, adjusting the Editor path if needed:

```powershell
$unityEditor = 'C:\Program Files\Unity\Hub\Editor\6000.3.23f1\Editor\Unity.exe'
& $unityEditor -batchmode -quit -projectPath . -executeMethod WebGLPlaytestBuild.Build -buildOutput Builds/WebGL -logFile webgl-build.log
```

The helper builds the enabled scenes with Gzip compression and decompression fallback, then restores the previous project settings. Serve the output through a web server for browser testing.

## Project structure

```text
Assets/
  Editor/                 Scene setup and build tools
  Fonts/                  Bundled Barlow fonts and licenses
  Resources/              Runtime art, music, audio and story assets
  Scenes/                 Menu and shared gameplay scene
  Scripts/WorldShift/     Level layouts, simulation, hazards and presentation
  Shaders/                Custom rendering effects
  Tests/Editor/           Automated tests and gameplay capture helpers
Docs/
  Images/                 Actual gameplay screenshots used in this README
  Archive/                Historical modes, notes and retired scene tools
Packages/                 Unity package declarations and lock file
ProjectSettings/          Unity version, build scenes and project configuration
Tools/                    Supporting art and audio scripts
```

The current build has two scenes: `WorldShift_Menu` and `City_WorldShift`. Training and all five destinations use the same gameplay scene, with course data selecting the environment and layout.

## Development and testing

Level layouts live in `Assets/Scripts/WorldShift/WorldShiftLevelCourse.cs`. New courses should supply layout data rather than introduce another gameplay scene. `WorldShiftCity` handles the shared driving simulation, collisions, world switching and retries; separate presentation systems provide each destination's scenery, hazards, audio and cinematics.

Open Unity's Test Runner to run targeted Editor tests. Choose checks that match the change:

| Area | Relevant tests |
| --- | --- |
| Scenes and build setup | `WorldShiftSceneSetupTests` |
| Level rules, presentation and navigation | `WorldShiftLevelTests` and its partial files |
| Mountain layouts and keyboard driving | `WorldShiftLevelTests.Mountain.cs` |
| Snow layouts and ice handling | `WorldShiftLevelTests.Snow.cs` |
| Desert layouts and hazards | `DesertLevelCourseTests` |
| Shared jumps and landings | `WorldShiftRelayTests` |

For gameplay changes, verify the relevant mechanics and inspect a representative view. Documentation-only changes need a diff and link review. Read [AGENTS.md](AGENTS.md) before changing the project for the current gameplay rules and working conventions.

## Further documentation

- [Documentation index](Docs/README.md)
- [Architecture and code map](Docs/ARCHITECTURE.md)
- [Current scenes](Docs/SCENES.md)
- [Obstacle visual rules](Docs/OBSTACLE_VISUAL_RULES.md)
- [Road geometry and tuning](Docs/CURVED_ROADS.md)
- [Ocean level notes](Docs/LEVEL3_OCEAN.md)
- [Desert level notes](Docs/LEVEL2_DESERT.md)
- [Analytics reference](Docs/ANALYTICS.md)

The project builds on Team 19's Money Heist and Team 21's Redline Run. See the [integration history](Docs/INTEGRATION.md) and [contribution records](Docs/TeamContribution.md) for that provenance. The older endless escape mode is no longer accessible from the menu; its rules remain in the [legacy archive](Docs/Archive/LEGACY_ENDLESS_ESCAPE.md).

## Asset credits

Each destination features music by **Kevin MacLeod**, licensed under **Creative Commons Attribution 4.0**. Track names, source URLs and license details are preserved in the [music credits](Assets/Resources/WorldShiftMusic/CREDITS.txt) and the in-game pause menu.

The interface uses bundled **Barlow** fonts. Their source information and **SIL Open Font License** are included in [Assets/Fonts/Barlow](Assets/Fonts/Barlow).

**Contributors:** Drew Carroll, Khalid (Data-Driven-Motors), Lydia Chatziioannou, Tejas Vinayaka Rao Kangod and Tianyu He.
