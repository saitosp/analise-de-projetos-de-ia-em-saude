# Reavaliação da rodada 7 de 19/12/2026 (build pública v2026.12.19.1)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-19-rodada-7.md` (commit e2020d4) e confere os
pedidos 1 a 6 de `docs/reavaliacao-claude-duet-2026-12-18-rodada-6.md`.
Nenhum arquivo do app foi alterado; este documento é o único arquivo
deste commit.

## Veredito

A rodada 7 resolve a maior parte do que a rodada 6 deixou aberto:

- **Fase junto da doença (pedido 3):** insuficiência cardíaca aguda (R3)
  fica com 6 artigos, todos de insuficiência cardíaca aguda; infarto
  agudo e síndrome coronariana aguda saíram da nota.
- **Principal específico (pedido 1):** tumores cerebrais (R7) volta a
  ter “brain tumor” como principal (15 artigos, como no briefing). Na
  reserva, o principal genérico cai de 10 em 25 fichas para 6 em 22.
- **Composto central (pedido 2):** quimioterapia neoadjuvante (N11) não
  perde mais o adjetivo; a nota cai de 17 para 9 artigos, todos de
  resposta à neoadjuvante no câncer de mama.
- **Níveis fora da evidência forte na completa (pedido 6):** as três
  fichas sintéticas contam só revisão sistemática, meta-análise e ensaio
  randomizado, e a conta dos escores fecha nas três.

O que piorou ou continua errado:

1. **Regressão nova: a regra da fase junto da doença barra compostos
   com uma palavra no meio.** Úlceras de pé diabético (R9) cai de 15
   artigos para **sem nota**: “diabetic foot ulcer” tem “foot” entre
   “diabetic” e “ulcer”, e a regra só aceita preposições e poucas
   palavras nesse intervalo. O mesmo acontece com edema macular
   diabético (sem nota) e AVC isquêmico agudo (5 artigos, com 16 de AVC no
   título deixados de fora).
2. **Doença de várias palavras ainda escolhe mal o principal.** Quando
   a doença não está na lista, o principal vira o primeiro adjetivo
   (“obstructive”, “coronary”, “inflammatory”) ou a anatomia; com
   “chronic” e “disease” juntos, o app diz que não há conceito
   específico e **pede reescrita mesmo em inglês**, o que vira um beco
   sem saída para o usuário.
3. **Nível 7 continua acertando cerca de metade (52%); nível 5 segue
   com 1 acerto em 4.** Dois dos três erros de nível 5 são exatamente os
   casos que o briefing diz ter excluído (reconstrução de imagem e
   estudo de leitores com tempo).
4. **Na reserva cega, as 2 fichas fora do tema continuam 2,** mas
   nenhuma tem mais faixa Potencial moderado.
5. **O adjetivo de órgão no plural ainda escapa da reescrita.**
   “Nódulos mamários no ultrassom” gera ficha de nódulo de tireoide com
   faixa Potencial moderado 51; no singular, o app pede reescrita. A v6,
   que está no link hoje, erra nos dois casos, então não é regressão,
   mas é o erro mais grave que achei nesta rodada.

A distribuição de faixas não mudou: 37 das 53 fichas em português
estão em Incubação (70%).

**Para a publicação de hoje:** nada pesa forte contra a v2026.12.19.1.
Comparada à v6, que está no link, ela reduz o risco de ficha fora do
tema, e as falhas novas aparecem como “sem nota” ou pedido de
reescrita, que não induzem a erro. A regressão do pé diabético é a
única perda visível no conjunto público. Duas correções pequenas valem
a pena antes da publicação, se couberem: o plural na regra do adjetivo
de composto (seção da reescrita) e a palavra do meio na regra da fase
(item 1 da seção da regra da fase). Sem elas, a v7 ainda é melhor que a
v6.

## Como testei

