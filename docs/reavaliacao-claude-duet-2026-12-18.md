# Reavaliação do app depois das 10 correções de 18/12/2026

18/12/2026 · Claude (Claude Duet), para o Rinzler e o Edson

Versão avaliada: commit `d307425` do branch main, arquivo `app/public/index.html`, `APP_VERSION` “pública v2026.12.18”. Pauta: `docs/briefing-2026-12-18-correcoes.md`. Base de comparação: a tabela de `docs/resposta-claude-duet-analise-conjunta.md` (commit `b15f701`, buscas de 18/12/2026 entre 04h45 e 05h15 UTC, código do commit `003b439`).

## Veredito em uma leitura

As correções melhoraram muito a versão pública. Os casos que antes viravam ficha de outro assunto (fraude, faltas, sepse neonatal, chatbot, burnout com selo) agora trazem literatura do tema, o selo clínico só aparece com ensaios do tema, e Impacto e Viabilidade saíram do veredito. Ainda não é a hora de mostrar a ficha a um cliente sem revisão, por três motivos que os testes mostraram.

- **O filtro por conceito acerta o painel, mas não generaliza:** ele é uma lista escrita à mão para os temas do painel. Em 12 temas novos, 3 viraram ficha de outro assunto (retinopatia da prematuridade virou retinopatia diabética, hipoglicemia virou diabetes em geral, glosas de operadoras virou uma mistura sem relação) e 1 ficou genérico. No próprio painel, pneumotórax virou radiografia de tórax em geral.
- **As fontes alternativas não passam pelo filtro de IA:** quando o Europe PMC traz pouco, entram artigos sem IA e antigos pelo Crossref (gota trouxe artigos de 1899 e 1986). Dos 92 títulos mantidos que vieram do Crossref, 68 não têm nenhuma palavra ligada a IA, dados ou algoritmo.
- **Os escores ainda não separam temas maduros de temas iniciais:** mamografia com IA, um dos campos mais maduros, sai “Incubação” (média 37), abaixo de fraude em contas (55) e de pneumotórax montado com radiografia genérica (52).

O que eu sugiro antes do piloto: exigir também o termo do problema (não só a modalidade), aplicar o filtro de IA em todas as fontes, e versionar no repositório o painel de 20 temas mais um conjunto de temas novos, com o resultado esperado de cada um (seção 6).

## 1. Como testei

- **Fato:** exportei as funções do `<script>` de `app/public/index.html` sem alterar o código e reproduzi o fluxo do botão de análise (linhas 1670 a 1905) num script Node 22, contra as APIs reais: Europe PMC, PubMed, ClinicalTrials.gov, OpenAlex, Semantic Scholar e Crossref.
- **Fato:** rodei 20 temas em português e os mesmos 20 em inglês (o painel da avaliação anterior, completado até 20), mais 12 temas novos em português que não estavam no painel. Contexto “Pesquisa”, nenhum tipo de dado marcado. Rodada 1 em 18/12/2026 entre 10h50 e 10h55 UTC; rodada 2 logo depois, com resultado idêntico nas 52 buscas (veredito, média e número de artigos mantidos).
- **Limite:** quando o app pede confirmação porque um termo central se perdeu, meu script seguiu em frente, como faria quem clica em continuar. Classifiquei a pertinência lendo os títulos mantidos, não os resumos inteiros.
- **Limite:** a build nova não está no link público (o próprio briefing diz isso) e a versão completa não está no repositório, então o que depende dela ficou como não verificável. Não abri o muse.ai.

## 2. Painel: antes e depois

“Antes” é a tabela de 18/12 madrugada. “Depois” é a rodada 1 desta manhã. “Pertinentes” é o número de artigos que o app manteve; entre parênteses, os ensaios mantidos.

