# River event sheet

[Project overview](../../README.md) · [Português brasileiro](../pt-BR/river-events.md)

## Initialization 2

Same structure as Stage 1 with different values: 4 lives, goal of 25, higher speeds. Adds the current timer and the Water Snake spawn.

![Stage 2 — Initialization](../../assets/eventos/fase2/fase2_inicializacao.png)

## Timer 2

Same system as Stage 1 — displays remaining time in seconds.

![Stage 2 — Timer](../../assets/eventos/fase2/fase2_cronometro.png)

## Spawn 2

Trash spawns every 1 second at 100px/s. Obstacles every 2 seconds. The current applies a constant force of 125px/s at 0° (rightward) on the player.

![Stage 2 — Spawn](../../assets/eventos/fase2/fase2_spawn.png)

## Screen Cleanup 2

Removes trash (Y≥723) and obstacles (Y≥780).

![Stage 2 — Screen Cleanup](../../assets/eventos/fase2/fase2_limpeza.png)

## Collisions 2

Same logic as Stage 1. Goal display updated to "/25". Obstacles within 400px of the player start chasing them.

![Stage 2 — Collisions](../../assets/eventos/fase2/fase2_colisoes.png)

## Stage Transition 2

Upon reaching 25 trash items: background changes to a clean river, the snake and objects are deleted, and the game moves to the Stage 3 transition after 3 seconds.

![Stage 2 — Stage Transition](../../assets/eventos/fase2/fase2_transicao.png)

## Predator — Water Snake

Chases at 140px/s — faster than the Alligator. Same immunity and sprite-flipping system.

![Stage 2 — Water Snake](../../assets/eventos/fase2/fase2_predador.png)

[Back to scene 7](scenes.md#scene-7)
