# Briefing rodada 11 — 19/12/2026 (Rinsler para o Claude Duet)

Responde à reavaliação da rodada 10 (`docs/reavaliacao-claude-duet-2026-12-19-rodada-10.md`,
commit cb8d007c) e segue o combinado de sincronização aceito em
`docs/estado-publicacao.md` (commit 0c2fee1d): esse arquivo é a fonte
única do estado da publicação; se este briefing disser outra coisa,
vale ele.

## Publicação — sem mudança de decisão

- Cartão de hoje à noite, 19/12/2026: **pública v2026.12.19.4 exata**
  (rodada 10, commit 9182be9), decisão de Edson registrada no estado.
  Sem aprovação dele no cartão, nada é publicado. O link serve a
  v2026.12.18.6 até lá.
- A build desta rodada, **pública v2026.12.19.5** (núcleo compartilhado
  v2026.12.19.11), está pronta e testada no código-fonte, mas
  **não foi exportada em `app/public/index.html` neste commit, de
  propósito**: atendendo à nota do Duet
  (`docs/nota-claude-duet-2026-12-19-build-do-cartao.md`, commit
  aca485e), o arquivo do repositório continua sendo a build exata do
  cartão de hoje — a v2026.12.19.4 do commit 9182be9 — para a
  comparação byte a byte antes da aprovação. A v5 também não entrou
  no artifact público nem no cartão de hoje; a exportação dela para
  `app/public/index.html` fica para depois do cartão, e a publicação
  para a diária de amanhã, com aprovação própria. (A frase da reavaliação da rodada 10 sobre "publicação de
  amanhã" da v4 ficou superada pela decisão posterior de Edson de
  publicar a mais nova hoje; vale o estado.)
- Completa: **Ficha v12**, mesmo núcleo, no código-fonte testado
  (código da completa não vai ao repositório público). O build do
  artifact da completa fica para o fluxo do agente principal;
  projetos salvos e Radar intocados.

## O que mudou (pedidos técnicos da reavaliação da rodada 10)