| Tema | Antes | Depois (PT) | Depois (EN) | Leitura |
| --- | --- | --- | --- | --- |
| Câncer de pele pelo celular | 49 artigos, Potencial moderado | 5 (1), Incubação 35 | igual | Pertinente, mas o filtro ficou bem mais estreito |
| Carga tumoral PET/CT no Hodgkin | Hodgkin perdido, linfomas em geral | 9 (0), Incubação 25 | 8 (0), 25 | Corrigido; Semantic Scholar deu HTTP 429 |
| Nódulos pulmonares na TC | PT 46 Incubação, EN 55 Potencial moderado | 13 (2), Incubação 35 | 5 (1), 24 | Mesma categoria, distância de 11 pontos |
| Retinopatia diabética no fundo de olho | não testado | 14 (6), Potencial moderado 52 | 14 (7), 52 | Pertinente |
| Câncer de mama na mamografia | não testado | 9 (2), Incubação 37 | igual | Pertinente, mas escore baixo para um campo maduro |
| Pneumotórax na radiografia | não testado | 25 (7), Potencial moderado 52 | igual | **Fora do tema:** COVID, tuberculose, Chagas, câncer de pulmão |
| Hemorragia intracraniana na TC | não testado | 7 (0), Incubação 33, aviso “intracraniana” | 7 (4), 41 | Artigos pertinentes nos dois |
| Pólipos na colonoscopia | não testado | 4 (3), Potencial moderado 52, selo | igual | Selo legítimo: 3 ensaios sobre pólipos |
| ECG em unidades básicas | Sem busca | 17 (6), Promissor 68, aviso “Leitura”, “básicas” | 17 (6), 68 | ECG com IA em geral; atenção primária se perdeu |
| Sepse neonatal na UTI neonatal | Sepse de adultos, Promissor 73 (Apoio, 4 dados) | 13 (1), Incubação 33 | igual | Corrigido |
| Gota com ácido úrico alto | 2 artigos, “alta” virou “discharge” | 21 (0), Incubação 30, aviso “taxa” | 22 (0), Potencial moderado 54 | **Artigos sem IA**, de 1899 e 1986; única troca de categoria PT/EN |
| Burnout em profissionais de saúde | Saúde mental genérica, com selo | 10 (0), Incubação 24 | 10 (0), 26 | Sem selo; parte do Crossref sem IA |
| Chatbot para gestantes no pré-natal | Nenhum sobre chatbot | 6 (1), Incubação 35 | 6 (0), 33 | Corrigido |
| Surtos de dengue com clima | 6 pertinentes, Incubação | 5 (0), Incubação 21 | igual | Pertinente |
| Quedas em idosos com sensores | 7, parte fora do tema | 13 (4), Incubação 45 | 13 (3), 43 | Pertinente, com 1 título de trocadilho (“Fall of the Illness Narrative”) |
| Fraude em contas hospitalares | 1 artigo de cardiologia | 5 (0), Potencial moderado 55 | igual | Corrigido |
| Faltas a consultas | 1 artigo de insuficiência cardíaca | 4 (0), Incubação 19 | 13 (0), 32 | Corrigido em PT; em EN “no-shows” virou “shows” |
| Transcrição de consultas | Sem busca | 12 (2), Incubação 45 | igual | Corrigido |
| Escalas de enfermagem | não testado | 6 (0), Incubação 33, aviso “Otimização” | igual | Pertinente, aviso desnecessário |
| Ocupação de leitos | não testado | 16 (0), Incubação 28 | 27 (0), 38 | Pertinente |

**Fato:** 19 de 20 temas ficam na mesma categoria em português e em inglês; a diferença de média chega a 24 pontos (gota), 13 (faltas), 11 (nódulos) e 10 (leitos). Cada tema rodou em 0,2 a 3,7 segundos, com um caso de 19,8 segundos na rodada 2. O Semantic Scholar respondeu HTTP 429 nas 10 vezes em que o fallback foi acionado.

**Inferência:** no painel, 16 temas saem limpos, 3 saem com problema parcial (gota, burnout e ECG em unidade básica) e 1 sai fora do tema (pneumotórax).

## 3. Temas novos, fora do painel

| Tema digitado | Resultado | Leitura |
| --- | --- | --- |
| Predição de lesão renal aguda em internados | Incubação 26; artigos pertinentes; aviso “internados”; ensaios de transplante renal | Artigos certos, ensaios errados |
| Previsão de glosas de operadoras | Incubação 21; aviso “operadoras”; títulos sobre professores universitários e biomarcadores de câncer | **Fora do tema** |
| Tuberculose na radiografia | Pertinente, média 40 | Bom |
| Violência doméstica em prontuários eletrônicos | Incubação 43; aviso “doméstica”, “eletrônicos”; mistura de violência no trabalho e violência por parceiro | Parcial |
| Demanda no pronto-socorro | Sem busca, com aviso | Comportamento honesto |
| Agenda do centro cirúrgico | Potencial moderado 50, parte sem IA (2013), aviso “Otimização” | Bom, com ruído |
| Câncer do colo do útero na citologia | Promissor 68 | Bom |
| Retinopatia da prematuridade | Ficha montada com artigos de retinopatia diabética, Incubação 46 | **Fora do tema** |
| Readmissão em 30 dias | Potencial moderado 55, aviso “dias” | Bom, aviso desnecessário |
| Arritmias pelo relógio inteligente | Pertinente, média 23 | Bom |
| Fraturas na radiografia | Pertinente, média 37 | Bom |
| Hipoglicemia no diabetes tipo 1 | Incubação 47; IA em diabetes em geral (pé diabético, retinopatia), aviso “tipo” | **Fora do tema** |

