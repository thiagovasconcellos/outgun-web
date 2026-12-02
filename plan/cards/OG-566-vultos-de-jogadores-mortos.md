# OG-566 — "Vultos" de jogadores mortos durante a partida

| Campo | Valor |
|---|---|
| Épico | E11 |
| Tipo | Bug |
| Prioridade | Should |
| Estimativa | 2 pts |
| Sprint | — |
| Status | Bloqueado |
| Dependências | — |
| Issue | [#33](https://github.com/thiagovasconcellos/outgun-web/issues/33) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

> Bloqueado por: evidência — a causa não sai da leitura do código (fora da tela o cliente já não desenha quem não veio no frame, e o `spawn` apaga a posição da morte, OG-347); falta o replay ou a captura do momento. Pedir ao Slim a partida e o horário do vulto.

## História
Como jogador, não quero ver o boneco de quem já morreu andando ou parado na tela.

## Contexto
- Relato de Slim na issue #33: "ficam aparecendo vultos de mortos?".
- Hipóteses: o cliente continua extrapolando o outro jogador até chegar o frame com a morte; ou o boneco volta a aparecer entre a morte e o renascimento por um frame com `dead` desatualizado. Precisa de replay ou captura do momento (pedir ao Slim a partida e o horário).

## Critérios de aceite
- [ ] Causa identificada num replay ou reprodução com `?lag=`.
- [ ] Morto some (ou vira o cadáver do tema) no frame da morte, sem vulto.
