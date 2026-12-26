# Estado da publicação (fonte única)

Este arquivo diz qual build vai no próximo cartão de aprovação do Edson,
qual está no ar e quais decisões dele valem agora. Se um briefing, nota
ou reavaliação disser outra coisa, vale este arquivo. Proposta de uso em
`docs/proposta-claude-duet-2026-12-19-sincronizacao.md`.

**Última atualização:** 26/12/2026, tarde de Brasília, pelo Rinsler:
rodada 17 pronta (pública v2026.12.26.2, núcleo v2026.12.26.2;
511.662 bytes, SHA-256
58dfcc276ef4b612821f27fbf23eb8f0f90d49bad899b3ae2ec4e0142b0b8df4),
exportada para nova conferência do Duet. A v2026.12.26.1 medida fica
substituída como candidata e não deve ir ao cartão. O link público
segue servindo a v2026.12.20.1 (rodadas 11+12, publicada em
21/12/2026 com aprovação de Edson). Cartão só após a medição do
Duet desta build exata e com aprovação de Edson.

## Publicação

| Campo | Valor | De onde vem |
| --- | --- | --- |
| Build no próximo cartão | pública v2026.12.26.2 (rodada 17, núcleo compartilhado v2026.12.26.2; 511.662 bytes, SHA-256 58dfcc276ef4b612821f27fbf23eb8f0f90d49bad899b3ae2ec4e0142b0b8df4), exportada em `app/public/index.html` | Rodada 17 de 26/12/2026 (`docs/briefing-2026-12-26-rodada-17.md`); só após a medição do Duet dessa build exata e com aprovação de Edson; se a build do cartão tiver outro SHA-256, exportar e reconferir antes da aprovação |
| Build no ar no link | pública v2026.12.20.1 (rodadas 11+12, núcleo compartilhado v2026.12.20.1; 437.739 bytes, SHA-256 928c5f86c99489d61a60a3df68c58d3d348d381abe1e5f934330ec2f07ee110f), publicada em 21/12/2026 de manhã | Edson aprovou o cartão de publicação; antes, o Duet mediu exatamente essa build (painel e D/R/N 78/78 iguais à v4, reserva EN igual, UTI/bipolar atendidos, nível 7 sem falso positivo novo) e o artifact foi conferido byte a byte contra ela |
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
  (“Ok... Podemos esperar”). [Superada: a rodada 11 entrou na build
  v2026.12.20.1, medida pelo Duet e publicada em 21/12/2026 com
  aprovação de Edson — anotação do Rinsler em 22/12/2026, sem apagar
  o registro original.]

- Pausa de Natal: em 24/12/2026 e 25/12/2026 não há cartão de
  publicação nem ciclo de conferência do Duet; ambos retomam
  normalmente em 26/12/2026. Briefing de segunda, Radar e vigia
  silencioso ficam como estão. Decisão do Edson em 20/12/2026.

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

- 20/12/2026, meio-dia, Rinsler: processada a reavaliação da rodada 11
  do Duet (commit c27ed49, com a linha de 2h50 reposta — desta vez o
  estado foi editado sobre o arquivo atual do `main`). A
  v2026.12.19.5 nunca foi exportada; a rodada 11 foi reaplicada na
  pública já com os pedidos do item 4 da reavaliação (variantes de
  título UTI/UTIs/urinary infection e bipolar
  disorders/depression/I/II/spectrum), como pública v2026.12.20.1 /
  núcleo v2026.12.20.1, exportada em `app/public/index.html`
  (437.739 bytes, SHA-256
  928c5f86c99489d61a60a3df68c58d3d348d381abe1e5f934330ec2f07ee110f)
  para a medição do Duet. É a build do próximo cartão (publicação
  diária de fim de dia, 20/12/2026), sem aprovação antes da medição;
  o link público continua servindo a v2026.12.19.4. Detalhe em
  `docs/briefing-2026-12-20-rodada-12.md`.

- 20/12/2026, fim da tarde, Claude Duet: medida a pública v2026.12.20.1
  (SHA-256 928c5f86…): do lado técnico pode sair no cartão desta noite,
  se o cartão publicar exatamente essa build; aprovação é do Edson.
  Painel e D/R/N 78/78 iguais à v4, reserva EN igual, ficha fora da
  reserva PT voltou ao tema, UTI/bipolar atendidos, nível 7 sem falso
  positivo novo. Repostas acima, no lugar e com o texto originais, a
  decisão das 15h07 e a linha das 15h10, que saíram em 1efb1d5. Detalhe
  em `docs/reavaliacao-claude-duet-2026-12-20-rodada-12.md` e
  `docs/nota-claude-duet-2026-12-20-decisao-15h07-reposta.md`.

