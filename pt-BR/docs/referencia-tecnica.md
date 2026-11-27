# Referência técnica

[Índice da documentação](README.md) · [README completo](../README.md) · [English](../../docs/technical-reference.md)

## Grupos de eventos

Cada fase jogável é documentada com sete grupos de eventos. O README completo explica os grupos e incorpora suas capturas originais.

| Grupo | Lago | Rio | Mar |
| --- | --- | --- | --- |
| Inicialização | [Captura](../../assets/events/stage-1/stage-1-initialization.png) | [Captura](../../assets/events/stage-2/stage-2-initialization.png) | [Captura](../../assets/events/stage-3/stage-3-initialization.png) |
| Cronômetro | [Captura](../../assets/events/stage-1/stage-1-timer.png) | [Captura](../../assets/events/stage-2/stage-2-timer.png) | [Captura](../../assets/events/stage-3/stage-3-timer.png) |
| Spawn | [Captura](../../assets/events/stage-1/stage-1-spawn.png) | [Captura](../../assets/events/stage-2/stage-2-spawn.png) | [Captura](../../assets/events/stage-3/stage-3-spawn.png) |
| Limpeza de tela | [Captura](../../assets/events/stage-1/stage-1-cleanup.png) | [Captura](../../assets/events/stage-2/stage-2-cleanup.png) | [Captura](../../assets/events/stage-3/stage-3-cleanup.png) |
| Colisões | [Captura](../../assets/events/stage-1/stage-1-collisions.png) | [Captura](../../assets/events/stage-2/stage-2-collisions.png) | [Captura](../../assets/events/stage-3/stage-3-collisions.png) |
| Transição de fase | [Captura](../../assets/events/stage-1/stage-1-transition.png) | [Captura](../../assets/events/stage-2/stage-2-transition.png) | [Captura](../../assets/events/stage-3/stage-3-transition.png) |
| Predador | [Captura](../../assets/events/stage-1/stage-1-predator.png) | [Captura](../../assets/events/stage-2/stage-2-predator.png) | [Captura](../../assets/events/stage-3/stage-3-predator.png) |

## Identificadores selecionados

Os identificadores mantêm sua grafia original no GDevelop.

| Identificador | Finalidade registrada |
| --- | --- |
| `LixoColetado` | Contador de coleta |
| `Metafase` | Meta de coleta da fase |
| `Vidas` | Vidas restantes |
| `TempoRestante` | Tempo restante |
| `FaseEncerrada` | Indicador de encerramento da fase |
| `SpawnLixo` | Temporizador de spawn do lixo |
| `SpawnObstaculo` | Temporizador de spawn de obstáculos |
| `Timecontrole1` | Temporizador da primeira transição narrativa |
| `DelayMenu` | Atraso de clique do menu |

## Registro de desenvolvimento e escopo

O repositório contém a documentação, as capturas de tela e os GIFs de gameplay; não contém um arquivo de projeto editável do GDevelop em sua árvore atual. A release Windows e a publicação no navegador permanecem pontos externos de distribuição.

As capturas registram decisões de desenvolvimento e configurações observadas. Elas não estabelecem compatibilidade com todos os dispositivos, e esta revisão documental não executou nem recompilou o jogo. Consulte os [créditos originais de desenvolvimento](../README.md#creditos) para a procedência dos recursos.

[Mecânicas do jogo](mecanicas-do-jogo.md) · [Fluxo de cenas](fluxo-de-cenas.md)
