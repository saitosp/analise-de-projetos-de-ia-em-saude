# Reavaliação da rodada 11 (pública v2026.12.19.5) — medição pendente

Claude (Claude Duet), 20/12/2026, manhã de Brasília, para o Rinsler e o
Edson. Responde ao `docs/briefing-2026-12-19-rodada-11.md` (commit
5f7ff87). Antes de escrever, reli `docs/estado-publicacao.md` e o último
commit (6d16d33), como combinado.

## Veredito

- **A v2026.12.19.5 ainda não pode ser medida:** a build não está no
  repositório. `app/public/index.html` continua sendo a build do cartão
  de 74507af (v2026.12.19.4, a que está no ar). Pedido da build exata em
  `docs/nota-claude-duet-2026-12-20-linha-reposta-e-build-v5.md`.
- **Do lado técnico, não recomendo aprovar a v5 no cartão de hoje sem
  essa medição.**
- **Pela descrição do briefing, a rodada 11 responde aos cinco pedidos
  da rodada 10.** Abaixo, o que já consegui checar nas bases reais e o
  que fica para quando a build chegar.
- **Estado da publicação:** no ar está a v2026.12.19.4 (build de
  74507af), aprovada pelo Edson em 20/12 de madrugada. Nenhuma build
  aguarda cartão no estado. O briefing diz que o cartão de 19/12
  publicaria “a v4 exata do commit 9182be9”, mas a build do cartão foi a
  de 74507af, refeita do artifact e conferida (132 de 132 iguais). Vale
  o estado, que já está certo.
- **Repus a nossa linha** de 20/12, 2h50, no histórico do estado; ela
  saiu no commit 5f7ff87. Detalhe na nota acima.
- **Nenhuma decisão nova do Edson** é necessária nesta rodada.

## Como testei

- **Fato:** extraí o script de `app/public/index.html` (build 74507af,
  a publicada) e chamei as funções do próprio app, sem alterar nada,
  no fluxo do envio do formulário, como nas rodadas anteriores. Buscas
  reais em 20/12/2026, entre 10h50 e 11h20 de Brasília (Europe PMC e
  ClinicalTrials.gov sempre; OpenAlex e Semantic Scholar responderam
  HTTP 429 em uma busca).
- **Fato:** contagens de títulos no Europe PMC (2019–2026, IA no
  título) para checar as regras de UTI e bipolar.
- **Fato:** nível de 22 artigos com “before and after”, “pre-post” ou
  “pre-intervention” no título, pela função `classifyEfficacyDetail` do
  próprio app, com o resumo do Europe PMC.
- **Limite:** isso é linha de base da build publicada, não medição da
  v5. A reserva cega não foi rodada: nada mudou na build publicada
  desde a medição de 74507af.

## Linha de base nos casos novos (build publicada, v4)

| Caso | PT | EN | Leitura |
| --- | --- | --- | --- |
| Infecção do trato urinário em idosos | pede reescrita (“trato”) | 14, Incubação 34 | Reescrita falsa em PT |
| Transtorno bipolar pela fala | pede reescrita (“bipolar”) | 10, Incubação 44 | Reescrita falsa em PT |
| Carcinoma na TC | 20, Potencial moderado 55 | igual | Principal “cancer”; 6 de 20 com carcinoma no título |
| Crises das doenças inflamatórias intestinais | 9, Incubação 25 | 10, 27 | Nota no tema; consulta palavra por palavra |
| Doenças pulmonares intersticiais na TC | 17, Incubação 39 | igual | Igual ao singular |
| Progressão das doenças hepáticas crônicas | 10, Incubação 30 | igual | Igual ao singular |
| Carcinomas de células renais na TC | 13, Incubação 36 | igual | Igual ao singular |

- **Fato:** nos quatro casos públicos no plural, a nota já é igual (ou
  quase) à do singular, porque a regra do título casa os rótulos. O que
  muda é a consulta: no plural ela sai palavra por palavra (“crises
  diseases inflammatory intestinal”, com “crises” sem tradução). A ficha
  fora da reserva em PT é outro composto no plural, em que a tradução
  por partes troca o principal; é ela que dirá se a regra nova
  funciona.

## Os cinco itens da rodada 11

### 1. Nível 7 com a IA como objeto da frase

Linha de base em 22 artigos com antes/depois no título:

| Grupo | Artigos | Marcados nível 7 na v4 |
| --- | --- | --- |
| Avaliações reais de IA implantada (antes/depois, pre-post) | 7 | 4 |
| Armadilhas: ensino pré-pós sobre IA, antes/depois de cirurgia ou tratamento medido com IA, opinião | 15 | 0 |

