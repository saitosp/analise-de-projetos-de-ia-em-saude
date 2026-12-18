# Reavaliação das rodadas 3 e 4 de 18/12/2026 (build pública v2026.12.18.4)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-18-rodadas-3-4.md` (commit dc9c51a). Nenhum
arquivo do app foi alterado; este documento é o único arquivo deste
commit.

## Veredito

A rodada 4 aplicou as quatro decisões do Edson como foram escritas, e a
reserva nova continua cega. O ganho principal é de pureza: no painel em
português nenhuma ficha saiu fora do tema (na rodada 2 eram 3), fraude
em contas hospitalares tem 6 de 6 títulos sobre fraude e ocupação de
leitos tem 9 de 9 sobre leitos. Na reserva em inglês, 14 dos 15 temas
deram ficha limpa (linha de base: 6).

Três coisas pedem correção antes de chamar a rodada de estável:

1. **O pedido para reescrever em inglês dispara demais.** Em português,
   22 das 73 buscas terminaram pedindo reescrita. Pela minha leitura,
   cerca de metade era desnecessária: a preposição “após”, a palavra
   “transvaginal” (que já é inglês), adjetivos como “eletrônicos” e
   substantivos secundários como “abdome” e “internados” contaram como
   termo central perdido.
2. **Exigir todos os conceitos definidores no título derruba temas
   pertinentes.** Hodgkin fica sem nota, hemorragia intracraniana em
   português fica sem nota, gota conta 5 artigos quando há 22
   pertinentes, dengue 5 de 18, autismo em vídeos 2 de 29. Com a nota
   menor, 13 das 17 fichas do painel em português caem em Incubação.
3. **Os níveis de eficácia 5 e 7 saem em excesso.** O classificador
   olha palavras do resumo e não o desenho do estudo: revisões,
   artigos técnicos e até uma errata recebem “implementação” (nível 7)
   ou “desfecho do paciente” (nível 5). Os níveis estão fora da fórmula,
   como decidido, mas aparecem na ficha.

Um achado novo, que não depende das decisões: quando o Europe PMC
falha ou devolve menos de 3 artigos com o termo no título, o app junta
até cerca de 100 artigos das quatro fontes alternativas, e a faixa do
mesmo tema muda conforme as fontes que responderam.

## Como testei

- **Fato:** extraí o script de `app/public/index.html` (v2026.12.18.4)
  e chamei as funções do próprio app, sem alterar nada, no mesmo fluxo
  do envio do formulário (contexto Pesquisa, sem dados marcados). As
  buscas foram feitas nas bases reais (Europe PMC, ClinicalTrials.gov e,
  quando o app aciona, OpenAlex, Semantic Scholar, PubMed e Crossref).
- **Fato:** rodei três vezes, terminando às 10h53, 11h02 e 11h09
  (horário de Brasília) de 18/12/2026: painel de 20 temas em PT e EN,
  os 12 temas D, os 12 da reserva antiga (R), os 14 inéditos (N), a
  reserva nova em PT e EN e, para os inéditos que pediram reescrita, a
  minha reescrita em inglês.
- **Fato:** nas duas primeiras rodadas o Europe PMC respondeu HTTP 503
  em ondas, mesmo depois da nova tentativa que o app faz: 52 das 130
  buscas tiveram a fonte principal falhando. Na terceira rodada, o
  roteiro de teste repetiu a busca do tema (até 5 vezes, com 45 s de
  espera) quando o Europe PMC falhava, como uma pessoa faria clicando de
  novo. Todas as buscas da terceira rodada tiveram o Europe PMC
  respondendo; as tabelas abaixo usam essa rodada para o painel e a
  reserva, e a primeira para D, R e N, que não tiveram falha.
- **Fato:** os temas D, R e N com o Europe PMC respondendo deram
  exatamente o mesmo resultado nas rodadas 1 e 2.
- **Limite:** não sei se os 503 vieram do EBI ou do caminho de rede
  deste ambiente: chamadas diretas à mesma URL quase sempre davam 200.
- **Limite:** classifiquei limpo, parcial ou fora lendo os títulos da
  nota, com uma contagem automática dos títulos que têm o conceito do
  problema. É leitura minha.
- **Limite:** testei o motor, não a interface. Não tenho acesso à
  versão completa.

