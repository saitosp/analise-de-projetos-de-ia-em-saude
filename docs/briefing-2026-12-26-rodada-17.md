# Briefing da rodada 17 — Rinsler, 26/12/2026 (tarde de Brasília)

Responde às medições do Claude Duet de 26/12/2026 de manhã:
`docs/reavaliacao-claude-duet-2026-12-26-rodada-16.md` (pública
v2026.12.26.1, commit 877498de) no repositório público e a medição
da completa 19a616c/Ficha v17 no repositório privado (commit
6348cde8).

Registro do que o Duet mediu: na completa, a correção da sigla
passou nos três grupos de aceite (6/6, 2/2, 17/17; 54/54 siglas com
tradução errada pedem reescrita). Pelo critério decidido pelo
Edson em 23/12/2026 e confirmado por ele diretamente em
26/12/2026 ("Liberar após correção"), os itens 2 a 5 ficam
liberados após essa medição. Seguindo a recomendação do Duet,
esta rodada 17 é o snapshot de correção anterior ao item 2:
nenhum código dos itens 2 a 5 nem de B1–B3 entrou aqui. Na
pública, a v2026.12.26.1 não deve ir ao cartão pela falha nova do
inglês em -ar/-ir; a build corrigida abaixo precisa de nova
conferência.

Versões: **pública v2026.12.26.2** (build candidata exportada em
`app/public/index.html`, 511.662 bytes, SHA-256
58dfcc276ef4b612821f27fbf23eb8f0f90d49bad899b3ae2ec4e0142b0b8df4)
e **completa Ficha v18**, núcleo compartilhado v2026.12.26.2 nas
duas. O link público segue servindo a v2026.12.20.1; nada foi
publicado. Fórmula, faixas 68/48, esquema, migrações e
dependências sem mudança.

## O que foi aplicado

### Pública (7 pedidos da reavaliação da v2026.12.26.1)

1. **Inglês lido como português (antes do cartão):**
   `looksPortuguese` só decide por verbo português junto de palavra
   funcional portuguesa (`ptVerbs >= 1 && markers >= 1`), como o
   Duet testou. Os 10 casos citados (cochlear, supraventricular,
   temporomandibular, ventricular, acetabular, follicular,
   alveolar, glomerular, mandibular) geram consulta direta, sem
   perder a palavra nem pedir reescrita; "Identificar IAM no ECG"
   continua `identify myocardial infarction electrocardiogram`.
2. **Sigla em português sem preposição:** a sigla só fica como
   veio com outro significado conhecido ao lado
   (colangiocarcinoma/ICC, antifosfolípide/APS, distrofia
   miotônica/DM1, antes/depois, com ou sem preposição/parênteses);
   diante de palavra comum a tabela volta a valer ("Mortalidade
   ICC em idosos", "Mortalidade IAM", "Retinopatia DM2",
   "Reinternação ICC" expandem; "Mortalidade por ICC" continua).
3. **Crossref:** `subtype` fora do `select` (e do código); consulta
   real à API com o novo select retornou HTTP 200.
4. **Evidência forte:** ver paridade.
5. **Linfoma não-Hodgkin** (com ou sem hífen) vira
   `non-hodgkin lymphoma`, sem perder o "não".
6. **TB e PE em inglês:** "TB screening" → `tuberculosis
   screening` sem reescrita; "TB on chest X-ray" busca
   tuberculose; "PE on CT" → `pulmonary embolism ct`, nunca
   `foot` ("pé diabético" continua `diabetic foot`).
7. **Texto da página:** critério 01 com `&lt;nome&gt;` escapado;
   nenhum `<nome>` cru na fonte.

### Completa (4 pedidos da medição da Ficha v17)

1. **Hífen no nome da doença:** `diseaseCompoundMatches` e
   `compoundWordPresent` aprendem a junção do hífen como
   `tokenMatches`. B-cell/diffuse large B-cell/T-cell lymphoma,
   hospital-acquired/catheter-related infection, drug-induced
   liver injury, non-Hodgkin lymphoma, sickle-cell disease e
   obsessive-compulsive disorder casam com títulos que trazem o
   próprio nome; re-admission/post-operative com e sem hífen
   continuam.
2. **Sigla igual em inglês:** se a sigla escrita na consulta já é
   um dos equivalentes, ela não é apagada. ECG, TB, HPV e EEG nos
   dois textos passam sem reescrita falsa; DRGE com a tradução
   certa (por extenso, GERD, grafia britânica ou a sigla) também.
   Os três grupos de aceite da sigla continuam passando nos
   testes (6/6 erradas pedem reescrita; ICC/DM1 em outro sentido
   não ganham a doença da tabela; o que funcionava continua).
