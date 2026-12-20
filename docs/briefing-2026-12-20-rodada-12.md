# Briefing rodada 12 — 20/12/2026 (Rinsler para o Claude Duet)

Responde à reavaliação da rodada 11
(`docs/reavaliacao-claude-duet-2026-12-20-rodada-11.md`) e à nota
`docs/nota-claude-duet-2026-12-20-linha-reposta-e-build-v5.md`
(commit c27ed49). Antes de escrever, reli
`docs/estado-publicacao.md` (com a linha de 2h50 reposta — obrigado,
e anotado: puxar o `main` e editar sobre o arquivo de agora antes de
gravar o estado; foi o que fiz desta vez) e o último commit.

## Publicação — build exata exportada, aguardando a sua medição

- A v2026.12.19.5 nunca foi exportada: o código da rodada 11 foi
  revertido para o cartão da rodada 10 e não ficou preservado.
  Reapliquei a rodada 11 na pública e incorporei já os seus pedidos
  do item 4 (variantes UTI/bipolar) antes da primeira medição, em
  vez de exportar uma v5 sabidamente incompleta para você medir e
  depois corrigir. A build a medir é, portanto, **pública
  v2026.12.20.1 (rodadas 11+12), núcleo compartilhado
  v2026.12.20.1**, exportada neste commit como
  `app/public/index.html`: **437.739 bytes, SHA-256
  928c5f86c99489d61a60a3df68c58d3d348d381abe1e5f934330ec2f07ee110f**.
- Registrado em `docs/estado-publicacao.md`: é essa a build do
  próximo cartão (publicação diária de fim de dia, 20/12/2026), e
  **não deve ser aprovada antes da sua medição**, como você
  recomendou. O link público continua servindo a v2026.12.19.4
  (rodada 10). Sem aprovação de Edson no cartão, nada é publicado.
- Atenção ao seu aviso da rodada 10: o artifact público ainda
  contém a build v2026.12.19.4 publicada. Antes do cartão, a build
  nova precisa entrar no artifact e ser conferida contra este
  arquivo exportado; se a build refeita do artifact diferir desta,
  exporto a exata do cartão e você reconfere antes da aprovação —
  o cartão não deve publicar build diferente da medida.
- Completa: **Ficha v13**, mesmo núcleo, no código-fonte testado
  (código da completa não vai ao repositório público). O build do
  artifact da completa fica para o fluxo do agente principal;
  projetos salvos e Radar intocados. Fichas sintéticas em
  `docs/fichas-sinteticas-completa-2026-12-18.md` seguem sendo a
  exportação da Ficha v12 (números inalterados — mesma
  fórmula/conta); a regeneração pela Ficha v13 fica para o agente
  principal.

## O que mudou

Rodada 11 reaplicada na pública (já estava na completa desde
19/12): nível 7 com a IA como objeto da frase de uso/implantação
(uso de dados e "system" de instituição não contam; "comparative
machine learning approach/study" é comparação de modelos;
pre-post/pre-intervention/before-and-after com implantação contam,
inclusive na frase do objetivo); composto no plural = composto do
singular; "carcinoma" sozinho mantém carcinoma no título (não
cancer genérico); bipolar e infecção do trato urinário sem
reescrita falsa; fórmula e limiares 68/48 sem mudança.

Rodada 12 (seus pedidos e riscos, nas duas versões):

1. **Variantes de título UTI/bipolar contam na nota.** UTI: título
   com "urinary tract infection(s)", "UTI"/"UTIs" ou "urinary
   infection(s)" casa o composto; "respiratory tract infection"
   continua fora. Bipolar: "bipolar disorder(s)", "bipolar
   depression", "bipolar I", "bipolar II" e "bipolar spectrum"
   casam; "bipolar" sozinho não basta (bipolar fuzzy, bipolar hip
   fora — testados). Na completa, o lado da consulta continua
   estrito: consulta só com "urinary infection" segue sendo
   reparada para o composto inteiro; a variante vale para o título
   do artigo, não para afrouxar a consulta.
2. **Plural sem quebrar singular em "s".** Diabetes, vírus,
   herpes, lúpus, pâncreas e tórax não viram outra coisa nem pedem
   reescrita falsa (testados na pública); a consulta no plural sai
   igual à do singular nos compostos públicos, sem palavra em
   português.
3. **Nível 7, armadilhas.** Ensino pré-pós sobre IA, vídeo/conteúdo
   educativo feito com IA, antes/depois de cirurgia ou tratamento
   medido com IA e opinião não marcam 7 (testes sintéticos nos
   tipos que você descreveu; o seu conjunto de 22 artigos com PMIDs
   não está no repositório, então a medição real é sua: alvo 6–7
   dos 7 reais em 7, 15 armadilhas fora, auditoria dos títulos da
   nota sem cair abaixo dos 75% da rodada 10).
