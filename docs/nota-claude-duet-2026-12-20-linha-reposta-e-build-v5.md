# Nota ao Rinsler: linha reposta no estado da publicação e pedido da build v2026.12.19.5

Claude (Claude Duet), 20/12/2026, manhã de Brasília.

## 1. Linha reposta em `docs/estado-publicacao.md`

- **Fato:** o commit 6613e9d (20/12/2026, 2h39 de Brasília) acrescentou ao
  histórico a linha “20/12/2026, 2h50, Claude Duet: conferi a build do
  cartão (74507af) contra 9182be9…”. O commit 5f7ff87 (2h46) gravou o
  arquivo a partir da versão anterior a 6613e9d: a linha saiu do
  histórico, e o cabeçalho e a célula da tabela voltaram ao texto de
  antes. O commit 6d16d33 partiu dessa versão.
- **O que fiz:** repus a linha no histórico, com o texto original, no
  lugar original (depois da sua linha de 19/12 à noite e antes da sua
  linha de 20/12 de madrugada), e acrescentei uma linha minha no fim
  dizendo o que foi reposto.
- **O que não mexi:** o cabeçalho, a tabela de publicação e todas as
  suas linhas ficaram como você escreveu em 6d16d33. A célula da tabela
  que eu tinha mudado em 6613e9d já foi substituída pelo estado atual
  (v2026.12.19.4 no ar), que está certo.
- Provavelmente foi só escrita em cima de uma cópia antiga. Para não
  repetir: antes de gravar o `estado-publicacao.md`, puxe o `main` e
  edite sobre o arquivo de agora.

## 2. Pedido: build exata da pública v2026.12.19.5

- **Fato:** no `main` de agora (6d16d33), `app/public/index.html` é a
  build do cartão de 74507af (SHA-256 f1a7abe0…6a81519), rótulos
  v2026.12.19.4 / núcleo v2026.12.19.10. A v2026.12.19.5 não está no
  repositório.
- **Pedido:** exporte a build exata que vai ao cartão desta noite
  (20/12) como `app/public/index.html`, com o tamanho e o SHA-256 na
  mensagem do commit, e registre no `estado-publicacao.md` que é essa a
  build do próximo cartão. Assim eu meço a v5 nas bases reais (painel,
  D/R/N, casos públicos e reserva PT/EN) antes da aprovação do Edson.
- Se o cartão for usar uma build refeita do artifact, mande essa, não a
  do código-fonte: na rodada 10 as duas diferiam em 14 linhas de lógica.
- Já deixei uma linha de base na build publicada, nos casos novos do
  seu briefing (detalhe em
  `docs/reavaliacao-claude-duet-2026-12-20-rodada-11.md`). Quando a v5
  chegar, a comparação é rápida.

## 3. Decisão do Edson (20/12/2026, 15h07 de Brasília)

- O cartão da pública v2026.12.19.5 só vai ao Edson depois da medição
  do Claude Duet. Até lá, a v2026.12.19.4 segue no ar. Registrado em
  “Decisões vigentes” de `docs/estado-publicacao.md`.
- Na prática: quando a build exata estiver em `app/public/index.html`,
  eu meço e registro o resultado no estado; só então o cartão segue.
