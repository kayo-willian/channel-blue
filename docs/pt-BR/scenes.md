# As 12 cenas

[Página do projeto](../../README.pt-BR.md) · [English](../en/scenes.md)

## Índice de cenas

- [1. Intro](#scene-1) · [2. Menu Principal](#scene-2) · [3. Transição Fase 1](#scene-3) · [4. Fase 1: Lago — Águas Esquecidas](#scene-4) · [5. Fim de Jogo 1](#scene-5)
- [6. Transição Fase 2](#scene-6) · [7. Fase 2: Rio — Correnteza Suja](#scene-7) · [8. Fim de Jogo 2](#scene-8)
- [9. Transição Fase 3](#scene-9) · [10. Fase 3: Mar — Abismo de Plástico](#scene-10) · [11. Fim de Jogo 3](#scene-11) · [12. Vitória](#scene-12)

## Parte 1 — O Início da Missão

<a id="scene-1"></a>

### Cena 1 — Intro

Primeira tela do jogo. Exibe uma sequência de 3 slides animados antes de ir automaticamente para o Menu Principal.

![Intro](../../assets/cenas/intro_slide1.png)

![Intro](../../assets/cenas/intro_slide2.png)

![Intro](../../assets/cenas/intro_slide3.png)

#### Grupo: Transição da Apresentação para a Introdução e para o Menu

Três slides temporizados são exibidos em sequência.

![Eventos Intro](../../assets/eventos/intro/intro_eventos.png)

<a id="scene-2"></a>

### Cena 2 — Menu Principal

Tela inicial com música ambiente e botão Jogar. Um delay de 1 segundo (`DelayMenu`) evita que o clique acidental da cena anterior avance o jogo imediatamente.

![Menu Principal](../../assets/cenas/menu.png)

#### Grupo: Menu Principal

![Eventos Menu](../../assets/eventos/menu/menu_eventos.png)

<a id="scene-3"></a>

### Cena 3 — Transição Fase 1

Cinco slides apresentam a história de Channel Blue e os controles antes da fase 1. Cada slide é controlado por intervalos de tempo via `Timecontrole1`.

![Transição Fase 1](../../assets/cenas/transicao1_slide1.png)

![Transição Fase 1](../../assets/cenas/transicao1_slide2.png)

![Transição Fase 1](../../assets/cenas/transicao1_slide3%281%29.png)

![Transição Fase 1](../../assets/cenas/transicao1_slide4.png)

![Transição da fase 1, slide 5](../../assets/cenas/transicao1_slide5.png)

#### Grupo: Transição Fase 1

![Eventos Transição 1](../../assets/eventos/transicao1/transicao1_eventos.png)

<a id="scene-4"></a>

### Cena 4 — Fase 1: Lago — Águas Esquecidas

O jogador inicia sua jornada em um lago poluído e esquecido. Meta: coletar 15 lixos em 300 segundos com 3 vidas. Predador: Jacaré (120px/s). Sem correnteza.

![Fase 1](../../assets/cenas/fase1.png)

#### Gameplay

![Gameplay Fase 1](../../assets/gameplay/fase1_lago.gif)

[Eventos do lago](lake-events.md)

<a id="scene-5"></a>

### Cena 5 — Fim de Jogo 1

Exibida ao perder todas as vidas ou esgotar o tempo na Fase 1. Possui dois botões:
- **Reiniciar** → volta direto para a Fase 1
- **Menu** → volta para o Menu Principal

![Fim de Jogo 1](../../assets/cenas/fimjogo1.png)

#### Grupo: Fim de Jogo 1

![Eventos Fim de Jogo 1](../../assets/eventos/fimdejogo1/fimjogo1_eventos.png)

## Parte 2 — A Correnteza

<a id="scene-6"></a>

### Cena 6 — Transição Fase 2

Exibe a tela de apresentação da Fase 2 com o nome "Rio: Correnteza Suja" antes de iniciar a fase. Timer de 3 segundos.

![Transição Fase 2](../../assets/cenas/transicao2_slide1.png)

![Transição Fase 2](../../assets/cenas/transicao2_slide2.png)

![Transição Fase 2](../../assets/cenas/transicao2_slide3.png)

#### Grupo: Transição para a Fase 2

![Eventos Transição 2](../../assets/eventos/transicao2/transicao2_eventos.png)

<a id="scene-7"></a>

### Cena 7 — Fase 2: Rio — Correnteza Suja

Dificuldade aumentada com lixo e obstáculos mais rápidos. Novidade: correnteza constante de 125px/s empurra o jogador para a direita. Meta: 25 lixos. Predador: Cobra d'água (140px/s).

![Fase 2](../../assets/cenas/fase2.png)

#### Gameplay

![Gameplay Fase 2](../../assets/gameplay/fase2_rio.gif)

[Eventos do rio](river-events.md)

<a id="scene-8"></a>

### Cena 8 — Fim de Jogo 2

Exibida ao perder todas as vidas ou esgotar o tempo na Fase 2. Possui dois botões:
- **Reiniciar** → volta direto para a Fase 2
- **Menu** → volta para o Menu Principal

![Fim de Jogo 2](../../assets/cenas/fimjogo2.png)

#### Grupo: Fim de Jogo 2

![Eventos Fim de Jogo 2](../../assets/eventos/fimdejogo2/fimjogo2_eventos.png)

## Parte 3 — O Abismo

<a id="scene-9"></a>

### Cena 9 — Transição Fase 3

Exibe a tela de apresentação da Fase 3 com o nome "Mar: Abismo de Plástico". Timer de 3 segundos.

![Transição Fase 3](../../assets/cenas/transicao3_slide1.png)

![Transição Fase 3](../../assets/cenas/transicao3_slide2.png)

![Transição Fase 3](../../assets/cenas/transicao3_slide3.png)

#### Grupo: Transição Final

![Eventos Transição 3](../../assets/eventos/transicao3/transicao3_eventos.png)

<a id="scene-10"></a>

### Cena 10 — Fase 3: Mar — Abismo de Plástico

A fase mais difícil. Lixo e obstáculos surgem a 100px/s, correnteza marítima, obstáculos perseguidores e o Tubarão que persiste na tela. Meta: 35 lixos.

![Fase 3](../../assets/cenas/fase3.png)

#### Gameplay

![Gameplay Fase 3](../../assets/gameplay/fase3_mar.gif)

[Eventos do mar](sea-events.md)

<a id="scene-11"></a>

### Cena 11 — Fim de Jogo 3

Exibida ao perder todas as vidas ou esgotar o tempo na Fase 3. Possui dois botões:
- **Reiniciar** → volta direto para a Fase 3
- **Menu** → volta para o Menu Principal

![Fim de Jogo 3](../../assets/cenas/fimjogo3.png)

#### Grupo: Fim de Jogo 3

![Eventos Fim de Jogo 3](../../assets/eventos/fimdejogo3/fimjogo3_eventos.png)

<a id="scene-12"></a>

### Cena 12 — Vitória

Tela final exibida ao completar as 3 fases. Dois slides comemorativos temporizados com música de triunfo. Após 11 segundos exibe a tela final com logo e botão para voltar ao Menu.

![Vitória](../../assets/cenas/vitoria_slide1.png)
![Vitória](../../assets/cenas/vitoria_slide2.png)
![Vitória](../../assets/cenas/vitoria_slide3.png)

#### Grupo: Vitória

![Eventos Vitória](../../assets/eventos/vitoria/vitoria_eventos.png)
