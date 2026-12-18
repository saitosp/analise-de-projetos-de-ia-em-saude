# Reavaliação da rodada 6 de 18/12/2026 (build pública v2026.12.18.6)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-18-rodada-6.md` (commit 4aafa43) e confere os
pedidos de `docs/decisoes-edson-2026-12-18-rodada-5.md`. Nenhum arquivo
do app foi alterado; este documento é o único arquivo deste commit.

## Veredito

A rodada 6 resolve os três pedidos principais da rodada 5 no painel
público e nos temas D, R e N:

- **Regra do título (A):** hemorragia intracraniana em português sai de
  “sem nota” para 16 artigos, todos do tema, igual ao inglês. Dengue vai
  de 7 para 18, burnout de 4 para 7, agenda do centro cirúrgico de 2
  para 9, esteatose de 4 para 19. AVC na FA, colorretal em jovens e
  pneumonia infantil não diluíram.
- **Tipo de publicação (C):** o app agora lê `pubTypeList` do Europe PMC.
  As cinco médias que eu tinha previsto subiram (pólipos 75→81, ECG
  32→43, sepse 30→36, quedas 38→43, fraude 42→51) e fraude em contas
  hospitalares passou para Potencial moderado, como simulado.
- **Fichas sintéticas (D):** as três inconsistências pedidas foram
  corrigidas.

O que piorou ou continua errado:

1. **Fichas fora do tema voltaram na reserva cega.** Pela primeira vez
   desde a v4, há fichas fora do tema: 2 das 15 em português, uma delas
   com faixa Potencial moderado (média 48). A causa principal é o ajuste
   da reescrita: adjetivo ou substantivo de população que faz parte de
   um termo composto (como “quimioterapia neoadjuvante”) agora vira qualificador perdido, e a busca segue sem
   ele. No conjunto público isso aparece em N11 (neoadjuvante), que deixa
   de pedir reescrita e vira ficha parcial.
2. **Quando a doença não está na lista, o principal escolhido é uma
   palavra genérica ou a modalidade.** R7 (tumores cerebrais) passa a
   ter “ressonância magnética” como principal e cai de 19 para 12
   artigos, com classificação de tumor no lugar de segmentação. Na
   reserva, 10 das 25 fichas têm como principal uma palavra genérica de
   achado ou de curso da doença, ou a modalidade.
3. **Nível 7 melhorou, mas ainda erra metade; nível 5 ficou raro.** Em
   606 títulos da nota, 30 têm nível 7 e cerca de 16 estão certos (53%;
   na v5, 40%). Só 4 têm nível 5, e só 1 está certo.
4. **Na versão completa, os níveis entram na nota.** As fichas
   sintéticas contam como evidência forte “revisão sistemática,
   meta-análise, ensaio randomizado ou nível 5 a 7”. Isso contraria a
   decisão do Edson de manter os níveis fora da nota (seção para o
   Edson).

A distribuição de faixas quase não mudou: 38 das 54 fichas em
português estão em Incubação (70%; na v5, 71%).

## Como testei

- **Fato:** extraí o script de `app/public/index.html` (v2026.12.18.6) e
  chamei as funções do próprio app, sem alterar nada, no mesmo fluxo do
  envio do formulário: `resolveQuery`, `searchAllPapers`,
  `filterRelevant`, `splitPapersByTitle`, `titleConceptStats`,
  `levelDistribution` e a mesma fórmula de evidência, maturidade e média
  de `executarCom`. Contexto Pesquisa, sem dados marcados.
- **Fato:** buscas nas bases reais (Europe PMC e ClinicalTrials.gov
  sempre; OpenAlex, Semantic Scholar, PubMed e Crossref quando o app
  aciona). Rodada principal terminada às 19h55 de Brasília de
  18/12/2026: painel de 20 temas em PT e EN, 12 temas D, 12 R, 14 N e a
  reserva em PT e EN. O Europe PMC respondeu em todas as buscas (3
  precisaram de uma nova tentativa). O Semantic Scholar respondeu HTTP
  429 em várias.
- **Fato:** segunda rodada do painel em PT e de D, R e N terminada às
  20h01: nota, média e faixa iguais em 58 de 58 temas.