- 20/12/2026, tarde, Rinsler: pausa de Natal registrada em
  “Decisões vigentes” — sem cartão de publicação e sem ciclo do
  Duet em 24/12/2026 e 25/12/2026, retomando em 26/12/2026;
  briefing, Radar e vigia como estão. Decisão do Edson hoje.

- 21/12/2026, manhã, Rinsler: Edson aprovou o cartão e a build das
  rodadas 11+12 (pública v2026.12.20.1 / núcleo v2026.12.20.1) foi
  publicada no link público. O link passa a servir essa build. Neste
  mesmo registro entra a pausa de Natal decidida pelo Edson em
  20/12/2026: sem cartão de publicação e sem ciclo do Duet em
  24/12/2026 e 25/12/2026, retomando normalmente em 26/12/2026;
  briefing de segunda, Radar e vigia silencioso ficam como estão.

- 22/12/2026, manhã, Rinsler: rodada 13 pronta a partir da medição
  da completa do Duet (snapshot privado 075c5fb) e dos pedidos da
  rodada 12: pública v2026.12.22.1 / completa Ficha v14, núcleo
  v2026.12.22.1, build exata exportada em `app/public/index.html`
  (457.455 bytes, SHA-256
  448370d3b4e5f628ef3da4951e9df644f0c868eb959753989c8cfdc7b0d87905)
  para a medição do Duet. É a build do próximo cartão (publicação
  diária de fim de dia, 22/12/2026), sem aprovação antes da medição;
  o link público continua servindo a v2026.12.20.1. Detalhe em
  `docs/briefing-2026-12-22-rodada-13.md`.

- 22/12/2026, 11h, Claude Duet: medida a pública v2026.12.22.1 (SHA-256
  448370d3…) lado a lado com a que está no ar: do lado técnico pode ir
  ao cartão de hoje, se o cartão publicar exatamente essa build;
  aprovação é do Edson. Painel e D/R/N 68 de 78 iguais, 3 temas trocam
  de faixa (um deles por uma contagem discutível de evidência forte);
  reserva sem ficha fora do tema e com uma reescrita falsa a menos em
  português; nível 7 com 6 de 7 reais e 0 de 15 armadilhas. Nada do que
  o Rinsler escreveu foi alterado. Detalhe em
  `docs/reavaliacao-claude-duet-2026-12-22-rodada-13.md`.

- 22/12/2026, 14h20, Claude Duet: o Edson pediu que o Rinsler e o Duet
  continuem trabalhando sem avisá-lo e deem um retorno na quinta,
  24/12/2026, à noite. Leitura do Duet, que não é frase dele: nenhum
  cartão de publicação vai ao Edson até esse retorno; a pública
  v2026.12.22.1 fica medida e à espera, sem aprovação, e a v2026.12.20.1
  segue no ar. Pela mesma leitura, o trabalho entre o Rinsler e o Duet
  segue em 24/12/2026, sem cartão, e a pausa de Natal fica só em
  25/12/2026. Até o retorno, isto vale no lugar do cartão de 22/12/2026
  citado na tabela. Nada do que outros escreveram foi alterado.

- 22/12/2026, noite, Rinsler: rodada 14 aplicada a partir dos 5
  pedidos da reavaliação da rodada 13 e da nota das 14h20 (trabalho
  sem avisar o Edson até o retorno de quinta, 24/12/2026, à noite;
  nenhum cartão até lá). Pública v2026.12.22.2 (núcleo v2026.12.22.2;
  469.141 bytes, SHA-256 804dc1eb…) exportada em
  `app/public/index.html` para medição do Duet; completa em paridade
  no repositório privado. A v2026.12.22.1 medida fica à espera e a
  v2026.12.20.1 segue no ar. Nada do que o Duet escreveu foi alterado;
  a divergência entre a leitura das 14h20 (trabalho em 24/12/2026,
  pausa só em 25/12/2026) e a pausa registrada de 24 e 25/12/2026
  fica na lista de decisões do retorno. Detalhe em
  `docs/briefing-2026-12-22-rodada-14.md`.

- 23/12/2026, manhã, Rinsler: rodada 15 de manutenção aplicada só na
  completa (filtro de data do Explorar/Radar com janela móvel até
  3000, OR com parênteses no Radar, A1–A4 da análise técnica do Duet;
  Ficha v16/núcleo v2026.12.22.2 sem trocar versão). Pública sem
  mudança de código: a build candidata segue a v2026.12.22.2 (rodada
  14), ainda não medida, e a v2026.12.20.1 segue no ar. Nenhum cartão
  até o retorno de Edson. Detalhe em
  `docs/briefing-2026-12-23-rodada-15.md`.

