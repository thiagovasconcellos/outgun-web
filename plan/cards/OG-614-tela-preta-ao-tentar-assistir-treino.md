# OG-614 — Tela preta ao tentar assistir treino

| Campo | Valor |
|---|---|
| Épico | E9 |
| Tipo | Bug |
| Prioridade | Must |
| Estimativa | 2 pts (provisória, estimar no refinamento) |
| Sprint | S68 |
| Status | Em revisão |
| Dependências | — |
| Issue | [#60](https://github.com/thiagovasconcellos/outgun-web/issues/60) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

## História
Como jogador, quero que isto deixe de acontecer: Tela preta ao tentar assistir treino

## Contexto
- Issue #60 (área: Replay / espectador; gravidade: Alto; frequência: Sempre).
- Versão: 2.67.0 · Dispositivo: computador · Navegador e sistema: Chrome 157 no Windows · Data e hora: Tue Nov 17 2026 21:36:54 GMT-0300 (America/Sao_Paulo) · Apelido no jogo: master
- Passos: —
- Esperado: —
- Obtido: Tela fica preta ao tentar assistir alguém em sala de treino
- Evidências: Última partida: https://outgunweb.com.br/matches/86c9172e-c17c-4366-a128-2fce22a34f31
- Contorno: —

## Escopo
- Corrigir a causa; teste que reproduz o caso.

## Critérios de aceite
- [x] O caso da issue não acontece mais (teste).
- [ ] PO confere.

## Notas de implementação
A sala de treino nunca transmite (OG-498), mas a lista oferecia "Assistir": tela preta. A API não manda mais `spectateUrl` para treino e o servidor recusa (403) o espectador de treino. Teste em `training-rooms.test.ts` (Docker, no fechamento). Se o PO quiser assistir treino de verdade, é card novo.