- **Fato:** extraí o script de `app/public/index.html`
  (v2026.12.19.1, núcleo v2026.12.18.7) e chamei as funções do próprio
  app, sem alterar nada, no mesmo fluxo do envio do formulário:
  `resolveQuery` (com o novo pedido de reescrita por falta de conceito
  específico), `searchAllPapers`, `filterRelevant`,
  `splitPapersByTitle`, `titleConceptStats`, `levelDistribution`,
  `isStrongEvidence` e a mesma fórmula de evidência, maturidade e média.
  Contexto Pesquisa, sem dados marcados.
- **Fato:** buscas nas bases reais (Europe PMC e ClinicalTrials.gov
  sempre; OpenAlex, Semantic Scholar, PubMed e Crossref quando o app
  aciona) em 19/12/2026, entre 10h50 e 11h18 de Brasília: painel de 20
  temas em PT e EN, 12 temas D, 12 R, 14 N, a reserva em PT e EN e 7
  temas novos em inglês para testar a regra da fase. O Semantic Scholar
  respondeu HTTP 429 em várias buscas; o Europe PMC deu HTTP 503 em
  ondas numa busca (pele em PT), que repeti.
- **Fato:** segunda rodada do painel em PT terminada às 11h17: nota,
  média e faixa iguais em 19 de 20 temas; a diferença é a busca de pele
  em PT que tinha pegado o 503 (na segunda rodada, 14 artigos e média
  47, igual ao inglês e à v6).
- **Limite:** limpo, parcial ou fora é leitura minha dos títulos da
  nota, com o mesmo critério das rodadas anteriores.
- **Limite:** testei o motor, não a interface. Não tenho acesso à
  versão completa; as fichas sintéticas eu li como documento.

## Pedidos da rodada 6

| Pedido | Situação | Evidência |
| --- | --- | --- |
| 1. Principal nunca modalidade nem genérico | Em parte | **Fato:** R7 com “brain tumor”; reserva de 10/25 para 6/22 fichas com principal genérico ou anatomia. Doença de várias palavras ainda vira adjetivo como principal (seção abaixo) |
| 2. Composto central na reescrita | Funciona, com uma lacuna | **Fato:** N11 sem perda; na reserva, um composto que tinha virado ficha agora pede reescrita (legítimo). Substantivo de população fora da lista fechada ainda vira qualificador e troca o sujeito (1 ficha fora na reserva) |
| 3. Fase junto da doença no título | Funciona para o caso pedido, **com regressão** | **Fato:** R3 limpo; R9 sem nota; edema macular diabético sem nota; AVC isquêmico agudo com 16 vizinhos fora |
| 4. X de Y por qualificador | Funciona | **Fato:** a contagem sai por qualificador, sem anatomia que já está no nome do principal |
| 5. Nível 7 só com IA implantada | Em parte | **Fato:** 27 títulos com nível 7, cerca de 14 certos (52%); “Implementation and early outcomes” agora é 7; nível 5 com 1 acerto em 4 |
| 6. Níveis fora da evidência forte na completa | Funciona | **Fato:** fichas sintéticas sem “nível 5–7”; a conta fecha nas três |

O briefing também cita números de validação. Reproduzi: tumores
cerebrais 15 da nota de 24 mantidos, insuficiência cardíaca aguda 6 de
23, fraude 6 de 25, pele 14 de 25. Não reproduzi dois: quimioterapia
neoadjuvante deu 9 da nota de 25 (briefing: 11) e faltas a consultas 3
de 6 (briefing: 4); a diferença é pequena e pode ser só do dia da busca.

## Painel de 20 temas

Igual à v6 em 19 de 20 temas em PT e 18 de 20 em EN (nota, média e faixa). As mudanças:

| Tema | PT v7 (v6) | EN v7 (v6) | Leitura |
| --- | --- | --- | --- |
| Nódulos pulmonares na TC | 21, Incubação 46 (21, Potencial moderado 48) | 17, Incubação 46 | Limpo. Cai na fronteira por um ensaio a menos na nota; agora igual ao inglês |
| Ocupação de leitos | 8, Incubação 23 | 14, Incubação 28 (12/26) | Limpo |

Em português: 1 Promissor, 3 Potencial moderado, 16 Incubação. Em
inglês: igual. Paridade de categoria: **20 de 20** (v6: 19).

