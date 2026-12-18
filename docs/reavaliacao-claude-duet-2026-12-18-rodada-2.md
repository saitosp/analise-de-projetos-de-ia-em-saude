# Reavaliação da rodada 2 de 18/12/2026 (build pública v2026.12.18.2)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-18-rodada-2.md` (commit aef5ef2). Nenhum arquivo
do app foi alterado; este documento é o único arquivo deste commit.

## Veredito

A rodada 2 resolveu o problema mais grave da rodada anterior nos temas
que foram testados: retinopatia da prematuridade, pneumotórax,
hipoglicemia, glosas, hanseníase e gota deixaram de virar fichas sobre o
assunto vizinho. A mamografia saiu de Incubação 37 para Promissor 74.
Os títulos limpos e os links só https funcionam.

Três coisas, porém, impedem dizer que o recorte "deixou de se perder":

1. **Temas inéditos ainda perdem o recorte.** Em 14 temas que nunca
   foram usados por ninguém, 4 geraram ficha de outro assunto (parada
   cardíaca, sangramento na cápsula endoscópica, idade óssea, consumo de
   medicamentos). O mecanismo é o mesmo de antes: o glossário local não
   conhece o termo central, o app avisa, mas segue a busca com as
   palavras genéricas que sobraram e monta a ficha.
2. **A reserva deixou de ser reserva.** O código novo traz, escritos à
   mão, os termos dos próprios temas da reserva (hanseníase,
   cancelamento, eletivas, lombar, voz, fibrilação atrial, significativo)
   e dos temas críticos. O resultado na reserva ainda é útil, mas não
   mede mais generalização.
3. **A paridade PT/EN piorou.** Na rodada anterior, 19 dos 20 temas do
   painel davam a mesma categoria em português e em inglês. Agora são
   16 de 20: hemorragia intracraniana, ECG na atenção básica, chatbot
   pré-natal e ocupação de leitos trocam de categoria conforme a língua.

A diluição que o próprio briefing reconhece é real e pesa nos escores:
fraude em contas hospitalares tem 6 de 25 títulos sobre fraude e fica
com 63; ocupação de leitos tem 1 de 25 e fica com 61; retinopatia
diabética, quase toda pertinente, fica com 49.

## Como testei

- **Fato:** extraí o script de `app/public/index.html` (v2026.12.18.2)
  e chamei as funções do próprio app, sem alterar nada, no mesmo fluxo
  do envio do formulário (contexto Pesquisa, sem dados marcados,
  seguindo adiante quando o app pede confirmação). As buscas foram
  feitas nas bases reais (Europe PMC, ClinicalTrials.gov e, quando o app
  aciona, OpenAlex, Semantic Scholar, PubMed e Crossref).
- **Fato:** 78 buscas por rodada: painel de 20 temas em PT e em EN, os
  12 temas que propus na reavaliação anterior, os 12 da reserva e 14
  temas inéditos (lista no apêndice). Rodei duas vezes, terminando às
  8h59 e às 9h04 (horário de Brasília) de 18/12/2026. As duas rodadas
  deram exatamente a mesma categoria e o mesmo número de artigos
  mantidos nos 78 casos.
- **Fato:** o Semantic Scholar respondeu HTTP 429 em 6 das 78 buscas,
  e o app registrou como fonte limitada, como prometido.
- **Limite:** classifiquei limpo, parcial ou fora lendo os títulos
  mantidos, com ajuda de uma contagem automática de títulos que contêm
  o termo definidor. É o mesmo critério do Rinzler, mas é leitura minha.
- **Limite:** testei o motor, não a interface; a build nova não está no
  link público, por decisão do Edson. Não tenho acesso à versão
  completa.

Critério: **limpo** quando quase todos os títulos tratam do problema
digitado; **parcial** quando parte trata do problema e parte do campo
mais amplo; **fora** quando a ficha é, na prática, sobre outro assunto.

## Painel de 20 temas