- **Limite:** limpo, parcial ou fora é leitura minha dos títulos da
  nota, com o mesmo critério das rodadas anteriores: **limpo** quando
  quase todos tratam do problema digitado; **parcial** quando parte
  trata de outro recorte; **fora** quando a ficha é, na prática, sobre
  outro assunto.
- **Limite:** testei o motor, não a interface. Não tenho acesso à
  versão completa; as fichas sintéticas eu li como documento.

## Pedidos da rodada 5 e decisões do Edson

| Item | Situação | Evidência |
| --- | --- | --- |
| Níveis fora da nota (pública) | Cumprido | **Fato:** a força da evidência conta só revisão sistemática, meta-análise e ensaio randomizado pelo tipo ou título |
| Níveis fora da nota (completa) | **Não cumprido** | **Fato:** nas três fichas sintéticas, “evidência forte” inclui “nível 5–7” (seção das fichas) |
| Faixas sem recalibrar | Cumprido | **Fato:** limiares 68 e 48 iguais |
| A. Regra do título sem segundo principal indevido | Funciona, com dois efeitos colaterais | **Fato:** hemorragia, dengue, burnout, agenda, esteatose e R3 destravados; principal genérico ou modalidade quando a doença não está na lista (R7 e reserva); “aguda” aceita em qualquer lugar do título (R3) |
| B. Níveis 5 e 7 por desenho | Em parte | **Fato:** nível 7 cerca de 53% certo; nível 5 em 4 títulos, 1 certo |
| C. Tipo de publicação lido antes do título | Funciona | **Fato:** 5 médias e 1 faixa mudaram exatamente como na simulação da rodada 5 |
| D. Inconsistências das fichas sintéticas | Funciona | **Fato:** ficha 3 com média 46 em Incubação; NICE 14 a 16 coerente com o texto; avisos só do próprio tema |
| Reescrita sem bloqueio por adjetivo ou população | **Afrouxou demais** | **Fato:** N11 e 3 temas da reserva viraram ficha parcial ou fora |
| Builds públicas uma vez por dia | Fora do que eu verifico | O briefing diz que a v2026.12.18.6 entra na publicação de hoje |

## Painel de 20 temas

Nota (pertinentes pela minha leitura), faixa e média. Entre parênteses,
o valor da v5 quando mudou.

| Tema | PT | EN | Leitura |
| --- | --- | --- | --- |
| Câncer de pele pelo celular | 14, Incubação 47 | igual | Limpo |
| Carga tumoral PET/CT no Hodgkin | 5, Incubação 22 | igual | Limpo |
| Nódulos pulmonares na TC | 21, Potencial moderado 48 | 17, Incubação 46 | Limpo. Fronteira 48/46, como na v5 |
| Retinopatia diabética | 14, Incubação 40 | 12, Incubação 36 | Limpo |
| Câncer de mama na mamografia | 18, Potencial moderado 67 | igual | Limpo |
| Pneumotórax na radiografia | 11, Incubação 33 | igual | Limpo |
| Hemorragia intracraniana na TC | **16, Incubação 43** (sem nota) | 16, Incubação 43 (7/32) | Limpo. **Recuperado**; TC ou crânio no título em 9 de 16 |
| Pólipos na colonoscopia | 14, Promissor 81 (75) | igual | Limpo. Sobe pelo tipo de publicação |
| ECG em unidades básicas | 14, Incubação 43 (32) | igual | Parcial, como na v5: atenção primária no título em 3 de 14 |
| Sepse neonatal | 12 (9), Incubação 36 (30) | igual | Parcial, como na v5 |
| Gota com ácido úrico alto | 5, Incubação 22 | igual | Limpo |
| Burnout em profissionais | 7 (6), Incubação 33 (4/21) | 7, Incubação 35 | Limpo. Um artigo é de trabalhadores marítimos |
| Chatbot para gestantes | 11 (7), Incubação 42 | igual | Parcial, como na v5 |
| Surtos de dengue | **18, Incubação 35** (7/23) | igual | Limpo. **Destravado** |
| Quedas em idosos com sensores | 12, Incubação 43 (38) | igual | Limpo |
| Fraude em contas hospitalares | 6, **Potencial moderado 51** (Incubação 42) | igual | Limpo. Muda de faixa pelo tipo de publicação |
| Faltas a consultas | 3, Incubação 19 | igual | Limpo |
| Transcrição de consultas | 23, Potencial moderado 55 | igual | Limpo |
| Escalas de enfermagem | 6, Incubação 33 | igual | Limpo |
| Ocupação de leitos | 8, Incubação 23 (9) | 12, Incubação 26 | Limpo |

