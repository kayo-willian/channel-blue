# Eventos do mar

[Página do projeto](../../README.pt-BR.md) · [English](../en/sea-events.md)

## Inicialização 3

Meta de 35 lixos, música épica. Adiciona timer do tubarão. Estrutura idêntica às fases anteriores com valores máximos.

![Fase 3 — Inicialização](../../assets/eventos/fase3/fase3_inicializacao.png)

## Cronômetro 3

Mesmo sistema das fases anteriores.

![Fase 3 — Cronômetro](../../assets/eventos/fase3/fase3_cronometro.png)

## Spawn 3

Lixo a cada 0.8 segundos com 100px/s. Obstáculos a cada 2 segundos com 100px/s. Correnteza 140px/s. Todos os obstáculos a menos de 400px perseguem o jogador.

![Fase 3 — Spawn](../../assets/eventos/fase3/fase3_spawn.png)

## Limpeza de Tela 3

Remove lixo (Y≥723) e obstáculos (Y≥780).

![Fase 3 — Limpeza de Tela](../../assets/eventos/fase3/fase3_limpeza.png)

## Colisões 3

Mesma lógica. Meta atualizada para "/35".

![Fase 3 — Colisões](../../assets/eventos/fase3/fase3_colisoes.png)

## Transição de Fase 3

Ao atingir 35 lixos: fundo muda para oceano limpo e após 3 segundos vai para a tela de Vitória.

![Fase 3 — Transição de Fase](../../assets/eventos/fase3/fase3_transicao.png)

## Predador — Tubarão

O predador mais perigoso. 160px/s, persiste na tela como ameaça constante. Tamanho 150x100px. Mesmo sistema de imunidade e espelhamento.

![Fase 3 — Tubarão](../../assets/eventos/fase3/fase3_predador.png)

[Voltar à cena 10](scenes.md#scene-10)
