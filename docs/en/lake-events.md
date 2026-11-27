# Lake event sheet

[Project overview](../../README.md) · [Português brasileiro](../pt-BR/lake-events.md)

## Initialization

Sets all initial variables: score, lives, trash collected, goal, stage-finished flag, remaining time. Starts all timers and the music. Keeps the player within the screen boundaries.

![Stage 1 — Initialization](../../assets/eventos/fase1/fase1_inicializacao.png)

## Timer

Calculates and displays remaining time by subtracting elapsed time from 300 seconds, using `TimerElapsedTime`.

![Stage 1 — Timer](../../assets/eventos/fase1/fase1_cronometro.png)

## Spawn

Spawns trash every 2 seconds and obstacles every 3 seconds at random positions at the top of the screen, with a constant downward force.

![Stage 1 — Spawn](../../assets/eventos/fase1/fase1_spawn.png)

## Screen Cleanup

Removes trash (Y≥723) and obstacles (Y≥780) that go past the bottom screen boundary.

![Stage 1 — Screen Cleanup](../../assets/eventos/fase1/fase1_limpeza.png)

## Collisions

Collision with trash: +1 toward the goal = +1 trash collected, plays a sound effect. Collision with obstacle: -1 life, obstacle deleted. If lives reach 0: Game Over.

![Stage 1 — Collisions](../../assets/eventos/fase1/fase1_colisoes.png)

## Stage Transition

Upon reaching the 15-trash goal: background changes to a clean lake, objects are removed, a transition timer starts, and after 3 seconds the game moves to Stage 2. If time runs out: Game Over.

![Stage 1 — Stage Transition](../../assets/eventos/fase1/fase1_transicao.png)

## Predator — Alligator

Actively chases the player with 120px/s force. Has a 3-second immunity window between hits. Sprite flips according to the player's direction.

![Stage 1 — Alligator](../../assets/eventos/fase1/fase1_predador.png)

[Back to scene 4](scenes.md#scene-4)
