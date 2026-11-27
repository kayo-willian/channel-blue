![Banner](../assets/banner.png)

# 🌊 Clean It Up! : Channel Blue

<div align="center">

[![Read in English](https://img.shields.io/badge/READ%20IN%20ENGLISH-0B3D91?style=for-the-badge)](../README.md)
[![Documentação técnica](https://img.shields.io/badge/DOCUMENTA%C3%87%C3%83O%20T%C3%89CNICA-1E293B?style=for-the-badge)](docs/README.md)

![GDevelop](https://img.shields.io/badge/Engine-GDevelop%205-4F46E5?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square)
![Concluído](https://img.shields.io/badge/Status-Conclu%C3%ADdo-16A34A?style=flat-square)
[![MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-2563EB?style=flat-square)](../LICENSE)

**Jogo educacional 2D top-down desenvolvido no GDevelop 5.**

[![Jogar no navegador](https://img.shields.io/badge/JOGAR%20AGORA-GD.games-0B3D91?style=for-the-badge)](https://gd.games/kayozkx/clean-it-up)

</div>

## 📥 Download

[![Download](https://img.shields.io/badge/Download-Windows-0078D4?style=for-the-badge)](https://github.com/kayo-willian/channel-blue/releases/latest)

## 📋 Índice

- [Sobre o Jogo](#sobre-o-jogo)
- [Como Jogar](#como-jogar)
- [Estrutura do Repositório](#estrutura-do-repositorio)
- [Controles](#controles)
- [Personagens e Objetos](#personagens-e-objetos)
- [Comparativo das 3 Fases](#comparativo-das-3-fases)
- [Extensões Utilizadas](#extensoes-utilizadas)
- [Parte 1 — O Início da Missão](#parte-1)
  - [Cena 1 — Intro](#cena-1)
  - [Cena 2 — Menu Principal](#cena-2)
  - [Cena 3 — Transição Fase 1](#cena-3)
  - [Cena 4 — Fase 1: Lago](#cena-4)
  - [Cena 5 — Fim de Jogo 1](#cena-5)
- [Parte 2 — A Correnteza](#parte-2)
  - [Cena 6 — Transição Fase 2](#cena-6)
  - [Cena 7 — Fase 2: Rio](#cena-7)
  - [Cena 8 — Fim de Jogo 2](#cena-8)
- [Parte 3 — O Abismo](#parte-3)
  - [Cena 9 — Transição Fase 3](#cena-9)
  - [Cena 10 — Fase 3: Mar](#cena-10)
  - [Cena 11 — Fim de Jogo 3](#cena-11)
  - [Cena 12 — Vitória](#cena-12)
- [Créditos](#creditos)
- [O que Aprendi](#o-que-aprendi)
- [Desafios Enfrentados](#desafios-enfrentados)
- [Resultados do Projeto](#resultados-do-projeto)
- [Inspirações](#inspiracoes)
- [Autor](#autor)

<a name="sobre-o-jogo"></a>
## 🎮 Sobre o Jogo

Channel Blue é um espírito das águas que percorre três ecossistemas aquáticos coletando lixo e enfrentando predadores corrompidos pela poluição. O objetivo é restaurar o equilíbrio ambiental dos ecossistemas, fase por fase.

**Gênero:** Ação / Educacional / Top-Down
**Plataforma:** PC (Windows) e Mobile (Android)
**Engine:** GDevelop 5
**Tempo de gameplay:** ~15 minutos (3 fases de 5 min)

<a name="como-jogar"></a>
## 🎯 Como Jogar

1. Mova Channel Blue pelo cenário usando as teclas direcionais ou joystick virtual.
2. Colete o lixo que desce pelo ecossistema.
3. Evite obstáculos e predadores — cada colisão custa uma vida.
4. Complete a meta de coleta antes do tempo acabar.
5. Restaure os três ecossistemas para vencer.

<a name="estrutura-do-repositorio"></a>
## 📂 Estrutura do Repositório

```text
channel-blue/
├── assets/
│   ├── banner.png
│   ├── scenes/
│   ├── events/
│   │   ├── intro/
│   │   ├── menu/
│   │   ├── transition-1/
│   │   ├── stage-1/
│   │   ├── game-over-1/
│   │   ├── transition-2/
│   │   ├── stage-2/
│   │   ├── game-over-2/
│   │   ├── transition-3/
│   │   ├── stage-3/
│   │   ├── game-over-3/
│   │   └── victory/
│   ├── gameplay/
│   └── objects/
├── docs/
│   ├── README.md
│   ├── game-mechanics.md
│   ├── scene-flow.md
│   └── technical-reference.md
├── pt-BR/
│   ├── README.md
│   └── docs/
│       ├── README.md
│       ├── mecanicas-do-jogo.md
│       ├── fluxo-de-cenas.md
│       └── referencia-tecnica.md
├── LICENSE
└── README.md
```

Os recursos visuais são compartilhados pelas duas versões; os nomes dos arquivos de mídia seguem o inglês. As capturas originais do GDevelop mantêm a interface em português.

<a name="controles"></a>
## 🕹️ Controles

### PC
| Tecla | Ação |
|-------|------|
| ↑ / W | Mover para cima |
| ← / A | Mover para esquerda |
| ↓ / S | Mover para baixo |
| → / D | Mover para direita |

### Mobile
O jogo conta com suporte a joystick virtual na tela, permitindo jogar diretamente pelo celular via navegador no [GD.games](https://gd.games/kayozkx/clean-it-up).

![Joystick](../assets/objects/joystick.png)

<a name="personagens-e-objetos"></a>
## 🎭 Personagens e Objetos

### 💧 Channel Blue — Protagonista

O espírito guardião das águas. Controlado pelo jogador, percorre os três ecossistemas coletando lixo e desviando de obstáculos e predadores. Possui 5 animações direcionais: parado, cima, baixo, direita e esquerda.

![Channel Blue](../assets/objects/channel-blue.png)

![Channel Blue](../assets/objects/up.png)
![Channel Blue](../assets/objects/down.png)
![Channel Blue](../assets/objects/left.png)
![Channel Blue](../assets/objects/right.png)

### 🗑️ Lixos

Itens coletáveis que descem pelo cenário. Cada fase possui tipos diferentes de resíduos representando os reais encontrados nos ecossistemas.

| Fase | Tipos de Lixo |
|------|--------------|
| Fase 1 — Lago | Garrafas PET, latas, sacolas plásticas, embalagens e garrafas de vidro |
| Fase 2 — Rio | Isopor, fraldas, canos PVC, sacolas, pneu e garrafas de vidro |
| Fase 3 — Mar | Tambores, embalagens, canudos, garrafas PET grande, garrafas de vidro |

![Lixos](../assets/objects/trash.png)

### 🚧 Obstáculos

Elementos que causam dano ao jogador ao colidir. Nas Fases 2 e 3, obstáculos próximos (menos de 400px) passam a perseguir ativamente o jogador.

| Fase | Tipos de Obstáculo |
|------|-------------------|
| Fase 1 — Lago | Pedras, troncos flutuantes, cobras e piranhas |
| Fase 2 — Rio | Pedras de rio, troncos longos, redemoinhos, jacarés |
| Fase 3 — Mar | Minas navais, arraia, água-viva |

![Obstáculos](../assets/objects/obstacles.png)

### 🐊 Jacaré — Predador Fase 1

Predador do lago. Persegue ativamente o jogador com velocidade de 120px/s. Sistema de imunidade de 3 segundos entre danos. Sprite espelha conforme a direção do jogador.
Tamanho maior: 75x50px

![Jacaré](../assets/objects/alligator.png)

### 🐍 Cobra d'água — Predador Fase 2

Predador do rio. Mais veloz que o Jacaré, persegue com 140px/s. Mesmo sistema de imunidade e espelhamento. Representa o desequilíbrio ecológico causado pela poluição. Tamanho maior: 80x55px

![Cobra](../assets/objects/water-snake.png)

### 🦈 Tubarão — Predador Fase 3

O predador mais perigoso do jogo. Persegue com 160px/s. Mesmo sistema de imunidade e espelhamento. Tamanho maior: 150x100px.

![Tubarão](../assets/objects/shark.png)

### 📊 Interface — HUD

Textos exibidos durante o gameplay em todas as fases:

| Elemento | Posição | Função |
|----------|---------|--------|
| Cronômetro | Canto superior esquerdo | Tempo restante em segundos |
| Vidas | Canto superior esquerdo | Vidas restantes |
| Meta | Canto superior esquerdo | Lixo coletado / Total necessário |

![HUD](../assets/objects/hud-stage-1.png)  ![HUD](../assets/objects/hud-stage-2.png)  ![HUD](../assets/objects/hud-stage-3.png)

<a name="comparativo-das-3-fases"></a>
## 📊 Comparativo das 3 Fases

| Parâmetro | Fase 1 — Lago | Fase 2 — Rio | Fase 3 — Mar |
|-----------|--------------|-------------|-------------|
| Meta de Lixo | 15 itens | 25 itens | 35 itens |
| Vidas | 3 | 4 | 5 |
| Velocidade inicial do lixo | 80 px/s | 100 px/s | 100 px/s |
| Velocidade inicial do obstáculo | 60 px/s | 100 px/s | 100 px/s |
| Força de perseguição do obstáculo | — | 110 px/s | 120 px/s |
| Spawn Lixo | 2 segundos | 1 segundo | 0.8 segundos |
| Spawn Obstáculo | 3 segundos | 2 segundos | 2 segundos |
| Correnteza | ❌ | ✅ 125px/s | ✅ 140px/s |
| Obstáculo Perseguidor | ❌ | ✅ | ✅ |
| Predador | Jacaré | Cobra d'água | Tubarão |
| Velocidade Predador | 120 px/s | 140 px/s | 160 px/s |
| Predador Persiste | ✅ | ✅ | ✅ |

<a name="extensoes-utilizadas"></a>
## 🧩 Extensões Utilizadas

| Extensão | Função |
|----------|--------|
| TopDownMovementAnimator | Animações direcionais do personagem |
| TopDownCornerSliding | Deslizamento suave em cantos |
| BehaviorRemapper | Remapeamento de controles |
| SpriteMultitouchJoystick | Joystick virtual para jogar no celular |
| Gamepads | Suporte a controles externos |

Referência complementar: [mecânicas do jogo](docs/mecanicas-do-jogo.md) · [fluxo de cenas](docs/fluxo-de-cenas.md) · [referência técnica](docs/referencia-tecnica.md).

<a name="parte-1"></a>
## 📖 Parte 1 — O Início da Missão

<a name="cena-1"></a>
### 🎬 Cena 1 — Intro

Primeira tela do jogo. Exibe uma sequência de 3 slides animados antes de ir automaticamente para o Menu Principal.

![Intro](../assets/scenes/intro-slide-1.png)

![Intro](../assets/scenes/intro-slide-2.png)

![Intro](../assets/scenes/intro-slide-3.png)

#### Grupo: Transição da Apresentação para a Introdução e para o Menu

Três slides temporizados são exibidos em sequência.

![Eventos Intro](../assets/events/intro/intro-events.png)

<a name="cena-2"></a>
### 🏠 Cena 2 — Menu Principal

Tela inicial com música ambiente e botão Jogar. Um delay de 1 segundo (`DelayMenu`) evita que o clique acidental da cena anterior avance o jogo imediatamente.

![Menu Principal](../assets/scenes/menu.png)

#### Grupo: Menu Principal

![Eventos Menu](../assets/events/menu/menu-events.png)

<a name="cena-3"></a>
### 📜 Cena 3 — Transição Fase 1

Exibe 5 slides narrativos contando a história de Channel Blue e apresentando os controles antes de entrar na Fase 1. Cada slide é controlado por intervalos de tempo via `Timecontrole1`.

![Transição Fase 1](../assets/scenes/transition-1-slide-1.png)

![Transição Fase 1](../assets/scenes/transition-1-slide-2.png)

![Transição Fase 1](../assets/scenes/transition-1-slide-3-alternate.png)

![Transição Fase 1](../assets/scenes/transition-1-slide-4.png)

![Transição Fase 1](../assets/scenes/transition-1-slide-5.png)

#### Grupo: Transição Fase 1

![Eventos Transição 1](../assets/events/transition-1/transition-1-events.png)

<a name="cena-4"></a>
### 🏞️ Cena 4 — Fase 1: Lago — Águas Esquecidas

O jogador inicia sua jornada em um lago poluído e esquecido. Meta: coletar 15 lixos em 300 segundos com 3 vidas. Predador: Jacaré (120px/s). Sem correnteza.

![Fase 1](../assets/scenes/stage-1.png)

#### 🎥 Gameplay

![Gameplay Fase 1](../assets/gameplay/stage-1-lake.gif)

#### 🔵 Inicialização

Define todas as variáveis iniciais: pontos, vidas, lixo coletado, meta, fase encerrada, tempo restante. Inicia todos os timers e a música. Limita a posição do jogador dentro dos limites da tela.

![Fase 1 — Inicialização](../assets/events/stage-1/stage-1-initialization.png)

#### 🟡 Cronômetro

Calcula e exibe o tempo restante subtraindo o tempo decorrido de 300 segundos usando `TimerElapsedTime`.

![Fase 1 — Cronômetro](../assets/events/stage-1/stage-1-timer.png)

#### 🟢 Spawn

Cria lixo a cada 2 segundos e obstáculos a cada 3 segundos em posições aleatórias no topo da tela, com força descendente constante.

![Fase 1 — Spawn](../assets/events/stage-1/stage-1-spawn.png)

#### ⚫ Limpeza de Tela

Remove lixo (Y≥723) e obstáculos (Y≥780) que saem pelos limites inferiores.

![Fase 1 — Limpeza de Tela](../assets/events/stage-1/stage-1-cleanup.png)

#### 🔴 Colisões

Colisão com lixo: +1 na meta = +1 lixo coletado, efeito sonoro. Colisão com obstáculo: -1 vida, -1 de `LixoColetado`, obstáculo deletado. Se vidas chegam a 0: Game Over.

![Fase 1 — Colisões](../assets/events/stage-1/stage-1-collisions.png)

#### 🟠 Transição de Fase

Ao atingir a meta de 15 lixos: fundo muda para lago limpo, objetos são removidos, timer de transição inicia e após 3 segundos vai para a cena de transição da Fase 2. Se o tempo esgota: Game Over.

![Fase 1 — Transição de Fase](../assets/events/stage-1/stage-1-transition.png)

#### 🟣 Predador — Jacaré

Persegue ativamente o jogador com força de 120px/s. Sistema de imunidade de 3 segundos entre danos. Sprite espelha conforme a direção do jogador.

![Fase 1 — Jacaré](../assets/events/stage-1/stage-1-predator.png)

<a name="cena-5"></a>
### 💀 Cena 5 — Fim de Jogo 1

Exibida ao perder todas as vidas ou esgotar o tempo na Fase 1. Possui dois botões:
- **Reiniciar** → volta direto para a Fase 1
- **Menu** → volta para o Menu Principal

![Fim de Jogo 1](../assets/scenes/game-over-1.png)

#### Grupo: Fim de Jogo 1

![Eventos Fim de Jogo 1](../assets/events/game-over-1/game-over-1-events.png)

<a name="parte-2"></a>
## 📖 Parte 2 — A Correnteza

<a name="cena-6"></a>
### 📜 Cena 6 — Transição Fase 2

Exibe a tela de apresentação da Fase 2 com o nome "Rio: Correnteza Suja" antes de iniciar a fase. Timer de 3 segundos.

![Transição Fase 2](../assets/scenes/transition-2-slide-1.png)

![Transição Fase 2](../assets/scenes/transition-2-slide-2.png)

![Transição Fase 2](../assets/scenes/transition-2-slide-3.png)

#### Grupo: Transição para a Fase 2

![Eventos Transição 2](../assets/events/transition-2/transition-2-events.png)

<a name="cena-7"></a>
### 🌊 Cena 7 — Fase 2: Rio — Correnteza Suja

Dificuldade aumentada com lixo e obstáculos mais rápidos. Novidade: correnteza constante de 125px/s empurra o jogador para a direita. Meta: 25 lixos. Predador: Cobra d'água (140px/s).

![Fase 2](../assets/scenes/stage-2.png)

#### 🎥 Gameplay

![Gameplay Fase 2](../assets/gameplay/stage-2-river.gif)

#### 🔵 Inicialização 2

Mesma estrutura da Fase 1 com valores diferentes: 4 vidas, meta 25, velocidades maiores. Adiciona timer de correnteza e spawn da cobra.

![Fase 2 — Inicialização](../assets/events/stage-2/stage-2-initialization.png)

#### 🟡 Cronômetro 2

Mesmo sistema da Fase 1 — exibe tempo restante em segundos.

![Fase 2 — Cronômetro](../assets/events/stage-2/stage-2-timer.png)

#### 🟢 Spawn 2

Lixo criado a cada 1 segundo com velocidade de 100px/s. Obstáculos a cada 2 segundos. Correnteza aplica força constante de 125px/s no ângulo 0° (direita) sobre o jogador.

![Fase 2 — Spawn](../assets/events/stage-2/stage-2-spawn.png)

#### ⚫ Limpeza de Tela 2

Remove lixo (Y≥723) e obstáculos (Y≥780).

![Fase 2 — Limpeza de Tela](../assets/events/stage-2/stage-2-cleanup.png)

#### 🔴 Colisões 2

Mesma lógica da Fase 1. Meta atualizada para "/25". Obstáculos a menos de 400px do jogador passam a persegui-lo. A colisão com obstáculo também subtrai 2 de `LixoColetado`, conforme o evento registrado.

![Fase 2 — Colisões](../assets/events/stage-2/stage-2-collisions.png)

#### 🟠 Transição de Fase 2

Ao atingir 25 lixos: fundo muda para rio limpo, cobra e objetos deletados, vai para Transição Fase 3 após 3 segundos.

![Fase 2 — Transição de Fase](../assets/events/stage-2/stage-2-transition.png)

#### 🟣 Predador — Cobra d'água

Persegue com 140px/s — mais rápida que o Jacaré. Mesmo sistema de imunidade e espelhamento de sprite.

![Fase 2 — Cobra](../assets/events/stage-2/stage-2-predator.png)

<a name="cena-8"></a>
### 💀 Cena 8 — Fim de Jogo 2

Exibida ao perder todas as vidas ou esgotar o tempo na Fase 2. Possui dois botões:
- **Reiniciar** → volta direto para a Fase 2
- **Menu** → volta para o Menu Principal

![Fim de Jogo 2](../assets/scenes/game-over-2.png)

#### Grupo: Fim de Jogo 2

![Eventos Fim de Jogo 2](../assets/events/game-over-2/game-over-2-events.png)

<a name="parte-3"></a>
## 📖 Parte 3 — O Abismo

<a name="cena-9"></a>
### 📜 Cena 9 — Transição Fase 3

Exibe a tela de apresentação da Fase 3 com o nome "Mar: Abismo de Plástico". Timer de 3 segundos.

![Transição Fase 3](../assets/scenes/transition-3-slide-1.png)

![Transição Fase 3](../assets/scenes/transition-3-slide-2.png)

![Transição Fase 3](../assets/scenes/transition-3-slide-3.png)

#### Grupo: Transição Final

![Eventos Transição 3](../assets/events/transition-3/transition-3-events.png)

<a name="cena-10"></a>
### 🌐 Cena 10 — Fase 3: Mar — Abismo de Plástico

A fase mais difícil. Lixo e obstáculos com força inicial de 100px/s e perseguição de obstáculos a 120px/s, correnteza marítima, obstáculos perseguidores e o Tubarão que persiste na tela. Meta: 35 lixos.

![Fase 3](../assets/scenes/stage-3.png)

#### 🎥 Gameplay

![Gameplay Fase 3](../assets/gameplay/stage-3-sea.gif)

#### 🔵 Inicialização 3

Meta de 35 lixos, música épica. Adiciona timer do tubarão. Estrutura idêntica às fases anteriores com valores máximos.

![Fase 3 — Inicialização](../assets/events/stage-3/stage-3-initialization.png)

#### 🟡 Cronômetro 3

Mesmo sistema das fases anteriores.

![Fase 3 — Cronômetro](../assets/events/stage-3/stage-3-timer.png)

#### 🟢 Spawn 3

Lixo a cada 0.8 segundos com 100px/s. Obstáculos a cada 2 segundos com 100px/s. Correnteza 140px/s. Todos os obstáculos a menos de 400px perseguem o jogador.

![Fase 3 — Spawn](../assets/events/stage-3/stage-3-spawn.png)

#### ⚫ Limpeza de Tela 3

Remove lixo (Y≥723) e obstáculos (Y≥780).

![Fase 3 — Limpeza de Tela](../assets/events/stage-3/stage-3-cleanup.png)

#### 🔴 Colisões 3

Mesma lógica. Meta atualizada para "/35". A colisão com obstáculo também subtrai 2 de `LixoColetado`, conforme o evento registrado.

![Fase 3 — Colisões](../assets/events/stage-3/stage-3-collisions.png)

#### 🟠 Transição de Fase 3

Ao atingir 35 lixos: fundo muda para oceano limpo e após 3 segundos vai para a tela de Vitória.

![Fase 3 — Transição de Fase](../assets/events/stage-3/stage-3-transition.png)

#### 🟣 Predador — Tubarão

O predador mais perigoso. 160px/s, persiste na tela como ameaça constante. Tamanho 150x100px. Mesmo sistema de imunidade e espelhamento.

![Fase 3 — Tubarão](../assets/events/stage-3/stage-3-predator.png)

<a name="cena-11"></a>
### 💀 Cena 11 — Fim de Jogo 3

Exibida ao perder todas as vidas ou esgotar o tempo na Fase 3. Possui dois botões:
- **Reiniciar** → volta direto para a Fase 3
- **Menu** → volta para o Menu Principal

![Fim de Jogo 3](../assets/scenes/game-over-3.png)

#### Grupo: Fim de Jogo 3

![Eventos Fim de Jogo 3](../assets/events/game-over-3/game-over-3-events.png)

<a name="cena-12"></a>
### 🏆 Cena 12 — Vitória

Tela final exibida ao completar as 3 fases. Dois slides comemorativos temporizados com música de triunfo. Após 11 segundos exibe a tela final com logo e botão para voltar ao Menu.

![Vitória](../assets/scenes/victory-slide-1.png)
![Vitória](../assets/scenes/victory-slide-2.png)
![Vitória](../assets/scenes/victory-slide-3.png)

#### Grupo: Vitória

![Eventos Vitória](../assets/events/victory/victory-events.png)

<a name="creditos"></a>
## 🎨 Créditos

| Recurso | Ferramenta | Uso |
|---------|-----------|-----|
| Sprites e cenários | ChatGPT (DALL-E) | Personagens, objetos e fundos |
| Interfaces | Canva Magic Media | HUD e menus |
| Músicas | Suno.ai | Trilha sonora |
| Efeitos sonoros | Freesound.org | Sons do gameplay |
| Engine e ferramentas visuais | GDevelop 5 | Desenvolvimento, eventos, lógica e publicação do jogo |

<a name="o-que-aprendi"></a>
## 📚 O que Aprendi

- Estruturação de jogos em cenas e eventos no GDevelop
- Criação de sistemas de fases com dificuldade progressiva
- Desenvolvimento de jogos 2D top-down
- Design de interfaces e HUD para jogos
- Publicação de jogos para PC e Mobile

<a name="desafios-enfrentados"></a>
## ⚔️ Desafios Enfrentados

- Implementar o sistema de perseguição dos predadores sem travar o jogo
- Equilibrar a dificuldade progressiva entre as três fases
- Adaptar os controles para funcionar bem tanto no PC quanto no mobile
- Otimizar o spawn de objetos para não sobrecarregar o desempenho

<a name="resultados-do-projeto"></a>
## 📊 Resultados do Projeto

| Métrica | Resultado |
|---------|-----------|
| Cenas desenvolvidas | 12 |
| Fases jogáveis | 3 |
| Tempo de gameplay | ~15 minutos |
| Plataformas | PC e Mobile |
| Publicado em | [GD.games](https://gd.games/kayozkx/clean-it-up) |

**Sistemas implementados:**
- ✅ Coleta de lixo com metas por fase
- ✅ Sistema de vidas
- ✅ Cronômetro regressivo
- ✅ Predadores com IA de perseguição
- ✅ Correnteza (Fases 2 e 3)
- ✅ Joystick virtual para Mobile
- ✅ Telas de intro, transição e vitória

<a name="inspiracoes"></a>
## 💡 Inspirações

- O nome "Channel Blue" foi inspirado no álbum "Channel Orange" de Frank Ocean
- A conexão entre o nome "Ocean" do artista e os ecossistemas aquáticos do jogo tornou a referência ainda mais natural
- Sempre tive vontade de criar um jogo e esse projeto foi minha primeira oportunidade de tornar isso realidade
- Preocupação com a poluição dos ecossistemas aquáticos ao redor do mundo
- Vontade de criar um jogo acessível e divertido
- Desejo de unir diversão e consciência ambiental em uma só experiência
- Curiosidade em explorar o desenvolvimento de jogos do zero usando ferramentas modernas

<a name="autor"></a>
## 👤 Autor

Desenvolvido por **Kayozkx**

> Projeto com foco em educação ambiental e preservação dos ecossistemas aquáticos.

> Início do Desenvolvimento — 26 maio de 2026.
