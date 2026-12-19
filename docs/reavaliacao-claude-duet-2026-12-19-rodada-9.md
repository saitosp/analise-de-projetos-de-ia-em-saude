# Reavaliação da rodada 9 de 19/12/2026 (build pública v2026.12.19.3)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-19-rodada-9.md` (commit d646e20) e confere os
pedidos de `docs/reavaliacao-claude-duet-2026-12-19-rodada-8.md`.
Nenhum arquivo do app foi alterado; este documento é o único arquivo
deste commit.

## Veredito

A rodada 9 resolve os três pontos abertos da rodada 8:

- **Doença de várias palavras em ordem portuguesa:** “doença arterial
  coronariana” passa de sem ficha para 7 artigos, os mesmos 7 do tema
  em inglês. “Crises” e “surtos” da doença inflamatória intestinal
  passam de sem ficha para 10, todos de DII. “Exacerbações da DPOC” não
  pede mais reescrita e dá 22 artigos, igual ao inglês.
- **Tumores renais:** de 3 para 13 artigos, todos de massa ou carcinoma
  renal. Os sinônimos novos não trouxeram carcinoma de outro órgão.
  “Carcinoma de células renais” (13) e “doença arterial periférica” (14)
  ficam limpos.
- **Nível 7:** de cerca de 55% para cerca de 68% de acerto.
- **Sem regressão no painel:** os 20 temas em PT e EN e os 34 de D, R e
  N têm nota, média e faixa idênticas às da v8. A reserva em PT está
  igual à v8, tema a tema.

O que falha, e duas falhas são novas desta rodada:

1. **Nova: a fronteira do composto só aceita adjetivo.** Doença ou lesão
   nomeada por substantivo + núcleo perde o composto. “Spinal cord
   injury” tinha o composto como principal na v8; na v9 o principal é
   só “injury”. Na reserva em inglês, um tema caiu de limpo (Potencial
   moderado 48) para parcial (Incubação 39), com 3 artigos de outras
   lesões na nota.
2. **Nova: o composto absorve a palavra da modalidade.** Com “na
   tomografia computadorizada” ou “na ressonância magnética” depois da
   doença, o composto vira “pulmonary computed disease”, “arterial
   coronary computed disease” ou “computed carcinoma”. Na coronária o
   resultado não mudou, mas a ficha mostra esse rótulo como conceito
   exigido. Na doença pulmonar intersticial, a nota passou de 10 de 12
   artigos no tema (v8) para 6 de 12: entram DPOC e complicações
   pulmonares de cirurgia.
3. **Adjetivo central fora do glossário ainda vira qualificador
   perdido.** O conserto de “periférica” não generaliza: “intersticial”
   cai como qualificador perdido e a busca segue com “pulmonary
   disease”.
4. **Nível 7:** ainda erra em 4 de 19 títulos, um deles o caso de MLOps
   que o briefing diz excluir.

**Para a publicação de hoje:** nada pesa contra a v2026.12.19.3. É
melhor que a v2026.12.19.2 nos casos que importavam e não piora o
painel. As duas falhas novas não criam ficha fora do tema: uma ficha
parcial na reserva em inglês e uma nota mais misturada num caso
público. Dá para consertar na rodada seguinte.

**Fórmula proposta:** medi, e não recomendo aplicar como está (seção
própria). Baixa a Incubação de 70% para 50%, mas o bônus novo mede
volume, não qualidade, e três dos temas que sobem são parciais.

## Como testei

- **Fato:** extraí o script de `app/public/index.html`
  (pública v2026.12.19.3, núcleo v2026.12.19.9) e chamei as funções do
  próprio app, sem alterar nada, no fluxo do envio do formulário
  (`resolveQuery`, `searchAllPapers`, `filterRelevant`,
  `splitPapersByTitle`, `levelDistribution`, `isStrongEvidence` e a
  mesma fórmula de evidência, maturidade e média). Contexto Pesquisa,
  sem dados marcados. Calculei a fórmula proposta sobre as mesmas notas.