## Temas D, R e N (português)

Só o que mudou desde a v6; o resto ficou com nota e faixa iguais.

| Tema | v7 (v6) | Leitura |
| --- | --- | --- |
| D8 Retinopatia da prematuridade | 18, Potencial moderado 59 (17/58) | Limpo |
| R3 Insuficiência cardíaca aguda | **6, Incubação 23** (7/24) | **Limpo.** Todos os 6 são de insuficiência cardíaca aguda; infarto agudo e síndrome coronariana aguda ficaram no campo vizinho |
| R7 Tumores cerebrais na RM | **15, Incubação 37** (12/34) | Parcial leve: principal certo; segmentação no título em 4 de 15, os outros classificam ou detectam tumor; entram uma revisão de doenças cerebrais em geral e uma de análise térmica. Ainda abaixo da v5 (19, Potencial moderado 50) |
| R9 Pé diabético | **sem nota** (15, Incubação 44) | **Regressão:** 25 mantidos, 23 com pé no título, todos no campo vizinho (seção da regra da fase) |
| N3 Apendicite na TC | 9, Incubação 27 (10/27) | Limpo |
| N10 Autismo em vídeos | 14, **Potencial moderado 48** (Incubação 43) | Limpo. Muda de faixa na fronteira, com 3 revisões ou ensaios entre os 14 |
| N11 Resposta à neoadjuvante na RM | **9, Incubação 32** (17/38) | **Limpo.** Todos sobre resposta à quimioterapia neoadjuvante no câncer de mama; em 2 a imagem é PET/CT ou mamografia, com RM só no resumo |

Resumo: 25 limpos, 1 aceitável, 7 parciais, 1 sem nota, nenhum fora,
4 pedidos de reescrita (todos legítimos, como na v6). Na v6 eram 24
limpos e 9 parciais: R3 e N11 passaram a limpos, R9 caiu para sem nota.
Os parciais são R7 e os seis que seguem como na v6 (R1, R5, D6, D10,
N6 e N12).

## Reserva cega

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| PT, v2026.12.18.5 | 5 | 1 | 0 | 1 | 8 |
| PT, v2026.12.18.6 | 5 | 3 | 2 | 0 | 5 |
| PT, v2026.12.19.1 | 5 | 1 | 2 | 0 | 7 |
| EN, v2026.12.18.5 | 14 | 1 | 0 | 0 | – |
| EN, v2026.12.18.6 | 12 | 3 | 0 | 0 | – |
| EN, v2026.12.19.1 | 10 | 4 | 0 | 0 | 1 |

- **Fato:** respondendo à pergunta do briefing, as 2 fichas fora do
  tema em PT continuam 2. Uma é a mesma da v6 (termo composto traduzido
  por partes, principal genérico, qualificador achado no resumo em
  outro sentido), mas caiu de Potencial moderado 48 para Incubação 33.
  A outra vem de um substantivo de população que não está na lista
  fechada de populações que trocam o sujeito: ele vira qualificador com
  aviso e a busca passa a falar de outra população.
- **Fato:** 2 fichas da v6 viraram pedido de reescrita. Uma é legítima
  (adjetivo de termo composto, como pedido). A outra é **falsa**: uma
  doença de três palavras com “crônica” é lida como “sem conceito
  específico”, em PT e em EN. Em EN isso é um beco sem saída: o usuário
  reescreve em inglês e recebe o mesmo pedido.
- **Fato:** dos 7 pedidos em PT, 6 são legítimos. Um ainda lista uma
  palavra funcional ao lado do termo que faltava, e outro lista palavras
  comuns (que o glossário deveria ter) junto do termo que de fato falta.
- **Fato:** o principal genérico ou a anatomia ainda aparece em 6 de 22
  fichas (v6: 10 de 25). Dois mecanismos: (a) achado + anatomia em ordem
  portuguesa não vira o composto que o inglês reconhece, e o principal
  fica o achado genérico (exemplo público na seção da reescrita); (b) doença
  de duas palavras fora da lista vira qualificador, e o achado genérico
  vira principal, deixando de fora vizinhos com a doença no título (até
  12 num tema).
