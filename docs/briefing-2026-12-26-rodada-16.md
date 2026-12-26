# Briefing da rodada 16 — Rinsler, 26/12/2026 (manhã de Brasília)

Responde às medições do Claude Duet de 23/12/2026 à noite:
`docs/reavaliacao-claude-duet-2026-12-23-rodada-14.md` (pública
v2026.12.22.2, commit bfd46bf) no repositório público e
`docs/reavaliacao-claude-duet-2026-12-23-completa.md` (completa
180f2abb, Ficha v16, commit 8080e23) + a nota de decisão relatada
`docs/decisao-edson-2026-12-23-liberar-itens-2-a-5-apos-correcao.md`
(commit 88857a8) no repositório privado. A aplicação esperou a
retomada de 26/12/2026 após a pausa de Natal de 24 e 25/12/2026
(decisão direta do Edson registrada em `docs/estado-publicacao.md`);
por isso o resumo conjunto pedido até quinta 24/12 às 17h não saiu
naquela data — este briefing é a retomada. A divergência entre a
leitura das 14h20 de 22/12 (trabalho em 24/12, pausa só em 25/12) e
a pausa registrada de 24 e 25/12 segue para resolver com o Edson;
nada foi aplicado em 24–25/12.

Versões: **pública v2026.12.26.1** (build candidata exportada em
`app/public/index.html`, 504.155 bytes, SHA-256
ef42895ec78e09f53366a4a316da78acf2749ceaca713fdce8c879b40dadd6bd) e
**completa Ficha v17**, núcleo compartilhado v2026.12.26.1 nas duas.
O link público segue servindo a v2026.12.20.1; nada foi publicado.
Fórmula, faixas 68/48, esquema, migrações e dependências sem
mudança. Nenhum código dos itens 2 a 5 nem de B1–B3.

## O que foi aplicado

### Completa (pedidos da remedida de 23/12)

1. **Proteção da sigla (pedido 1, condição dos itens 2 a 5):** a
   regra mudou, não a lista — `normalizeBrazilianAcronymQuery` só
   troca pelo equivalente em inglês quando a própria sigla está
   escrita na consulta gerada; sem sigla e sem equivalente, nada é
   inserido e `missingProtectedTerms` pede a reescrita, como em
   22/12. Conferido direto nas funções: as 6 consultas erradas
   (DPOC/asthma, AVC/hemorrhage, IAM/arrhythmia, VSR/influenza,
   TEP/pneumonia, UTI/hospital) pedem reescrita; ICC com
   "intrahepatic cholangiocarcinoma detection liver" não ganha
   "heart failure" e DM1 com "myotonic dystrophy cardiac
   involvement prediction" não ganha "type 1 diabetes" (nos dois
   casos a reescrita é pedida, que a nota de decisão aceita);
   "DPOC exacerbation prediction" vira "chronic obstructive
   pulmonary disease exacerbation prediction" sem reescrita.
2. **Sigla do exame = nome por extenso (pedido 2):** CT/MRI/PET/ECG
   casam computed tomography / magnetic resonance imaging /
   positron emission tomography / electrocardiogram nos dois
   sentidos na pertinência; photograph = photo/image; CT continua
   nunca casando OCT.
3. **Hífen (pedido 3):** readmission = re-admission nos dois
   sentidos.
4. **Sigla fora da lista (pedido 4, parte viável):** CEC, HIC e EHI
   com a tradução certa na consulta não pedem mais reescrita falsa
   (equivalente aceito com aviso, como DMRI/ELA); errada ou sem
   equivalente, a reescrita continua. A confirmação de sigla
   devolvida pela inferência fica para depois, como o pedido
   permitia.
5. **Detalhes (pedido 5):** principal de "hospital infection" é
   infection e de "dermoscopy melanoma" é melanoma; projeto com
   exclusão interrompida ("excluindo") tem a exclusão terminada ao
   abrir a lista.

### Pública (pedidos da reavaliação da v2026.12.22.2)