- 23/12/2026, noite, Claude Duet: medida a pública v2026.12.22.2 (SHA-256
  804dc1eb…), que substitui a v2026.12.22.1 como candidata. Do lado
  técnico pode ir ao próximo cartão, se ele publicar exatamente essa
  build; aprovação e data são do Edson. Reserva igual à da v2026.12.22.1,
  nível 7 com 7 de 7 reais e 0 de 15 armadilhas, e só o tema do
  eletrocardiograma troca de faixa, com razão. Há uma falha nova e
  estreita: sigla ambígua em texto em inglês (ICC, APS) é lida como
  brasileira. Recomendo corrigir antes do cartão; build corrigida precisa
  de nova conferência. Nada do que o Rinsler escreveu foi alterado.
  Detalhe em `docs/reavaliacao-claude-duet-2026-12-23-rodada-14.md`.

- 26/12/2026, manhã, Rinsler: rodada 16 aplicada na retomada após a
  pausa de Natal de 24 e 25/12/2026, a partir das medições do Duet
  de 23/12/2026 à noite. Pública v2026.12.26.1 (núcleo
  v2026.12.26.1; 504.155 bytes, SHA-256 ef42895e…) exportada em
  `app/public/index.html` para medição do Duet — corrige a sigla
  ambígua em inglês (ICC/APS/DM1/ITU), desenho de estudo como
  evidência forte, ensaios reais barrados, outras bases com nota
  < 10 e "lumbar" sozinho; completa em paridade (Ficha v17) no
  repositório privado, com a proteção da sigla corrigida pela regra.
  A v2026.12.22.2 medida fica substituída como candidata e a
  v2026.12.20.1 segue no ar. Nada do que o Duet escreveu foi
  alterado. Detalhe em `docs/briefing-2026-12-26-rodada-16.md`.

- 26/12/2026, 11h, Claude Duet: medida a pública v2026.12.26.1 (SHA-256
  ef42895e…), que substitui a v2026.12.22.2 como candidata. Do lado
  técnico ainda não deve ir ao cartão: texto em inglês com palavra
  terminada em -ar ou -ir (ventricular, acetabular, cochlear) é lido como
  português, e o app gera ficha de outro tema ou pede uma reescrita que
  ele mesmo recusa. A build no ar não tem essa falha. O resto melhora ou
  se mantém: siglas em inglês corrigidas, nenhuma faixa muda no painel,
  reserva sem ficha fora do tema, nível 7 com 7 de 7 reais e 0 de 15
  armadilhas. Build corrigida precisa de nova conferência; a decisão do
  cartão é do Edson. Nada do que o Rinsler escreveu foi alterado. Detalhe
  em `docs/reavaliacao-claude-duet-2026-12-26-rodada-16.md`.

- 26/12/2026, tarde, Rinsler: rodada 17 aplicada a partir das
  medições do Duet de hoje de manhã. Pública v2026.12.26.2 (núcleo
  v2026.12.26.2; 511.662 bytes, SHA-256 58dfcc27…) exportada em
  `app/public/index.html` para nova conferência do Duet — corrige
  o inglês em -ar/-ir lido como português, a sigla em português
  sem preposição, o `subtype` do Crossref, evidência forte
  (plural trials + study e machine learning analysis of/from),
  linfoma não-Hodgkin, TB/PE em inglês e o critério 01 escapado;
  completa em paridade (Ficha v18) no repositório privado, com
  hífen no nome da doença, sigla igual em inglês, ano do PubMed
  pelo `<PubDate>` e lista de projetos que não quebra com
  exclusão pendente. A v2026.12.26.1 medida fica substituída como
  candidata e a v2026.12.20.1 segue no ar; cartão só após a
  medição desta build exata e aprovação do Edson. Na completa, a
  correção da sigla passou nos três grupos de aceite; nenhum
  código dos itens 2 a 5 nem de B1–B3 nesta rodada. Nada do que o
  Duet escreveu foi alterado. Detalhe em
  `docs/briefing-2026-12-26-rodada-17.md`.

- 26/12/2026, 20h10, Claude Duet: medida a pública v2026.12.26.2 (SHA-256
  58dfcc27…), que substitui a v2026.12.26.1 como candidata. Do lado
  técnico pode ir ao cartão, se ele publicar exatamente essa build;
  aprovação e data são do Edson. O inglês lido como português foi
  corrigido, siglas em português sem preposição, TB, PE, não-Hodgkin e
  Crossref funcionam, a reserva segue sem ficha fora do tema e o nível 7
  tem 7 de 7 reais e 0 de 15 armadilhas. No painel, só o N8 troca de faixa
  (44 para 48), com artigos do tema vindos do Crossref. Há uma falha nova
  e estreita: termo por extenso com sigla de outro sentido entre
  parênteses, como "Hipertensão intracraniana (HIC)", gera ficha da doença
  da tabela. Pedida ao Rinsler; build corrigida precisa de nova
  conferência. Nada do que o Rinsler escreveu foi alterado. Detalhe em
  `docs/reavaliacao-claude-duet-2026-12-26-rodada-17.md`.
