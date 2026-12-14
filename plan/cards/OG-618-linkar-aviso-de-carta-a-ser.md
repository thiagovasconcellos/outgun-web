# OG-618 — Linkar aviso de carta a ser claimada

| Campo | Valor |
|---|---|
| Épico | E9 |
| Tipo | Bug |
| Prioridade | Should |
| Estimativa | 2 pts (provisória, estimar no refinamento) |
| Sprint | S69 |
| Status | Em revisão |
| Dependências | — |
| Issue | [#78](https://github.com/thiagovasconcellos/outgun-web/issues/78) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

## História
Como jogador, quero que isto deixe de acontecer: linkar aviso de carta a ser claimada

## Contexto
- Issue #78 (área: Portal (início, perfil, ranking, hall da fama); gravidade: Médio; frequência: Sempre).
- Versão: 2.68.0 · Dispositivo: computador · Navegador e sistema: Chrome 156 no Linux · Data e hora: Mon Dec 07 2026 23:50:00 GMT-0300 (America/Sao_Paulo) · Apelido no jogo: jaru
- Passos: 1. linkar aviso de carta a ser claimada
- Esperado: linkar aviso de carta a ser claimada
- Obtido: linkar aviso de carta a ser claimada
- Evidências: Última partida: https://outgunweb.com.br/matches/ec4d2c1a-84d5-4b9d-963e-06f5043400f7
- Contorno: —

## Escopo
- Corrigir a causa; teste que reproduz o caso.

## Critérios de aceite
- [ ] O caso da issue não acontece mais (teste).
- [ ] PO confere.

## Notas de implementação
- O toast sticky da notificação (ex.: "suas 2 cartas da semana estão liberadas") era só texto. Agora é um link para `notificationPath` (cartas → `/cartas/resgatar`; vale também para OutCup, clã e marcos), e clicar marca como lida.
- Sem texto novo (nada a traduzir). Verificado só por `tsc` do web; PO confere no navegador.