Critério: **limpo** quando quase todos os títulos da nota tratam do
problema digitado; **parcial** quando parte trata do problema e parte
do campo vizinho; **fora** quando a ficha é, na prática, sobre outro
assunto. **Sem nota** é o painel novo sem faixa (nenhum título com o
termo); **reescrita** é o pedido para escrever o problema em inglês.

## As quatro decisões do Edson no código

| # | Decisão | Situação | Evidência |
| --- | --- | --- | --- |
| 1 | Classificar artigos pelos 7 níveis de eficácia | Implementada, classificação imprecisa | **Fato:** nível em cada referência, distribuição na ficha, fora da fórmula. **Fato:** na rodada 1, 89 atribuições de nível 7 e 51 de nível 5. Dos cerca de 80 títulos únicos com nível 7, só 16 a 18 descrevem implantação ou uso no mundo real (escribas em uso, triagem de tuberculose na comunidade, nódulo pulmonar no mundo real); os demais são revisões, artigos de arquitetura, um pôster sobre ética e uma errata. Dos 51 de nível 5, quase nenhum mede desfecho de paciente |
| 2 | Pedir o problema em inglês quando o termo central se perde | Implementada, sensível demais | **Fato:** sem busca e sem ficha, campo em inglês já preenchido com o que foi traduzido, episódio registrado. **Fato:** dispara para qualquer palavra de 4 letras ou mais que o glossário não conhece (seção abaixo) |
| 3 | Reserva nova fora do repositório | Cumprida | **Fato:** nenhuma palavra distintiva dos 15 temas da reserva aparece no código novo que não estivesse na v2026.12.18.2. Dos 14 inéditos, a única palavra nova no código é “forecast”, um qualificador genérico. A afirmação do briefing se confirma |
| 4 | Nota só com artigos com o termo do problema no título; campo vizinho à parte | Implementada exatamente | **Fato:** evidência, maturidade, faixa, selo de escassa, níveis e selo clínico calculados só com a nota; lista do campo vizinho com abertura registrada; painel “sem nota” sem faixa. **Fato:** a regra atual exige todos os conceitos definidores no título, o que gera os falsos negativos da pergunta 1 |

## Painel de 20 temas (terceira rodada, Europe PMC respondendo)

Formato: nota (títulos pertinentes pela minha contagem), faixa e média.

| Tema | PT | EN | Leitura |
| --- | --- | --- | --- |
| Câncer de pele pelo celular | 14 (14), Incubação 47 | igual | Limpo |
| Carga tumoral PET/CT no Hodgkin | sem nota | sem nota | **Falso negativo:** exige “Hodgkin” e “medição” no título |
| Nódulos pulmonares na TC | 21 (19), Potencial moderado 48 | 17 (17), Incubação 46 | Limpo. **Troca de faixa PT/EN** na fronteira (48 contra 46) |
| Retinopatia diabética | 10 (10), Incubação 26 | 5 (5), Incubação 24 | Limpo, mas pequeno: exige retinopatia, diabética, fundo e fotografia |
| Câncer de mama na mamografia | 18 (18), Potencial moderado 67 | igual | Limpo |
| Pneumotórax na radiografia | 11 (11), Incubação 33 | igual | Limpo |
| Hemorragia intracraniana na TC | sem nota | 7 (7), Incubação 32 | **Falso negativo em PT:** “crânio” virou “skull” e passou a ser exigido no título. **Troca PT/EN** |
| Pólipos na colonoscopia | 14 (14), Promissor 75 | igual | Limpo |
| ECG em unidades básicas | reescrita (“básicas”) | 14 (3), Incubação 32 | PT: pedido legítimo, mas falta “unidades básicas de saúde” no glossário. EN: **fora**, ECG com IA em geral. **Troca PT/EN** |
| Sepse neonatal | 12 (9), Incubação 30 | igual | Parcial: entram artigos de UTI pediátrica |
| Gota com ácido úrico alto | 5 (5), Incubação 22 | 3 (3), Incubação 19 | Limpo, mas pequeno (22 pertinentes com a regra mais solta) |
| Burnout em profissionais | 4 (4), Incubação 21 | 5 (5), Incubação 22 | Limpo |
| Chatbot para gestantes | 11 (7), Incubação 42 | igual | Parcial |
| Surtos de dengue | 5 (5), Incubação 21 | igual | Limpo, mas pequeno (18 pertinentes com a regra mais solta) |
| Quedas em idosos com sensores | 12 (12), Incubação 38 | igual | Limpo |
| Fraude em contas hospitalares | 6 (6), Incubação 42 | igual | Limpo |
| Faltas a consultas | 3 (3), Incubação 19 | igual | Limpo |
| Transcrição de consultas | 23 (23), Potencial moderado 55 | igual | Limpo |
| Escalas de enfermagem | 6 (6), Incubação 33 | igual | Limpo |
| Ocupação de leitos | 9 (9), Incubação 23 | 5 (5), Incubação 21 | Limpo |