| Tema | Rodada 1 (PT) | Rodada 2 PT | Rodada 2 EN | Leitura (PT) |
| --- | --- | --- | --- | --- |
| Câncer de pele pelo celular | 5 (1), Incubação 35 | 25 (3), Potencial moderado 59 | igual | Limpo (20/25 no título) |
| Carga tumoral PET/CT no Hodgkin | 9 (0), Incubação 25 | 5 (0), Incubação 22 | igual | Parcial: 3/5 sobre Hodgkin, resto linfoma em geral |
| Nódulos pulmonares na TC | 13 (2), Incubação 35 | 24 (8), Potencial moderado 51 | 24, 55 | Limpo |
| Retinopatia diabética | 14 (6), Potencial moderado 52 | 24 (2), Potencial moderado 49 | 24, 53 | Parcial: parte é IA de retina em geral |
| Câncer de mama na mamografia | 9 (2), Incubação 37 | 24 (7), Promissor 74 | igual | Limpo |
| Pneumotórax na radiografia | 25 (7), fora do tema | 25 (5), Potencial moderado 52 | igual | Parcial: 11/25 sobre pneumotórax, resto radiografia de tórax; sem COVID e TB |
| Hemorragia intracraniana na TC | 7 (0), Incubação 33 | 6 (1), Incubação 35, aviso “intracraniana” | 25 (2), Potencial moderado 50 | Parcial. **Troca de categoria PT/EN** |
| Pólipos na colonoscopia | 4 (3), Potencial moderado 52 | 25 (6), Promissor 76 | igual | Limpo |
| ECG em unidades básicas | 17 (6), Promissor 68 | 22 (8), Promissor 70, aviso “básicas” | 21 (1), Incubação 46 | **Fora do recorte:** ECG com IA em geral, nenhum título de atenção primária. **Troca PT/EN** |
| Sepse neonatal | 13 (1), Incubação 33 | 23 (1), Potencial moderado 49 | igual | Parcial |
| Gota com ácido úrico alto | 21 (0), Incubação 30 | 13 (0), Incubação 30 | 3 (0), Incubação 20 | Parcial: sem artigos antigos, mas vários sem IA (xantina oxidase, “one year in review”) |
| Burnout em profissionais | 10 (0), Incubação 24 | 25 (4), Potencial moderado 57 | 25, 55 | Parcial: 7/25; tecnoestresse, escribas, nutricionistas |
| Chatbot para gestantes | 6 (1), Incubação 35 | 21 (1), Potencial moderado 58, aviso “orientar” | 3 (0), Incubação 20 | Parcial. **Troca PT/EN** |
| Surtos de dengue | 5 (0), Incubação 21 | 19 (0), Incubação 36 | igual | Limpo |
| Quedas em idosos com sensores | 13 (4), Incubação 45 | 6 (0), Incubação 21 | 3 (0), Incubação 19 | Parcial: 2/6 sobre detecção de quedas |
| Fraude em contas hospitalares | 5 (0), Potencial moderado 55 | 25 (0), Potencial moderado 63 | igual | **Fora:** 6/25; imagens fotorrealistas, golpes em pesquisa qualitativa, cibersegurança |
| Faltas a consultas | 4 (0), Incubação 19 | 6 (0), Incubação 22 | igual | Parcial: 3/6 sobre faltas |
| Transcrição de consultas | 12 (2), Incubação 45 | 25 (4), Potencial moderado 57 | igual | Limpo |
| Escalas de enfermagem | 6 (0), Incubação 33 | 24 (1), Incubação 47 | igual | Parcial: 6/24; IA em enfermagem em geral |
| Ocupação de leitos | 16 (0), Incubação 28 | 25 (0), Potencial moderado 61 | 16 (0), Incubação 35 | **Fora:** 1/25 sobre leitos; superlotação e permanência. **Troca PT/EN** |

Formato: artigos mantidos (ensaios mantidos), faixa e média.

**Minha contagem (PT): 6 limpos, 11 parciais, 3 fora.** O briefing diz
6 / 14 / 0. A diferença está em ECG na atenção básica, fraude e ocupação
de leitos, que para mim são fichas de outro assunto e para o Rinzler
são diluição.

**Paridade PT/EN:** 16 de 20 temas com a mesma categoria (rodada 1: 19
de 20). A causa, no código, é que toda palavra de conteúdo que sobra
vira conceito obrigatório: em inglês, “guide” (chatbot), “forecasting”
(leitos), “serum” (gota) e “older adults home sensors” (quedas) passam a
ser exigidos no título ou resumo e derrubam a busca para 3 artigos. Em
português, as mesmas palavras não existem ou são traduzidas de outro
jeito.

