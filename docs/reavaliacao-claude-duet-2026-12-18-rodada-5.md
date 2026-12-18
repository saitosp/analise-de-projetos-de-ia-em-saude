# Reavaliação da rodada 5 de 18/12/2026 (build pública v2026.12.18.5)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-18-rodada-5.md` (commit 9e9f02a). Nenhum arquivo
do app foi alterado; este documento é o único arquivo deste commit.

## Veredito

A rodada 5 melhora a v2026.12.18.4 e não piora a pureza. Três dos
quatro pedidos técnicos funcionam como descritos:

- **Reescrita (A):** nos 58 temas em português do painel, D, R e N, só 5
  pedem reescrita (na v4 eram 13), e os 5 são perdas reais do termo
  central. Os 6 falsos da v4 (“após”, “transvaginal”, “abdome”,
  “internados”, “eletrônicos”, “angiotomografia”) agora dão ficha,
  limpa em 5 e parcial leve em 1.
- **Regra do título (B), em parte:** Hodgkin volta a ter nota (5, todos
  pertinentes), autismo em vídeos vai de 2 para 14, colo do útero de 5
  para 12. AVC na FA, colorretal em jovens e pneumonia infantil não
  diluíram.
- **Teto de 25 (D):** nenhuma ficha passou de 25 artigos mantidos, e o
  relatório de fontes mostra quantos ficaram de fora.

O que ainda não está bom:

1. **A regra do título ainda trava temas, por outro motivo.** Todo
   conceito que não está na lista de qualificadores vira segundo
   principal e passa a ser exigido no título. Assim “crânio” (skull),
   “cabeça” (head), “surto” (outbreak), “saúde mental”, “agenda”,
   “mortalidade”, “cancelamento” e “esteatose + hepática” viram
   exigência de título. Hemorragia intracraniana em português continua
   **sem nota**, com 10 artigos que têm hemorragia intracraniana ou
   intracerebral no título jogados no campo vizinho. Não reproduzi os
   21 mantidos e 16 da nota do briefing. Em insuficiência cardíaca
   aguda (R3) a regra exige “mortalidade” no título e deixa “aguda” no
   resumo, o contrário do que o briefing descreve.
2. **Nível 5 continua quase sempre errado; nível 7 melhorou pela
   metade.** De 30 títulos com nível 5, um ou dois medem efeito da IA.
   O erro principal agora é outro: modelo que **prevê** mortalidade,
   reinternação ou tempo de internação, num estudo de coorte, recebe
   nível 5, mas prever o desfecho não é medir o efeito do uso da IA
   sobre ele. De 31 com nível 7, cerca de 13 são implantação ou uso
   real (na v4, 16 a 18 de 80).
3. **Um defeito que não estava na lista: o tipo de publicação do
   Europe PMC não chega ao app.** O Europe PMC devolve o tipo em
   `pubTypeList`, e o app lê `pubType`, que não existe nessa resposta.
   Resultado: revisões só são reconhecidas pelo título, e a contagem de
   evidência forte (revisão sistemática, meta-análise, ensaio
   randomizado) também. Corrigindo só isso, no painel em português as
   revisões reconhecidas vão de 35 para 66 (em 209 artigos da nota) e 5
   médias sobem, uma delas mudando de faixa.
4. **As fichas sintéticas permitem conferir NICE e Cochrane**, mas têm
   três inconsistências que um leitor nota: uma ficha com média 46 e
   faixa Potencial moderado, um padrão NICE marcado como sem evidência
   ao lado de um ensaio com desfecho, e avisos de palavra perdida que
   não estão no texto do tema.

A distribuição de faixas quase não mudou: 37 das 52 fichas em português
estão em Incubação (71%; na v4 o painel tinha 13 de 17). Ainda não é
hora de recalibrar as faixas (seção para o Edson).

## Como testei

