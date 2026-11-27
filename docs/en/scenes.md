# The 12 scenes

[Project overview](../../README.md) · [Português brasileiro](../pt-BR/scenes.md)

## Scene index

- [1. Intro](#scene-1) · [2. Main Menu](#scene-2) · [3. Stage 1 Transition](#scene-3) · [4. Stage 1: Lake — Forgotten Waters](#scene-4) · [5. Game Over 1](#scene-5)
- [6. Stage 2 Transition](#scene-6) · [7. Stage 2: River — Dirty Current](#scene-7) · [8. Game Over 2](#scene-8)
- [9. Stage 3 Transition](#scene-9) · [10. Stage 3: Sea — Plastic Abyss](#scene-10) · [11. Game Over 3](#scene-11) · [12. Victory](#scene-12)

## Part 1 — The Beginning of the Mission

<a id="scene-1"></a>

### Scene 1 — Intro

The game's first screen. Shows a sequence of 3 animated slides before automatically moving to the Main Menu.

![Intro](../../assets/cenas/intro_slide1.png)

![Intro](../../assets/cenas/intro_slide2.png)

![Intro](../../assets/cenas/intro_slide3.png)

#### Event Group: Transition from Splash to Intro to Menu

Three timed slides are displayed in sequence.

![Intro Events](../../assets/eventos/intro/intro_eventos.png)

<a id="scene-2"></a>

### Scene 2 — Main Menu

Starting screen with ambient music and a Play button. A 1-second delay (`DelayMenu`) prevents an accidental click from the previous scene from skipping ahead immediately.

![Main Menu](../../assets/cenas/menu.png)

#### Event Group: Main Menu

![Menu Events](../../assets/eventos/menu/menu_eventos.png)

<a id="scene-3"></a>

### Scene 3 — Stage 1 Transition

Five slides introduce Channel Blue’s story and the controls before Stage 1. Each slide is timed via `Timecontrole1`.

![Stage 1 Transition](../../assets/cenas/transicao1_slide1.png)

![Stage 1 Transition](../../assets/cenas/transicao1_slide2.png)

![Stage 1 Transition](../../assets/cenas/transicao1_slide3%281%29.png)

![Stage 1 Transition](../../assets/cenas/transicao1_slide4.png)

![Stage 1 transition, slide 5](../../assets/cenas/transicao1_slide5.png)

#### Event Group: Stage 1 Transition

![Stage 1 Transition Events](../../assets/eventos/transicao1/transicao1_eventos.png)

<a id="scene-4"></a>

### Scene 4 — Stage 1: Lake — Forgotten Waters

The player begins their journey in a polluted, forgotten lake. Goal: collect 15 pieces of trash within 300 seconds, with 3 lives. Predator: Alligator (120px/s). No current.

![Stage 1](../../assets/cenas/fase1.png)

#### Gameplay

![Stage 1 Gameplay](../../assets/gameplay/fase1_lago.gif)

[Lake event sheet](lake-events.md)

<a id="scene-5"></a>

### Scene 5 — Game Over 1

Shown when the player loses all lives or runs out of time in Stage 1. Has two buttons:
- **Restart** → goes directly back to Stage 1
- **Menu** → returns to the Main Menu

![Game Over 1](../../assets/cenas/fimjogo1.png)

#### Event Group: Game Over 1

![Game Over 1 Events](../../assets/eventos/fimdejogo1/fimjogo1_eventos.png)

## Part 2 — The Current

<a id="scene-6"></a>

### Scene 6 — Stage 2 Transition

Shows the presentation screen for Stage 2, titled "River: Dirty Current," before the stage begins. 3-second timer.

![Stage 2 Transition](../../assets/cenas/transicao2_slide1.png)

![Stage 2 Transition](../../assets/cenas/transicao2_slide2.png)

![Stage 2 Transition](../../assets/cenas/transicao2_slide3.png)

#### Event Group: Stage 2 Transition

![Stage 2 Transition Events](../../assets/eventos/transicao2/transicao2_eventos.png)

<a id="scene-7"></a>

### Scene 7 — Stage 2: River — Dirty Current

Increased difficulty with faster trash and obstacles. New mechanic: a constant 125px/s current pushes the player to the right. Goal: 25 trash items. Predator: Water Snake (140px/s).

![Stage 2](../../assets/cenas/fase2.png)

#### Gameplay

![Stage 2 Gameplay](../../assets/gameplay/fase2_rio.gif)

[River event sheet](river-events.md)

<a id="scene-8"></a>

### Scene 8 — Game Over 2

Shown when the player loses all lives or runs out of time in Stage 2. Has two buttons:
- **Restart** → goes directly back to Stage 2
- **Menu** → returns to the Main Menu

![Game Over 2](../../assets/cenas/fimjogo2.png)

#### Event Group: Game Over 2

![Game Over 2 Events](../../assets/eventos/fimdejogo2/fimjogo2_eventos.png)

## Part 3 — The Abyss

<a id="scene-9"></a>

### Scene 9 — Stage 3 Transition

Shows the presentation screen for Stage 3, titled "Sea: Plastic Abyss." 3-second timer.

![Stage 3 Transition](../../assets/cenas/transicao3_slide1.png)

![Stage 3 Transition](../../assets/cenas/transicao3_slide2.png)

![Stage 3 Transition](../../assets/cenas/transicao3_slide3.png)

#### Event Group: Final Transition

![Stage 3 Transition Events](../../assets/eventos/transicao3/transicao3_eventos.png)

<a id="scene-10"></a>

### Scene 10 — Stage 3: Sea — Plastic Abyss

The hardest stage. Trash and obstacles spawn at 100px/s, a sea current, chasing obstacles, and a Shark that persists on screen. Goal: 35 trash items.

![Stage 3](../../assets/cenas/fase3.png)

#### Gameplay

![Stage 3 Gameplay](../../assets/gameplay/fase3_mar.gif)

[Sea event sheet](sea-events.md)

<a id="scene-11"></a>

### Scene 11 — Game Over 3

Shown when the player loses all lives or runs out of time in Stage 3. Has two buttons:
- **Restart** → goes directly back to Stage 3
- **Menu** → returns to the Main Menu

![Game Over 3](../../assets/cenas/fimjogo3.png)

#### Event Group: Game Over 3

![Game Over 3 Events](../../assets/eventos/fimdejogo3/fimjogo3_eventos.png)

<a id="scene-12"></a>

### Scene 12 — Victory

Final screen shown after completing all 3 stages. Two timed celebration slides with triumphant music. After 11 seconds, shows the final screen with the logo and a button to return to the Menu.

![Victory](../../assets/cenas/vitoria_slide1.png)
![Victory](../../assets/cenas/vitoria_slide2.png)
![Victory](../../assets/cenas/vitoria_slide3.png)

#### Event Group: Victory

![Victory Events](../../assets/eventos/vitoria/vitoria_eventos.png)