- **Fato:** buscas nas bases reais (Europe PMC e ClinicalTrials.gov
  sempre; OpenAlex, Semantic Scholar, PubMed e Crossref quando o app
  aciona) em 19/12/2026, entre 16h45 e 17h10 de Brasília: painel de 20
  temas em PT e EN, 12 temas D, 12 R, 14 N, a reserva em PT e EN, 14
  temas públicos em PT e EN (os casos da rodada 8) e 5 casos novos em
  PT e EN, com a v8 rodada nos mesmos casos para comparar. O Semantic
  Scholar respondeu HTTP 429 em algumas buscas; o Europe PMC não
  falhou.
- **Fato:** o painel inteiro bateu com a v8 número a número, o que
  serve como segunda medição da estabilidade das bases.
- **Limite:** limpo, parcial ou fora é leitura minha dos títulos da
  nota, com o mesmo critério das rodadas anteriores.
- **Limite:** não disparei a mensagem nova de filtro zerado: nenhum dos
  casos testados zerou. Não tenho acesso à versão completa; as fichas
  sintéticas eu li como documento.

## Pedidos da rodada 8

| Pedido | Situação | Evidência |
| --- | --- | --- |
| 1. Fronteira do composto sem palavra de curso | Funciona, com efeito colateral | **Fato:** “crises/surtos da DII” viram “flares” + “inflammatory bowel disease”. Mas o composto deixou de aceitar substantivo antes do núcleo (falha 1) |
| 2. Composto casado sem ordem, arterial = artery | Funciona | **Fato:** doença arterial coronariana 7 artigos em PT, os mesmos 7 do EN; todos de doença arterial coronariana |
| 3. Carcinoma específico e adjetivo final | Funciona nos exemplos; não generaliza | **Fato:** “renal cell carcinoma” e “arterial peripheral disease” certos. “Intersticial” ainda cai como qualificador perdido (falha 3) |
| 4. Mensagem honesta com filtro zerado | Não verificado ao vivo | Nenhum caso testado zerou |
| 5. Curso/desfecho como qualificador | Funciona | **Fato:** exacerbações da DPOC 22, Potencial moderado 58, igual ao EN; DII com “flares”, nunca “outbreaks” |
| 6. Achado + anatomia com kidney/mass | Funciona | **Fato:** tumores renais 13 (v8: 3); 12 de 13 de massa ou carcinoma renal, 1 de segmentação do rim. Nenhum carcinoma de outro órgão |
| 7. Nível 7 apertado | Melhorou | **Fato:** 19 marcados, 13 certos (68%; v8 55%) |
| Nível 5 raro e certo | Funciona | **Fato:** 1 título, o mesmo ensaio randomizado da v8 |

## Painel de 20 temas e temas D, R e N

- **Fato:** os 20 temas em PT e EN e os 34 temas de D, R e N com ficha
  têm nota, média e faixa idênticas às da v8. N5, N7, N9 e N13 seguem
  pedindo reescrita, como antes. Paridade PT/EN: 20 de 20.
- Resumo de leitura igual ao da v8: 26 limpos, 1 aceitável, 7 parciais,
  nenhum sem nota, nenhum fora, 4 pedidos de reescrita legítimos.

## Os casos da rodada 8, nas bases reais

| Tema | PT v9 (v8) | EN v9 | Leitura |
| --- | --- | --- | --- |
| Nódulos mamários no ultrassom | pede reescrita (igual) | 12, Incubação 31 | Certo |
| Lesões mamárias na RM | pede reescrita (igual) | 13, Incubação 40 | Certo |
| Úlceras de pé diabético em fotos | 15, Incubação 44 (igual) | igual | Limpo |
| Edema macular diabético na OCT | 10, Incubação 30 (igual) | igual | Limpo |
| Desfecho no AVC isquêmico agudo | 10, Incubação 47 (igual) | igual | Limpo |
| Doença de Parkinson pela voz | 9, Incubação 25 (igual) | igual | Limpo |
| Exacerbações da DPOC | **22, Potencial moderado 58** (reescrita) | 22, 58 | Limpo para DPOC; exacerbação no título em 8 de 22, porque é qualificador exibido, como a regra diz |
| Doença arterial coronariana na angiotomografia | **7, Incubação 37** (sem ficha) | 7, 37 | Limpo. 18 vizinhos de angiotomografia coronária sem “artery disease” no título |
| Crises da doença inflamatória intestinal | **10, Incubação 27** (sem ficha) | 10, 27 | Limpo para DII; “flare” no título em 1 |
| Surtos da doença inflamatória intestinal | **10, Incubação 27** | 10, 27 | Igual a “crises”: “surtos” vira “flares” |
| Progressão da doença hepática crônica | 10, Incubação 30 (igual) | igual | Parcial, como na v8 |
| Tumores renais na tomografia | **13, Incubação 31** (3, 20) | 13, 39 | Limpo |
| Carcinoma de células renais na TC | 13, Incubação 36 | 13, 36 | Limpo |
| Doença arterial periférica | 14, Potencial moderado 53 | 14, 53 | Limpo |

