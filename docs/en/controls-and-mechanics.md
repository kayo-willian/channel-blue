# Controls and stage mechanics

[Project overview](../../README.md) · [Português brasileiro](../pt-BR/controls-and-mechanics.md)

## How to Play

1. Move Channel Blue through the scenario using the arrow keys or the virtual joystick.
2. Collect the trash that flows through the ecosystem.
3. Avoid obstacles and predators — each collision costs a life.
4. Reach the collection goal before time runs out.
5. Restore all three ecosystems to win.

## Controls

### PC

| Key | Action |
|-----|--------|
| ↑ / W | Move up |
| ← / A | Move left |
| ↓ / S | Move down |
| → / D | Move right |

### Mobile

The game supports an on-screen virtual joystick, letting you play directly from your phone's browser on [GD.games](https://gd.games/kayozkx/clean-it-up).

![Joystick](../../assets/objetos/joystick.png)

## Stage Comparison

| Parameter | Stage 1 — Lake | Stage 2 — River | Stage 3 — Sea |
|-----------|-----------------|-------------------|------------------|
| Trash Goal | 15 items | 25 items | 35 items |
| Lives | 3 | 4 | 5 |
| Trash speed at spawn | 80 px/s | 100 px/s | 100 px/s |
| Obstacle speed at spawn | 60 px/s | 100 px/s | 100 px/s |
| Trash Spawn Rate | every 2s | every 1s | every 0.8s |
| Obstacle Spawn Rate | every 3s | every 2s | every 2s |
| Current | ❌ | ✅ 125px/s | ✅ 140px/s |
| Chasing Obstacles | ❌ | ✅ | ✅ |
| Predator | Alligator | Water Snake | Shark |
| Predator Speed | 120 px/s | 140 px/s | 160 px/s |
| Predator Persists | ✅ | ✅ | ✅ |

## Extensions Used

| Extension | Function |
|-----------|----------|
| TopDownMovementAnimator | Character directional animations |
| TopDownCornerSliding | Smooth corner sliding |
| BehaviorRemapper | Control remapping |
| SpriteMultitouchJoystick | Virtual joystick for mobile play |
| Gamepads | External controller support |