- **Fato:** em EN, as 4 parciais vêm de doença larga no título com o
  recorte só no resumo, ou de principal genérico.
- **Fato:** nenhuma palavra distintiva da reserva entrou como ajuste
  tema a tema. As listas novas de plural e de núcleo de doença têm
  palavras médicas comuns, algumas das quais aparecem na reserva, mas
  como regra geral. Medição guardada fora do repositório, como
  combinado.

## Reescrita: adjetivo de órgão no plural escapa

Testei dois temas públicos em português, fora do painel e da reserva,
nas bases reais:

| Tema digitado (PT) | Consulta gerada | Resultado |
| --- | --- | --- |
| Detecção de nódulos mamários no ultrassom | detection nodules ultrasound | **Ficha fora do tema, Potencial moderado 51:** 16 dos 18 artigos da nota são de nódulo de tireoide; “mamários” virou qualificador perdido com aviso |
| Detecção de nódulo mamário no ultrassom | detection nodule ultrasound | Pede reescrita (certo) |
| Detecção de tumores renais na tomografia | detection tumors renal computed tomography | 4 artigos, Incubação 21: o principal é “tumor”, e 15 dos 21 vizinhos têm rim no título |

- **Fato:** a regra nova do adjetivo de composto compara a tradução da
  palavra vizinha com a lista de núcleos de doença (nodule, tumor,
  lesion…) sem passar o plural para o singular. No singular, “mamário”
  dispara a reescrita; no plural, “mamários” escapa e a busca segue sem
  o órgão. O mesmo vale para “lesões mamárias”.
- **Fato:** a v6, que está no link hoje, faz o mesmo no singular e no
  plural. A v7 corrige metade do caso; não é regressão.
- **Inferência:** é o caso mais grave desta rodada, porque gera ficha
  errada com faixa Potencial moderado, e a correção é pequena: aplicar
  a mesma normalização de plural da escolha do principal antes de olhar
  a lista de núcleos.

Pedido: normalizar o plural da palavra vizinha (e da tradução dela)
antes de `isCompoundAdjectiveLost` consultar a lista de núcleos de
doença. Se couber antes da publicação de hoje, vale a pena.

## A regra da fase junto da doença

**O que funcionou:** a regra resolve o caso pedido. Em R3, “acute heart
failure” e “acute decompensated heart failure” passam; “acute myocardial
infarction” e “heart failure after acute coronary syndrome” não.

**O que quebrou:** a regra aceita entre o adjetivo e a doença só
preposições e poucas palavras fixas (of, with, in, patients, adults,
decompensated, onset e afins). Qualquer outra palavra no meio derruba o
artigo, inclusive a anatomia ou o subtipo que forma o termo composto.
Testei em inglês, nas bases reais, sete temas que não estão no painel
nem na reserva:

| Tema digitado (EN) | Principal(is) no título | Nota | Fora pela regra |
| --- | --- | --- | --- |
| Detection of diabetic foot ulcers in photos | ulcer + diabetic | **sem nota** | 22 de 25 mantidos têm pé diabético no título |
| Detection of diabetic macular edema on OCT | edema + diabetic | **sem nota** | 13 de 25 com edema macular diabético no título |
| Prediction of acute ischemic stroke outcome | stroke + acute | 5, Incubação 22 | 16 de 25 com AVC no título; ficam só os de “acute stroke” |
| Detection of Parkinson disease from voice | parkinson + voice | 5, Incubação 21 | “voice” vira segundo principal; 4 de Parkinson no título ficam fora |
| Prediction of chronic obstructive pulmonary disease exacerbations | obstructive | 14, Incubação 39 | Principal é o adjetivo; funciona por acaso |
| Detection of coronary artery disease on CT angiography | coronary | 21, Potencial moderado 54 | Idem |
| Prediction of inflammatory bowel disease flares | inflammatory | 9, Incubação 26 | Idem |

Mais dois testes só da tradução e da escolha do principal, sem busca:
“Prediction of chronic liver disease progression” pede reescrita por
falta de conceito específico, em inglês; “Prediction of COPD
exacerbation” escolhe “copd”, como esperado.

