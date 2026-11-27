# Controles e mecânicas das fases

[Página do projeto](../../README.pt-BR.md) · [English](../en/controls-and-mechanics.md)

## Como Jogar

1. Mova Channel Blue pelo cenário usando as teclas direcionais ou joystick virtual.
2. Colete o lixo que desce pelo ecossistema.
3. Evite obstáculos e predadores — cada colisão custa uma vida.
4. Complete a meta de coleta antes do tempo acabar.
5. Restaure os três ecossistemas para vencer.

## Controles

### PC

| Tecla | Ação |
|-------|------|
| ↑ / W | Mover para cima |
| ← / A | Mover para esquerda |
| ↓ / S | Mover para baixo |
| → / D | Mover para direita |

### Mobile

O jogo conta com suporte a joystick virtual na tela, permitindo jogar diretamente pelo celular via navegador no [GD.games](https://gd.games/kayozkx/clean-it-up).

![Joystick](../../assets/objetos/joystick.png)

## Comparativo das 3 Fases

| Parâmetro | Fase 1 — Lago | Fase 2 — Rio | Fase 3 — Mar |
|-----------|--------------|-------------|-------------|
| Meta de Lixo | 15 itens | 25 itens | 35 itens |
| Vidas | 3 | 4 | 5 |
| Velocidade inicial do lixo | 80 px/s | 100 px/s | 100 px/s |
| Velocidade inicial dos obstáculos | 60 px/s | 100 px/s | 100 px/s |
| Spawn Lixo | 2 segundos | 1 segundo | 0.8 segundos |
| Spawn Obstáculo | 3 segundos | 2 segundos | 2 segundos |
| Correnteza | ❌ | ✅ 125px/s | ✅ 140px/s |
| Obstáculo Perseguidor | ❌ | ✅ | ✅ |
| Predador | Jacaré | Cobra d'água | Tubarão |
| Velocidade Predador | 120 px/s | 140 px/s | 160 px/s |
| Predador Persiste | ✅ | ✅ | ✅ |

## Extensões Utilizadas

| Extensão | Função |
|----------|--------|
| TopDownMovementAnimator | Animações direcionais do personagem |
| TopDownCornerSliding | Deslizamento suave em cantos |
| BehaviorRemapper | Remapeamento de controles |
| SpriteMultitouchJoystick | Joystick virtual para jogar no celular |
| Gamepads | Suporte a controles externos |
