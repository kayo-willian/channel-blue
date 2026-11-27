# Characters, objects and HUD

[Project overview](../../README.md) · [Português brasileiro](../pt-BR/characters-and-objects.md)

## Channel Blue — Protagonist

The guardian spirit of the waters. Controlled by the player, it travels through the three ecosystems collecting trash while dodging obstacles and predators. Has 5 directional animations: idle, up, down, right, and left.

![Channel Blue](../../assets/objetos/channelblue.png)

![Channel Blue](../../assets/objetos/cima.png)
![Channel Blue](../../assets/objetos/baixo.png)
![Channel Blue](../../assets/objetos/esquerda.png)
![Channel Blue](../../assets/objetos/direita.png)

## Trash

Collectible items that flow through the scenario. Each stage features different types of waste representing real pollution found in these ecosystems.

| Stage | Trash Types |
|-------|-------------|
| Stage 1 — Lake | Plastic bottles, cans, plastic bags, packaging, glass bottles |
| Stage 2 — River | Styrofoam, diapers, PVC pipes, plastic bags, tires, glass bottles |
| Stage 3 — Sea | Barrels, packaging, straws, large plastic bottles, glass bottles |

![Trash](../../assets/objetos/lixos.png)

## Obstacles

Elements that damage the player on collision. In Stages 2 and 3, nearby obstacles (under 400px) actively chase the player.

| Stage | Obstacle Types |
|-------|-----------------|
| Stage 1 — Lake | Rocks, floating logs, snakes, piranhas |
| Stage 2 — River | River rocks, long logs, whirlpools, alligators |
| Stage 3 — Sea | Naval mines, stingrays, jellyfish |

![Obstacles](../../assets/objetos/obstaculos.png)

## Alligator — Stage 1 Predator

The lake's predator. Actively chases the player at 120px/s. Has a 3-second immunity window between hits. Sprite flips depending on the player's direction.
Larger size: 75x50px

![Alligator](../../assets/objetos/jacare.png)

## Water Snake — Stage 2 Predator

The river's predator. Faster than the Alligator, chasing at 140px/s. Same immunity and sprite-flipping system. Represents the ecological imbalance caused by pollution. Larger size: 80x55px

![Snake](../../assets/objetos/cobra.png)

## Shark — Stage 3 Predator

The most dangerous predator in the game. Chases at 160px/s. Same immunity and sprite-flipping system. Larger size: 150x100px.

![Shark](../../assets/objetos/tubarao.png)

## Interface — HUD

Text displayed during gameplay across all stages:

| Element | Position | Function |
|---------|----------|----------|
| Timer | Top-left corner | Remaining time in seconds |
| Lives | Top-left corner | Remaining lives |
| Goal | Top-left corner | Trash collected / Total required |

![HUD](../../assets/objetos/hudfase1.png)
![HUD](../../assets/objetos/hudfase2.png)
![HUD](../../assets/objetos/hudfase3.png)