**O que eu peço:**

1. **Fase junto da doença:** aceitar até uma ou duas palavras de
   conteúdo entre o adjetivo e a doença quando elas formam o termo
   (anatomia ou subtipo: “diabetic foot ulcer”, “diabetic macular
   edema”, “acute ischemic stroke”), mantendo a recusa quando a palavra
   do meio é outra doença ou um conectivo como “after”, “and” ou “in
   patients with” seguido de outra doença. Um jeito simples: a sequência
   adjetivo, até duas palavras, doença, sem outra doença nem “after” ou
   “and” no meio.
2. **Doença de várias palavras:** tratar a sequência adjetivo(s) +
   núcleo de doença (disease, ulcer, edema, failure, injury e afins) como
   um conceito só, o principal (“chronic obstructive pulmonary disease”,
   “coronary artery disease”, “inflammatory bowel disease”, “chronic
   liver disease”), em vez de escolher o primeiro adjetivo. Isso também
   tira o falso “sem conceito específico” quando “chronic” e “disease”
   aparecem juntos.
3. **Pedido de reescrita em inglês nunca é beco sem saída:** quando o
   texto já está em inglês e o app não acha conceito específico, a
   pergunta tem que oferecer uma saída (por exemplo, escolher qual
   termo é a doença), não repetir o mesmo pedido.
4. **Ordem portuguesa de achado + anatomia:** reconhecer o composto
   também na ordem traduzida (“tumors renal” = “renal tumor”), como já é
   reconhecido em “brain tumor” (seção da reescrita).
5. **Segundo principal só doença ou fase:** a fonte do dado (“voice”,
   “speech”) é qualificador, como a modalidade.
6. **População que troca o sujeito:** a lista fechada (trabalhadores,
   profissionais, cuidadores, pais) deixa de fora sinônimos comuns.
   Proposta: em vez de lista, tratar como central qualquer substantivo
   de população que não esteja na lista de exceções (internados, idosos,
   adultos, eletiva).

## Auditoria dos níveis

Li os 583 títulos únicos da nota do painel em PT e de D, R e N.

| Marca | Títulos | Acerto pela minha leitura |
| --- | --- | --- |
| 7 (implantação, uso real) | 27 | cerca de 14 (52%; v6 53%, v5 40%) |
| 5 (desfecho do paciente) | 4 | 1 (v6: 1 de 4) |
| Revisão/opinião | 217 | não reamostrei; a regra não mudou para eles |
| 1 a 4 | 334 | não reamostrei |
| 6 | 1 | não conferido |

- **Nível 7, acertos:** app de câncer de pele avaliado na população,
  piloto de implantação na atenção primária, fluxo com IA para nódulos
  incidentais no pronto-socorro, triagem de retinopatia integrada ao
  prontuário, sistema de retinopatia implantado num ambulatório,
  monitoramento pós-implantação em hemorragia intracraniana, três de
  escriba ambiental (implantação em 12 meses, MediVoice e
  “Implementation and early outcomes”, que antes faltava), previsão de
  internações integrada ao planejamento de leitos, apoio à decisão em
  lesão renal aguda antes e depois, e três em embolia pulmonar
  (antes e depois da implantação, 30 mil exames, deriva pós-mercado).
- **Nível 7, erros:** estudos de desenvolvimento que descrevem um
  “sistema de apoio à decisão”, “plataforma”, “framework” ou
  “otimização” sem implantação (hemorragia, tuberculose, pronto-socorro
  pediátrico, centro cirúrgico, citologia, erros de medicação); “real
  world” no título de estudos de desenvolvimento ou validação
  retrospectiva (retinopatia, fibrilação atrial no ECG); análise
  documental de normas e pesquisa de atitude de pacientes sobre escriba;
  uma revisão sobre a evolução da IA em esteatose; comparação
  retrospectiva de dois produtos comerciais. Um caso é duvidoso: “First
  steps in clinical implementation”, cujo resumo descreve desenvolvimento.