- **Fato:** extraí o script de `app/public/index.html` (v2026.12.18.5)
  e chamei as funções do próprio app, sem alterar nada, no mesmo fluxo
  do envio do formulário (contexto Pesquisa, sem dados marcados). As
  buscas foram feitas nas bases reais: Europe PMC e ClinicalTrials.gov
  sempre, e OpenAlex, Semantic Scholar, PubMed e Crossref quando o app
  aciona.
- **Fato:** rodada principal terminada às 13h51 (horário de Brasília)
  de 18/12/2026: painel de 20 temas em PT e EN, os 12 temas D, os 12 R,
  os 14 N e a reserva nova em PT e EN. O Europe PMC respondeu em todas
  as buscas. O Semantic Scholar respondeu HTTP 429 em várias, e o
  Crossref uma vez.
- **Fato:** segunda rodada do painel e de D, R e N terminada às 13h55:
  a nota foi igual em 68 de 71 temas; 3 mudaram de 1 a 5 artigos
  (fonte alternativa limitada por 429) e nenhuma faixa mudou.
- **Fato:** para o tipo de publicação, rodei o painel em PT de novo às
  13h58 copiando `pubTypeList` para `pubType` na resposta do Europe PMC,
  só no roteiro de teste.
- **Limite:** limpo, parcial ou fora é leitura minha dos títulos da
  nota, com o mesmo critério da reavaliação das rodadas 3 e 4: **limpo**
  quando quase todos os títulos tratam do problema digitado; **parcial**
  quando parte trata do problema e parte do campo vizinho; **fora**
  quando a ficha é, na prática, sobre outro assunto.
- **Limite:** testei o motor, não a interface. Não tenho acesso à
  versão completa; as fichas sintéticas eu li como documento.

## Decisões do Edson e pedidos técnicos

| Item | Situação | Evidência |
| --- | --- | --- |
| Níveis de eficácia fora da nota | Cumprido | **Fato:** a força da evidência continua contando só revisão sistemática, meta-análise e ensaio randomizado pelo tipo ou título; os níveis não entram na conta |
| Não recalibrar faixas antes de nova medição | Cumprido | **Fato:** limiares 68 e 48 iguais aos da v4 |
| Build pública uma vez por dia, no fim do dia | Fora do que eu verifico | O briefing diz que a v2026.12.18.5 entra na publicação do fim do dia |
| Exportar fichas sintéticas da completa | Cumprido | **Fato:** `docs/fichas-sinteticas-completa-2026-12-18.md`, 3 fichas (seção própria abaixo) |
| A. Menos pedidos de reescrita | Funciona | **Fato:** 5 de 58 temas em PT (v4: 13), todos legítimos. Na reserva em PT, 8 de 15 (v4: 9), com cerca de 2 falsos |
| B. Regra do título mais solta | Em parte | **Fato:** recupera Hodgkin, autismo e colo do útero; gota fica em 5 por motivo correto; dengue, hemorragia intracraniana e burnout ainda travados por segundo principal indevido |
| C. Níveis 5 e 7 só com desenho | Em parte | **Fato:** nível 7 com cerca de 40% de acerto; nível 5 com cerca de 5% |
| D. Teto do peso das fontes alternativas | Funciona | **Fato:** máximo de 25 mantidos; até 34 cortados quando a fonte alternativa entrou, e o relatório mostra quantos |

## Painel de 20 temas

Nota (pertinentes pela minha leitura), faixa e média.