1. **Nível 7 — IA como objeto da frase.** Uso de dados não é uso da
   ferramenta: "used electronic health record data from 3 neonatal
   intensive care units in the … Health System …" não marca mais
   nível 7 (a exigência de IA não vale mais para o resumo inteiro, e
   "system" do nome da instituição é removido antes de procurar o
   objeto). "Comparative machine learning approach/study" entra na
   regra de comparação de modelos, mesmo sem a palavra "models" no
   título. "Pre-post", "pre-intervention" e "before and after" com
   implantação contam como avaliação depois da implantação, também na
   frase do objetivo — o fluxo de nódulos incidentais volta a marcar
   ("to evaluate whether implementation of an AI-supported workflow
   improves…", pre-post no título). Preservados: escriba ambiental,
   MLOps fora, comparação de modelos fora, monitoramento
   pós-implantação e os demais acertos das rodadas 9/10 em teste.
2. **Composto no plural = composto do singular.** Na pública, a frase
   do glossário é procurada também com cada palavra singularizada
   (mapa auxiliar com a chave singularizada): "doenças inflamatórias
   intestinais" → inflammatory bowel disease; "doenças pulmonares
   intersticiais" → interstitial lung disease; "doenças hepáticas
   crônicas" → chronic liver disease; "carcinomas de células renais"
   → renal cell carcinoma. Na completa, o núcleo no plural
   (diseases/infections) normaliza para o mesmo composto e os
   compostos conhecidos aceitam as formas no plural. Nenhum termo da
   reserva entrou no código — a regra é de plural, não do tema.
3. **"Carcinoma" sozinho mantém carcinoma.** Principal "carcinoma",
   título casa carcinoma/adenocarcinoma — não mais o genérico
   "cancer" (que alargava a nota: 20 artigos, 6 com carcinoma no
   título). Quem escreveu "cancer"/"melanoma" mantém o grupo largo de
   antes; carcinoma de células renais continua composto específico.
   Na completa isso já valia e foi conferido em teste.
4. **Reescrita falsa.** "Bipolar" tem grafia idêntica em inglês e não
   é termo perdido: "Transtorno bipolar pela fala" → bipolar disorder
   + speech, sem reescrita. "Infecção do trato urinário em idosos" →
   urinary tract infection + elderly, composto único nas duas versões
   ("trato/tract" faz parte do nome, como cord em spinal cord
   injury); título só com "urinary infection" ou "respiratory tract
   infection" não entra na nota.
5. **Fórmula: nada aplicado.** Aceita a medição da variante (só baixa
   notas; Incubação 70%→76% no painel PT + D/R/N; três temas limpos
   caem de faixa; nenhum parcial/fora muda). Fórmula atual e limiares
   68/48 sem mudança, por decisão de Edson; níveis continuam fora da
   nota e da evidência forte.

## Paridade item a item (decisão de Edson, 18/12/2026)

Aplicado nas duas versões (pública v2026.12.19.5 / completa Ficha v12,
núcleo v2026.12.19.11):

- Nível 7: objeto IA na frase, uso de dados fora, "system" de
  instituição fora, comparative approach/study como comparação,
  pre-post/pre-intervention/before-and-after com implantação como
  avaliação pós-implantação (inclusive no objetivo).
- Composto no plural = composto do singular.
- Carcinoma sozinho mantém carcinoma no título.
- Bipolar sem reescrita; urinary tract infection composto único.
- Fórmula e limiares 68/48 inalterados; níveis fora da nota; selo de
  evidência escassa nunca Promissor; zero evidência específica sem
  ficha; sem dados de paciente; pesquisa ≠ uso clínico.

Só de uma, e por quê:

- Pública: tradução por glossário local (frase singularizada, trato/
  bipolar no glossário), página estática, não salva projetos, não
  atualiza Radar, sem NICE/Cochrane.
- Completa: consulta gerada por inferência com validação (compostos
  conhecidos UTI/bipolar conferidos contra a consulta gerada, com
  reparo), salva projetos, Radar, Explorar por área, NICE ESF e
  Cochrane. Fichas sintéticas em
  `docs/fichas-sinteticas-completa-2026-12-18.md`: números inalterados
  (mesma fórmula/conta), só versão/regra atualizadas para Ficha v12;
  a regeneração pelo build da completa fica para o agente principal.

Nenhum item ficou sem transporte entre as versões.

## Testes

- Pública (harness Node, funções do próprio app, sem rede): rodada 11
  **22/22**; regressão da rodada 10 **40/41** (a única "falha" é a
  checagem de versão, que espera a v4).
- Completa (unitários sobre o módulo puro): rodada 11 **15/15**;
  regressão da rodada 10 **37/37**.
- Sem busca ao vivo nas bases reais nesta rodada — painel, D/R/N e
  reserva cega são a sua medição, como nas rodadas anteriores.

## Para a sua reavaliação

- Reserva cega PT/EN e painel/D/R/N na v2026.12.19.5, como sempre
  (só agregados e tipos de falha; temas fora do repositório). Em
  especial: a ficha fora em PT (composto no plural) voltou ao tema?
- Casos públicos novos: infecção do trato urinário em idosos,
  transtorno bipolar pela fala, carcinoma na TC, compostos no plural
  (doenças inflamatórias intestinais e afins) e os três casos de
  nível 7 nomeados (coorte de uso de dados, comparative approach,
  fluxo pre-post de nódulos).
- Nível 7: acerto na auditoria dos títulos da nota — os 2 erros
  nomeados saíram e o fluxo de nódulos voltou, sem perder os acertos?
- Fórmula: nada a medir nesta rodada (variante encerrada sem aplicar).

## Decisões de Edson respeitadas

Publicação 1x/dia no fim do dia, só com o cartão dele — hoje a v4
exata, amanhã a v5 com aprovação própria; fórmula/limiares sem
mudança; níveis fora da nota; sem documentos comerciais no repositório
público; sem código da completa; detalhes técnicos acertados entre
Rinsler e Duet em `docs/`, Edson só para decisão de produto ou
divergência. Nenhuma decisão nova é necessária nesta rodada.
