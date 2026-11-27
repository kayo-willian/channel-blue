# Personagens, objetos e HUD

[Página do projeto](../../README.pt-BR.md) · [English](../en/characters-and-objects.md)

## Channel Blue — Protagonista

O espírito guardião das águas. Controlado pelo jogador, percorre os três ecossistemas coletando lixo e desviando de obstáculos e predadores. Possui 5 animações direcionais: parado, cima, baixo, direita e esquerda.

![Channel Blue](../../assets/objetos/channelblue.png)

![Channel Blue](../../assets/objetos/cima.png)
![Channel Blue](../../assets/objetos/baixo.png)
![Channel Blue](../../assets/objetos/esquerda.png)
![Channel Blue](../../assets/objetos/direita.png)

## Lixos

Itens coletáveis que descem pelo cenário. Cada fase possui tipos diferentes de resíduos representando os reais encontrados nos ecossistemas.

| Fase | Tipos de Lixo |
|------|--------------|
| Fase 1 — Lago | Garrafas PET, latas, sacolas plásticas, embalagens e garrafas de vidro |
| Fase 2 — Rio | Isopor, fraldas, canos PVC, sacolas, pneu e garrafas de vidro |
| Fase 3 — Mar | Tambores, embalagens, canudos, garrafas PET grande, garrafas de vidro |

![Lixos](../../assets/objetos/lixos.png)

## Obstáculos

Elementos que causam dano ao jogador ao colidir. Nas Fases 2 e 3, obstáculos próximos (menos de 400px) passam a perseguir ativamente o jogador.

| Fase | Tipos de Obstáculo |
|------|-------------------|
| Fase 1 — Lago | Pedras, troncos flutuantes, cobras e piranhas |
| Fase 2 — Rio | Pedras de rio, troncos longos, redemoinhos, jacarés |
| Fase 3 — Mar | Minas navais, arraia, água-viva |

![Obstáculos](../../assets/objetos/obstaculos.png)

## Jacaré — Predador Fase 1

Predador do lago. Persegue ativamente o jogador com velocidade de 120px/s. Sistema de imunidade de 3 segundos entre danos. Sprite espelha conforme a direção do jogador.
Tamanho maior: 75x50px

![Jacaré](../../assets/objetos/jacare.png)

## Cobra d'água — Predador Fase 2

Predador do rio. Mais veloz que o Jacaré, persegue com 140px/s. Mesmo sistema de imunidade e espelhamento. Representa o desequilíbrio ecológico causado pela poluição. Tamanho maior: 80x55px

![Cobra](../../assets/objetos/cobra.png)

## Tubarão — Predador Fase 3

O predador mais perigoso do jogo. Persegue com 160px/s. Mesmo sistema de imunidade e espelhamento. Tamanho maior: 150x100px.

![Tubarão](../../assets/objetos/tubarao.png)

## Interface — HUD

Textos exibidos durante o gameplay em todas as fases:

| Elemento | Posição | Função |
|----------|---------|--------|
| Cronômetro | Canto superior esquerdo | Tempo restante em segundos |
| Vidas | Canto superior esquerdo | Vidas restantes |
| Meta | Canto superior esquerdo | Lixo coletado / Total necessário |

![HUD](../../assets/objetos/hudfase1.png)
![HUD](../../assets/objetos/hudfase2.png)
![HUD](../../assets/objetos/hudfase3.png)