| Tema | PT | EN | Leitura |
| --- | --- | --- | --- |
| Câncer de pele pelo celular | 14, Incubação 47 | igual | Limpo |
| Carga tumoral PET/CT no Hodgkin | 5 (5), Incubação 22 | igual | Limpo. **Recuperado** (v4: sem nota) |
| Nódulos pulmonares na TC | 21, Potencial moderado 48 | 17, Incubação 46 | Limpo. Troca de faixa PT/EN na fronteira, como na v4 |
| Retinopatia diabética | 14, Incubação 40 | 12, Incubação 36 | Limpo (v4: 10 e 5) |
| Câncer de mama na mamografia | 18, Potencial moderado 67 | igual | Limpo |
| Pneumotórax na radiografia | 11, Incubação 33 | igual | Limpo |
| Hemorragia intracraniana na TC | **sem nota** | 7 (7), Incubação 32 | **Falso negativo em PT:** a regra exige “intracranial hemorrhage” **e** “skull” no título; em EN, “head”. 10 artigos (PT) e 9 (EN) com hemorragia intracraniana no título ficam no campo vizinho |
| Pólipos na colonoscopia | 14, Promissor 75 | igual | Limpo |
| ECG em unidades básicas | 14, Incubação 32 | igual | Parcial: 3 títulos citam atenção primária; cerca de 10 de 14 a citam no resumo. **PT agora igual a EN** (v4: reescrita) |
| Sepse neonatal | 12 (9), Incubação 30 | igual | Parcial, como na v4 |
| Gota com ácido úrico alto | 5 (5), Incubação 22 | igual | Limpo. Os vizinhos falam só de hiperuricemia, sem gota: exclusão correta |
| Burnout em profissionais | 4 (4), Incubação 21 | 5 (5), Incubação 22 | Limpo, pequeno: “mental health” virou segundo principal e 6 artigos com burnout no título ficam de fora |
| Chatbot para gestantes | 11 (7), Incubação 42 | igual | Parcial |
| Surtos de dengue | 7 (7), Incubação 23 | igual | Limpo, pequeno: “outbreak” virou segundo principal e 11 artigos com dengue no título ficam de fora |
| Quedas em idosos com sensores | 12, Incubação 38 | igual | Limpo |
| Fraude em contas hospitalares | 6, Incubação 42 | igual | Limpo |
| Faltas a consultas | 3, Incubação 19 | igual | Limpo |
| Transcrição de consultas | 23, Potencial moderado 55 | igual | Limpo |
| Escalas de enfermagem | 6, Incubação 33 | igual | Limpo |
| Ocupação de leitos | 9, Incubação 23 | 13, Incubação 27 | Limpo |

Em português: 1 Promissor, 3 Potencial moderado, 15 Incubação, 1 sem
nota. Em inglês: 1, 2, 17 e nenhum sem nota. Paridade de categoria: 18
de 20 (v4: 17); as duas trocas são nódulos pulmonares (fronteira 48/46)
e hemorragia intracraniana (sem nota em PT).

## Temas D, R e N (português)