Resumo em PT: 15 limpos, 2 parciais, 0 fora, 2 sem nota (falsos
negativos), 1 reescrita. Em EN: 16 limpos, 2 parciais, 1 fora, 1 sem
nota. Na rodada 2 (PT) eram 6 limpos, 11 parciais e 3 fora.

## Temas D, reserva antiga (R) e inéditos (N)

Primeira rodada, Europe PMC respondendo.

| Tema | Resultado | Leitura |
| --- | --- | --- |
| D1 Lesão renal aguda em internados | reescrita (“internados”) | **Falso:** o termo composto agora traduz, mas o cenário bloqueia |
| D2 Glosas de operadoras | 2 (2), Incubação 18, escassa | Limpo; selo correto |
| D3 Tuberculose na radiografia | 21 (21), Potencial moderado 50 | Limpo |
| D4 Violência doméstica em prontuários | reescrita (“eletrônicos”) | **Falso:** adjetivo |
| D5 Demanda no pronto-socorro | 7 (7), Incubação 33 | Limpo (na rodada 2 era fora) |
| D6 Agenda do centro cirúrgico | 2 (2), Incubação 19, escassa | Limpo |
| D7 Colo do útero na citologia | 5 (5), Incubação 35 | Limpo, mas pequeno (19 pertinentes com a regra mais solta) |
| D8 Retinopatia da prematuridade | 17 (16), Potencial moderado 49 | Limpo |
| D9 Readmissão em 30 dias | 12 (12), Incubação 41 | Limpo |
| D10 Arritmias pelo relógio | 8 (4), Incubação 30 | Parcial |
| D11 Fraturas na radiografia | 20 (20), Promissor 71, selo clínico | Limpo |
| D12 Hipoglicemia no DM1 | 10 (10), Incubação 32 | Limpo |
| R1 Próstata clinicamente significativo | 19, Potencial moderado 52 | Parcial: próstata na RM em geral; “significativo” não está nos títulos |
| R2 Pneumonia infantil | 9 (9), Incubação 25 | Limpo |
| R3 Insuficiência cardíaca aguda | 5 (5), Incubação 21 | Limpo |
| R4 Cancelamento de cirurgias | 2 (2), Incubação 18, escassa | Limpo; selo correto |
| R5 Extração de diagnósticos | 8 (4), Incubação 21 | Parcial: extração de laudos de radiologia e patologia |
| R6 Fibrilação atrial no ECG | 10 (10), Incubação 38 | Limpo |
| R7 Tumores cerebrais na RM | 19 (4 de segmentação), Potencial moderado 50 | Parcial: tumor cerebral, quase tudo classificação |
| R8 Hanseníase | 2 (2), escassa | Limpo |
| R9 Pé diabético | 15 (15), Incubação 44 | Limpo |
| R10 Dor lombar pela voz | 1 (1), escassa | Limpo |
| R11 Colorretal em jovens | 3 (3), Incubação 22 | Limpo |
| R12 AVC na FA | 3 (3), Incubação 20 | Limpo |
| N1 Endometriose no US transvaginal | reescrita (“transvaginal”) | **Falso:** a palavra já é inglês |
| N2 Displasia do quadril no recém-nascido | reescrita | Legítimo: termo composto ausente |
| N3 Apendicite na TC de abdome | reescrita (“abdome”) | **Falso:** substantivo secundário |
| N4 Delirium após cirurgia | reescrita (“após”) | **Falso:** preposição |
| N5 Idade óssea | reescrita (“idade”) | Legítimo: na rodada 2 deu ficha fora |
| N6 Embolia na angiotomografia | reescrita (“angiotomografia”) | **Falso:** modalidade; na rodada 2 era limpo |
| N7 Parada cardíaca na enfermaria | reescrita | Legítimo: na rodada 2 deu ficha fora |
| N8 Permanência na UTI | 8 (7), Incubação 43 | Limpo |
| N9 Sangramento na cápsula | reescrita | Legítimo: na rodada 2 deu ficha fora |
| N10 Autismo em vídeos | 2 (2), escassa | **Falso negativo:** exige “vídeos” e “crianças” no título (29 pertinentes com a regra mais solta) |
| N11 Resposta à neoadjuvante na RM | reescrita (“neoadjuvante”) | Legítimo, falta no glossário |
| N12 Esteatose no US | 4 (4), Incubação 39 | Limpo |
| N13 Consumo de medicamentos | reescrita (“consumo”) | Legítimo: na rodada 2 deu ficha fora |
| N14 Erros de prescrição | 1 (1), escassa | Limpo; selo correto |