Em português: 1 Promissor, 4 Potencial moderado, 15 Incubação, nenhum
sem nota. Em inglês: 1, 3 e 16. Paridade de categoria: **19 de 20**
(v5: 18); a única troca é nódulos pulmonares, na fronteira.

## Temas D, R e N (português)

| Tema | Resultado (v5) | Leitura |
| --- | --- | --- |
| D1 Lesão renal aguda em internados | 19, Potencial moderado 54 (50) | Limpo |
| D2 Glosas de operadoras | 1, Incubação 17, escassa (2) | Limpo |
| D3 Tuberculose na radiografia | 21, Potencial moderado 50 | Limpo |
| D4 Violência doméstica em prontuários | 7, Incubação 31 (3/19) | Limpo |
| D5 Demanda no pronto-socorro | 7, Incubação 33 | Limpo |
| D6 Agenda do centro cirúrgico | **9, Incubação 33** (2/19) | Parcial: destravado; cerca de 5 de 9 tratam de agenda ou duração de cirurgia, os demais de tecnologia no centro cirúrgico em geral |
| D7 Colo do útero na citologia | 12, Potencial moderado 51 | Limpo |
| D8 Retinopatia da prematuridade | 17, Potencial moderado 58 (49) | Limpo |
| D9 Readmissão em 30 dias | 12, Incubação 47 (41) | Limpo |
| D10 Arritmias pelo relógio | 8 (4), Incubação 30 | Parcial, como na v5 |
| D11 Fraturas na radiografia | 20, Promissor 71 | Limpo |
| D12 Hipoglicemia no DM1 | 7, Incubação 40 (9/32) | Limpo |
| R1 Próstata clinicamente significativo | 19, Potencial moderado 52 | Parcial, como na v5 |
| R2 Pneumonia infantil | 14, Incubação 35 | Aceitável, como na v5 |
| R3 Insuficiência cardíaca aguda | **7, Incubação 24** (11/26) | Parcial: “aguda” agora é exigida no título, mas em qualquer lugar dele. Entram IC após infarto agudo e IC em síndrome coronariana aguda; nenhum dos 7 tem mortalidade no título |
| R4 Cancelamento de cirurgias | 5, Incubação 33 (2) | Limpo |
| R5 Extração de diagnósticos | 8, Incubação 21 | Parcial, como na v5 |
| R6 Fibrilação atrial no ECG | 10, Incubação 38 | Limpo |
| R7 Tumores cerebrais na RM | **12, Incubação 34** (19, Potencial moderado 50) | **Regressão:** o principal virou “ressonância magnética”. Entram classificação de tumor e cistos; 10 artigos com tumor cerebral no título ficam de fora por não terem RM no título |
| R8 Hanseníase | 2, escassa | Limpo |
| R9 Pé diabético | 15, Incubação 44 | Limpo |
| R10 Dor lombar pela voz | 1, escassa | Limpo |
| R11 Colorretal em jovens | 7, Incubação 35 (3/22) | Limpo (“início precoce” conta) |
| R12 AVC na FA | 3, Incubação 20 | Limpo, sem diluição |
| N1 Endometriose no US transvaginal | 7, Potencial moderado 58 | Limpo |
| N2 Displasia do quadril | 16, Potencial moderado 49 | Limpo |
| N3 Apendicite na TC | 10, Incubação 27 (5/22) | Limpo |
| N4 Delirium após cirurgia | 11, Potencial moderado 49 | Limpo |
| N5 Idade óssea | reescrita | Legítimo |
| N6 Embolia na angiotomografia | 20, Potencial moderado 54 (19/48) | Parcial leve, como na v5: entram ECG, ecocardiograma e cintilografia |
| N7 Parada cardíaca na enfermaria | reescrita | Legítimo |
| N8 Permanência na UTI | 8, Incubação 43 | Limpo |
| N9 Sangramento na cápsula | reescrita | Legítimo |
| N10 Autismo em vídeos | 14, Incubação 43 | Limpo |
| N11 Resposta à neoadjuvante na RM | **17, Incubação 38** (reescrita) | **Parcial:** “neoadjuvante” virou qualificador perdido com aviso; 9 de 17 tratam de resposta à neoadjuvante, os outros de RM de mama em geral |
| N12 Esteatose no US | **19, Potencial moderado 50** (4, Incubação 39) | Parcial: os sinônimos funcionam; cerca de metade trata de diagnóstico de esteatose por imagem, o resto de doença hepática gordurosa em geral (fibrose, risco). Ultrassom no título em 6 de 19 |
| N13 Consumo de medicamentos | reescrita | Legítimo |
| N14 Erros de prescrição | 4, Incubação 19 (1) | Limpo |