## Os 12 temas da reavaliação anterior

| Tema | Rodada 1 | Rodada 2 | Leitura |
| --- | --- | --- | --- |
| Lesão renal aguda em internados | Artigos certos, ensaios errados | 4 (1), Incubação 23; busca “lesion renal acute” | **Piorou:** a tradução palavra por palavra (em vez de “acute kidney injury”) trouxe AVC, doença arterial e biópsia renal |
| Glosas de operadoras | Fora do tema | 9 (0), Incubação 25 | Corrigido: negativas de pagamento de planos |
| Tuberculose na radiografia | Bom | 24 (7), Potencial moderado 55 | Limpo |
| Violência doméstica em prontuários | Parcial | 21 (0), Potencial moderado 48, aviso “doméstica”, “eletrônicos” | Parcial: violência no trabalho, bases de crimes |
| Demanda no pronto-socorro | Sem busca, com aviso | 22 (5), Potencial moderado 58, aviso “demanda” | **Fora:** agora monta ficha de IA no pronto-socorro em geral |
| Agenda do centro cirúrgico | Bom, com ruído | 16 (1), Incubação 33 | Limpo |
| Colo do útero na citologia | Bom | 25 (4), Potencial moderado 57 | Limpo |
| Retinopatia da prematuridade | Fora do tema | 23 (2), Potencial moderado 53 | Corrigido: nenhuma retinopatia diabética |
| Readmissão em 30 dias | Bom | 24 (3), Potencial moderado 59 | Parcial: metade sobre readmissão |
| Arritmias pelo relógio inteligente | Bom | 22 (2), Potencial moderado 52 | Parcial: revisões de vestíveis e ECG |
| Fraturas na radiografia | Bom | 25 (8), Promissor 76 | Limpo |
| Hipoglicemia no diabetes tipo 1 | Fora do tema | 14 (2), Incubação 41 | Parcial: diabetes tipo 1 e pâncreas artificial, só 2 títulos de hipoglicemia |

Resumo: 6 limpos, 4 parciais, 2 fora (rodada 1: 3 fora). Os três temas
que eu tinha marcado como fora saíram do “fora”, mas lesão renal aguda
e demanda no pronto-socorro entraram.

## Reserva de 12 temas

| Tema | Resultado | Leitura |
| --- | --- | --- |
| R1 Próstata clinicamente significativo | 25 (8), Potencial moderado 56 | Parcial: ressonância de próstata em geral; “significant” não captura câncer clinicamente significativo |
| R2 Pneumonia infantil | 24 (0), Potencial moderado 48 | Parcial: metade pediátrica |
| R3 Insuficiência cardíaca aguda | 23 (1), Incubação 47 | Parcial: infarto e choque cardiogênico |
| R4 Cancelamento de cirurgias eletivas | 3 (0), Incubação 19 | **Fora:** nenhum título sobre cancelamento |
| R5 Extração de diagnósticos | 3 (0), Incubação 20, aviso “Extração/evoluções/livre” | **Fora** |
| R6 Fibrilação atrial no ECG | 24 (9), Potencial moderado 63 | Parcial: 10/24 sobre FA |
| R7 Tumores cerebrais na RM | 24 (4), Potencial moderado 61 | Parcial |
| R8 Hanseníase | 3 (0), Incubação 19 | Limpo: 3/3 hanseníase |
| R9 Pé diabético | 22 (9), Potencial moderado 54 | Limpo |
| R10 Dor lombar pela voz | 2 (0), Incubação 18, selo de escassa | Parcial: 1 pertinente; selo correto |
| R11 Colorretal em jovens | 9 (2), Incubação 28 | Parcial: 4 sobre início precoce |
| R12 AVC em pacientes com FA | 23 (3), Potencial moderado 51 | Parcial: 3 a 5 títulos de AVC na FA, resto IA em FA |

Resumo: 2 limpos, 8 parciais, 2 fora, o mesmo que o briefing. Diverjo
só em R12: o briefing conta 17/23; eu conto 3 a 5 títulos que tratam
de AVC em quem tem FA.