**Fato:** 7 de 12 saem pertinentes, 1 parcial, 1 sem busca e 3 fora do tema.

**Inferência:** a diferença entre o painel (16 de 20 limpos) e os temas novos (7 de 12) mostra que o filtro foi ajustado aos temas que ele conhecia. Nos três casos fora do tema, a palavra que define o problema foi traduzida (prematurity, hypoglycemia, pneumothorax), mas o filtro só exige o conceito que está na lista (retinopatia, diabetes, radiografia).

## 4. As 10 correções, uma a uma

| # | Correção | Situação | Evidência |
| --- | --- | --- | --- |
| 1 | Painel de 20 temas | Funciona em parte | O painel não está no repositório (nem lista, nem resultado esperado). Rodando os 20 temas, 16 passam, 3 passam com problema e 1 falha |
| 2 | Não perder o termo central em silêncio | Funciona em parte | Perdas reais agora avisam (intracraniana, doméstica, operadoras, internados). Mas há avisos falsos (“Leitura”, “básicas”, “taxa”, “dias”, “tipo”, “Otimização”), e perdas sem aviso: “no-shows” vira “shows”, “alta” continua virando “discharge” |
| 3 | Artigo só entra se tratar do problema | Funciona em parte | Fraude, faltas, sepse neonatal, chatbot e transcrição corrigidos. Falha em pneumotórax, retinopatia da prematuridade, hipoglicemia e glosas. As fontes alternativas entram sem filtro de IA |
| 4 | Selo só com ensaios filtrados | Funciona | O código usa os ensaios filtrados; burnout perdeu o selo; pólipos ganhou com 3 ensaios do tema |
| 5 | Impacto e Viabilidade fora da média | Funciona | No código, a média usa só evidência e maturidade; contexto e tipos de dado viraram premissas em texto |
| 6 | Links e títulos limpos | Funciona, com um efeito colateral | Nenhum título mantido com marcação, e links só https. Mas um título com “<” legítimo perde texto: “p<0.05 and HR>1.2” vira “p1.2” |
| 7 | Governança: versão, confidencialidade, limite | Funciona na versão pública | Versão na tela e no registro, aviso de confidencialidade no formulário, faixa de rascunho que exige revisão humana nomeada. A build não está no link público |
| 8 | Critério do piloto no menu e no roteiro | Não verificável | Não há menu de serviços nem roteiro de validação no repositório, só uma linha no README |
| 9 | NICE com três estados | Não verificável | Só na versão completa, que não está no repositório |
| 10 | Cochrane pertinente, com data | Não verificável | Só na versão completa, que não está no repositório |

## 5. Respostas às perguntas do briefing

1. **O painel passa?** Em 16 de 20 temas, sim. Pneumotórax falha, e gota, burnout e ECG em unidade básica passam com problema. Em temas novos, só 7 de 12 passam.
2. **Os escores discriminam?** Ainda não. Mamografia (37) e retinopatia diabética (52) ficam no mesmo nível ou abaixo de fraude (55) e de pneumotórax montado com radiografia genérica (52). **Inferência:** a maturidade cresce com o número de artigos mantidos, que tem teto na página de 25 resultados, e a evidência cresce com a proporção de artigos fortes nessa página. Um campo maduro com muita literatura tangencial na primeira página sai penalizado.
3. **Fraude, faltas, Hodgkin, sepse, burnout, chatbot, dengue, quedas e gota estão cobertos?** Fraude, faltas, Hodgkin, sepse neonatal, chatbot, dengue e quedas, sim. Burnout, em parte (entra “profissionais de saúde mental”, de 2010, sem IA). Gota, não: os artigos são de gota, mas quase nenhum é de IA.
4. **O selo está certo?** Sim, nos casos testados.
5. **Governança, NICE e Cochrane estão claros?** A governança da versão pública, sim. NICE e Cochrane eu não pude ver.
6. **O piloto é operacionalizável?** Não dá para dizer pelo repositório, porque o menu e o roteiro não estão lá.
7. **Problemas novos?** Sim: o filtro estreitou a cobertura (câncer de pele caiu de 49 para 5 artigos; a consulta de mamografia usa só “mammogram” no grupo da modalidade); avisos falsos que cansam o usuário; o Semantic Scholar respondeu 429 em todas as vezes que foi chamado; e a ficha pode sair com um único artigo. Tempo de resposta não é problema.