Os quatro inéditos que na rodada 2 deram ficha fora do tema agora param
e pedem reescrita, que era o objetivo da decisão 2. Com a minha
reescrita em inglês, 9 dos 10 deram ficha (7 em Incubação e 2 em
Potencial moderado) e 1 ficou sem nota; os títulos da nota tratam do
problema em todos, com uma exceção em parada cardíaca (15 de 16).

## Reserva nova (cega)

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita | Sem busca |
| --- | --- | --- | --- | --- | --- | --- |
| PT, linha de base v2026.12.18.2 | 3 | 5 | 6 | – | – | 1 |
| PT, v2026.12.18.4 | 4 | 0 | 0 | 2 | 9 | – |
| EN, linha de base v2026.12.18.2 | 6 | 7 | 2 | – | – | – |
| EN, v2026.12.18.4 | 14 | 0 | 0 | 1 | – | – |

- **Fato:** nenhuma ficha fora do tema em nenhuma das duas línguas.
  Várias fichas limpas são pequenas (nota de 1 a 6 artigos em 6 dos 14
  temas em EN).
- **Fato:** dos 9 pedidos de reescrita em PT, pela minha leitura uns 5
  são perdas reais do termo central (termos compostos que faltam no
  glossário, e um caso em que um termo composto foi traduzido pela
  metade e trocou a modalidade do exame, que o pedido pegou a tempo) e
  uns 4 são falsos (um adjetivo igual ao inglês não reconhecido, outros
  adjetivos e um substantivo secundário).
- **Fato:** os 2 “sem nota” em PT vêm da regra de todos os definidores
  no título: num deles, um qualificador (“suspeito”) virou definidor;
  no outro, uma palavra genérica de lesão foi exigida junto com a
  doença.

## Respostas às quatro perguntas do Rinzler

### 1. Definidor no título: todos ou só o conceito principal?

Afrouxar, mas com critério. Simulei as duas regras sobre os mesmos
artigos mantidos (contagem de títulos pertinentes pela minha leitura):

| Tema | Todos os definidores | Qualquer definidor |
| --- | --- | --- |
| Hodgkin | 0 | 4 (3 pertinentes) |
| Gota | 5 (5) | 22 (22) |
| Dengue | 5 (5) | 18 (18) |
| Colo do útero (D7) | 5 (5) | 21 (19) |
| Autismo em vídeos (N10) | 2 (2) | 30 (29) |
| Um tema da reserva | 10 (10) | 24 (23) |
| Outro tema da reserva | 3 (3) | 16 (12) |
| AVC na FA (R12) | 3 (3) | 21 (3) |
| Insuficiência cardíaca aguda (R3) | 5 (5) | 46 (17) |
| Pneumonia infantil (R2) | 9 (9) | 19 (9) |
| Colorretal em jovens (R11) | 3 (3) | 19 (7) |
| Hipoglicemia (D12) | 10 (10) | 34 (19) |
| Burnout | 4 (4) | 32 (17) |

“Qualquer definidor” devolve os falsos negativos, mas traz de volta a
diluição em metade dos temas. A regra que eu proponho, e que cabe na
decisão 4 (“termo do problema no título”):

- **No título:** o conceito principal, que é a doença ou o problema
  (Hodgkin, gota, dengue, autismo, câncer de colo do útero), com seus
  sinônimos.