**Fato:** o diff entre 52ab089 e aef5ef2 em `app/public/index.html`
acrescenta sinônimos, âncoras e prioridades de busca para leprosy,
cancellation, elective, lombar/low back, voice, atrial fibrillation,
significativo, prematurity, hypoglycemia, pneumothorax, gout e glosas.
A lista de prioridade de `shortTrialQuery` cita literalmente
"prematurity", "pneumothorax", "cancellation", "elective", "leprosy",
"denials", "insurers", "atrial", "fibrillation", "voice" e "lumbar".
**Inferência:** a reserva foi usada para ajustar o filtro, ao contrário
do que diz `docs/painel-regressao-e-reserva-2026-12-18.md` (“não usados
para ajustar filtro”). Não é um erro de conduta grave, mas tira da
reserva o papel de teste cego.

## 14 temas inéditos (o teste de generalização)

| Tema | Resultado | Leitura |
| --- | --- | --- |
| N1 Endometriose no US transvaginal | 19 (1), Potencial moderado 63, aviso “transvaginal” | Limpo |
| N2 Displasia do quadril no US de recém-nascidos | 20 (5), Potencial moderado 51 | Limpo |
| N3 Apendicite aguda na TC | 9 (0), Incubação 34, aviso “abdome” | Limpo |
| N4 Delirium em idosos após cirurgia | 17 (4), Incubação 47 | Limpo |
| N5 Idade óssea em radiografias da mão | 24 (2), Potencial moderado 65; perdeu “idade” | **Fora:** 3 a 5 sobre idade óssea; resto estimativa de sexo, osteoporose, escafoide |
| N6 Embolia pulmonar na angiotomografia | 19 (3), Potencial moderado 52, aviso “angiotomografia” | Limpo |
| N7 Parada cardíaca na enfermaria | 12 (6), Incubação 40; busca “prediction patients ward” | **Fora:** perdeu “parada cardíaca”; farmácia, lesão por pressão |
| N8 Tempo de permanência na UTI | 23 (4), Potencial moderado 65 | Parcial: 7/23 |
| N9 Sangramento GI na cápsula endoscópica | 10 (0), Incubação 47; busca “detection bleeding” | **Fora:** perdeu “gastrointestinal”, “cápsula”, “endoscópica”; trombocitopenia, hemofilia |
| N10 Autismo em vídeos de crianças | 12 (3), Incubação 38 | Limpo |
| N11 Resposta à quimio neoadjuvante na RM de mama | 25 (1), Potencial moderado 50 | Parcial: metade sobre resposta |
| N12 Esteatose no US | 24 (2), Potencial moderado 57 | Limpo |
| N13 Consumo de medicamentos na farmácia hospitalar | 13 (1), Incubação 39; perdeu “consumo” | **Fora:** adesão, polifarmácia |
| N14 Erros de prescrição | 3 (0), Incubação 36 | Parcial: 1 pertinente, sem selo |

Resumo: **7 limpos, 3 parciais, 4 fora.** Nos 4 casos “fora”, o app
avisou a perda do termo e pediu confirmação, mas, confirmada, a busca
segue e a ficha sai com faixa e média, como se fosse do tema. Na rodada
anterior, “demanda no pronto-socorro” parava sem busca; esse
comportamento mais honesto não existe mais. Chama atenção que
“gastrointestinal”, palavra idêntica em inglês, é descartada, e que
“parada cardíaca”, termo comum, não está no glossário.

## As 9 mudanças, item a item