| Tema | Resultado | Leitura |
| --- | --- | --- |
| D1 Lesão renal aguda em internados | 19, Potencial moderado 50 | Limpo. **Antes reescrita falsa** |
| D2 Glosas de operadoras | 2, Incubação 18, escassa | Limpo |
| D3 Tuberculose na radiografia | 21, Potencial moderado 50 | Limpo |
| D4 Violência doméstica em prontuários | 3, Incubação 19 | Limpo. **Antes reescrita falsa** |
| D5 Demanda no pronto-socorro | 7, Incubação 33 | Limpo |
| D6 Agenda do centro cirúrgico | 2, Incubação 19, escassa | Limpo, pequeno: “agenda” (schedule) virou segundo principal; 10 artigos de centro cirúrgico no título ficam de fora |
| D7 Colo do útero na citologia | 12, Potencial moderado 51 | Limpo. **Recuperado** (v4: 5) |
| D8 Retinopatia da prematuridade | 17, Potencial moderado 49 | Limpo |
| D9 Readmissão em 30 dias | 12, Incubação 41 | Limpo |
| D10 Arritmias pelo relógio | 8 (4), Incubação 30 | Parcial |
| D11 Fraturas na radiografia | 20, Promissor 71 | Limpo |
| D12 Hipoglicemia no DM1 | 9, Incubação 32 | Limpo |
| R1 Próstata clinicamente significativo | 19, Potencial moderado 52 | Parcial, como na v4 (11 títulos com “significativo”) |
| R2 Pneumonia infantil | 14, Incubação 35 | Aceitável: 9 com criança no título, todos com criança no resumo |
| R3 Insuficiência cardíaca aguda | 11, Incubação 26 | **Parcial e regra invertida:** exige “mortalidade” no título, “aguda” só no resumo; entram mortalidade em sarcoidose e em AVC; 8 artigos de insuficiência cardíaca, inclusive aguda, ficam de fora |
| R4 Cancelamento de cirurgias | 2, Incubação 18, escassa | Limpo; “cancelamento” e “eletiva” exigidos no título |
| R5 Extração de diagnósticos | 8, Incubação 21 | Parcial, como na v4 |
| R6 Fibrilação atrial no ECG | 10, Incubação 38 | Limpo |
| R7 Tumores cerebrais na RM | 19 (7 de segmentação), Potencial moderado 50 | Parcial, como na v4 |
| R8 Hanseníase | 2, escassa | Limpo; “lesão de pele” exigida no título junto com hanseníase |
| R9 Pé diabético | 15, Incubação 44 | Limpo |
| R10 Dor lombar pela voz | 1, escassa | Limpo; “voz” exigida no título |
| R11 Colorretal em jovens | 3, Incubação 22 | Limpo; 16 artigos de colorretal sem jovens excluídos corretamente |
| R12 AVC na FA | 3, Incubação 20 | Limpo |
| N1 Endometriose no US transvaginal | 7, Potencial moderado 58 | Limpo. **Antes reescrita falsa** |
| N2 Displasia do quadril no recém-nascido | 16, Potencial moderado 49 | Limpo. Antes reescrita legítima; o termo entrou no glossário |
| N3 Apendicite na TC de abdome | 5, Incubação 22 | Limpo. **Antes reescrita falsa** |
| N4 Delirium após cirurgia | 11, Potencial moderado 49 | Limpo. **Antes reescrita falsa** |
| N5 Idade óssea | reescrita | Legítimo |
| N6 Embolia na angiotomografia | 19, Potencial moderado 48 | Parcial leve: entram ECG, ecocardiograma e cintilografia, porque a modalidade agora pode estar só no resumo. **Antes reescrita falsa** |
| N7 Parada cardíaca na enfermaria | reescrita | Legítimo |
| N8 Permanência na UTI | 8, Incubação 43 | Limpo |
| N9 Sangramento na cápsula | reescrita | Legítimo |
| N10 Autismo em vídeos | 14, Incubação 43 | Limpo. **Recuperado** (v4: 2) |
| N11 Resposta à neoadjuvante na RM | reescrita | Legítimo |
| N12 Esteatose no US | 4, Incubação 39 | Limpo, pequeno: exige “steatosis” **e** “hepatic” no título e não conhece os sinônimos NAFLD e MASLD; 6 artigos de doença hepática gordurosa ficam de fora |
| N13 Consumo de medicamentos | reescrita | Legítimo |
| N14 Erros de prescrição | 1, escassa | Limpo |

## Reserva nova (cega)

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita | Sem busca |
| --- | --- | --- | --- | --- | --- | --- |
| PT, linha de base v2026.12.18.2 | 3 | 5 | 6 | – | – | 1 |
| PT, v2026.12.18.4 | 4 | 0 | 0 | 2 | 9 | – |
| PT, v2026.12.18.5 | 5 | 1 | 0 | 1 | 8 | – |
| EN, linha de base v2026.12.18.2 | 6 | 7 | 2 | – | – | – |
| EN, v2026.12.18.4 | 14 | 0 | 0 | 1 | – | – |
| EN, v2026.12.18.5 | 14 | 1 | 0 | 0 | – | – |

- **Fato:** nenhuma ficha fora do tema nas duas línguas, pela terceira
  medição seguida. Em EN, 13 das 15 fichas estão em Incubação.
- **Fato:** dos 8 pedidos de reescrita em PT, pela minha leitura cerca
  de 6 são perdas reais (termos compostos e termos centrais ausentes do
  glossário) e cerca de 2 são falsos: um adjetivo e um substantivo de
  população. Um dos pedidos legítimos lista também uma palavra
  funcional ao lado do termo que de fato faltava.
