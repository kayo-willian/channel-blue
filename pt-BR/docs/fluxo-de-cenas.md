# Fluxo de cenas

[Índice da documentação](README.md) · [README completo](../README.md) · [English](../../docs/scene-flow.md)

## Arquitetura das doze cenas

O diagrama resume as transições documentadas no jogo original e nas capturas de eventos.

```mermaid
flowchart TD
    S01["01 · Intro"] --> S02["02 · Menu principal"]
    S02 -->|Jogar| S03["03 · Transição fase 1"]
    S03 --> S04["04 · Lago"]
    S04 -->|Meta atingida| S06["06 · Transição fase 2"]
    S04 -->|Vidas ou tempo esgotados| S05["05 · Fim de Jogo 1"]
    S05 -->|Reiniciar| S04
    S05 -->|Menu| S02
    S06 --> S07["07 · Rio"]
    S07 -->|Meta atingida| S09["09 · Transição fase 3"]
    S07 -->|Vidas ou tempo esgotados| S08["08 · Fim de Jogo 2"]
    S08 -->|Reiniciar| S07
    S08 -->|Menu| S02
    S09 --> S10["10 · Mar"]
    S10 -->|Meta atingida| S12["12 · Vitória"]
    S10 -->|Vidas ou tempo esgotados| S11["11 · Fim de Jogo 3"]
    S11 -->|Reiniciar| S10
    S11 -->|Menu| S02
    S12 -->|Menu| S02
```

## Referência das cenas

| Cena | Função | Registro completo |
| --- | --- | --- |
| 01 | Introdução animada | [Intro](../README.md#cena-1) |
| 02 | Tela inicial com botão Jogar | [Menu principal](../README.md#cena-2) |
| 03 | Narrativa e controles | [Transição fase 1](../README.md#cena-3) |
| 04 | Gameplay do lago | [Lago](../README.md#cena-4) |
| 05 | Reiniciar lago ou voltar ao menu | [Fim de Jogo 1](../README.md#cena-5) |
| 06 | Apresentação do rio | [Transição fase 2](../README.md#cena-6) |
| 07 | Gameplay do rio | [Rio](../README.md#cena-7) |
| 08 | Reiniciar rio ou voltar ao menu | [Fim de Jogo 2](../README.md#cena-8) |
| 09 | Apresentação do mar | [Transição fase 3](../README.md#cena-9) |
| 10 | Gameplay do mar | [Mar](../README.md#cena-10) |
| 11 | Reiniciar mar ou voltar ao menu | [Fim de Jogo 3](../README.md#cena-11) |
| 12 | Celebração final e retorno ao menu | [Vitória](../README.md#cena-12) |

## Evidência das transições

A [captura dos eventos da primeira transição](../../assets/events/transition-1/transition-1-events.png) registra cinco slides temporizados e mudança de cena após 25 segundos. Os eventos de conclusão das fases utilizam um temporizador de transição de três segundos.

[Mecânicas do jogo](mecanicas-do-jogo.md) · [Referência técnica](referencia-tecnica.md)