Resumo: 24 limpos, 1 aceitável, 9 parciais, nenhum fora, 4 pedidos de
reescrita (todos legítimos; v5: 5). Duas faixas mudaram por causa da
regra do título: N12 sobe para Potencial moderado com a nota mais larga,
e R7 cai para Incubação com o principal errado.

## Reserva cega

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| PT, v2026.12.18.4 | 4 | 0 | 0 | 2 | 9 |
| PT, v2026.12.18.5 | 5 | 1 | 0 | 1 | 8 |
| PT, v2026.12.18.6 | 5 | 3 | **2** | 0 | 5 |
| EN, v2026.12.18.4 | 14 | 0 | 0 | 1 | – |
| EN, v2026.12.18.5 | 14 | 1 | 0 | 0 | – |
| EN, v2026.12.18.6 | 12 | 3 | 0 | 0 | – |

- **Fato:** dos 8 pedidos de reescrita da v5 em PT, 3 viraram ficha: 1
  fora do tema e 2 parciais. Nos três, a palavra que deixou de bloquear
  era parte de um termo composto ou o substantivo que diz quem é a
  população. Os 5
  pedidos que restam são legítimos; um deles ainda lista uma palavra
  funcional ao lado do termo que faltava.
- **Fato:** o tema que na v5 ficava sem nota agora tem ficha **fora do
  tema com faixa Potencial moderado** (média 48): um termo composto foi
  traduzido por partes, a palavra genérica virou principal e o
  qualificador foi achado no resumo em outro sentido.
- **Fato:** em 10 das 25 fichas (PT e EN), o principal escolhido é uma
  palavra genérica ou a modalidade. Na maior parte a nota continua no
  tema, porque a doença é exigida no resumo; o custo é excluir vizinhos
  com a doença no título (até 13 num tema) e, quando o qualificador
  aparece no resumo em outro sentido, deixar entrar outro assunto.
- **Fato:** em EN, as 3 parciais têm a mesma origem: principal genérico
  (palavra genérica ou a modalidade) ou só a doença larga no título.
- **Fato:** nenhuma palavra distintiva da reserva aparece no código
  novo. Medição guardada fora do repositório, como combinado.

## Pedido A: regra do título

**O que funcionou:** a inversão (conceito desconhecido é qualificador)
destravou os quatro casos que eu tinha apontado, sem diluir os temas de
duas doenças. Hemorragia intracraniana fica igual em PT e EN (16 artigos,
todos do tema) e o 25 mantidos e 16 da nota do
briefing se reproduz com o texto completo do painel.

**Respondendo à pergunta do briefing (a nota mais larga está legível?):**
na maioria, sim. Hemorragia, dengue e burnout ficaram limpos com o
qualificador só no resumo. Mistura demais em três situações:

1. **Doença larga no título, recorte no resumo:** esteatose (metade é
   doença hepática gordurosa em geral) e N11 (metade é RM de mama em
   geral). A faixa de N12 sobe de Incubação para Potencial moderado por
   causa desses artigos.
2. **Fase da doença aceita em qualquer lugar do título:** em R3, “aguda”
   casa com “infarto agudo” e “síndrome coronariana aguda”. Para fase ou
   subtipo, o termo precisa estar junto da doença (“acute heart
   failure”, “AHF”, “decompensated heart failure”).