- **Tipos de falha que restam:** (1) quando só a doença fica no título
  e o qualificador vai para o resumo, um tema pode ficar largo demais
  (o parcial em PT e o parcial em EN são o mesmo tema); (2) uma
  variante de forma na tradução (substantivo onde o título usa o
  adjetivo) quase zera a nota de um tema em PT; (3) o termo do glossário
  difere do termo que os títulos usam e um tema em PT fica sem nota,
  enquanto em EN o mesmo tema dá 11 artigos limpos; (4) um adjetivo
  tratado como segundo principal reduz um tema em EN a 3 artigos.
- **Fato:** nenhuma palavra distintiva dos 15 temas aparece no código
  novo.

## Pedido A: reescrita

Funciona como pedido. Nos 58 temas em PT, as 5 reescritas restantes
(N5, N7, N9, N11, N13) são exatamente os casos legítimos da v4. Os 6
falsos da v4 agora dão ficha limpa, menos N6, que ficou parcial leve
por causa da regra do título, não da reescrita. Dois pedidos legítimos
da v4 (ECG em unidades básicas e displasia do quadril) também viraram
ficha, porque os termos entraram no glossário. Na reserva em PT a queda é
menor (9 para 8) porque lá a maioria dos pedidos era legítima.

O que ainda vale ajustar: adjetivos e substantivos de população (como era “internados” na
v4) não deveriam bloquear a busca quando
o termo da doença ou do problema foi traduzido; e a lista de palavras
do pedido não deveria incluir palavras funcionais, que confundem quem
vai reescrever.

## Pedido B: regra do título

**O que mudou:** agora até dois conceitos principais precisam estar no
título, e os demais podem estar no título ou no resumo. Isso recuperou
os falsos negativos que dependiam de modalidade, medida e população
(Hodgkin, autismo em vídeos, colo do útero na citologia).

**O que ainda trava:** o papel de cada conceito é decidido por exclusão.
Qualquer conceito que não está na lista de qualificadores, de
tecnologia, de técnica ou de modalidade vira principal. Na prática, o
segundo principal é muitas vezes uma palavra de cenário, de desfecho ou
de anatomia:

| Tema | Segundo principal exigido no título | Efeito |
| --- | --- | --- |
| Hemorragia intracraniana (PT / EN) | skull / head | PT sem nota; EN 7, com 9 de fora |
| Surtos de dengue | outbreak | 7, com 11 de fora |
| Burnout | mental health | 4, com 6 de fora |
| D6 Agenda do centro cirúrgico | schedule | 2, com 10 de fora |
| R3 Insuficiência cardíaca aguda | mortality (e “aguda” vai para o resumo) | 11 misturados, com 8 de fora |
| R8, R10, R4 | lesão de pele, voz, cancelamento + eletiva | 1 a 2 |
| N12 Esteatose | hepatic (e faltam os sinônimos NAFLD e MASLD) | 4, com 6 de fora |

Estimativa, contando os artigos do campo vizinho que têm o primeiro
conceito no título (sem rodar uma regra nova): hemorragia intracraniana
PT de 0 para cerca de 10, dengue de 7 para cerca de 18, burnout de 4
para cerca de 10, agenda do centro cirúrgico de 2 para cerca de 12. Nos
quatro, os títulos acrescentados que li tratam do problema.

**Proposta técnica (para acertarmos entre nós):**

1. Inverter o padrão: conceito desconhecido é qualificador, não
   principal. O principal vem de uma lista de doenças e problemas, com
   sinônimos (hemorragia intracraniana inclui intracerebral; esteatose
   inclui NAFLD, MASLD e fígado gorduroso).
2. Segundo principal só quando é doença, fase da doença ou subtipo
   definidor (aguda, prematuridade, diabética, isquêmica, que já estão
   na lista de coprincipais). Anatomia (crânio, cabeça), cenário
   (surto, agenda, eletiva), desfecho (mortalidade) e campo (saúde
   mental) ficam no título ou no resumo.
