![Banner](assets/banner.png)

# 🌊 Clean It Up! : Channel Blue

<div align="center">

[![Leia em português](https://img.shields.io/badge/LEIA%20EM%20PORTUGU%C3%8AS-009C3B?style=for-the-badge)](pt-BR/README.md)
[![Technical documentation](https://img.shields.io/badge/TECHNICAL%20DOCS-1E293B?style=for-the-badge)](docs/README.md)

![GDevelop](https://img.shields.io/badge/Engine-GDevelop%205-4F46E5?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square)
![Completed](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)
[![MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](LICENSE)

**A 2D top-down educational game built with GDevelop 5.**

[![Play in your browser](https://img.shields.io/badge/PLAY%20NOW-GD.games-0B3D91?style=for-the-badge)](https://gd.games/kayozkx/clean-it-up)

</div>

## 📥 Download

[![Download](https://img.shields.io/badge/Download-Windows-0078D4?style=for-the-badge)](https://github.com/kayo-willian/channel-blue/releases/latest)

## 📋 Table of Contents

- [About the Game](#about-the-game)
- [How to Play](#how-to-play)
- [Repository Structure](#repository-structure)
- [Controls](#controls)
- [Characters and Objects](#characters-and-objects)
- [Stage Comparison](#stage-comparison)
- [Extensions Used](#extensions-used)
- [Part 1 — The Beginning of the Mission](#part-1)
  - [Scene 1 — Intro](#scene-1)
  - [Scene 2 — Main Menu](#scene-2)
  - [Scene 3 — Stage 1 Transition](#scene-3)
  - [Scene 4 — Stage 1: Lake](#scene-4)
  - [Scene 5 — Game Over 1](#scene-5)
- [Part 2 — The Current](#part-2)
  - [Scene 6 — Stage 2 Transition](#scene-6)
  - [Scene 7 — Stage 2: River](#scene-7)
  - [Scene 8 — Game Over 2](#scene-8)
- [Part 3 — The Abyss](#part-3)
  - [Scene 9 — Stage 3 Transition](#scene-9)
  - [Scene 10 — Stage 3: Sea](#scene-10)
  - [Scene 11 — Game Over 3](#scene-11)
  - [Scene 12 — Victory](#scene-12)
- [Credits](#credits)
- [What I Learned](#what-i-learned)
- [Challenges Faced](#challenges-faced)
- [Project Results](#project-results)
- [Inspirations](#inspirations)
- [Author](#author)

<a name="about-the-game"></a>
## 🎮 About the Game

Channel Blue is a water spirit who travels through three aquatic ecosystems, collecting trash and facing predators corrupted by pollution. The goal is to restore the environmental balance of each ecosystem, stage by stage.

**Genre:** Action / Educational / Top-Down
**Platform:** PC (Windows) and Mobile (Android)
**Engine:** GDevelop 5
**Playtime:** ~15 minutes (3 stages, ~5 min each)

<a name="how-to-play"></a>
## 🎯 How to Play

1. Move Channel Blue through the scenario using the arrow keys or the virtual joystick.
2. Collect the trash that flows through the ecosystem.
3. Avoid obstacles and predators — each collision costs a life.
4. Reach the collection goal before time runs out.
5. Restore all three ecosystems to win.

<a name="repository-structure"></a>
## 📂 Repository Structure

```text
channel-blue/
├── assets/
│   ├── banner.png
│   ├── scenes/
│   ├── events/
│   │   ├── intro/
│   │   ├── menu/
│   │   ├── transition-1/
│   │   ├── stage-1/
│   │   ├── game-over-1/
│   │   ├── transition-2/
│   │   ├── stage-2/
│   │   ├── game-over-2/
│   │   ├── transition-3/
│   │   ├── stage-3/
│   │   ├── game-over-3/
│   │   └── victory/
│   ├── gameplay/
│   └── objects/
├── docs/
│   ├── README.md
│   ├── game-mechanics.md
│   ├── scene-flow.md
│   └── technical-reference.md
├── pt-BR/
│   ├── README.md
│   └── docs/
│       ├── README.md
│       ├── mecanicas-do-jogo.md
│       ├── fluxo-de-cenas.md
│       └── referencia-tecnica.md
├── LICENSE
└── README.md
```

Visual assets are shared by both versions; media filenames use English. The original GDevelop captures retain their Portuguese interface.

<a name="controls"></a>
## 🕹️ Controls

### PC
| Key | Action |
|-----|--------|
| ↑ / W | Move up |
| ← / A | Move left |
| ↓ / S | Move down |
| → / D | Move right |

### Mobile
The game supports an on-screen virtual joystick, letting you play directly from your phone's browser on [GD.games](https://gd.games/kayozkx/clean-it-up).

![Joystick](assets/objects/joystick.png)

<a name="characters-and-objects"></a>
## 🎭 Characters and Objects

### 💧 Channel Blue — Protagonist

The guardian spirit of the waters. Controlled by the player, it travels through the three ecosystems collecting trash while dodging obstacles and predators. Has 5 directional animations: idle, up, down, right, and left.

![Channel Blue](assets/objects/channel-blue.png)

![Channel Blue](assets/objects/up.png)
![Channel Blue](assets/objects/down.png)
![Channel Blue](assets/objects/left.png)
![Channel Blue](assets/objects/right.png)

### 🗑️ Trash

Collectible items that flow through the scenario. Each stage features different types of waste representing real pollution found in these ecosystems.

| Stage | Trash Types |
|-------|-------------|
| Stage 1 — Lake | Plastic bottles, cans, plastic bags, packaging, glass bottles |
| Stage 2 — River | Styrofoam, diapers, PVC pipes, plastic bags, tires, glass bottles |
| Stage 3 — Sea | Barrels, packaging, straws, large plastic bottles, glass bottles |

![Trash](assets/objects/trash.png)

### 🚧 Obstacles

Elements that damage the player on collision. In Stages 2 and 3, nearby obstacles (under 400px) actively chase the player.

| Stage | Obstacle Types |
|-------|-----------------|
| Stage 1 — Lake | Rocks, floating logs, snakes, piranhas |
| Stage 2 — River | River rocks, long logs, whirlpools, alligators |
| Stage 3 — Sea | Naval mines, stingrays, jellyfish |

![Obstacles](assets/objects/obstacles.png)

### 🐊 Alligator — Stage 1 Predator

The lake's predator. Actively chases the player at 120px/s. Has a 3-second immunity window between hits. Sprite flips depending on the player's direction.
Larger size: 75x50px

![Alligator](assets/objects/alligator.png)

### 🐍 Water Snake — Stage 2 Predator

The river's predator. Faster than the Alligator, chasing at 140px/s. Same immunity and sprite-flipping system. Represents the ecological imbalance caused by pollution. Larger size: 80x55px

![Snake](assets/objects/water-snake.png)

### 🦈 Shark — Stage 3 Predator

The most dangerous predator in the game. Chases at 160px/s. Same immunity and sprite-flipping system. Larger size: 150x100px.

![Shark](assets/objects/shark.png)

### 📊 Interface — HUD

Text displayed during gameplay across all stages:

| Element | Position | Function |
|---------|----------|----------|
| Timer | Top-left corner | Remaining time in seconds |
| Lives | Top-left corner | Remaining lives |
| Goal | Top-left corner | Trash collected / Total required |

![HUD](assets/objects/hud-stage-1.png)  ![HUD](assets/objects/hud-stage-2.png)  ![HUD](assets/objects/hud-stage-3.png)

<a name="stage-comparison"></a>
## 📊 Stage Comparison

| Parameter | Stage 1 — Lake | Stage 2 — River | Stage 3 — Sea |
|-----------|-----------------|-------------------|------------------|
| Trash Goal | 15 items | 25 items | 35 items |
| Lives | 3 | 4 | 5 |
| Initial trash speed | 80 px/s | 100 px/s | 100 px/s |
| Initial obstacle speed | 60 px/s | 100 px/s | 100 px/s |
| Obstacle chase force | — | 110 px/s | 120 px/s |
| Trash Spawn Rate | every 2s | every 1s | every 0.8s |
| Obstacle Spawn Rate | every 3s | every 2s | every 2s |
| Current | ❌ | ✅ 125px/s | ✅ 140px/s |
| Chasing Obstacles | ❌ | ✅ | ✅ |
| Predator | Alligator | Water Snake | Shark |
| Predator Speed | 120 px/s | 140 px/s | 160 px/s |
| Predator Persists | ✅ | ✅ | ✅ |

<a name="extensions-used"></a>
## 🧩 Extensions Used

| Extension | Function |
|-----------|----------|
| TopDownMovementAnimator | Character directional animations |
| TopDownCornerSliding | Smooth corner sliding |
| BehaviorRemapper | Control remapping |
| SpriteMultitouchJoystick | Virtual joystick for mobile play |
| Gamepads | External controller support |

Further reference: [game mechanics](docs/game-mechanics.md) · [scene flow](docs/scene-flow.md) · [technical reference](docs/technical-reference.md).

<a name="part-1"></a>
## 📖 Part 1 — The Beginning of the Mission

<a name="scene-1"></a>
### 🎬 Scene 1 — Intro

The game's first screen. Shows a sequence of 3 animated slides before automatically moving to the Main Menu.

![Intro](assets/scenes/intro-slide-1.png)

![Intro](assets/scenes/intro-slide-2.png)

![Intro](assets/scenes/intro-slide-3.png)

#### Event Group: Transition from Splash to Intro to Menu

Three timed slides are displayed in sequence.

![Intro Events](assets/events/intro/intro-events.png)

<a name="scene-2"></a>
### 🏠 Scene 2 — Main Menu

Starting screen with ambient music and a Play button. A 1-second delay (`DelayMenu`) prevents an accidental click from the previous scene from skipping ahead immediately.

![Main Menu](assets/scenes/menu.png)

#### Event Group: Main Menu

![Menu Events](assets/events/menu/menu-events.png)

<a name="scene-3"></a>
### 📜 Scene 3 — Stage 1 Transition

Shows 5 narrative slides telling Channel Blue's story and introducing the controls before entering Stage 1. Each slide is timed via `Timecontrole1`.

![Stage 1 Transition](assets/scenes/transition-1-slide-1.png)

![Stage 1 Transition](assets/scenes/transition-1-slide-2.png)

![Stage 1 Transition](assets/scenes/transition-1-slide-3-alternate.png)

![Stage 1 Transition](assets/scenes/transition-1-slide-4.png)

![Stage 1 Transition](assets/scenes/transition-1-slide-5.png)

#### Event Group: Stage 1 Transition

![Stage 1 Transition Events](assets/events/transition-1/transition-1-events.png)

<a name="scene-4"></a>
### 🏞️ Scene 4 — Stage 1: Lake — Forgotten Waters

The player begins their journey in a polluted, forgotten lake. Goal: collect 15 pieces of trash within 300 seconds, with 3 lives. Predator: Alligator (120px/s). No current.

![Stage 1](assets/scenes/stage-1.png)

#### 🎥 Gameplay

![Stage 1 Gameplay](assets/gameplay/stage-1-lake.gif)

#### 🔵 Initialization

Sets all initial variables: score, lives, trash collected, goal, stage-finished flag, remaining time. Starts all timers and the music. Keeps the player within the screen boundaries.

![Stage 1 — Initialization](assets/events/stage-1/stage-1-initialization.png)

#### 🟡 Timer

Calculates and displays remaining time by subtracting elapsed time from 300 seconds, using `TimerElapsedTime`.

![Stage 1 — Timer](assets/events/stage-1/stage-1-timer.png)

#### 🟢 Spawn

Spawns trash every 2 seconds and obstacles every 3 seconds at random positions at the top of the screen, with a constant downward force.

![Stage 1 — Spawn](assets/events/stage-1/stage-1-spawn.png)

#### ⚫ Screen Cleanup

Removes trash (Y≥723) and obstacles (Y≥780) that go past the bottom screen boundary.

![Stage 1 — Screen Cleanup](assets/events/stage-1/stage-1-cleanup.png)

#### 🔴 Collisions

Collision with trash: +1 toward the goal = +1 trash collected, plays a sound effect. Collision with obstacle: -1 life, -1 from `LixoColetado`, obstacle deleted. If lives reach 0: Game Over.

![Stage 1 — Collisions](assets/events/stage-1/stage-1-collisions.png)

#### 🟠 Stage Transition

Upon reaching the 15-trash goal: background changes to a clean lake, objects are removed, a transition timer starts, and after 3 seconds the game moves to the Stage 2 transition. If time runs out: Game Over.

![Stage 1 — Stage Transition](assets/events/stage-1/stage-1-transition.png)

#### 🟣 Predator — Alligator

Actively chases the player with 120px/s force. Has a 3-second immunity window between hits. Sprite flips according to the player's direction.

![Stage 1 — Alligator](assets/events/stage-1/stage-1-predator.png)

<a name="scene-5"></a>
### 💀 Scene 5 — Game Over 1

Shown when the player loses all lives or runs out of time in Stage 1. Has two buttons:
- **Restart** → goes directly back to Stage 1
- **Menu** → returns to the Main Menu

![Game Over 1](assets/scenes/game-over-1.png)

#### Event Group: Game Over 1

![Game Over 1 Events](assets/events/game-over-1/game-over-1-events.png)

<a name="part-2"></a>
## 📖 Part 2 — The Current

<a name="scene-6"></a>
### 📜 Scene 6 — Stage 2 Transition

Shows the presentation screen for Stage 2, titled "River: Dirty Current," before the stage begins. 3-second timer.

![Stage 2 Transition](assets/scenes/transition-2-slide-1.png)

![Stage 2 Transition](assets/scenes/transition-2-slide-2.png)

![Stage 2 Transition](assets/scenes/transition-2-slide-3.png)

#### Event Group: Stage 2 Transition

![Stage 2 Transition Events](assets/events/transition-2/transition-2-events.png)

<a name="scene-7"></a>
### 🌊 Scene 7 — Stage 2: River — Dirty Current

Increased difficulty with faster trash and obstacles. New mechanic: a constant 125px/s current pushes the player to the right. Goal: 25 trash items. Predator: Water Snake (140px/s).

![Stage 2](assets/scenes/stage-2.png)

#### 🎥 Gameplay

![Stage 2 Gameplay](assets/gameplay/stage-2-river.gif)

#### 🔵 Initialization 2

Same structure as Stage 1 with different values: 4 lives, goal of 25, higher speeds. Adds the current timer and the Water Snake spawn.

![Stage 2 — Initialization](assets/events/stage-2/stage-2-initialization.png)

#### 🟡 Timer 2

Same system as Stage 1 — displays remaining time in seconds.

![Stage 2 — Timer](assets/events/stage-2/stage-2-timer.png)

#### 🟢 Spawn 2

Trash spawns every 1 second at 100px/s. Obstacles every 2 seconds. The current applies a constant force of 125px/s at 0° (rightward) on the player.

![Stage 2 — Spawn](assets/events/stage-2/stage-2-spawn.png)

#### ⚫ Screen Cleanup 2

Removes trash (Y≥723) and obstacles (Y≥780).

![Stage 2 — Screen Cleanup](assets/events/stage-2/stage-2-cleanup.png)

#### 🔴 Collisions 2

Same logic as Stage 1. Goal display updated to "/25". Obstacles within 400px of the player start chasing them. Obstacle collisions also subtract 2 from `LixoColetado`, as recorded in the event.

![Stage 2 — Collisions](assets/events/stage-2/stage-2-collisions.png)

#### 🟠 Stage Transition 2

Upon reaching 25 trash items: background changes to a clean river, the snake and objects are deleted, and the game moves to the Stage 3 transition after 3 seconds.

![Stage 2 — Stage Transition](assets/events/stage-2/stage-2-transition.png)

#### 🟣 Predator — Water Snake

Chases at 140px/s — faster than the Alligator. Same immunity and sprite-flipping system.

![Stage 2 — Water Snake](assets/events/stage-2/stage-2-predator.png)

<a name="scene-8"></a>
### 💀 Scene 8 — Game Over 2

Shown when the player loses all lives or runs out of time in Stage 2. Has two buttons:
- **Restart** → goes directly back to Stage 2
- **Menu** → returns to the Main Menu

![Game Over 2](assets/scenes/game-over-2.png)

#### Event Group: Game Over 2

![Game Over 2 Events](assets/events/game-over-2/game-over-2-events.png)

<a name="part-3"></a>
## 📖 Part 3 — The Abyss

<a name="scene-9"></a>
### 📜 Scene 9 — Stage 3 Transition

Shows the presentation screen for Stage 3, titled "Sea: Plastic Abyss." 3-second timer.

![Stage 3 Transition](assets/scenes/transition-3-slide-1.png)

![Stage 3 Transition](assets/scenes/transition-3-slide-2.png)

![Stage 3 Transition](assets/scenes/transition-3-slide-3.png)

#### Event Group: Final Transition

![Stage 3 Transition Events](assets/events/transition-3/transition-3-events.png)

<a name="scene-10"></a>
### 🌐 Scene 10 — Stage 3: Sea — Plastic Abyss

The hardest stage. Trash and obstacles with an initial force of 100px/s and obstacle chase force of 120px/s, a sea current, chasing obstacles, and a Shark that persists on screen. Goal: 35 trash items.

![Stage 3](assets/scenes/stage-3.png)

#### 🎥 Gameplay

![Stage 3 Gameplay](assets/gameplay/stage-3-sea.gif)

#### 🔵 Initialization 3

Goal of 35 trash items, epic music. Adds the Shark timer. Identical structure to previous stages, with maximum values.

![Stage 3 — Initialization](assets/events/stage-3/stage-3-initialization.png)

#### 🟡 Timer 3

Same system as the previous stages.

![Stage 3 — Timer](assets/events/stage-3/stage-3-timer.png)

#### 🟢 Spawn 3

Trash every 0.8 seconds at 100px/s. Obstacles every 2 seconds at 100px/s. Current at 140px/s. All obstacles within 400px chase the player.

![Stage 3 — Spawn](assets/events/stage-3/stage-3-spawn.png)

#### ⚫ Screen Cleanup 3

Removes trash (Y≥723) and obstacles (Y≥780).

![Stage 3 — Screen Cleanup](assets/events/stage-3/stage-3-cleanup.png)

#### 🔴 Collisions 3

Same logic. Goal display updated to "/35". Obstacle collisions also subtract 2 from `LixoColetado`, as recorded in the event.

![Stage 3 — Collisions](assets/events/stage-3/stage-3-collisions.png)

#### 🟠 Stage Transition 3

Upon reaching 35 trash items: background changes to a clean ocean, and after 3 seconds the game moves to the Victory screen.

![Stage 3 — Stage Transition](assets/events/stage-3/stage-3-transition.png)

#### 🟣 Predator — Shark

The most dangerous predator. 160px/s, persists on screen as a constant threat. Size 150x100px. Same immunity and sprite-flipping system.

![Stage 3 — Shark](assets/events/stage-3/stage-3-predator.png)

<a name="scene-11"></a>
### 💀 Scene 11 — Game Over 3

Shown when the player loses all lives or runs out of time in Stage 3. Has two buttons:
- **Restart** → goes directly back to Stage 3
- **Menu** → returns to the Main Menu

![Game Over 3](assets/scenes/game-over-3.png)

#### Event Group: Game Over 3

![Game Over 3 Events](assets/events/game-over-3/game-over-3-events.png)

<a name="scene-12"></a>
### 🏆 Scene 12 — Victory

Final screen shown after completing all 3 stages. Two timed celebration slides with triumphant music. After 11 seconds, shows the final screen with the logo and a button to return to the Menu.

![Victory](assets/scenes/victory-slide-1.png)
![Victory](assets/scenes/victory-slide-2.png)
![Victory](assets/scenes/victory-slide-3.png)

#### Event Group: Victory

![Victory Events](assets/events/victory/victory-events.png)

<a name="credits"></a>
## 🎨 Credits

| Resource | Tool | Use |
|----------|------|-----|
| Sprites and backgrounds | ChatGPT (DALL-E) | Characters, objects, and backgrounds |
| Interfaces | Canva Magic Media | HUD and menus |
| Music | Suno.ai | Soundtrack |
| Sound effects | Freesound.org | Gameplay sounds |
| Engine and visual tools | GDevelop 5 | Development, events, logic, and game publishing |

<a name="what-i-learned"></a>
## 📚 What I Learned

- Structuring games into scenes and events in GDevelop
- Building stage systems with progressive difficulty
- Developing 2D top-down games
- Designing interfaces and HUDs for games
- Publishing games for PC and Mobile

<a name="challenges-faced"></a>
## ⚔️ Challenges Faced

- Implementing the predator-chasing system without freezing the game
- Balancing progressive difficulty across the three stages
- Adapting controls to work well on both PC and mobile
- Optimizing object spawning to avoid performance overload

<a name="project-results"></a>
## 📊 Project Results

| Metric | Result |
|--------|--------|
| Scenes developed | 12 |
| Playable stages | 3 |
| Playtime | ~15 minutes |
| Platforms | PC and Mobile |
| Published on | [GD.games](https://gd.games/kayozkx/clean-it-up) |

**Implemented systems:**
- ✅ Trash collection with per-stage goals
- ✅ Lives system
- ✅ Countdown timer
- ✅ Predators with chasing AI
- ✅ Current (Stages 2 and 3)
- ✅ Virtual joystick for Mobile
- ✅ Intro, transition, and victory screens

<a name="inspirations"></a>
## 💡 Inspirations

- The name "Channel Blue" was inspired by Frank Ocean's album "Channel Orange"
- The connection between the artist's name "Ocean" and the game's aquatic ecosystems made the reference feel even more natural
- I had always wanted to make a game, and this project was my first chance to make that happen
- Concern about pollution in aquatic ecosystems around the world
- A desire to create something accessible and fun
- A wish to combine entertainment with environmental awareness in a single experience
- Curiosity about building a game from scratch using modern tools

<a name="author"></a>
## 👤 Author

Developed by **Kayozkx**

> A project focused on environmental education and the preservation of aquatic ecosystems.

> Development started — May 26, 2026.