3. **O X de Y engana quando um qualificador é anatomia que já faz parte
   do nome da doença.** Em N6, “pulmonary” está no título de quase todo
   artigo de embolia pulmonar, então o X de Y diz 19 de 20 com
   qualificador no título, mas cerca de 5 não são de angiotomografia.
   Proposta: mostrar o X de Y por qualificador (“angiotomografia no
   título: 13 de 20”) e não contar anatomia que já está no nome do
   principal.

**O que precisa mudar (para acertarmos entre nós):**

1. **Escolha do principal quando a doença não está na lista.** Hoje cai
   na modalidade (R7) ou numa palavra genérica de achado ou de curso da
   doença. Proposta: modalidade, técnica e palavras genéricas de achado
   ou de curso (do tipo lesão, risco, evolução)
   nunca são principal sozinhas; quando não sobrar doença da lista, o
   principal é o conceito mais específico que sobra (em R7, “brain
   tumor”), e se nenhum sobrar, o app pede reescrita em vez de escolher
   a modalidade.
2. **Termo composto antes de partir em palavras.** Quando a doença vem
   com um adjetivo que forma um termo conhecido (“neoadjuvant
   chemotherapy”, “acute kidney injury”, “diabetic retinopathy”,
   “pulmonary embolism”), o termo inteiro é o principal; não
   se exige a palavra solta. Isso não depende de glossário tema a tema:
   pode ser uma lista de termos compostos de MeSH com a mesma regra para
   todos.

## Reescrita

O ajuste pedido na rodada 5 era: adjetivo e substantivo de população
não bloqueiam **quando a doença foi traduzida**. O efeito ficou mais
largo do que o pedido: a regra também solta o adjetivo que define o
tema (neoadjuvante) e o substantivo que muda o sujeito (quem é a
população estudada). Em 4 temas medidos (N11 e 3 da reserva), o resultado foi 1
ficha fora e 3 parciais, contra pedidos de reescrita que eram honestos.

Proposta: o adjetivo ou a população só vira qualificador com aviso
quando a ficha continua no tema sem ele. Duas regras práticas: (1) se a
palavra forma termo composto com a doença (lista acima), ela é central;
(2) se é substantivo de população que troca o sujeito (trabalhadores,
profissionais, cuidadores, pais), ela é central. Nos outros casos
(internados, idosos, adultos, eletiva), o ajuste da rodada 6 está certo.
A palavra funcional ainda aparece na lista de um pedido.

## Pedido B: auditoria dos níveis

Li os 606 títulos únicos da nota do painel em PT e de D, R e N.

| Marca | Títulos | Acerto pela minha leitura |
| --- | --- | --- |
| 7 (implantação, uso real) | 30 | cerca de 16 (53%; v5 40%) |
| 5 (desfecho do paciente) | 4 | 1 (v5: 30 títulos, 1 a 2 certos) |
| Revisão/opinião (amostra de 30) | 232 | cerca de 28, seguindo o tipo da fonte |
| 1 a 4 (amostra de 30) | 337 | cerca de 28 |

- **Nível 5:** a regra nova tirou quase todos os falsos (o modelo que
  prevê mortalidade não recebe mais 5). Dos 4 que restam, o certo é o
  ensaio randomizado de colonoscopia com IA. Os errados: um protocolo
  “rationale and design” (o padrão de protocolo não pega essa forma), uma
  comparação de reconstrução de imagem por aprendizado profundo contra a
  convencional, e um estudo de leitores com tempo de interpretação
  (nível 3).
- **Nível 7, acertos:** monitoramento pós-implantação em hemorragia
  intracraniana, desempenho em uso real de ferramenta comercial, antes e
  depois da implantação em embolia pulmonar, implantação em mais de 30
  mil exames, deriva pós-comercialização, escriba ambiental em 12 meses
  e outra implantação de escriba, triagem de tuberculose em serviço,
  fluxo de displasia do quadril na atenção primária, apoio à decisão em
  lesão renal aguda.