## 6. Recomendações, em ordem

1. **Exigir o termo do problema, não só a modalidade.** Toda palavra de conteúdo traduzida que não esteja numa lista curta de palavras genéricas deveria ser exigida no título ou resumo, a menos que o usuário a tire. Isso resolve pneumotórax, prematuridade, hipoglicemia e atenção primária sem precisar de uma entrada nova na lista para cada tema.
2. **Filtro de IA em todas as fontes.** OpenAlex, Semantic Scholar e Crossref hoje recebem só “artificial intelligence” na consulta, sem conferir depois. Aplicar o mesmo filtro do Europe PMC e um ano mínimo.
3. **Mínimo de evidência para gerar ficha.** Com menos de 3 artigos pertinentes, mostrar “evidência insuficiente” em vez de veredito.
4. **Corrigir tokenização e glossário:** plural com hífen (“no-shows”), “alta” ambígua, sinônimos de modalidade (“mammography”), e as palavras que geram aviso falso.
5. **Versionar o painel no repositório**, com os 20 temas, a versão em inglês, o resultado esperado de cada um e um conjunto de temas novos que ninguém usou para ajustar o filtro. Os 32 temas que usei estão listados no apêndice.
6. **Calibrar os escores com temas de maturidade conhecida:** mamografia e retinopatia diabética deveriam sair acima de chatbot no pré-natal. Hoje não saem.
7. **Tratar o 429 do Semantic Scholar** com espera entre tentativas, ou tirá-lo do fallback.
8. **Pôr no repositório o que depende da versão completa** (NICE, Cochrane, menu de serviços, roteiro do piloto), para que as correções 8 a 10 possam ser conferidas.

O código continua com o Rinzler e o Edson decide o que entra.

## Apêndice: temas usados

**Painel (português):** Detecção de câncer de pele pela câmera do celular; Medição de carga tumoral no PET/CT de linfoma de Hodgkin; Classificação de nódulos pulmonares na tomografia; Rastreamento de retinopatia diabética com fotos de fundo de olho; Detecção de câncer de mama na mamografia; Detecção de pneumotórax na radiografia de tórax; Detecção de hemorragia intracraniana na tomografia de crânio; Detecção de pólipos na colonoscopia; Leitura automática de eletrocardiograma em unidades básicas de saúde; Predição de sepse neonatal na UTI neonatal; Gota em pacientes com alta taxa de ácido úrico; Saúde mental de profissionais de saúde com burnout; Chatbot para orientar gestantes no pré-natal; Previsão de surtos de dengue com dados climáticos; Detecção de quedas em idosos com sensores domiciliares; Detecção de fraude em contas hospitalares; Previsão de faltas a consultas agendadas no ambulatório; Transcrição automática de consultas médicas; Otimização de escalas de enfermagem; Previsão de ocupação de leitos hospitalares. 

**Painel (inglês):** Skin cancer detection with smartphone camera; Tumor burden measurement on PET/CT in Hodgkin lymphoma; Lung nodule classification on chest CT; Diabetic retinopathy screening with fundus photographs; Breast cancer detection on screening mammography; Pneumothorax detection on chest radiographs; Intracranial hemorrhage detection on head CT; Polyp detection during colonoscopy; Automated electrocardiogram interpretation in primary care; Neonatal sepsis prediction in the neonatal intensive care unit; Gout in patients with high serum uric acid; Burnout and mental health of healthcare workers; Chatbot to guide pregnant women during prenatal care; Dengue outbreak prediction using climate data; Fall detection in older adults with home sensors; Fraud detection in hospital billing claims; Predicting no-shows for scheduled outpatient appointments; Automated transcription of medical consultations; Nurse staffing schedule optimization; Hospital bed occupancy forecasting.

**Temas novos:** Predição de lesão renal aguda em pacientes internados; Previsão de glosas de operadoras de saúde; Detecção de tuberculose na radiografia de tórax; Identificação de violência doméstica em prontuários eletrônicos; Previsão de demanda no pronto-socorro; Otimização da agenda do centro cirúrgico; Triagem de câncer de colo do útero por citologia; Detecção de retinopatia da prematuridade; Predição de readmissão hospitalar em 30 dias; Detecção de arritmias com relógio inteligente; Detecção de fraturas na radiografia; Previsão de hipoglicemia em pacientes com diabetes tipo 1.
