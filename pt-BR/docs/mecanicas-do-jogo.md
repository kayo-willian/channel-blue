# Mecânicas do jogo

[Índice da documentação](README.md) · [README completo](../README.md) · [English](../../docs/game-mechanics.md)

## Parâmetros das fases

Os valores a seguir distinguem o movimento inicial descendente da força de perseguição, conforme as capturas registradas dos eventos do GDevelop.

| Parâmetro | Lago | Rio | Mar |
| --- | --- | --- | --- |
| Meta de coleta | 15 | 25 | 35 |
| Vidas iniciais | 3 | 4 | 5 |
| Duração da fase (segundos) | 300 | 300 | 300 |
| Intervalo de spawn de lixo (segundos) | 2 | 1 | 0.8 |
| Intervalo de spawn de obstáculos (segundos) | 3 | 2 | 2 |
| Força inicial do lixo (px/s) | 80 | 100 | 100 |
| Força inicial do obstáculo (px/s) | 60 | 100 | 100 |
| Força de perseguição do obstáculo (px/s) | — | 110 | 120 |
| Correnteza para a direita (px/s) | — | 125 | 140 |
| Predador | Jacaré | Cobra d'água | Tubarão |
| Velocidade do predador (px/s) | 120 | 140 | 160 |
| Imunidade a dano do predador (segundos) | 3 | 3 | 3 |
| Colisão com obstáculo: vidas perdidas | 1 | 1 | 1 |
| Colisão com obstáculo: redução do contador de coleta | 1 | 2 | 2 |

## Controles e feedback

As setas do teclado ou WASD movimentam o jogador; no celular, utiliza-se um joystick virtual. O HUD exibe tempo restante, vidas e progresso da coleta. A coleta adiciona um ao contador, exclui o objeto coletado e reproduz um som. Colisões com obstáculos reduzem vidas e progresso da coleta, removem o obstáculo e reproduzem um som de dano.

## Progressão

Atingir a meta marca a fase como encerrada, troca o fundo poluído por um ecossistema limpo, remove objetos do gameplay e elementos do HUD e inicia uma transição de três segundos. Perder todas as vidas ou esgotar o tempo leva à cena de Fim de Jogo correspondente.

## Evidências

- [Spawn da fase 1](../../assets/events/stage-1/stage-1-spawn.png) · [colisões](../../assets/events/stage-1/stage-1-collisions.png) · [transição](../../assets/events/stage-1/stage-1-transition.png)
- [Spawn da fase 2](../../assets/events/stage-2/stage-2-spawn.png) · [colisões](../../assets/events/stage-2/stage-2-collisions.png) · [transição](../../assets/events/stage-2/stage-2-transition.png)
- [Spawn da fase 3](../../assets/events/stage-3/stage-3-spawn.png) · [colisões](../../assets/events/stage-3/stage-3-collisions.png) · [transição](../../assets/events/stage-3/stage-3-transition.png)

O texto histórico usava 120 e 125 para a correnteza do rio e confundia o movimento inicial do mar com a força de perseguição. A tabela reflete as capturas dos eventos: correnteza do rio 125, força inicial do mar 100 e perseguição de obstáculos no mar 120. São valores documentados, não uma nova medição em execução.

[Fluxo de cenas](fluxo-de-cenas.md) · [Referência técnica](referencia-tecnica.md)
