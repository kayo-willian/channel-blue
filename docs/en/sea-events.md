# Sea event sheet

[Project overview](../../README.md) · [Português brasileiro](../pt-BR/sea-events.md)

## Initialization 3

Goal of 35 trash items, epic music. Adds the Shark timer. Identical structure to previous stages, with maximum values.

![Stage 3 — Initialization](../../assets/eventos/fase3/fase3_inicializacao.png)

## Timer 3

Same system as the previous stages.

![Stage 3 — Timer](../../assets/eventos/fase3/fase3_cronometro.png)

## Spawn 3

Trash every 0.8 seconds at 100px/s. Obstacles every 2 seconds at 100px/s. Current at 140px/s. All obstacles within 400px chase the player.

![Stage 3 — Spawn](../../assets/eventos/fase3/fase3_spawn.png)

## Screen Cleanup 3

Removes trash (Y≥723) and obstacles (Y≥780).

![Stage 3 — Screen Cleanup](../../assets/eventos/fase3/fase3_limpeza.png)

## Collisions 3

Same logic. Goal display updated to "/35".

![Stage 3 — Collisions](../../assets/eventos/fase3/fase3_colisoes.png)

## Stage Transition 3

Upon reaching 35 trash items: background changes to a clean ocean, and after 3 seconds the game moves to the Victory screen.

![Stage 3 — Stage Transition](../../assets/eventos/fase3/fase3_transicao.png)

## Predator — Shark

The most dangerous predator. 160px/s, persists on screen as a constant threat. Size 150x100px. Same immunity and sprite-flipping system.

![Stage 3 — Shark](../../assets/eventos/fase3/fase3_predador.png)

[Back to scene 10](scenes.md#scene-10)