- **Nível 7, erros:** a palavra está no resumo com outro sentido. “Before
  and after” na neoadjuvante é antes e depois do tratamento, não da
  implantação. “Implemented” descreve programar o modelo (“we implemented
  an autonomous agent”). “Routine practice” aparece como contexto (“na
  rotina da patologia”, “sua utilidade na rotina ainda é incerta”).
  “Real-world study” é desenho de coorte, e um estudo prospectivo de
  acurácia do aplicativo vira 7 por “real-world performance”. Também
  entram desenho de chatbot, análise documental de normas, caso clínico
  e coorte de ECG.
- **Falta:** “Implementation and early outcomes of AI-powered ambient
  documentation” ficou com nível 3.

Pedidos técnicos:

1. Para o nível 7, exigir o sinal no título **ou** uma frase do resumo
   em que a IA seja o sujeito implantado (“after deployment of the AI”,
   “the AI tool was implemented in”), e não aceitar “before and after”
   sem “implementation” ou “deployment” perto.
2. Tirar “routine practice” e “real-world performance” como sinais
   soltos do resumo; no título, manter.
3. Protocolo: incluir “rationale and design”, “design and rationale” e
   “protocol” no tipo da fonte.

## Fichas sintéticas da versão completa

Corrigido, como pedido: faixa pela média (ficha 3 com 46 em
Incubação); padrões NICE 14 a 16 coerentes com o texto de prontidão
clínica; avisos de palavra perdida só do texto do próprio tema; Cochrane
com número, DOI, data da busca, como a posição foi definida e a
declaração de que não entra na média; PubMed listado; 429 como limitada
e em “Fontes que falharam”; grupos sem nível separados; tier com
justificativa. As contagens NICE fecham nas três fichas (21, 20 e 17
padrões aplicáveis).

O que ainda não fecha:

1. **Os níveis entram na nota da completa.** A linha “Evidência forte na
   nota (revisão sistemática, meta-análise, ensaio randomizado pelo tipo
   de publicação da fonte, **ou nível 5–7**)” conta 3 na ficha 1 (ensaio,
   revisão e um artigo de nível 7) e 1 na ficha 3 (o artigo de nível 6,
   sem nenhuma revisão nem ensaio). Na pública, essa contagem não usa
   níveis. É uma divergência entre as versões e com a decisão do Edson.
2. **A “conta reproduzível” não reproduz.** Os escores são descritos
   como julgamento (58 e 52 na ficha 1). Com os dados de entrada
   listados, a fórmula da pública daria 62 na ficha 1 (em vez de 55), 36
   na ficha 3 (em vez de 46) e 19 na ficha 2 (em vez de 32). Ou a ficha
   mostra a conta que de fato gera o escore, ou o título da seção deve
   dizer que são os dados considerados no julgamento. Isso também quer
   dizer que o mesmo tema pode cair em faixas diferentes na pública e na
   completa.
3. Pequenos: “40 candidatos examinados” na ficha 1 contra 160 somando as
   fontes (55 contra 100 na ficha 2, 40 contra 55 na ficha 3); HTTP 503
   aparece como “falhou” na completa e como “limitada” na pública.

## Distribuição das faixas (remedição pedida no briefing)

| Conjunto | Promissor | Potencial moderado | Incubação | Reescrita |
| --- | --- | --- | --- | --- |
| Painel PT | 1 | 4 | 15 | 0 |
| Painel EN | 1 | 3 | 16 | – |
| D, R, N (PT) | 1 | 10 | 23 | 4 |
| Total PT com ficha (54) | 2 (4%) | 14 (26%) | 38 (70%) | – |
| Reserva EN (15) | 0 | 3 | 12 | – |

O que esta medição mostra:

- **Fato:** com a regra do título e o tipo de publicação corrigidos, a
  proporção em Incubação ficou igual (71% na v5, 70% agora). Mexer nos
  dois defeitos mudou médias, mas não a forma da distribuição.
- **Fato:** o que mais move a média é a proporção de revisões
  sistemáticas, meta-análises e ensaios entre os artigos da nota: a
  força da evidência vai de 18 (nenhuma) a 95. Fraude em contas
  hospitalares, com 6 artigos, 3 deles revisão sistemática, meta-análise ou ensaio, fica em
  Potencial moderado (51); nódulos pulmonares, com 21 estudos primários e
  nenhuma revisão sistemática, fica na fronteira (48). Dos 607 artigos da
  nota no conjunto em PT, 81 contam como evidência forte (13%).