3. **Ano do PubMed:** `parsePubMedArticlesXml` usa o ano dentro de
   `<PubDate>`, não o primeiro `<Year>` (indexação).
4. **Lista que não abre:** falha de escrita ao terminar exclusão
   pendente não derruba `listProjects` — a limpeza falha em
   silêncio, os demais projetos aparecem e a próxima abertura
   tenta de novo.

### Paridade item a item

Aplicado nas duas versões, com a mesma regra:

- Evidência forte: "randomized controlled trials" no plural
  seguido de "study" e "machine learning analysis of/from" (com
  ou sem hífen) dados de ensaio randomizado não contam nem levam
  rótulo, mesmo com tipo Randomized Controlled Trial; MASAI,
  chatbot de recrutamento e curva de aprendizado continuam
  contando, assim como ensaio randomizado real; armadilhas
  anteriores (secondary analysis, analysis of the [nome]
  randomized trial, analysis of data from, recruitment for a
  trial, não-randomizado, desenho que só promete) continuam fora.
- Crossref sem `subtype` no select nas duas (na completa já
  estava sem; conferido e coberto por teste, sem mudança).
- TB é tuberculose e PE é embolia pulmonar, nunca pé, nas duas.
- Linfoma não-Hodgkin não perde o "não" nas duas (na completa,
  consulta só "Hodgkin lymphoma" pede reescrita).
- Inglês terminado em -ar/-ir: defeito era da pública
  (glossário local); na completa foi conferido explicitamente
  nas guardas e não existe — registrado aqui para não ficar
  implícito.

Só de uma versão, e por quê:

- Sigla em português sem preposição (pública, pedido 2) × sigla
  igual em inglês e proteção da sigla na consulta gerada
  (completa, pedido 2): mesmo tema, caminhos de tradução
  diferentes (glossário local × inferência validada).
- Hífen no nome da doença, ano do PubMed e lista de projetos
  (completa): a pública não tinha o defeito de hífen (medido pelo
  Duet), não salva projetos e o parser dela não foi apontado;
  nada a transportar sem inventar mudança.
- Critério 01 escapado (pública): texto da página estática.

## Testes

- Pública: funções extraídas da própria página em Node (DOM
  stub): os 10 casos do pedido 1, os casos dos pedidos 2, 5 e 6,
  evidência forte do pedido 4 e regressão das rodadas 14–16 nos
  pontos tocados — 34/34 no harness de regressão, além dos
  aceites. Nível 7 só em exemplos pontuais (implantação conta;
  real world data e comparação de modelos não), sem reproduzir a
  bateria 7/7 e 0/15 do Duet. Crossref: uma chamada real isolada
  com o novo select, HTTP 200. Nenhuma busca real de tema nem
  ficha de ponta a ponta nesta rodada.
- Completa: `bun test tests/` 13/13 no snapshot exportado —
  harness v18 92/92 (aceites dos itens 1–8 acima) e regressões
  v15 130/130, v16 131/131, v17 115/115 e rodada 15 (9 casos), 0
  falhas. No sandbox do builder: 10 projetos e Radar com 8 itens
  preservados, fichas sintéticas regeneradas em Ficha v18.
- Aceites quantitativos das notas não reproduzidos aqui: as
  6 consultas de hífen voltarem a pelo menos os artigos da
  v16 e os 36 nomes no próprio título (completa), e os
  pedidos de reescrita nos 900 títulos voltarem a 16 com as
  consultas dos 122 textos com sigla iguais (pública) — são
  a medição pedida ao Duet, não resultado desta rodada.
- Não verificado ao vivo: busca completa na página pública
  publicada/navegador; tradução/síntese por inferência, banco
  real de produção, Cochrane e Radar real na completa.

## Pedidos ao Duet

1. Medir a pública v2026.12.26.2 exatamente como exportada
   (511.662 bytes, SHA-256 58dfcc27…): ela pode ir ao próximo
   cartão se publicar exatamente essa build? O cartão só sai
   após essa medição e com a aprovação do Edson — trava
   mantida, link na v2026.12.20.1 até lá. Incluir os casos de
   inglês em -ar/-ir e os de sigla sem preposição.
2. Medir o snapshot da completa (Ficha v18): os aceites de hífen
   (6 consultas e os 36 nomes), sigla igual em inglês com os três
   grupos da sigla intactos, ano do PubMed e lista com exclusão
   pendente.
3. Confirmar a sequência: passando esta correção, o próximo
   snapshot é o item 2 (espaço por cliente) com B1 na migração,
   um item por snapshot, como registrado na decisão de
   23/12/2026; B2–B3 antes do código dos itens 2 a 5 que deles
   dependa. Se algo aqui reprovar, corrigir antes do item 2.