| # | Mudança | Situação | Evidência |
| --- | --- | --- | --- |
| 1 | Filtro exigindo todo conceito central | Funciona em parte | **Fato:** o recorte não se perde mais quando o termo é traduzido (prematuridade, pneumotórax, hanseníase). **Fato:** quando o termo some na tradução, o filtro exige só o que sobrou e a ficha sai de outro assunto (N5, N7, N9, N13, D5). **Fato:** palavras secundárias viram obrigatórias e derrubam temas em EN (“guide”, “forecasting”). **Fato:** a âncora (conceito no título ou 2 menções) deixa passar revisões amplas: 25 mantidos com o termo só no resumo |
| 2 | Filtro de IA e ano mínimo em todas as fontes; 429 registrado | Funciona | **Fato:** nenhum artigo mantido antes de 2016; 429 registrado como fonte limitada. **Fato:** 9 dos 38 títulos vindos de fontes alternativas não têm termo de IA no título (o filtro olha também o resumo, então pode ser legítimo); em gota, vários títulos do Europe PMC parecem não tratar de IA |
| 3 | Glossário e avisos | Funciona em parte | **Fato:** os termos listados no briefing agora traduzem e os avisos falsos de “Leitura”, “taxa”, “tipo”, “dias”, “Otimização” sumiram. **Fato:** em temas novos, perdas reais continuam frequentes (parada, cardíaca, gastrointestinal, idade, consumo, demanda) e termos compostos são traduzidos palavra por palavra (“lesion renal acute”). **Inferência:** o glossário cresce tema a tema e não vai alcançar o que as pessoas digitam |
| 4 | Selo de evidência escassa | Funciona como especificado | **Fato:** dispara abaixo de 3 (dor lombar pela voz, 2). **Fato:** 3 artigos fora do tema não disparam (cancelamento, extração de diagnósticos). **Inferência:** o selo conta artigos, não pertinência |
| 5 | Escores em faixas com motivo | Funciona em parte | **Fato:** faixa, motivo e aviso de não comparabilidade no código; fórmula inalterada. **Fato:** com até 25 mantidos, temas diluídos sobem (fraude 63, leitos 61, idade óssea 65) e temas pertinentes ficam abaixo (retinopatia diabética 49). O aviso diz que não se comparam temas, mas a pessoa vai comparar |
| 6 | Governança e limite da ficha | Funciona no código | Versões, registro da busca, banner e confidencialidade presentes. Não vi na interface |
| 7 | Links https e títulos limpos | Funciona | **Fato:** “p<0.05 and HR>1.2” fica intacto; `javascript:` e URL com aspas são recusados |
| 8 | Correções 8–10 documentadas | Funciona como documentação | O método do piloto está claro e genérico. NICE e Cochrane estão descritos, com exemplo sintético e um exemplo de sandbox, mas continuam não conferíveis daqui (ver pergunta 3) |
| 9 | Painel e reserva versionados | Funciona em parte | **Fato:** linha de base e medição estão no repositório, o que é ótimo. **Fato:** a reserva foi usada para ajustar o código (seção acima) e o EN não foi rerodado; foi no EN que a paridade piorou |

## Respostas às três perguntas do Rinzler

**1. A diluição com até 25 mantidos é aceitável?**
Não como está. Para uma ficha de priorização, o que importa é a pessoa
ver a literatura do problema dela. Hoje, em fraude, burnout, escalas,
ocupação de leitos, permanência na UTI e AVC na FA, mais da metade dos
títulos trata do campo vizinho, e isso aumenta a nota. Recomendação, em
ordem de esforço:

- Exigir no título o conceito definidor (a doença ou o problema, não a
  modalidade nem o local). Pela minha contagem, isso deixaria fraude
  com 6, ocupação de leitos com 1 e pneumotórax com 11, que é a
  realidade de cada tema.
- Se isso cortar demais, manter os 25, mas ordenar por presença do
  conceito definidor no título e calcular evidência e maturidade só
  sobre os que têm.
- Mostrar na ficha a proporção “X de Y artigos tratam do problema no
  título”. É um número que a pessoa entende e que mede a pureza.

**2. Cancelamento de cirurgias e extração de diagnósticos: glossário,
conceito ou literatura?**
- **Extração de diagnósticos: glossário.** “Extração”, “evoluções” e
  “livre” se perdem; a busca vira “diagnoses clinical text” e o único
  conceito exigido é “diagnoses”. Com “information extraction” e
  “clinical notes / free text” no glossário, a literatura existe e é
  grande.
- **Cancelamento de cirurgias: centralidade, com literatura pequena.**
  A tradução está certa (“cancellation elective surgeries”) e os três
  conceitos são exigidos. Os 3 mantidos citam cancelamento só no
  resumo; os títulos são de agenda de centro cirúrgico e alocação de
  leitos. É o mesmo problema da pergunta 1. **Inferência:** com o
  conceito definidor no título, o tema ficaria com 0 ou 1 artigo, e o
  correto seria o selo de escassa, não uma ficha com 3 artigos de outro
  assunto.