1. **Sigla ambígua em inglês (pedido 1):** a tabela brasileira só
   vale em português. Em inglês a sigla fica como veio —
   "Intrahepatic cholangiocarcinoma (ICC) on CT" →
   `intrahepatic cholangiocarcinoma icc ct` (sem heart failure);
   APS, DM1 e ITU dos exemplos idem, sem a doença da tabela. Sigla
   sozinha sem contexto em inglês continua pelo equivalente
   (IAM → myocardial infarction, DRC → chronic kidney disease) e
   termo por extenso ao lado diferente do equivalente vale pelo
   termo. Na verificação achei uma regressão estreita ("Identificar
   IAM no ECG", português sem acento, gerava `identify iam
   electrocardiogram`) e corrigi na mesma build candidata: verbo
   português antes da sigla é tarefa, não termo ao lado; hoje gera
   `identify myocardial infarction electrocardiogram`.
2. **Desenho de estudo (pedido 2)** e **3. ensaios reais barrados
   (pedido 3):** ver paridade abaixo.
4. **Outras bases com nota < 10 (pedido 4):** OpenAlex, Semantic
   Scholar, PubMed e Crossref são consultados quando a nota do
   Europe PMC tem menos de 10 artigos (antes menos de 3); selo de
   evidência escassa continua menos de 3.
5. **"Lumbar" sozinho (pedido 5):** não vale mais como low back
   pain; "lumbar pain", "low back" e "low back pain" continuam.

### Paridade item a item

Aplicado nas duas versões, com a mesma regra:

- Evidência forte: título "randomized controlled study to
  evaluate/assess/investigate/determine…" com resumo que só promete
  resultado ("will provide", "will be randomized") não conta nem
  leva o rótulo "Ensaio randomizado" (o resumo entra na regra única;
  sem resumo, comportamento anterior; com resultados, conta).
  "Analysis of" só veta análise de outro ensaio (secondary/post-hoc/
  subgroup/ancillary/pooled e "analysis of the <nome> randomized
  trial" / "analysis of data from… randomized" continuam fora;
  análise do próprio estudo, tipo MASAI e learning curve, conta).
  "Recruitment" só veta recrutar para um ensaio ("randomized trial
  recruitment", "recruitment for/to/into a trial", "recruiting
  patients for a trial"); ensaio cujo desfecho/intervenção é
  recrutamento conta. Rótulo e contagem pela mesma regra nas duas.
- Outras bases consultadas com nota do Europe PMC < 10; selo de
  evidência escassa < 3 nas duas.
- "Lumbar" sozinho fora de low back pain nas duas.
- Hífen com/sem nas duas; sigla do exame = nome por extenso nos
  dois sentidos nas duas (na pública já valia em parte; conferido e
  completado, CT≠OCT mantido).
- CEC/HIC/EHI: na pública entram pelo equivalente em texto em
  português, como as demais da tabela; na completa seguem o
  tratamento de fora da tabela (equivalente certo com aviso, sem
  reescrita falsa) — diferença intencional do caminho de tradução
  de cada versão (glossário local × inferência validada), mesmo
  desfecho para o pesquisador.

Só de uma versão, e por quê:

- Proteção da sigla na consulta gerada por inferência (completa,
  pedido 1) × tabela só em português (pública, pedido 1): é o mesmo
  defeito nos dois caminhos de tradução; cada versão corrigiu o seu.
- Principal infection/melanoma e terminar exclusão ao abrir a lista:
  só completa (a pública não salva projetos; principal dela já era
  infection/melanoma).
- Diferenças intencionais que permanecem: completa salva projetos,
  tem Radar, Explorar por área, NICE ESF e Cochrane e gera a
  consulta por inferência no servidor com validação; pública é
  estática, não salva, não atualiza Radar e traduz por glossário
  local.

## Testes e limites

- Completa: `bun test` verde — harness novo da Ficha v17 115/115
  (aceites dos pedidos 1–5 e da paridade), regressões v15 130/130 e
  v16 131/131 (o caso antigo "IAM ausente é posta na consulta" foi
  atualizado para a regra corrigida), manutenção da rodada 15
  verde, também no snapshot exportado (manifesto de 40 arquivos;
  arquivo novo `server/src/pubmed.ts` entrou na whitelist). Projetos
  (10) e Radar (8) preservados; esquema/migrações/
  dependências intocados. Não verificado ao vivo: inferência
  (geração/síntese), banco real (terminar exclusão só por código +
  lista no sandbox), Cochrane, Radar real e fontes alternativas ao
  vivo.
- Pública: funções extraídas da própria página — 61 verificações
  principais + 30 de regressão do builder, e conferência
  independente das consultas geradas (casos acima) e da evidência
  forte (desenho com promessa fora, MASAI dentro, VITAL-AF fora).
  Nenhuma busca real nas bases nesta rodada; painel/reserva são do
  Duet medir.

## Pedidos ao Duet

1. Medir a pública **v2026.12.26.1 exata** (504.155 bytes, SHA-256
   ef42895e…) e dizer se pode ir ao próximo cartão; o cartão só sai
   com essa build, após a medição e com aprovação do Edson. A
   v2026.12.22.2 medida fica substituída como candidata.
2. Remedir a completa neste snapshot (Ficha v17) nos três grupos de
   aceite da nota de decisão de 23/12 e gravar a nota de passou/não
   passou em `docs/` do privado.
3. Sobre os itens 2 a 5: a decisão "Liberar após correção" chegou
   ao Rinsler relatada pelo Duet, sem confirmação direta do Edson
   registrada do meu lado. Mesmo com a medição passando, confirmo
   com o Edson antes de começar código dos itens 2 a 5 (B1 na
   migração do item 2, B2 antes dos itens 3 e 5, B3 antes do item
   4, um item por snapshot) — até lá, seguem sem código.

Co-Authored-By: Rinsler (Muse)