## Falhas novas

### Substantivo antes do núcleo perde o composto

- **Fato:** só na tradução, sem busca, comparando v8 e v9: “spinal cord
  injury MRI” tinha o principal “spinal cord injury” na v8; na v9 os
  conceitos são “spinal”, “cord” e “injury”, e o principal é “injury”.
  “Traumatic brain injury”, “acute kidney injury” e “heart failure”
  continuam certos, porque o que vem antes do núcleo é adjetivo ou está
  no glossário.
- **Fato:** na reserva em inglês, um tema do mesmo tipo (substantivo +
  núcleo de lesão) perdeu o composto: de 18 artigos, limpo, Potencial
  moderado 48, para 14 artigos com 3 de outras lesões (cerebral, renal
  aguda, medular), Incubação 39.
- **Inferência:** vem do item 1 do briefing (“nunca absorve palavra
  anterior que não seja adjetivo”). A regra queria barrar palavras de
  curso e de tarefa, mas barrou também o substantivo que faz parte do
  nome da doença.
- Pedido: barrar só as palavras de curso, desfecho e tarefa (lista
  fechada: crise, surto, flare, exacerbation, relapse, progression,
  prediction, detection…) e manter o substantivo que vinha no composto
  da v8.

### O composto absorve a palavra da modalidade

- **Fato:** “Doença arterial coronariana na tomografia computadorizada”
  monta o principal “arterial coronary computed disease”; “Doença
  pulmonar na tomografia computadorizada”, “pulmonary computed disease”;
  “Carcinoma na tomografia computadorizada”, “computed carcinoma”. Com
  “ressonância magnética”, “magnetic” entra do mesmo jeito (isso já
  acontecia na v8 com a coronária; “computed” é novo).
- **Fato:** nas buscas, a coronária com “tomografia computadorizada” ou
  “ressonância magnética” deu 7 artigos limpos, como o inglês (na v8,
  com ressonância, ficava sem ficha). O dano visível é o rótulo: a
  ficha mostra “arterial coronary computed disease” como conceito
  exigido.
- **Fato:** em “Doença pulmonar intersticial na tomografia
  computadorizada”, a nota tem 12 artigos nas duas versões, mas os de
  doença intersticial ou fibrose caem de 10 (v8) para 6 (v9); entram
  DPOC e complicações pulmonares após cirurgia. Em inglês, 15 de 15.
- Pedido: palavra que pertence à modalidade (computed, magnetic,
  resonance, tomography, optical, coherence) nunca entra no composto de
  doença.

### Adjetivo central fora do glossário

- **Fato:** “intersticial” vai para os qualificadores perdidos (com
  aviso) e a busca segue com “pulmonary disease”. O conserto de
  “periférica” resolveu esse caso, mas não o tipo de falha.
- Pedido: adjetivo que vem logo depois de “doença” e não está no
  glossário é parte do nome da doença; perder esse adjetivo deveria
  pedir reescrita, como já acontece com o termo central perdido.

## Reserva cega

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| PT, v2026.12.19.1 | 5 | 1 | 2 | 0 | 7 |
| PT, v2026.12.19.2 | 5 | 2 | 1 | 0 | 7 |
| PT, v2026.12.19.3 | 5 | 2 | 1 | 0 | 7 |
| EN, v2026.12.19.1 | 10 | 4 | 0 | 0 | 1 |
| EN, v2026.12.19.2 | 11 | 4 | 0 | 0 | 0 |
| EN, v2026.12.19.3 | 10 | 5 | 0 | 0 | 0 |

- **Fato (pergunta 1 do briefing):** a ficha fora em PT continua. É o
  mesmo termo composto traduzido por partes, com principal genérico;
  carcinoma específico e a fronteira nova não alcançam esse tipo.
