# Eventos do lago

[Página do projeto](../../README.pt-BR.md) · [English](../en/lake-events.md)

## Inicialização

Define todas as variáveis iniciais: pontos, vidas, lixo coletado, meta, fase encerrada, tempo restante. Inicia todos os timers e a música. Limita a posição do jogador dentro dos limites da tela.

![Fase 1 — Inicialização](../../assets/eventos/fase1/fase1_inicializacao.png)

## Cronômetro

Calcula e exibe o tempo restante subtraindo o tempo decorrido de 300 segundos usando `TimerElapsedTime`.

![Fase 1 — Cronômetro](../../assets/eventos/fase1/fase1_cronometro.png)

## Spawn

Cria lixo a cada 2 segundos e obstáculos a cada 3 segundos em posições aleatórias no topo da tela, com força descendente constante.

![Fase 1 — Spawn](../../assets/eventos/fase1/fase1_spawn.png)

## Limpeza de Tela

Remove lixo (Y≥723) e obstáculos (Y≥780) que saem pelos limites inferiores.

![Fase 1 — Limpeza de Tela](../../assets/eventos/fase1/fase1_limpeza.png)

## Colisões

Colisão com lixo: +1 na meta = +1 lixo coletado, efeito sonoro. Colisão com obstáculo: -1 vida, obstáculo deletado. Se vidas chegam a 0: Game Over.

![Fase 1 — Colisões](../../assets/eventos/fase1/fase1_colisoes.png)

## Transição de Fase

Ao atingir a meta de 15 lixos: fundo muda para lago limpo, objetos são removidos, timer de transição inicia e após 3 segundos vai para a Fase 2. Se o tempo esgota: Game Over.

![Fase 1 — Transição de Fase](../../assets/eventos/fase1/fase1_transicao.png)

## Predador — Jacaré

Persegue ativamente o jogador com força de 120px/s. Sistema de imunidade de 3 segundos entre danos. Sprite espelha conforme a direção do jogador.

![Fase 1 — Jacaré](../../assets/eventos/fase1/fase1_predador.png)

[Voltar à cena 4](scenes.md#scene-4)
