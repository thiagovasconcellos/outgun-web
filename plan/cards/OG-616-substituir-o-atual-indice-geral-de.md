# OG-616 — Substituir o atual índice geral de 0 a 100 pelo Rating dos jogadores.

| Campo | Valor |
|---|---|
| Épico | E9 |
| Tipo | Bug |
| Prioridade | Should |
| Estimativa | 2 pts (provisória, estimar no refinamento) |
| Sprint | S68 |
| Status | Em revisão |
| Dependências | — |
| Issue | [#66](https://github.com/thiagovasconcellos/outgun-web/issues/66) |
| Regras de negócio | — |
| Skills | `outgun-card-workflow` |

## História
Como jogador, quero que isto deixe de acontecer: Substituir o atual índice geral de 0 a 100 pelo Rating dos jogadores.

## Contexto
- Issue #66 (área: Portal (início, perfil, ranking, hall da fama); gravidade: Médio; frequência: Sempre).
- Versão: 2.67.0 · Dispositivo: computador · Navegador e sistema: app desktop/Steam no Windows · Data e hora: Sat Nov 28 2026 13:53:51 GMT-0300 (America/Sao_Paulo) · Apelido no jogo: coiote
- Passos: 1. Acessar a aba Ranking. 2. Selecionar Jogadores. 3. Selecionar a estatística Geral do mês. 4. Observar que a classificação utiliza um índice ponderado de 0 a 100, em vez do Rating já existente no perfil dos jogadores.
- Esperado: Que o ranking geral utilizasse o Rating como principal critério de classificação, ordenando os jogadores do maior para o menor Rating e mantendo as demais estatísticas disponíveis em suas respectivas categorias.
- Obtido: Atualmente, o ranking geral utiliza um índice de 0 a 100, calculado a partir de pesos atribuídos a diferentes estatísticas. Entretanto, o jogo já possui um sistema de Rating individual, exibido no perfil dos jogadores, mas que não é utilizado como referência no ranking geral.

A coexistência de dois sistemas de classificação geral dificulta a compreensão de qual deles representa efetivamente o desempenho competitivo dos jogadores. A adoção do Rating como critério principal tornaria o ranking mais intuitivo, consistente e integrado ao sistema de pontuação já existente.
- Evidências: ![Imagem 1](https://outgunweb.com.br/api/feedback/images/695bc278-15e1-446b-aa68-d50981617269) Última partida: https://outgunweb.com.br/matches/6b4f3cf9-6a98-4cda-aab2-939173269ac0
- Contorno: —

## Escopo
- Corrigir a causa; teste que reproduz o caso.

## Critérios de aceite
- [x] O caso da issue não acontece mais (teste).
- [ ] PO confere.

## Notas de implementação
D-101 (PO, 2026-12-02): "Geral do mês", "Melhor do mês", número 1, medalhas e Hall da Fama usam o Rating (`overallBoard` lê `ratings`/`format_ratings`; mínimo = `MINIMUM_SCORE`). Resposta da API sem `weights` e sem `positions`; textos novos no i18n. Teste reescrito em `leaderboard-stats.test.ts` (Docker, no fechamento). Estimativa real maior que os 2 pts provisórios.