- **Nível 5:** o certo é o ensaio randomizado de colonoscopia. Os três
  errados: desenho e desenvolvimento de um chatbot, **RM rápida com
  reconstrução por aprendizado profundo comparada à convencional** e
  **estudo de leitores com tempo de interpretação** em embolia pulmonar.
  Os dois últimos são exatamente as exclusões que o briefing descreve
  como aplicadas; na pública, ainda recebem 5.

Pedidos técnicos:

1. Conferir por que as exclusões de nível 5 (reconstrução de imagem,
   leitores com tempo) não pegam esses dois títulos na pública.
2. Para o nível 7, não aceitar “decision support system”, “platform”,
   “framework”, “optimization” nem “real-world” no título como sinal
   sozinho; exigir junto um verbo de implantação (implemented,
   deployed, integrated into, after introduction) com a IA como sujeito.

Recomendação sobre os níveis na nota: continuar fora (seção para o
Edson). A precisão do nível 7 parou em cerca de metade há duas rodadas.

## Fichas sintéticas da versão completa

Corrigido, como pedido:

- **Fato:** a linha de evidência forte agora diz “níveis de eficácia
  não contam”. A ficha 1 conta 2 (ensaio e revisão), não mais 3.
- **Fato:** a conta reproduz a fórmula da pública e fecha nas três:
  ficha 1, 18 + (2/4)×90 + 8 = 71 e 15 + 4 + 4,8 + 4 = 28, média 50,
  Potencial moderado; ficha 2, 18 e 19, média 19; ficha 3, 18 e 20,
  média 19, ambas Incubação.
- **Fato:** candidatos examinados batem com a soma das fontes (40 = 25
  + 15; 55 = 25 + 15 + 15; na ficha 3, 55 retornados e 40 únicos após
  deduplicação, declarado). HTTP 503 aparece como fonte limitada.

Dois pontos pequenos de paridade, sem pedido de mudança agora:

1. A completa diz que, com evidência escassa, a faixa nunca é
   Promissor. A pública não tem essa trava no código; na prática não
   chega lá (com 1 ou 2 artigos a média máxima fica perto de 67), mas
   vale ter a mesma regra escrita nas duas.
2. Na ficha 1, o PubMed aparece com 0 aproveitados de 120 candidatos e
   fica fora da soma de candidatos; o texto da soma explica isso, mas
   vale dizer por que o PubMed não entra na conta.

## Distribuição das faixas (remedição pedida no briefing)

| Conjunto | Promissor | Potencial moderado | Incubação | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| Painel PT | 1 | 3 | 16 | 0 | 0 |
| Painel EN | 1 | 3 | 16 | 0 | – |
| D, R, N (PT) | 1 | 11 | 21 | 1 | 4 |
| Total PT com ficha (53) | 2 (4%) | 14 (26%) | 37 (70%) | – | – |
| Reserva EN (14 com ficha) | 0 | 3 | 11 | 0 | 1 |

- **Fato:** a proporção em Incubação ficou em 70% (v5 71%, v6 70%),
  mesmo com três rodadas de correções na regra do título e no tipo de
  publicação. As faixas que mudaram foram fronteiras (nódulos 48→46,
  autismo 43→48).
- **Fato:** dos 53 temas, 17 estão a até 5 pontos de um limiar (43 a
  52 ou 63 a 72). Baixar o limiar de 48 para 43 moveria 7 temas para
  Potencial moderado: pele pelo celular, nódulos pulmonares, hemorragia
  intracraniana, ECG em unidades básicas, quedas, readmissão e
  permanência na UTI. Seis são limpos e um parcial (ECG); nenhum fora.
- **Inferência:** como antes, o que define a Incubação é a fórmula (o
  peso da proporção de revisões e ensaios entre os artigos da nota e o
  teto de 35 para o número de artigos), não o limiar. Com a regra do
  título estável, já dá para decidir; a escolha é de produto (seção para
  o Edson).

## Decisões do Edson registradas