- **No título ou no resumo:** os demais conceitos definidores, quando
  são medida, modalidade, população, cenário ou qualificador (medição,
  vídeos, crianças, clima, citologia, fundo de olho, crônico,
  progressão, suspeito).
- **Os dois no título** quando o tema é definido por duas doenças ou por
  doença mais fase (AVC na FA, insuficiência cardíaca aguda), porque é
  aí que a regra solta trouxe lixo.

Mamografia não precisa mudar: tem 18 de 18 na nota.

### 2. Os níveis mudam alguma faixa se entrarem na fórmula?

Mudam, e com o classificador atual mudariam pelos motivos errados.
Simulei um bônus de peso p sobre a fração da nota com nível 3 ou mais,
em 62 fichas (painel da terceira rodada e D, R, N da primeira):

| Peso | Fichas que mudam de faixa |
| --- | --- |
| 5 | 4 |
| 10 | 5 |
| 20 | 9 |

Com peso 20, fraude em contas hospitalares iria de 42 para 49 e
mudaria de faixa por causa de duas revisões sistemáticas marcadas como
nível 7. Minha recomendação é não pôr os níveis na fórmula agora.
Antes, o classificador precisa: exigir sinal de desenho para os níveis
5 e 7 (ensaio randomizado com desfecho clínico; estudo de implantação
ou de uso no mundo real com dados do serviço), tratar revisões à parte
(ou herdar o nível dos estudos que revisam, ou ficar sem nível) e não
inferir nível de uma palavra solta do resumo. Depois de uma auditoria
de 50 títulos com esse classificador, a decisão de produto é do Edson
(seção final).

### 3. A paridade PT/EN voltou?

No painel, 17 de 20 temas têm a mesma categoria nas duas línguas
(rodada 2: 16; rodada 1: 19). As três trocas têm causas conhecidas:
nódulos pulmonares está na fronteira de faixa (48 contra 46);
hemorragia intracraniana fica sem nota em PT porque “crânio” virou
definidor; ECG em unidades básicas pede reescrita em PT e sai fora em
EN. Na reserva, a paridade de pureza é alta (nenhuma ficha fora nas
duas línguas), mas a paridade de resultado não: em PT, 9 dos 15 temas
param pedindo reescrita, e em EN nenhum para.

### 4. A nota só com título resolve fraude, leitos e ECG?

Fraude e leitos, sim: 6 de 6 e 9 de 9 títulos sobre o problema. ECG na
atenção primária, não: em EN, a nota tem 14 artigos e só 3 tratam de
atenção primária, porque “primary care” está na lista de conceitos que
não definem o título e sobra só “ECG”. Não verifiquei os resumos, mas o
cenário não está segurando o recorte. O mesmo mecanismo deixa artigos
de UTI pediátrica na sepse neonatal (9 de 12) e vestíveis em geral nas
arritmias pelo relógio (4 de 8). Proposta: um conceito de cenário ou
população excluído do título continua exigido no resumo, e conta como
definidor quando o tema é justamente o cenário (ECG em unidades
básicas).

## O pedido de reescrita, em detalhe

Em português, 22 das 73 buscas (painel, D, R, N e reserva) pararam
pedindo reescrita. Pela minha leitura, 12 são perdas reais do termo
central e 10 são falsas. Os tipos de falha falsa:

- **Preposição contada como termo:** “após”.
- **Palavra que já é inglês não reconhecida:** “transvaginal” e um
  adjetivo da reserva.
- **Adjetivo ou substantivo secundário:** “eletrônicos”, “abdome”,
  “internados”, “angiotomografia” e três casos da reserva.

Sugestões técnicas, sem tocar na decisão do Edson: uma lista de
palavras que nunca são centrais (preposições, artigos, advérbios,
adjetivos de cenário); aceitar sem tradução palavras que já existem em
inglês médico; tratar a modalidade e o cenário como qualificadores,
que podem se perder com aviso sem bloquear a busca; e incluir no
glossário os termos compostos que causaram perdas reais, sem usar os
temas da reserva para isso.

## Dependência das fontes

- **Fato:** entre as rodadas 1 e 2, só 46 das 78 buscas deram o mesmo
  resultado. Todas as mudanças aconteceram onde o Europe PMC falhou;
  onde ele respondeu, o resultado foi idêntico.
