# Scene flow

[Documentation index](README.md) · [Full README](../README.md) · [Português (Brasil)](../pt-BR/docs/fluxo-de-cenas.md)

## Twelve-scene architecture

The diagram summarizes the transitions documented in the original game and event captures.

```mermaid
flowchart TD
    S01["01 · Intro"] --> S02["02 · Main menu"]
    S02 -->|Play| S03["03 · Stage 1 transition"]
    S03 --> S04["04 · Lake"]
    S04 -->|Goal reached| S06["06 · Stage 2 transition"]
    S04 -->|Lives or time exhausted| S05["05 · Game Over 1"]
    S05 -->|Restart| S04
    S05 -->|Menu| S02
    S06 --> S07["07 · River"]
    S07 -->|Goal reached| S09["09 · Stage 3 transition"]
    S07 -->|Lives or time exhausted| S08["08 · Game Over 2"]
    S08 -->|Restart| S07
    S08 -->|Menu| S02
    S09 --> S10["10 · Sea"]
    S10 -->|Goal reached| S12["12 · Victory"]
    S10 -->|Lives or time exhausted| S11["11 · Game Over 3"]
    S11 -->|Restart| S10
    S11 -->|Menu| S02
    S12 -->|Menu| S02
```

## Scene reference

| Scene | Role | Complete record |
| --- | --- | --- |
| 01 | Animated introduction | [Intro](../README.md#scene-1) |
| 02 | Start screen with Play button | [Main menu](../README.md#scene-2) |
| 03 | Narrative and controls | [Stage 1 transition](../README.md#scene-3) |
| 04 | Lake gameplay | [Lake](../README.md#scene-4) |
| 05 | Restart lake or return to menu | [Game Over 1](../README.md#scene-5) |
| 06 | River presentation | [Stage 2 transition](../README.md#scene-6) |
| 07 | River gameplay | [River](../README.md#scene-7) |
| 08 | Restart river or return to menu | [Game Over 2](../README.md#scene-8) |
| 09 | Sea presentation | [Stage 3 transition](../README.md#scene-9) |
| 10 | Sea gameplay | [Sea](../README.md#scene-10) |
| 11 | Restart sea or return to menu | [Game Over 3](../README.md#scene-11) |
| 12 | Final celebration and menu return | [Victory](../README.md#scene-12) |

## Transition evidence

The [first transition event sheet](../assets/events/transition-1/transition-1-events.png) records five timed slides and a scene change after 25 seconds. The gameplay completion events use a three-second transition timer.

[Game mechanics](game-mechanics.md) · [Technical reference](technical-reference.md)
