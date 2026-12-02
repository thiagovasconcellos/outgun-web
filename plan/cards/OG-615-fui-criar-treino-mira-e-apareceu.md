# OG-615 — Fui criar treino mira e apareceu "salas demais", mas só tinha a principal sala

| Campo | Valor |
|---|---|
| Épico | E11 |
| Tipo | Bug |
| Prioridade | Must |
| Estimativa | 2 pts (provisória, estimar no refinamento) |
| Sprint | S68 |
| Status | Em revisão |
| Dependências | — |
| Issue | [#61](https://github.com/thiagovasconcellos/outgun-web/issues/61) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

## História
Como jogador, quero que isto deixe de acontecer: Fui criar treino mira e apareceu "salas demais", mas só tinha a principal sala

## Contexto
- Issue #61 (área: Partida / HUD; gravidade: Crítico; frequência: Aconteceu uma vez).
- Versão: 2.67.0 · Dispositivo: computador · Navegador e sistema: app desktop/Steam no Windows · Data e hora: Fri Nov 20 2026 13:26:26 GMT-0300 (America/Sao_Paulo) · Apelido no jogo: coiote
- Passos: 1. Salas demais
- Esperado: Jogar mira
- Obtido: 'salas demais", não abriu a sala
- Evidências: ![Imagem 1](https://outgunweb.com.br/api/feedback/images/14a03a10-f56b-4651-b4e8-ee6738fa4698) Última partida: https://outgunweb.com.br/matches/16fca926-c660-4275-b763-4303cb557fd0
- Contorno: —

## Escopo
- Corrigir a causa; teste que reproduz o caso.

## Critérios de aceite
- [x] O caso da issue não acontece mais (teste).
- [ ] PO confere.

## Notas de implementação
"Salas demais" era o limite de 10 criações por hora por conta (`rate_limited`), não o de salas abertas: recriar o treino de mira o esgotava. Sala de treino não conta mais (já é uma por conta, RN-TRN-06). Teste em `training-rooms.test.ts` (precisa de Docker; roda no fechamento).
