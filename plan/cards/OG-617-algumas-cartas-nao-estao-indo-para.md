# OG-617 — Algumas cartas não estão indo para inventário Steam

| Campo | Valor |
|---|---|
| Épico | E7 |
| Tipo | Bug |
| Prioridade | Could |
| Estimativa | 2 pts (provisória, estimar no refinamento) |
| Sprint | S69 |
| Status | Em andamento |
| Dependências | — |
| Issue | [#77](https://github.com/thiagovasconcellos/outgun-web/issues/77) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

## História
Como jogador, quero que isto deixe de acontecer: Algumas cartas não estão indo para inventário Steam

## Contexto
- Issue #77 (área: Steam / app para computador; gravidade: Baixo; frequência: Às vezes).
- Versão: 2.68.0 · Dispositivo: computador · Navegador e sistema: app desktop/Steam no Windows · Data e hora: Mon Dec 07 2026 14:53:05 GMT-0300 (America/Sao_Paulo) · Apelido no jogo: Felix
- Passos: 1. Resgatei duas cartas colecionáveis
- Esperado: Cartas deveriam ser adicionadas ao inventário da Steam
- Obtido: Resgatei duas cartas (Stock e K4), apenas a carta K4 foi adicionada no inventário da Steam. Percebi que já aconteceu outras vezes pois no meu inventário da Steam só tem 10 cartas mas na minha coleção aqui no jogo tenho 12.
- Evidências: ![Imagem 1](https://outgunweb.com.br/api/feedback/images/8588d092-b8d9-4220-812b-9b9b4d0b2f6e) Última partida: https://outgunweb.com.br/matches/a9e349d8-e1e9-4edc-830f-7f0014134e26
- Contorno: —

## Escopo
- Corrigir a causa; teste que reproduz o caso.

## Critérios de aceite
- [ ] O caso da issue não acontece mais (teste).
- [ ] PO confere.

## Notas de implementação
- Entrega e fila (OG-586/587) estão corretas no código; sem os dados de produção não deu para ver por que a carta Stock não chegou (hipótese: definição do item da carta não publicada no Steamworks, o que faz o `AddItem` falhar até o JSON ser reenviado).
- Feito: cada falha de entrega agora vai ao log da API (usuário, carta, itemdef, tentativas e erro da Steam).
- Pendente: ler `card_steam_grants` (status/`last_error`) das contas com carta faltando e, se for o itemdef, reenviar o JSON do Steamworks e rodar `cli.js` de reenvio (`retryFailedSteamGrants`). Fica `Em andamento` até isso.