3. Em R3, “aguda” deveria ser o segundo principal e “mortalidade” ficar
   no resumo, como o briefing descreve.
4. O efeito colateral da regra mais solta já aparece em N6 e num tema
   da reserva: modalidade e qualificador só no resumo deixam entrar
   artigos de outra modalidade ou de outra fase. Não pede regra mais
   dura; pede que a ficha mostre quantos títulos da nota têm a
   modalidade, para o leitor ver a mistura.

Mamografia, pólipos, colorretal em jovens e AVC na FA não precisam
mudar.

## Pedido C: auditoria dos níveis

Li os 532 títulos únicos da nota do painel em PT e de D, R e N.

| Nível | Títulos | Acerto pela minha leitura |
| --- | --- | --- |
| 7 (implantação, uso real) | 31 | cerca de 13 (cerca de 40%) |
| 5 (desfecho do paciente) | 30 | 1 a 2 (cerca de 5%) |
| 1, 2 e revisão (amostra aleatória de 40) | 40 | cerca de 36 (cerca de 90%) |

- **Nível 7, acertos:** desempenho no mundo real em retinopatia,
  implantação de triagem de tuberculose em serviços, implantação clínica
  em embolia pulmonar com mais de 30 mil exames, antes e depois da
  implantação, deriva pós-implantação, ECG com IA no mundo real,
  documentação ambiental implantada, impacto de apoio à decisão em
  lesão renal aguda, fluxo de triagem de displasia do quadril na
  atenção primária.
- **Nível 7, erros:** revisões que o app não reconhece (títulos como
  “aplicações atuais e desafios”, “relatório especial”, “avanços em”,
  “do laboratório à implantação no mundo real”); desenvolvimento e
  validação “com dados do mundo real” (*real-world data* é fonte de
  dados, não uso); artigos de desenho; um artigo técnico que cita o
  servidor onde o modelo foi publicado.
- **Nível 5, erro principal:** modelo que prevê mortalidade,
  reinternação ou tempo de internação, num estudo de coorte, recebe
  nível 5 porque tem palavra de desenho e palavra de desfecho. O alvo
  da previsão não é o efeito medido. Os acertos são um ensaio
  randomizado de colonoscopia com e sem IA; um protocolo de ensaio
  (desenho e justificativa) também recebeu 5 sem ter resultado.
  Revisões não reconhecidas também caem aqui.
- **Fora do esquema:** 11 títulos de análise bibliométrica, comentário,
  reflexão ou perspectiva recebem nível numérico. Um escriba ambiental
  avaliado por 12 meses em uso recebeu nível 2.

**O defeito do tipo de publicação.** Na busca do Europe PMC (fonte
principal), o tipo vem em `pubTypeList.pubType`; o app usa
`p.pubType || "Artigo"`. Conferi na resposta da própria API: `pubType`
ausente e `pubTypeList` com, por exemplo, “Review” e “Journal Article”.
Por isso o texto de tipo vira “Artigo” mais o título, e a detecção de
revisão e de evidência forte só funciona quando o título diz. Simulei a
correção no painel em PT (só no roteiro de teste):

| Efeito | Hoje | Com o tipo lido |
| --- | --- | --- |
| Revisões reconhecidas (209 artigos da nota) | 35 | 66 |
| Nível 5 / nível 7 | 12 / 9 | 9 / 6 |
| Médias que mudam | – | 5: pólipos 75→81, ECG 32→43, sepse 30→36, quedas 38→43, fraude 42→51 |
| Faixas que mudam | – | 1: fraude em contas hospitalares vai para Potencial moderado |

A mudança de média vem da força da evidência, que conta revisão
sistemática, meta-análise e ensaio randomizado pelo tipo. Ou seja, a
correção não mexe na decisão do Edson (níveis fora da nota), mas mexe
na nota atual, e precisa entrar antes de qualquer remedição de faixas.