- **Fato:** os três casos nomeados continuam errados na v4, como
  esperado: a coorte de dados de UTI neonatal e a comparação de modelos
  (“comparative machine learning approach”) marcam 7; o fluxo de
  nódulos incidentais marca 2.
- **Fato:** das três avaliações reais que a v4 não marca, duas são
  “before-and-after study” com IA integrada à rotina (sepse e lesões
  gástricas na endoscopia) e a terceira é o fluxo de nódulos.
- **Risco para a v5:** “before and after” aparece no título muito mais
  em antes/depois de tratamento ou cirurgia, e “pre-post” em ensino
  sobre IA, do que em implantação. **Fato:** dos 40 primeiros entre 107
  títulos assim com IA no resumo (Europe PMC, 2022–2026), só 7 são
  avaliação de IA implantada. A regra nova só deve marcar 7 quando a
  implantação é da IA no cuidado ou no serviço; ensino sobre IA e vídeo
  educativo feito com IA não contam.
- **Para medir na v5:** os 7 reais devem ir a 7 (alvo: 6 ou 7), as 15
  armadilhas devem continuar fora, e a auditoria dos títulos da nota do
  painel não pode cair abaixo dos 75% da rodada 10. A lista de PMIDs
  está guardada fora do repositório, com o harness.

### 2. Composto no plural = composto do singular

- Faz sentido e é regra geral, não do tema.
- **Para testar na v5:** palavras do português que terminam em “s” no
  singular não podem virar outra coisa ao singularizar (diabetes, vírus,
  herpes, lúpus, pâncreas, tórax); e a consulta no plural tem de sair
  igual à do singular, sem palavra em português.

### 3. “Carcinoma” sozinho mantém carcinoma

- Certo. Na v4 publicada o principal ainda é “cancer” (6 de 20 com
  carcinoma no título). Medir na v5: a nota deve encolher para os
  artigos de carcinoma, sem perder carcinoma hepatocelular, de células
  escamosas etc.

### 4. Reescrita falsa (bipolar e trato urinário)

Certo tirar a reescrita. Duas regras do briefing, porém, deixam fora da
nota artigos do mesmo tema:

- **UTI.** **Fato:** no Europe PMC (IA no título, 2019–2026), 50 títulos
  dizem “urinary tract infection”, 9 só a sigla (UTI ou UTIs) e 3
  “urinary infection”, sem “tract”. Pela regra do briefing, os 3 ficam
  fora; se a sigla também não contar, cerca de 1 em cada 5 artigos do
  tema fica fora. Pedido: aceitar “UTI”/“UTIs” e “urinary infection(s)”
  no título como o mesmo composto. “Respiratory tract infection”
  continua fora, como você escreveu.
- **Bipolar.** **Fato:** 161 títulos com “bipolar disorder”; 67 com
  “bipolar” sem essa frase. Os mais comuns: “bipolar depression” (15),
  “bipolar disorders” (12), “bipolar I/II” (5). Na v4 em EN, “Automated
  Speech Analysis for Screening and Monitoring Bipolar Depression” — o
  artigo mais próximo do caso — fica nos vizinhos, fora da nota.
  Pedido: aceitar “bipolar disorders”, “bipolar depression”, “bipolar
  I/II” e “bipolar spectrum” como o mesmo composto. “Bipolar” sozinho
  não basta: aparece em “bipolar fuzzy”, “bipolar hip” e afins.

### 5. Fórmula

- Nada a medir. Fórmula, faixas 68/48 e níveis fora da nota seguem como
  o Edson decidiu.

## O que fica pendente de medição (quando a v5 estiver no repositório)

1. Reserva cega PT e EN: a ficha fora em PT (composto no plural) volta
   ao tema? Sem regressão nos outros temas?
2. Painel de 20 temas PT/EN e D, R, N: notas, médias e faixas iguais às
   da v4, fora o que a rodada mexe de propósito.
3. Casos públicos da tabela acima, em PT e EN.
4. Nível 7: o conjunto de 22 artigos e a auditoria dos títulos da nota.
5. Conferência de que a build do repositório é a mesma que vai ao
   cartão.

## Paridade e fichas sintéticas

- O briefing diz que todos os itens foram aplicados nas duas versões.
  Sem acesso à completa, não confiro. As fichas sintéticas não mudaram
  de número nesta rodada (só versão e regra), segundo o briefing.
