# Technical reference

[Documentation index](README.md) · [Full README](../README.md) · [Português (Brasil)](../pt-BR/docs/referencia-tecnica.md)

## Event groups

Each playable stage is documented with seven event groups. The complete README explains the groups and embeds their original screenshots.

| Group | Lake | River | Sea |
| --- | --- | --- | --- |
| Initialization | [Capture](../assets/events/stage-1/stage-1-initialization.png) | [Capture](../assets/events/stage-2/stage-2-initialization.png) | [Capture](../assets/events/stage-3/stage-3-initialization.png) |
| Timer | [Capture](../assets/events/stage-1/stage-1-timer.png) | [Capture](../assets/events/stage-2/stage-2-timer.png) | [Capture](../assets/events/stage-3/stage-3-timer.png) |
| Spawn | [Capture](../assets/events/stage-1/stage-1-spawn.png) | [Capture](../assets/events/stage-2/stage-2-spawn.png) | [Capture](../assets/events/stage-3/stage-3-spawn.png) |
| Screen cleanup | [Capture](../assets/events/stage-1/stage-1-cleanup.png) | [Capture](../assets/events/stage-2/stage-2-cleanup.png) | [Capture](../assets/events/stage-3/stage-3-cleanup.png) |
| Collisions | [Capture](../assets/events/stage-1/stage-1-collisions.png) | [Capture](../assets/events/stage-2/stage-2-collisions.png) | [Capture](../assets/events/stage-3/stage-3-collisions.png) |
| Stage transition | [Capture](../assets/events/stage-1/stage-1-transition.png) | [Capture](../assets/events/stage-2/stage-2-transition.png) | [Capture](../assets/events/stage-3/stage-3-transition.png) |
| Predator | [Capture](../assets/events/stage-1/stage-1-predator.png) | [Capture](../assets/events/stage-2/stage-2-predator.png) | [Capture](../assets/events/stage-3/stage-3-predator.png) |

## Selected identifiers

Identifiers retain their original spelling in GDevelop.

| Identifier | Recorded purpose |
| --- | --- |
| `LixoColetado` | Collection counter |
| `Metafase` | Stage collection target |
| `Vidas` | Remaining lives |
| `TempoRestante` | Remaining time |
| `FaseEncerrada` | Stage completion flag |
| `SpawnLixo` | Trash spawn timer |
| `SpawnObstaculo` | Obstacle spawn timer |
| `Timecontrole1` | First narrative transition timer |
| `DelayMenu` | Menu click delay |

## Development record and scope

The repository contains the documentation, screenshots and gameplay GIFs; it does not contain an editable GDevelop project file in its current tree. The Windows release and browser publication remain external distribution entry points.

The captures record development decisions and observed configurations. They do not establish compatibility with every device, and this documentation revision did not execute or rebuild the game. Refer to the [original development credits](../README.md#credits) for asset provenance.

[Game mechanics](game-mechanics.md) · [Scene flow](scene-flow.md)