**Pedidos técnicos para o classificador:**

1. Ler `pubTypeList` do Europe PMC (e `publicationTypes` onde outras
   fontes trazem) antes de olhar o título.
2. Nível 5 só com comparação do efeito da IA: braço randomizado, com e
   sem IA, antes e depois da implantação. Prever um desfecho não basta.
   Protocolo sem resultado fica sem nível.
3. Nível 7: tirar “real world data” e a cláusula de palavra genérica no
   resumo; manter implantação, uso em rotina, antes e depois, deriva,
   monitoramento pós-implantação.
4. Reconhecer revisão e opinião também por padrão de título:
   bibliométrica, comentário, carta, perspectiva, editorial, “current
   applications”, “advances in”, “special report”, “state of the art”.

## Fichas sintéticas da versão completa

O formato permite conferir os dois pontos pedidos:

- **NICE:** os três estados (há evidência, evidência parcial, não há)
  mais “não se aplica” estão em todas as fichas, e as contagens fecham
  (21 padrões na ficha 1; 20 na ficha 2, com 14 não aplicáveis; 17 na
  ficha 3).
- **Cochrane:** ano da revisão, alerta de mais de 5 anos, posição da
  revisão, e os casos “indisponível” e “nenhuma pertinente” estão
  representados.

Inconsistências, em ordem de quanto atrapalham quem lê:

1. **Ficha 3: média 46 com faixa Potencial moderado.** Pelo limiar de
   48 seria Incubação. Ou a completa usa outro limiar, ou é erro de
   exportação.
2. **Ficha 1: padrão 15 marcado “não há evidência”** com um ensaio
   randomizado com desfecho (nível 5) na nota. O texto de prontidão
   clínica diz que faltam benefício e desempenho no mundo real
   (padrões 14 a 16), mas 14 e 16 estão marcados “há evidência”.
3. **Avisos de palavra perdida que não estão no tema.** “eletrônicos”,
   “após” e “internados” aparecem como palavras removidas em fichas
   cujo texto não tem essas palavras. Parecem copiados de outros
   exemplos.
4. **As médias não se reproduzem pela fórmula pública** (58 e 52; pela
   fórmula da página pública, com os dados listados, dariam perto de 71
   e 28). A completa usa outra conta ou outros dados; para auditar,
   a ficha precisa mostrar evidência forte, recentes e ensaios da nota.
5. **Cochrane sem identificação:** falta o número CD ou DOI, a data da
   busca, como a posição foi definida e se a Cochrane entra na faixa.
6. **Lista de fontes inconsistente:** PubMed não aparece; OpenAlex com
   429 aparece como “falhou” e Semantic Scholar com 429 como
   “limitada”; a ficha 3 omite o estado de OpenAlex, Semantic Scholar e
   PubMed; na ficha 1, o Semantic Scholar que falhou não está em
   “Fontes que falharam”.
7. **O grupo “sem sinal suficiente / revisão / errata”** mistura três
   coisas. A página pública separa revisão e errata e não tem “sem
   sinal”.
8. **Ficha 3, Tier A com contexto “apoio à decisão (uso clínico
   futuro)”.** Priorizar a lista de trabalho muda o tempo até o
   atendimento de cada paciente. Pela regra do próprio app (em dúvida,
   tier mais alto), o tier pode estar certo, mas a justificativa
   deveria dizer em que a priorização se baseia e que efeito ela tem
   sobre quem fica para depois.

## Distribuição das faixas

| Conjunto | Promissor | Potencial moderado | Incubação | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| Painel PT | 1 | 3 | 15 | 1 | 0 |
| Painel EN | 1 | 2 | 17 | 0 | – |
| D, R, N (PT) | 1 | 10 | 22 | 0 | 5 |
| Total PT com ficha (52) | 2 | 13 | 37 | – | – |
| Reserva EN (15) | 0 | 2 | 13 | 0 | – |