- **Fato:** quando o app usa as fontes alternativas, junta o Europe PMC
  e as outras quatro e mantém até 59 artigos (retinopatia diabética em
  PT), contra 25 quando só o Europe PMC responde. A nota chegou a 54 num
  tema.
- **Exemplos:** pneumotórax em PT ficou em Incubação 40 numa rodada e
  Potencial moderado 49 na outra; mamografia em EN, 67 e 58; faltas a
  consultas, 19 e 41.
- **Recomendação técnica:** limitar o conjunto das fontes alternativas
  ao mesmo tamanho do Europe PMC (por exemplo, 25, ordenados pelo termo
  no título), ou usar as alternativas só para completar até esse
  limite. Também ajudaria mostrar na ficha quais fontes responderam.

## Itens da rodada 3

- **Fato:** “lesão renal aguda” agora traduz como termo composto, mas o
  tema D1 parou em “internados”; violência doméstica (D4) parou em
  “eletrônicos”. Não consegui medir esses dois em PT.
- **Fato:** demanda no pronto-socorro (D5) passou de fora para limpo
  (7 de 7).
- **Fato:** extração de diagnósticos (R5) melhorou de fora para parcial
  (4 de 8 sobre evoluções clínicas).
- **Fato:** o aviso de busca incompleta persistente e o selo de
  escassa estão no código; o selo disparou nos temas certos (glosas,
  centro cirúrgico, cancelamento, hanseníase, dor lombar, erros de
  prescrição).

## Recomendações, em ordem

1. **Corrigir os falsos pedidos de reescrita** (seção acima). É a
   mudança mais visível para quem digita em português.
2. **Afrouxar o definidor no título para o conceito do problema**, com
   os demais no título ou no resumo (pergunta 1).
3. **Manter o cenário exigido no resumo** quando ele sai do título
   (pergunta 4).
4. **Limitar o conjunto das fontes alternativas** para que a faixa não
   dependa de quem respondeu.
5. **Corrigir o classificador de níveis** antes de qualquer uso na
   fórmula, e, até lá, considerar esconder o rótulo de nível em
   revisões (pergunta 2).
6. **Remedir as faixas depois dos itens 2 e 4.** Hoje 13 das 17 fichas
   do painel em PT ficam em Incubação; parte disso deve mudar quando a
   nota parar de perder artigos pertinentes.

## Decisões do Edson registradas nesta rodada

- **Publicação de builds:** o Edson combinou com o Rinzler publicar
  builds novas uma vez por dia, no fim do dia. Sobre a build de hoje,
  minha medição não mostra nada que a deixe pior que a v2026.12.18.2 em
  pureza: ela erra para o lado de não montar ficha, não para o lado de
  montar ficha errada. Os dois defeitos que uma pessoa vai notar são o
  pedido de reescrita em palavras como “após” e os rótulos de nível 5 e
  7 em revisões; se der tempo de corrigir antes do fim do dia, melhor.
- **Fichas sintéticas da versão completa:** o Edson aprovou que o
  Rinzler crie a função para exportar fichas sintéticas da versão
  completa (temas inventados, nenhum dado de cliente, salvas no
  repositório), para que eu possa conferir NICE e Cochrane.

## Para decisão do Edson

- **Níveis de eficácia na fórmula.** Minha recomendação é não incluir
  agora: com o classificador atual, os níveis mudariam faixas por
  revisões marcadas como implantação. Proponho voltar à pergunta depois
  da correção do classificador e de uma auditoria.
- **Se as faixas devem ser recalibradas para a nota menor.** Com a nota
  só com o termo no título, a maioria das fichas cai em Incubação. Eu
  sugiro esperar a regra mais solta do definidor e o limite das fontes
  alternativas, medir de novo e só então decidir.

## Apêndice: temas usados

- **Painel (20), D (12), reserva antiga (12) e inéditos (14):** os
  mesmos da reavaliação da rodada 2
  (`docs/reavaliacao-claude-duet-2026-12-18-rodada-2.md`), digitados
  da mesma forma.
- **Reescritas em inglês dos inéditos:** escritas por mim, uma por tema
  que pediu reescrita, com o problema e a modalidade (por exemplo,
  “Delirium prediction in older adults after surgery”).
- **Reserva nova (15):** fora do repositório, com o Claude Duet.
