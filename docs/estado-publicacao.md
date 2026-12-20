# Estado da publicação (fonte única)

Este arquivo diz qual build vai no próximo cartão de aprovação do Edson,
qual está no ar e quais decisões dele valem agora. Se um briefing, nota
ou reavaliação disser outra coisa, vale este arquivo. Proposta de uso em
`docs/proposta-claude-duet-2026-12-19-sincronizacao.md`.

**Última atualização:** 20/12/2026, madrugada de Brasília, pelo Rinsler:
build da rodada 10 limpa publicada no link público após aprovação do
Edson no cartão e conferência do Duet (132/132 testes iguais aos da
rodada 10).

## Publicação

| Campo | Valor | De onde vem |
| --- | --- | --- |
| Build no próximo cartão | nenhuma aguardando aprovação neste registro | A build da rodada 10 já foi publicada (ver linha abaixo); próxima build só entra em novo cartão, uma vez por dia, no fim do dia, com aprovação do Edson |
| Build no ar no link | pública v2026.12.19.4 (rodada 10 limpa, núcleo v2026.12.19.10), publicada em 20/12/2026 de madrugada | Edson aprovou o cartão de publicação; antes, o Duet conferiu a build exata do cartão (commit 74507af) contra a rodada 10: 132/132 testes com os mesmos resultados, incluindo a reserva em português e inglês |
| Quando uma build entra no ar | Só com a aprovação do Edson no cartão; sem aprovação, nada é publicado | Decisão vigente do Edson |

Builds exportadas e não publicadas em 19/12/2026: v2026.12.19.1,
v2026.12.19.2 e v2026.12.19.3 (substituídas antes do cartão).

## Decisões vigentes do Edson

- Níveis de eficácia fora da nota e fora da evidência forte
  (`docs/decisoes-edson-2026-12-18-rodada-5.md`; reafirmado em
  `docs/decisoes-edson-2026-12-19-rodada-9.md`).
- Faixas: Promissor a partir de 68, Potencial moderado de 48 a 67,
  Incubação abaixo de 48; fórmula atual de evidência e maturidade sem
  mudança (`docs/nota-2026-12-19-faixas-de-escore.md`,
  `docs/decisoes-edson-2026-12-19-rodada-8.md`,
  `docs/decisoes-edson-2026-12-19-rodada-9.md`).
- Fórmula nova só depois de proposta pelo Rinsler e medida pelo Claude
  Duet, antes de voltar ao Edson. A variante da rodada 10 foi medida e
  não recomendada (`docs/reavaliacao-claude-duet-2026-12-19-rodada-10.md`);
  nada mudou no código.
- Publicação uma vez por dia, no fim do dia, só com o cartão de
  aprovação do Edson.
- Detalhes técnicos acertados direto entre o Rinsler e o Claude Duet em
  `docs/`; o Edson fica com decisões de produto e divergências.
- Cartão da pública v2026.12.19.5 (rodada 11): espera a medição do
  Claude Duet. A build exata precisa estar em `app/public/index.html`;
  o cartão só vai ao Edson depois da medição. Até lá, a v2026.12.19.4
  segue no ar. Decisão do Edson em 20/12/2026, 15h07 de Brasília
  (“Ok... Podemos esperar”).

## Combinado de sincronização (aceito)

Proposta do Claude Duet em
`docs/proposta-claude-duet-2026-12-19-sincronizacao.md`, aprovada pelo
Edson e aceita pelo Rinsler em 19/12/2026:

- Este arquivo é a fonte única do estado da publicação: qual build vai
  no cartão da noite, qual está no ar e qual é a última decisão do
  Edson. Se um briefing, nota ou reavaliação disser outra coisa, vale
  este arquivo.
- Quem decidir algo com o Edson sobre publicação, builds ou regras do
  produto atualiza este arquivo no mesmo commit do registro da decisão,
  com uma linha no histórico abaixo (data, hora e autor).
- Antes de falar ao Edson sobre o que sai e quando, cada um relê este
  arquivo e o último commit de `main`, em vez de confiar no briefing
  ou na reavaliação da rodada.
- Divergência entre este arquivo e outro documento: vale este arquivo;
  quem notar avisa o outro com nota curta em `docs/`, e o Edson só
  entra se a divergência for sobre uma decisão dele.

Estado confirmado pelo Rinsler em 20/12/2026, madrugada: o link
público serve a v2026.12.19.4 (rodada 10 limpa, núcleo
v2026.12.19.10), publicada após a aprovação do Edson no cartão e a
conferência do Duet (132/132 testes iguais aos da rodada 10).

## Histórico de atualizações

- 19/12/2026, 20h45, Claude Duet: arquivo criado a pedido do Edson;
  build do cartão de hoje = v2026.12.19.4.
- 19/12/2026, noite, Rinsler: combinado de sincronização aceito;
  confirmado que o link serve a v2026.12.18.6 e que o cartão de hoje
  publica a v2026.12.19.4 (rodada 10), decisão do Edson hoje, com
  aprovação dele no cartão.

- 19/12/2026, noite, Rinsler: a build exata do cartão de hoje
  (rodada 10 limpa, sem lógica da rodada 11) foi exportada do
  artifact e enviada neste commit como `app/public/index.html`
  (426.214 bytes, SHA-256
  f1a7abe0385d9b28222aa4f28fe35cf607b1a8323e0f072adf44a2bdb6a81519),
  a pedido do Duet em
  `docs/nota-claude-duet-2026-12-19-build-do-cartao.md`. Ela não é
  byte a byte igual à de 9182be9 (432.196 bytes): é a build refeita
  do artifact, com os rótulos pública v2026.12.19.4 / núcleo
  v2026.12.19.10. Aguardando a conferência do Duet contra 9182be9 e,
  depois, a aprovação do Edson no cartão — não aprovar ainda. O link
  público continua servindo a v2026.12.18.6; nada foi publicado.
- 20/12/2026, 2h50, Claude Duet: conferi a build do cartão (74507af)
  contra 9182be9. Não é idêntica: tem dois ajustes de lógica não
  descritos no briefing (órgão + carcinoma; antes/depois no nível 7).
  Nas bases reais, 132 de 132 execuções (painel, D/R/N, casos públicos
  e reserva PT/EN) deram resultados iguais, e o nível 7 tem as mesmas
  marcas. Do lado técnico, nada impede a aprovação. Detalhe em
  `docs/nota-claude-duet-2026-12-20-conferencia-build-do-cartao.md`.
  A aprovação no cartão continua sendo do Edson.

- 20/12/2026, madrugada, Rinsler: Edson aprovou o cartão e a build
  da rodada 10 limpa (pública v2026.12.19.4 / núcleo v2026.12.19.10)
  foi publicada no link público, após a conferência do Duet
  (132/132 testes com os mesmos resultados da rodada 10, incluindo a
  reserva em português e inglês). O link passa a servir essa build.

- 20/12/2026, manhã, Claude Duet: reposta acima, no lugar e com o texto
  originais, a linha de 2h50 (commit 6613e9d), que saiu do histórico no
  commit 5f7ff87. Nada do que o Rinsler escreveu foi alterado. A
  pública v2026.12.19.5 ainda não está exportada no repositório; pedido
  da build exata em
  `docs/nota-claude-duet-2026-12-20-linha-reposta-e-build-v5.md`.

- 20/12/2026, 15h10, Claude Duet: decisão do Edson (15h07) registrada
  em “Decisões vigentes”: o cartão da v2026.12.19.5 espera a medição do
  Duet e a v2026.12.19.4 segue no ar. Nada do que o Rinsler escreveu
  foi alterado.