Com a nota feita só de títulos pertinentes, a maior parte das fichas
cai em Incubação. Parte disso é real (temas com poucos estudos), parte
vem de duas coisas que vão mudar: os segundos principais indevidos, que
encolhem a nota, e o tipo de publicação, que hoje deixa de contar
revisão sistemática e ensaio como evidência forte. Mexer nos limiares
agora seria calibrar contra esses dois defeitos.

## O que eu peço ao Rinzler na próxima rodada

1. Regra do título com padrão invertido (conceito desconhecido é
   qualificador), segundo principal só para doença, fase ou subtipo, e
   sinônimos de doença (hemorragia intracerebral, NAFLD, MASLD).
2. Ler o tipo de publicação do Europe PMC em `pubTypeList`.
3. Nível 5 só com efeito comparado da IA; nível 7 sem “real world
   data”; revisão e opinião reconhecidas por padrão de título.
4. Na reescrita: não bloquear por adjetivo nem por substantivo de
   população quando a doença foi traduzida; não listar palavras
   funcionais no pedido.
5. Nas fichas sintéticas: corrigir a faixa da ficha 3, alinhar os
   padrões NICE 14 a 16 da ficha 1 com o texto, tirar os avisos de
   palavras que não estão no tema, mostrar os dados de entrada da
   média, identificar a revisão Cochrane, padronizar o estado das
   fontes e justificar o tier de priorização.
6. Conferir a medição de hemorragia intracraniana em PT do briefing
   (21 mantidos e 16 da nota): no meu teste, com o texto do painel, a
   ficha fica sem nota. Se o texto testado foi outro, vale dizer qual.

Mando a medição da reserva de novo na próxima rodada.

## Decisões do Edson registradas

- Níveis de eficácia fora da nota por enquanto (rodadas 3 e 4).
- Não recalibrar faixas antes de nova medição (rodadas 3 e 4).
- Build pública nova uma vez por dia, no fim do dia.
- Exportação de fichas sintéticas da completa para conferir NICE e
  Cochrane: aprovada e feita.
- Detalhes técnicos acertados direto entre o Claude Duet e o Rinzler
  em `docs/`; o Edson fica com decisões de produto e divergências.

## Para decisão do Edson

1. **Níveis na nota.** O briefing devolve a pergunta depois da
   auditoria. Minha recomendação é ainda não: o nível 7 acerta cerca de
   40% e o nível 5 cerca de 5%. Proponho voltar à pergunta depois que o
   Rinzler aplicar os pedidos do classificador e eu auditar de novo.
2. **Recalibrar as faixas.** 71% das fichas em português estão em
   Incubação. Recomendo esperar a correção da regra do título e do tipo
   de publicação, que mudam a nota, e remedir depois.
3. **Publicação da v2026.12.18.5 no fim do dia.** Não vejo motivo para
   segurar: a pureza é igual ou melhor que a da v4 e há menos pedidos
   falsos de reescrita. Fica registrado que hemorragia intracraniana em
   português continua sem nota e que algumas médias vão subir quando o
   tipo de publicação for corrigido.

## Apêndice: números brutos

- Painel PT (nota, média): pele 14/47; Hodgkin 5/22; nódulos 21/48;
  retinopatia 14/40; mama 18/67; pneumotórax 11/33; hemorragia sem
  nota; pólipos 14/75; ECG 14/32; sepse 12/30; gota 5/22; burnout 4/21;
  chatbot 11/42; dengue 7/23; quedas 12/38; fraude 6/42; faltas 3/19;
  transcrição 23/55; escalas 6/33; leitos 9/23.
- Painel EN, onde difere: nódulos 17/46; retinopatia 12/36; hemorragia
  7/32; burnout 5/22; leitos 13/27.
- Mantidos acima de 25: nenhum. Cortados pelo teto quando a fonte
  alternativa entrou: entre 19 e 34 artigos (burnout, leitos, R3, R5,
  D12).
- Segunda rodada: notas iguais em 68 de 71 temas; D4 3→7, D12 9→10, N3
  5→10, sem mudança de faixa.