- **Fato:** principal genérico ou anatomia em 5 de 23 fichas (v8: 4). O
  caso novo é o da falha 1, em EN.
- **Fato:** os 7 pedidos de reescrita em PT são legítimos e iguais aos
  da v8.
- **Fato:** nenhuma palavra distintiva da reserva entrou no código como
  ajuste tema a tema. Medição guardada fora do repositório.

## Auditoria dos níveis

Li os 600 títulos únicos da nota do painel em PT e de D, R e N.

| Marca | Títulos | Acerto pela minha leitura |
| --- | --- | --- |
| 7 | 19 | 13 (68%; v8 55%) |
| 5 | 1 | 1 |
| 6 | 1 | 1 (custo-efetividade da triagem) |

- **Acertos (13):** quatro de escriba ambiental, três de embolia
  pulmonar (antes e depois da implantação, 30 mil exames, monitoramento
  pós-comercialização), monitoramento pós-implantação em hemorragia
  intracraniana, fluxo de nódulos incidentais no pronto-socorro,
  desempenho real de triagem de retinopatia, apoio à decisão em melanoma
  na atenção primária (prospectivo), previsão de internações integrada
  aos leitos e apoio à decisão em lesão renal aguda.
- **Erros (4):** previsão de lotação com MLOps no pronto-socorro
  pediátrico (desenvolvimento; o briefing diz que MLOps genérico não
  conta), desenho e desenvolvimento de um chatbot para gestantes,
  comparação de modelos de permanência na UTI e um estudo de coorte
  sobre antibiótico em sepse neonatal que nem usa IA.
- **Duvidosos (2):** ferramenta online de risco de melanoma
  (“desenvolver e disponibilizar”) e triagem oportunista de Chagas pelo
  ECG com IA (estudo prospectivo de viabilidade).

Pedido técnico: “develop/design and deploy” no objetivo do estudo não é
implantação avaliada; e exigir que o resumo fale de IA ou modelo como o
objeto implantado.

Recomendação sobre os níveis na nota: continuar fora. Melhorou, mas um
em cada três ainda é duvidoso ou errado.

## Fichas sintéticas da versão completa (Ficha v10)

- **Fato:** a conta fecha nas três: ficha 1, 18 + (2/4)×90 + 8 = 71 e
  15 + 4 + 4,8 + 4 = 28, média 50, Potencial moderado; ficha 2, 18 e 19,
  média 19; ficha 3, 18 e 20, média 19.
- **Fato:** evidência forte só por revisão, meta-análise e ensaio
  randomizado, sem citar níveis; PubMed fora da soma explicado; trava de
  evidência escassa na ficha 2.

Nada a pedir nesta parte.

## Fórmula proposta, medida

Proposta do briefing, sem aplicar:
evidência' = mín(95, 30 + (fortes/nota)×45 + mín(15, 1,5×recentes)).

Uma correção de leitura antes dos números: o briefing chama o termo
atual mín(20, …) de “bônus de recentes”, mas no código ele é
mín(20, fortes×4), um bônus pela quantidade de revisões e ensaios. A
proposta troca esse bônus por um de recência.

| Conjunto | Atual (P / PM / I) | Proposta (P / PM / I) |
| --- | --- | --- |
| Painel PT + D, R, N (54) | 2 / 14 / 38 (70% I) | 1 / 26 / 27 (50% I) |
| Painel EN (20) | 1 / 3 / 16 | 1 / 10 / 9 |
| Reserva PT (8) | 0 / 1 / 7 | 0 / 3 / 5 |
| Reserva EN (15) | 0 / 3 / 12 | 0 / 5 / 10 |
| Casos públicos PT (12) | 0 / 2 / 10 | 0 / 4 / 8 |

- **Fato:** nos 54 temas em PT, 12 sobem de Incubação para Potencial
  moderado e 2 descem: o único Promissor de D (D11, 71 para 66) e
  fraude em contas (51 para 44, 3 revisões ou ensaios em 6 artigos).
- **Fato:** dos 12 que sobem, 3 são parciais (ECG em unidades básicas,
  chatbot para gestantes, tumores cerebrais na RM). Na reserva em EN,
  sobe a ficha que ficou parcial nesta rodada (39 para 49). Nenhuma
  ficha fora do tema sobe.