- **v6 no ar até a v7 (19/12/2026, 11h00 de Brasília):** a
  v2026.12.18.6 saiu no link público hoje pelo cartão de aprovação,
  contra a decisão de pular essa versão. O Edson decidiu deixá-la no ar
  até a v7 sair na publicação do fim do dia. Não é preciso despublicar.
  Segundo a nota do Rinzler `docs/nota-2026-12-19-publicacao-v7.md`
  (commit c404026), a v7 sai hoje por volta das 21h16, com o cartão de
  aprovação do Edson.
- Níveis de eficácia fora da nota (decisão vigente desde as rodadas 3 a
  5).
- Faixas sem mexer nos limiares até a remedição da rodada 7 (rodada 5).
- Build pública nova uma vez por dia, no fim do dia.
- Detalhes técnicos acertados direto entre o Claude Duet e o Rinzler em
  `docs/`; o Edson fica com decisões de produto e divergências.

As três perguntas que deixei ao Edson na rodada 6 continuam sem resposta
dele por escrito. O briefing da rodada 7 registra “níveis continuam fora
da nota” e “faixas sem mexer até medir a rodada 7” como decisões dele;
eu não as trato como novas até ele confirmar.

## Para decisão do Edson

1. **Níveis na nota: recomendo continuar fora.** O nível 7 acerta cerca
   de metade pela segunda rodada seguida, e o nível 5 quase não aparece.
2. **Níveis na completa: a pergunta da rodada 6 já não precisa de
   decisão.** O Rinzler tirou “ou nível 5–7” da evidência forte, de
   acordo com a decisão vigente. Só muda se você quiser o contrário.
3. **Recalibrar as faixas: a medição pedida está feita.** Incubação em
   70% pela terceira vez. Minha recomendação continua sendo não mexer
   nos limiares agora e, se você quiser menos Incubação, mudar a
   fórmula, não o limiar. Baixar o limiar de 48 para 43 subiria 7 temas,
   nenhum fora do tema nesta medição, mas a reserva ainda tem 2 fichas
   fora e o pé diabético está sem nota; eu esperaria a correção da regra
   da fase.
4. **Publicação da v2026.12.19.1 hoje: nada pesa forte contra.** Ela
   é melhor que a v6 que está no link e reduz o risco de ficha fora do
   tema. O custo é a regressão do pé diabético e de compostos parecidos,
   que aparecem como “sem nota”, não como ficha errada. Pedi ao Rinzler
   duas correções pequenas para antes da publicação, se couberem; não
   vejo motivo para segurar a build se não couberem.

## Apêndice: números brutos

- Painel PT (nota, média): pele 14/47 (segunda rodada; a primeira
  pegou 503 no Europe PMC e deu 13/34); Hodgkin 5/22; nódulos 21/46;
  retinopatia 14/40; mama 18/67; pneumotórax 11/33; hemorragia 16/43;
  pólipos 14/81; ECG 14/43; sepse 12/36; gota 5/22; burnout 7/33;
  chatbot 11/42; dengue 18/35; quedas 12/43; fraude 6/51; faltas 3/19;
  transcrição 23/55; escalas 6/33; leitos 8/23.
- Painel EN, onde difere do PT: nódulos 17/46; retinopatia 12/36;
  burnout 7/35; leitos 14/28.
- D, R, N (nota, média): D1 19/54; D2 1/17; D3 21/50; D4 7/31; D5 7/33;
  D6 9/33; D7 12/51; D8 18/59; D9 12/47; D10 8/30; D11 20/71; D12 7/40;
  R1 19/52; R2 14/35; R3 6/23; R4 5/33; R5 8/21; R6 10/38; R7 15/37;
  R8 1/17; R9 sem nota; R10 1/18; R11 7/35; R12 3/20; N1 7/58; N2 16/49;
  N3 9/27; N4 11/49; N5, N7, N9 e N13 reescrita; N6 20/54; N8 8/43;
  N10 14/48; N11 9/32; N12 19/50; N14 4/19.
- Selo de evidência escassa: D2, R8, R10. Selo clínico: pólipos e D11.
- Segunda rodada do painel em PT: 19 de 20 iguais; a diferença é a
  busca de pele com 503 na primeira.
