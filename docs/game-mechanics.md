# Game mechanics

[Documentation index](README.md) · [Full README](../README.md) · [Português (Brasil)](../pt-BR/docs/mecanicas-do-jogo.md)

## Stage parameters

The following values distinguish initial downward movement from pursuit force, as shown in the recorded GDevelop event sheets.

| Parameter | Lake | River | Sea |
| --- | --- | --- | --- |
| Collection goal | 15 | 25 | 35 |
| Starting lives | 3 | 4 | 5 |
| Stage duration (seconds) | 300 | 300 | 300 |
| Trash spawn interval (seconds) | 2 | 1 | 0.8 |
| Obstacle spawn interval (seconds) | 3 | 2 | 2 |
| Initial trash force (px/s) | 80 | 100 | 100 |
| Initial obstacle force (px/s) | 60 | 100 | 100 |
| Obstacle chase force (px/s) | — | 110 | 120 |
| Rightward current (px/s) | — | 125 | 140 |
| Predator | Alligator | Water snake | Shark |
| Predator speed (px/s) | 120 | 140 | 160 |
| Predator damage immunity (seconds) | 3 | 3 | 3 |
| Obstacle collision: lives lost | 1 | 1 | 1 |
| Obstacle collision: collection counter reduction | 1 | 2 | 2 |

## Controls and feedback

Keyboard arrows or WASD move the player; mobile play uses a virtual joystick. The HUD displays time remaining, lives and collection progress. Collection adds one to the counter, deletes the collected object and plays a sound. Obstacle collisions reduce lives and collection progress, remove the obstacle and play a damage sound.

## Progression

Reaching the goal marks the stage finished, changes the polluted background to a clean ecosystem, removes gameplay objects and HUD elements, and starts a three-second transition. Losing all lives or running out of time leads to the corresponding Game Over scene.

## Evidence

- [Stage 1 spawn](../assets/events/stage-1/stage-1-spawn.png) · [collisions](../assets/events/stage-1/stage-1-collisions.png) · [transition](../assets/events/stage-1/stage-1-transition.png)
- [Stage 2 spawn](../assets/events/stage-2/stage-2-spawn.png) · [collisions](../assets/events/stage-2/stage-2-collisions.png) · [transition](../assets/events/stage-2/stage-2-transition.png)
- [Stage 3 spawn](../assets/events/stage-3/stage-3-spawn.png) · [collisions](../assets/events/stage-3/stage-3-collisions.png) · [transition](../assets/events/stage-3/stage-3-transition.png)

The historical text used 120 and 125 for the river current and conflated the sea's initial movement with the pursuit force. The table reflects the event captures: river current 125, sea initial force 100, sea obstacle pursuit 120. These are documented values, not a new runtime measurement.

[Scene flow](scene-flow.md) · [Technical reference](technical-reference.md)