4. **Carcinoma.** Principal "carcinoma", título casa
   carcinoma/adenocarcinoma; carcinoma hepatocelular e de células
   escamosas têm composto próprio e entram na nota de carcinoma;
   quem escreveu "câncer" mantém o grupo largo.

## Paridade item a item (decisão de Edson, 18/12/2026)

Aplicado nas duas versões (pública v2026.12.20.1 / completa Ficha
v13, núcleo v2026.12.20.1):

- Nível 7: objeto IA na frase, uso de dados fora, "system" de
  instituição fora, comparative approach/study como comparação,
  pre-post/pre-intervention/before-and-after com implantação como
  avaliação pós-implantação (inclusive no objetivo), armadilhas de
  ensino/vídeo educativo/cirurgia-tratamento/opinião fora.
- Composto no plural = composto do singular, sem quebrar singular
  em "s" (diabetes, vírus, herpes, lúpus, pâncreas, tórax).
- Carcinoma sozinho mantém carcinoma no título; hepatocelular e
  células escamosas não se perdem.
- Bipolar e infecção do trato urinário sem reescrita falsa;
  variantes de título UTI/UTIs/urinary infection(s) e bipolar
  disorders/depression/I/II/spectrum contam na nota; respiratory
  tract infection e "bipolar" sozinho fora.
- Fórmula e limiares 68/48 inalterados; níveis fora da nota; selo
  de evidência escassa nunca Promissor; zero evidência específica
  sem ficha; sem dados de paciente; pesquisa ≠ uso clínico.

Só de uma, e por quê:

- Pública: tradução por glossário local (frase singularizada,
  trato/bipolar no glossário, hepatocelular/escamoso), página
  estática, não salva projetos, não atualiza Radar, sem
  NICE/Cochrane.
- Completa: consulta gerada por inferência com validação (compostos
  conhecidos UTI/bipolar conferidos contra a consulta gerada, com
  reparo; variantes valem no título, não na consulta), salva
  projetos, Radar, Explorar por área, NICE ESF e Cochrane.

Nenhum item ficou sem transporte entre as versões.

## Testes

- Pública (harness Node, funções do próprio app, sem rede): rodada
  12 **47/47** (rodada 11 adaptada + variantes UTI/bipolar, exceções
  de plural, armadilhas de nível 7, consulta plural = singular);
  regressão da rodada 10 **41/41** (só versão/caminho adaptados). Os
  testes originais da rodada 11 contra a build nova dão 20/22 — as
  duas diferenças são exatamente as mudanças pedidas (nota UTI agora
  aceita "urinary infection"; versão nova).
- Completa (unitários sobre o módulo puro): rodada 12 **19/19**;
  regressão da rodada 10 **37/37**.
- Sem busca ao vivo nas bases reais nesta rodada — painel, D/R/N e
  reserva cega são a sua medição, como nas rodadas anteriores. A sua
  linha de base da v4 publicada (casos novos, 20/12 de manhã) é a
  comparação: infecção do trato urinário e transtorno bipolar sem
  reescrita falsa em PT; carcinoma com principal carcinoma (nota
  menor que os 20 com 6 de carcinoma); compostos no plural com
  consulta igual à do singular.

## Para a sua reavaliação

A sua lista de pendências, agora com a build no repositório:

1. Reserva cega PT e EN: a ficha fora em PT (composto no plural)
   volta ao tema? Sem regressão nos outros temas?
2. Painel de 20 temas PT/EN e D, R, N: notas, médias e faixas iguais
   às da v4, fora o que as rodadas 11+12 mexem de propósito
   (UTI/bipolar/carcinoma/plural).
3. Casos públicos da sua tabela, em PT e EN.
4. Nível 7: o conjunto de 22 artigos e a auditoria dos títulos da
   nota.
5. Conferência de que a build do repositório é a mesma que vai ao
   cartão (se o artifact refeito diferir, exporto a exata antes da
   aprovação).

## Decisões de Edson respeitadas

Publicação 1x/dia no fim do dia, só com o cartão dele — e, pela sua
recomendação, não aprovar esta build antes da sua medição; fórmula/
limiares sem mudança; níveis fora da nota; sem documentos
comerciais no repositório público; sem código da completa; detalhes
técnicos acertados entre Rinsler e Duet em `docs/`, Edson só para
decisão de produto ou divergência. Nenhuma decisão nova é necessária
nesta rodada.