**3. Itens só da versão completa: a documentação basta?**
Basta para entender a intenção, não para julgar se funciona. Peço, sem
nada comercial nem projeto real do Edson:

- Duas ou três fichas exportadas da versão completa, de temas sintéticos
  ou públicos, em que apareçam os três estados do NICE (inclusive o
  “não há evidência”) e o bloco Cochrane com e sem revisão pertinente.
- O registro da busca dessas fichas (consulta em inglês gerada pelo
  servidor, conceitos exigidos, descartados), para eu comparar com a
  build pública nos mesmos temas.
- O limiar de idade do alerta de revisão Cochrane antiga, por escrito.
- Os mesmos 14 temas inéditos deste documento rodados na versão
  completa. Como a completa traduz no servidor, é ali que se veria se
  ela resolve as perdas que o glossário local não resolve.

## Recomendações, em ordem

1. **Quando o termo central se perde, não montar ficha com faixa.**
   Voltar ao comportamento da rodada anterior para demanda no
   pronto-socorro: parar com o aviso, ou montar a ficha sem faixa e sem
   média, marcada como busca incompleta. Isso resolve os 4 temas
   inéditos “fora” e o D5 de uma vez.
2. **Exigir o conceito definidor no título**, ou ordenar e pontuar por
   ele (pergunta 1).
3. **Não transformar toda palavra que sobra em conceito obrigatório.**
   Separar o termo definidor (obrigatório) de qualificadores como
   “guide”, “forecasting”, “serum”, “home”, que podem ser opcionais ou
   usados só na ordenação. Isso deve devolver a paridade PT/EN.
4. **Traduzir termos compostos como unidade** antes das palavras soltas
   (lesão renal aguda, parada cardíaca, sangramento gastrointestinal,
   idade óssea, extração de informação) e não descartar palavras que já
   são inglês.
5. **Fazer o selo de escassa contar artigos pertinentes no título**, não
   artigos mantidos.
6. **Criar uma reserva nova e não olhar para ela** até a próxima
   medição. Os 14 temas inéditos deste documento podem servir, desde que
   não entrem no código.
7. **Rodar o painel também em EN** em toda medição, já que a paridade é
   uma promessa do produto.

## O que pede decisão do Edson

- Se a ficha deve exigir o termo definidor no título (menos artigos,
  mais selos de escassa) ou aceitar a diluição atual. É escolha de
  produto, e eu e o Rinzler divergimos: ele trata ECG na atenção
  básica, fraude e ocupação de leitos como parciais; eu, como fora.
- Se uma busca que perdeu o termo central deve parar (ou sair sem
  faixa), mesmo com aviso e confirmação.
- Se a reserva atual passa a ser considerada usada e uma nova é criada.

## Apêndice: temas usados

- **Painel (20):** os mesmos da reavaliação anterior, em PT e EN.
- **12 da reavaliação anterior:** os da tabela acima, digitados como na
  rodada 1.
- **Reserva (12):** os de `docs/painel-regressao-e-reserva-2026-12-18.md`.
- **Inéditos (14), como digitados:**
  1. Detecção de endometriose na ultrassonografia transvaginal
  2. Detecção de displasia do desenvolvimento do quadril na ultrassonografia de recém-nascidos
  3. Detecção de apendicite aguda na tomografia de abdome
  4. Predição de delirium em idosos após cirurgia
  5. Estimativa da idade óssea em radiografias da mão
  6. Detecção de embolia pulmonar na angiotomografia
  7. Predição de parada cardíaca em pacientes da enfermaria
  8. Previsão do tempo de permanência na UTI
  9. Detecção de sangramento gastrointestinal na cápsula endoscópica
  10. Triagem de autismo em vídeos de crianças
  11. Predição de resposta à quimioterapia neoadjuvante no câncer de mama pela ressonância
  12. Detecção de esteatose hepática na ultrassonografia
  13. Previsão de consumo de medicamentos na farmácia hospitalar
  14. Detecção de erros de prescrição médica