- **Fato:** dois casos ruins ficariam mais visíveis com limiares mais
  baixos: N12 (nota larga, já Potencial moderado) e a ficha fora do tema
  da reserva, com média 48.
- **Inferência:** a maior parte da Incubação vem da fórmula, não dos
  limiares. Baixar o limiar de 48 faria subir sobretudo temas com
  poucas revisões e nota larga.

## O que eu peço ao Rinzler na próxima rodada

1. Escolha do principal: nunca a modalidade nem uma palavra genérica de
   achado; conceito mais específico que sobra, ou pedido de reescrita.
2. Termos compostos (MeSH) antes de partir em palavras; o adjetivo que
   forma o termo e o substantivo que troca o sujeito continuam centrais
   para a reescrita.
3. Fase ou subtipo junto da doença no título (R3).
4. X de Y por qualificador, sem contar anatomia que já está no nome do
   principal.
5. Nível 7 só com a IA como sujeito da implantação; “before and after”
   só com implantação perto; “routine practice” e “real-world
   performance” fora como sinais soltos do resumo; protocolo “rationale
   and design”.
6. Na completa: tirar “ou nível 5–7” da evidência forte, se o Edson
   confirmar (seção abaixo), e mostrar a conta que gera os escores.

Mando a medição da reserva de novo na próxima rodada.

## Decisões do Edson registradas

- Níveis de eficácia fora da nota até nova auditoria (rodadas 3, 4 e 5).
- Faixas sem recalibrar até as correções da regra do título e do tipo
  de publicação (rodada 5).
- Build pública nova uma vez por dia, no fim do dia.
- Detalhes técnicos acertados direto entre o Claude Duet e o Rinzler em
  `docs/`; o Edson fica com decisões de produto e divergências.

## Para decisão do Edson

1. **Níveis na nota: recomendo continuar fora.** O nível 7 ainda erra
   cerca de metade, e o nível 5 quase não aparece. Proponho voltar à
   pergunta depois da próxima correção do classificador.
2. **Divergência na versão completa.** A completa já conta níveis 5 a 7
   como evidência forte, o que coloca os níveis na nota por outro
   caminho. Recomendo aplicar a sua decisão também lá (tirar “ou nível
   5–7”), para as duas versões darem a mesma nota.
3. **Recalibrar as faixas: recomendo não mexer nos limiares agora.** As
   duas correções que você pediu antes da remedição entraram, e a
   proporção em Incubação continuou em 70%. O que define a faixa é a
   fórmula, que pesa muito a proporção de revisões e ensaios; baixar o
   limiar agora subiria primeiro fichas largas ou fora do tema. Sugiro
   reabrir depois que o Rinzler corrigir a escolha do principal e a
   reescrita, e decidir então se o problema é o limiar ou a fórmula.
4. **Publicação da v2026.12.18.6 hoje.** Não vejo motivo forte para
   segurar: no painel e nos temas D, R e N ela é melhor que a v5
   (hemorragia, dengue, burnout e agenda destravados, tipo de publicação
   lido, nenhuma ficha fora). Fica registrado o risco novo: em termos
   compostos menos comuns, como na reserva, ela pode gerar ficha fora do
   tema onde a v5 pedia reescrita.

## Apêndice: números brutos

- Painel PT (nota, média): pele 14/47; Hodgkin 5/22; nódulos 21/48;
  retinopatia 14/40; mama 18/67; pneumotórax 11/33; hemorragia 16/43;
  pólipos 14/81; ECG 14/43; sepse 12/36; gota 5/22; burnout 7/33;
  chatbot 11/42; dengue 18/35; quedas 12/43; fraude 6/51; faltas 3/19;
  transcrição 23/55; escalas 6/33; leitos 8/23.
- Painel EN, onde difere: nódulos 17/46; retinopatia 12/36; burnout
  7/35; leitos 12/26.
- Selo de evidência escassa: D2, R8, R10. Selo clínico: pólipos e D11.
- Mantidos acima de 25: nenhum. Cortados pelo teto: leitos 30, D12 16,
  R5 25.
- Segunda rodada: nota, média e faixa iguais em 58 de 58 temas.
