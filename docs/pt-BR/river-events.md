# Eventos do rio

[Página do projeto](../../README.pt-BR.md) · [English](../en/river-events.md)

## Inicialização 2

Mesma estrutura da Fase 1 com valores diferentes: 4 vidas, meta 25, velocidades maiores. Adiciona timer de correnteza e spawn da cobra.

![Fase 2 — Inicialização](../../assets/eventos/fase2/fase2_inicializacao.png)

## Cronômetro 2

Mesmo sistema da Fase 1 — exibe tempo restante em segundos.

![Fase 2 — Cronômetro](../../assets/eventos/fase2/fase2_cronometro.png)

## Spawn 2

Lixo criado a cada 1 segundo com velocidade de 100px/s. Obstáculos a cada 2 segundos. Correnteza aplica força constante de 125px/s no ângulo 0° (direita) sobre o jogador.

![Fase 2 — Spawn](../../assets/eventos/fase2/fase2_spawn.png)

## Limpeza de Tela 2

Remove lixo (Y≥723) e obstáculos (Y≥780).

![Fase 2 — Limpeza de Tela](../../assets/eventos/fase2/fase2_limpeza.png)

## Colisões 2

Mesma lógica da Fase 1. Meta atualizada para "/25". Obstáculos a menos de 400px do jogador passam a persegui-lo.

![Fase 2 — Colisões](../../assets/eventos/fase2/fase2_colisoes.png)

## Transição de Fase 2

Ao atingir 25 lixos: fundo muda para rio limpo, cobra e objetos deletados, vai para Transição Fase 3 após 3 segundos.

![Fase 2 — Transição de Fase](../../assets/eventos/fase2/fase2_transicao.png)

## Predador — Cobra d'água

Persegue com 140px/s — mais rápida que o Jacaré. Mesmo sistema de imunidade e espelhamento de sprite.

![Fase 2 — Cobra](../../assets/eventos/fase2/fase2_predador.png)

[Voltar à cena 7](scenes.md#scene-7)
