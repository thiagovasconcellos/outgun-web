# OG-619 — Não é possível desfazer resultado da OutCup

| Campo | Valor |
|---|---|
| Épico | E8 |
| Tipo | Bug |
| Prioridade | Should |
| Estimativa | 2 pts (provisória, estimar no refinamento) |
| Sprint | S69 |
| Status | Em revisão |
| Dependências | — |
| Issue | [#79](https://github.com/thiagovasconcellos/outgun-web/issues/79) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

## História
Como jogador, quero que isto deixe de acontecer: Não é possível desfazer resultado da OutCup

## Contexto
- Issue #79 (área: Moderação / admin; gravidade: Médio; frequência: Às vezes).
- Versão: 2.68.0 · Dispositivo: computador · Navegador e sistema: app desktop/Steam no Windows · Data e hora: Mon Dec 07 2026 23:54:49 GMT-0300 (America/Sao_Paulo) · Apelido no jogo: Felix
- Passos: 1. Moderação > Outcup > Desfazer
- Esperado: Reverter resultado da Outcup
- Obtido: Tentei desfazer o resultado da Outcup da partida entre coiote e jarule vs shadow e edufelix1994 mas não foi possível. Na última edição aconteceu algo parecido.
- Evidências: ![Imagem 1](https://outgunweb.com.br/api/feedback/images/c4c69ada-3216-42ea-84a0-aacc860015f3) Última partida: https://outgunweb.com.br/matches/ec4d2c1a-84d5-4b9d-963e-06f5043400f7
- Contorno: —

## Escopo
- Corrigir a causa; teste que reproduz o caso.

## Critérios de aceite
- [ ] O caso da issue não acontece mais (teste).
- [ ] PO confere.

## Notas de implementação
- Causa: com duplo W.O. na semifinal, a outra semifinal avançava por `bye` até a final e a copa fechava com esse campeão; `reopen` só aceitava o seguinte em `pending`/`open`, então respondia `next_started` mesmo sem ninguém ter jogado.
- Agora o desfazer anda pela cadeia de confrontos resolvidos sozinhos pela chave (bye / W.O. duplo sem duplas), desfaz todos e, se chegou à final, a copa volta a `running` sem campeã. Segue recusando se houver horário, proposta, sala ou resultado de verdade adiante.
- Controle total do admin (pedido do PO, 2026-12-14): (1) desfazer um resultado que fechou a edição agora revoga os marcos `cup_*` dados no fechamento (`revokeCupMilestones`; a conquista já sincronizada na Steam não sai); (2) remarcar aceita horário fora da janela da fase, que se estende até 2 h depois; (3) o resultado do admin aceita o placar da série, para jogo disputado em outra sala (campos no painel).
- Limite: resultado do admin tem resolução `admin`, que não conta para os marcos "vitória em série" e "invicto". Sem teste novo (não rodamos a suíte por card).