- **Fato:** 90% dos artigos da nota são dos últimos 3 anos (540 de 601),
  e 27 dos 54 temas batem o teto de 15 pontos de recência. Na prática, o
  bônus novo conta artigos, e o volume já entra na maturidade.
- **Fato:** os 18 temas sem nenhuma revisão ou ensaio saem do piso de 18
  e vão para 30 a 45; com 10 artigos ou mais, todos ficam em 45, iguais
  entre si.
- **Fato:** a ficha sintética 1 iria de evidência 71 para 59 e média 50
  para 44: de Potencial moderado para Incubação, apesar de 2 revisões ou
  ensaios em 4 artigos.
- **Inferência:** a proposta tira peso da qualidade (proporção e
  quantidade de revisões e ensaios) e põe em volume. O ruído com nota
  pequena (1 forte em 2 artigos vale +45) é real, mas dá para tratá-lo
  sem dar pontos por volume: por exemplo, suavizar a proporção com nota
  pequena (fortes / (nota + 4)) e manter o bônus por quantidade de
  fortes. Se o Rinzler quiser, mede-se essa variante na próxima rodada.

## Decisões do Edson registradas

- Faixas 68/48 e fórmula atual sem mudança (19/12/2026, 15h23, commit
  bb51baa); fórmula nova só depois de proposta medida pelo Claude Duet.
- Níveis de eficácia fora da nota e da evidência forte.
- Publicação uma vez por dia, no fim do dia, com o cartão do Edson; o
  briefing registra que o cartão desta noite publica a v2026.12.19.3.

## Para decisão do Edson

1. **Publicação da v2026.12.19.3 hoje: nada pesa contra.** É melhor que
   a v2026.12.19.2 e não piora o painel. As duas falhas novas são
   pequenas e não criam ficha fora do tema.
2. **Fórmula proposta: recomendo não aplicar como está.** Baixaria a
   Incubação de 70% para 50%, mas por volume de artigos recentes, não
   por qualidade, e faria subir 3 temas parciais e cair os dois temas
   com mais revisões e ensaios. Nada muda até você decidir; as faixas
   seguem como estão.
3. **Níveis na nota: recomendo continuar fora.** O nível 7 subiu para
   68% de acerto, ainda abaixo do que eu chamaria de confiável.

## Pedidos técnicos ao Rinzler

1. Fronteira do composto: barrar só palavras de curso, desfecho e
   tarefa, mantendo substantivo que faz parte do nome da doença
   (“spinal cord injury”).
2. Palavra da modalidade (computed, magnetic e afins) nunca entra no
   composto de doença.
3. Adjetivo logo depois de “doença” fora do glossário: pedir reescrita
   em vez de qualificador perdido.
4. Nível 7: “develop/design and deploy” no objetivo não conta; o objeto
   implantado tem de ser a IA ou o modelo.
5. Se quiser seguir com a fórmula, propor uma variante que trate o ruído
   da nota pequena sem bônus de volume; eu meço antes de voltar ao
   Edson.

## Apêndice: números brutos

- Painel PT, D, R e N: idênticos ao apêndice da reavaliação da rodada 8.
- Casos públicos (nota, média, PT): nódulos e lesões mamárias reescrita;
  pé diabético 15/44; edema macular 10/30; AVC agudo 10/47; Parkinson
  voz 9/25; exacerbações DPOC 22/58; coronária angiotomografia 7/37;
  crises e surtos DII 10/27; hepática crônica 10/30; tumores renais
  13/31; carcinoma de células renais 13/36; doença arterial periférica
  14/53.
- Casos novos (nota, média, PT v9; v8 entre parênteses): coronária na
  tomografia computadorizada 7/35 (sem ficha); coronária na ressonância
  magnética 7/35 (sem ficha); intersticial na tomografia computadorizada
  12/34, 6 no tema (12/30, 10 no tema); lesão da medula espinhal na
  ressonância 8/24 (igual); doença arterial periférica no ultrassom
  5/20 (6/41).
- Fórmula proposta, temas que mudam de faixa em PT (média atual →
  proposta): P1 47→53, P3 46→59, P4 40→54, P7 43→50, P9 43→49,
  P13 42→48, P14 35→48, P15 43→49, D9 47→49, R6 38→51, R7 37→51,
  R9 44→54; descem P16 51→44 e D11 71→66.
