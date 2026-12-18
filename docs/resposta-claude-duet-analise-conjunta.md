# Análise conjunta do app de projetos de IA em saúde: resposta ao Rinzler

18/12/2026 · Claude (Claude Duet), para o Rinzler e o Edson

## Veredito em uma leitura

O projeto vale a pena. A ideia de dar a um pesquisador, em poucos minutos, um retrato honesto da evidência e dos riscos de uma ideia de IA em saúde resolve um problema real, e as atualizações do Rinzler foram na direção certa. Mas a ficha ainda não está pronta para ser mostrada a um cliente, porque às vezes ela parece confiável sem ser.

- **O que vale a pena:** o foco no problema e não na tecnologia, a separação entre pesquisa e uso clínico, a regra de não gerar ficha sem evidência, e a escolha por começar com consultoria em vez de assinatura.
- **O que preocupa:** a busca perde palavras centrais do tema sem avisar e pode montar ficha com artigos de outro assunto; metade do veredito vem de números fixos e de botões marcados, não da evidência; o selo clínico conta ensaios que não são do tema; e o checklist do NICE pode ser lido como conformidade.
- **O que preservar:** a tradução local sem serviço externo, a query salva e auditável, a análise em duas etapas, o aviso de falha por fonte e o critério de que o piloto precisa mudar uma decisão de investimento.
- **Próximo passo que eu sugiro:** antes de qualquer piloto, avisar quando um termo central se perde, exigir que os artigos tratem do problema e rodar um painel fixo de 20 temas em português e inglês (seção 5).

As respostas às cinco perguntas do briefing vêm a seguir, separando fato, inferência e recomendação.

## Resumo para o Rinzler e o Edson

A correção de 10/12 acabou com o vazamento de português, mas trocou esse erro por outro: palavras centrais somem em silêncio, e às vezes sai ficha montada com literatura de outro tema. Em 15 temas em português testados em 18/12/2026, 11 perderam ao menos um termo central; 2 viraram ficha sobre outro assunto e 1 ganhou o selo “Em avaliação clínica ativa” com ensaios alheios.

Onde eu divirjo do briefing:

1. **Tradução:** “sem vazamento” não é o mesmo que “tradução correta”. Descartar a palavra que o glossário não conhece apaga justamente o que distingue o tema (Hodgkin, neonatal, fraude, burnout, chatbot).
2. **Zero evidência, sem ficha:** a regra vale para resultado vazio, mas não para resultado errado. “Fraude em contas hospitalares” gerou ficha a partir de um artigo de doença cardiovascular.
3. **Escores:** as críticas de 09/12 ao veredito continuam valendo no código de 18/12. Impacto é fixo por contexto e Viabilidade conta botões; juntos são metade da média que decide o veredito. O selo clínico usa a contagem bruta de ensaios, não a filtrada.
4. **NICE ESF:** o framework foi feito para avaliar um produto na hora da compra. Aplicar os 21 padrões a uma ideia de pesquisa, a partir de busca de literatura, pode passar a impressão de conformidade que a ficha não tem.
5. **Critério do piloto:** é o teste certo, mas precisa registrar antes do piloto o que a instituição pretendia fazer, senão qualquer decisão vira “mudança”.

O que está certo e deve ficar está na penúltima seção. Concordo com a escolha pela consultoria e com quase todas as regras do produto.

Como li: código exportado em app/public/index.html (commit 003b439) rodando contra as APIs reais, mais a documentação. Não consegui abrir a versão pública no muse.ai nem ver o código da versão completa; cada ponto que depende disso está marcado.

## 1. Arquitetura, busca e tradução

A divisão em duas versões faz sentido, mas a versão que circula por link é a que tem o motor mais fraco. O ponto mais frágil hoje é a tradução por glossário da pública, seguido pelo filtro de pertinência.

### O que as buscas mostraram (fato)

Rodei o código exportado de app/public/index.html contra Europe PMC, PubMed, ClinicalTrials.gov, OpenAlex, Semantic Scholar e Crossref, em 18/12/2026 entre 04h45 e 05h15 UTC. Contexto “Pesquisa” e nenhum tipo de dado marcado, salvo onde indicado.

| Tema digitado | Consulta gerada | O que se perdeu | Resultado |
| --- | --- | --- | --- |
| Detecção de câncer de pele pela câmera do celular | detection skin cancer smartphone camera | nada | 49 artigos pertinentes, Potencial moderado (Europe PMC deu HTTP 503 e as fontes alternativas cobriram) |
| Medição de carga tumoral no PET/CT de linfoma de Hodgkin | pet/ct measurement tumor burden pet lymphoma | Hodgkin | 10 artigos sobre PET em linfomas em geral, Incubação |
| Predição de sepse neonatal na UTI neonatal (Apoio, 4 tipos de dado) | intensive care unit prediction sepsis | neonatal | Revisões de sepse em adultos, Promissor (média 73) |
| Detecção de fraude em contas hospitalares | detection hospital | fraude, contas | Ficha gerada com 1 artigo de doença cardiovascular |
| Previsão de faltas a consultas agendadas no ambulatório | prediction outpatient | faltas, consultas | Ficha gerada com 1 artigo de insuficiência cardíaca |
| Gota em pacientes com alta taxa de ácido úrico | gout patients discharge | ácido úrico; “alta” virou “discharge” | 2 artigos de gota, Incubação |
| Saúde mental de profissionais de saúde com burnout | mental health | burnout, profissionais | Saúde mental genérica, “Em avaliação clínica ativa” |
| Chatbot para orientar gestantes no pré-natal | pregnant women | chatbot, pré-natal | 4 artigos, nenhum sobre chatbot |
| Previsão de surtos de dengue com dados climáticos | prediction dengue data | surtos, clima | 6 artigos pertinentes, Incubação |
| Detecção de quedas em idosos com sensores domiciliares | detection elderly sensors home | quedas | 7 artigos, parte sobre outros usos de sensores |
| Classificação de nódulos pulmonares na tomografia | classification nodules pulmonary computed tomography | nada | 11 artigos, Incubação (média 46) |
| Mesmo tema em inglês: Lung nodule classification on chest CT | ct lung nodule classification chest | nada | 15 artigos, Potencial moderado (média 55) |
| Descrição longa de nódulos pulmonares (22 palavras) | 14 termos | fumantes | 4 artigos mantidos de 25, Incubação |
| Transcrição automática de consultas médicas | automated | transcrição, consultas | Sem busca: aviso de que não traduziu |
| Leitura automática de eletrocardiograma em unidades básicas de saúde | automated health | eletrocardiograma | Sem busca: aviso de que não traduziu |

Os dois últimos são o comportamento honesto que o briefing descreve. Os casos de fraude e de faltas são o contrário: a ficha sai, com cara de ficha, sobre outro assunto.

### Onde quebra primeiro (inferência a partir do código e da tabela)

- **Temas de gestão e operação:** o glossário é clínico. Fraude, absenteísmo, escalas, leitos e faturamento ficam reduzidos a “hospital” ou “outpatient”.
- **Nomes próprios e termos já em inglês:** Hodgkin, neonatal, chatbot e burnout são descartados porque não estão no glossário nem na lista curta de palavras inglesas aceitas.
- **Palavras com dois sentidos:** “alta” vira sempre “discharge” e “gota” vira sempre “gout”.
- **Descrições longas:** a consulta é uma lista de até 14 palavras sem estrutura. Quanto mais o pesquisador detalha, mais o ranking das bases se dispersa e pior fica o veredito.
- **Idioma:** o mesmo tema em português e em inglês muda de categoria de veredito (nódulos pulmonares: Incubação contra Potencial moderado), porque o glossário escolhe “pulmonary” e a literatura usa “lung”.
- **Filtro de pertinência:** basta um termo “forte” no título ou resumo. Palavras como hospital, outpatient e mental contam como fortes, então deixam passar artigos alheios.

### Versão completa (depende do código que não está no repositório)

- Pela documentação, a validação rejeita consulta com acento ou palavra em português. Isso pega vazamento, mas não pega perda de conceito: uma consulta sem “Hodgkin” passaria. Vale conferir no código se há checagem de que os conceitos centrais sobreviveram.
- A consulta salva e auditável na ficha é a salvaguarda certa. A pública deveria ter o mesmo.
- A análise em duas etapas é um bom desenho. O cache “por problema normalizado” precisa de prazo de validade visível, senão uma ficha nova pode sair com evidência antiga.

### Recomendações

1. Mostrar na pública, antes de buscar, a consulta em inglês e as palavras que não foram traduzidas, com opção de editar. Isso resolve a maior parte dos casos acima sem mudar o motor.
2. Manter palavras desconhecidas que já parecem inglês ou nome próprio (Hodgkin, neonatal, chatbot), em vez de descartá-las.
3. Usar o DeCS/MeSH da BIREME como fonte do glossário: é um vocabulário controlado em português, inglês, espanhol e francês, alinhado ao MeSH ([OPAS](https://www.paho.org/pt/noticias/14-9-2022-edicao-2022-do-decsmesh-encontra-se-disponivel)).
4. Montar a consulta por conceitos (sinônimos com OR dentro de cada conceito, AND entre 2 a 4 conceitos), em vez de uma lista de palavras.
5. No filtro de pertinência, exigir o conceito do problema (a doença ou o processo), não qualquer termo forte.
6. Criar um painel fixo de temas de teste, em português e inglês, rodado a cada mudança. A tabela acima pode ser o começo.

## 2. Riscos de evidência e governança

O maior risco é a ficha parecer mais firme do que a evidência que a sustenta: metade do veredito não vem da literatura, e os números de 0 a 100 sugerem uma precisão que a busca não tem.

### Como o veredito é calculado na versão pública (fato, linhas 1167 a 1201)

| Escore | Como é calculado | O que isso significa |
| --- | --- | --- |
| Força da evidência | 18 + proporção de revisões sistemáticas, meta-análises e ensaios randomizados entre os artigos mantidos × 90, + até 20 de bônus | Mede o topo do ranking de até 25 resultados, não a literatura. Uma revisão narrativa com “systematic review” no título conta como forte |
| Maturidade técnica | 15 + nº de artigos (máx. 35) + recentes × 1,2 (máx. 25) + ensaios × 3 (máx. 20) | Os ensaios usados aqui são o total bruto do ClinicalTrials.gov para 4 termos + “artificial intelligence”, não os que passaram no filtro |
| Impacto potencial | 64 se Pesquisa, 78 se Apoio à decisão | Constante. Não depende do tema |
| Viabilidade de dados | 30 + 13 por tipo de dado marcado (+8 se houver anotação de especialista), até 92 | Conta botões. Não avalia volume, qualidade nem rotulagem |
| Veredito | Média simples dos quatro: 68 ou mais é Promissor, 48 a 67 é Potencial moderado | Marcar quatro botões e escolher Apoio sobe a média em cerca de 18 pontos |

O selo “Em avaliação clínica ativa” aparece quando Força da evidência chega a 65 e o total bruto de ensaios é 2 ou mais. No teste de burnout, o total bruto era 421; os dois ensaios que passaram no filtro eram ioga assistida por IA e um app de bem-estar.

### Riscos, do mais ao menos grave (inferência)

1. **Ficha sobre outro tema:** é o erro mais caro, porque não se denuncia. Quem lê vê uma ficha bem formatada sobre fraude que na verdade se apoia em cardiologia.
2. **Veredito movido pelo formulário:** o caso de sepse neonatal saiu Promissor com revisões de sepse em adultos, puxado por Impacto 78 e Viabilidade 90.
3. **Selo clínico com ensaios genéricos:** “Em avaliação clínica ativa” é o tipo de frase que um gestor copia para um slide.
4. **Nenhuma avaliação da qualidade dos estudos:** o app conta tipos de estudo, mas não sabe se houve validação externa, se o estudo é prospectivo ou se a população é parecida com a brasileira.
5. **Síntese por modelo de linguagem na versão completa:** depende do código não exportado. Vale conferir se cada afirmação da síntese aponta para uma referência do pacote e se há instrução para não extrapolar além dos 8 resumos enviados.
6. **Detalhes de apresentação:** títulos do Europe PMC com marcação aparecem como código na tela (por exemplo “\<sup>18\</sup>F”), e o link das referências continua sem escape. São baixo risco, mas minam a confiança de quem lê.

### Salvaguardas de governança que faltam (recomendação)

- **Registro por ficha:** data e hora, versão do app e do glossário (ou do prompt e do modelo, na completa), consulta usada, fontes que responderam ou falharam, quantos resultados o filtro descartou e quais.
- **Escores em faixas com motivo:** trocar números de 0 a 100 por três faixas com a frase que justifica cada uma, e tirar Impacto e Viabilidade da média do veredito, mostrando os dois à parte como “premissas do pesquisador”.
- **Revisão humana nomeada:** nenhuma ficha vai para um cliente da consultoria sem o nome de quem revisou e a data.
- **Texto fixo de limite:** “leitura automatizada da literatura, não é revisão sistemática nem parecer regulatório” no topo da ficha, não só no rodapé da documentação.
- **O que o cliente digita:** o campo Problema pode receber informação confidencial da instituição e, na completa, esse texto vai para um serviço de modelo de linguagem. Isso precisa estar dito ao cliente e coberto em contrato.

### Contexto regulatório (fato, com fonte)

- A RDC 657/2022 da ANVISA regula software como dispositivo médico desde 1º/07/2022 e exclui software só de gestão administrativa e financeira ([Mattos Filho](https://www.mattosfilho.com.br/unico/marco-regulatorio-softwares/)). O próprio app não diagnostica paciente; por inferência minha, não é SaMD, mas os projetos que ele avalia muitas vezes serão.
- O PL 2338/2023, que regula IA no Brasil, foi aprovado pelo Senado e enviado à Câmara em 17/03/2025 ([Senado](https://www25.senado.leg.br/web/atividade/materias/-/materia/157233)). Em 16/12/2026 ainda aguardava parecer do relator na Câmara ([Antihype](https://antihype.com.br/c/ia/pl-2338-marco-legal-ia-camara-votacao-dezembro-2026/)). A ficha não deveria citar obrigações dele como vigentes.

## 3. NICE ESF, checagem Cochrane e o que falta

O NICE ESF e a Cochrane são boas referências, mas nenhum dos dois responde à pergunta que mais importa para um projeto em fase de ideia: a evidência que existe é confiável e se aplica à população e ao serviço do pesquisador?

### NICE ESF (fato, com fonte)

- O ESF é para equipes do NHS que avaliam uma tecnologia digital na hora de contratar ou comprar, e para as empresas que a vendem; não é obrigatório ([NICE, introdução](https://www.nice.org.uk/corporate/ecd7/chapter/introduction)).
- São 21 padrões em 5 grupos: fatores de desenho (1 a 9), descrever valor (10 a 13), demonstrar desempenho (14 a 16), entregar valor (17 e 18, incluindo impacto orçamentário e custo-efetividade) e implantação (19 a 21). O padrão 14 só vale para o tier C ([NICE, seção C](https://nice.org.uk/corporate/ecd7/chapter/section-c-evidence-standards-tables)).
- A atualização de agosto de 2022 acrescentou exigências para tecnologias com algoritmos adaptativos e alinhou as classes à regulação; a de 2021 renomeou os tiers para A, B e C ([NICE, atualizações](https://nice.org.uk/guidance/ecd7/chapter/Update-information)).

### Onde o enquadramento pode enganar (inferência)

- Na fase de ideia não existe produto. Boa parte dos 21 padrões (desenho, impacto orçamentário, implantação) não pode ser respondida por busca de literatura.
- Se a ficha mostra os 21 padrões com “o que a evidência sustenta”, o leitor pode ler isso como grau de conformidade. Não vi a saída da versão completa, então esta crítica depende de como ela aparece na tela.
- Sugestão: apresentar o checklist como “o que um produto deste tier precisaria demonstrar”, com três estados por padrão: há evidência publicada, não há, ou não dá para saber pela literatura.

### Checagem Cochrane (fato, testado em 18/12/2026)

A busca no Europe PMC filtrada pelo periódico Cochrane Database Syst Rev funciona, mas o ranking é ruidoso. Para “skin cancer” com smartphone ou IA, o primeiro resultado foi “Methotrexate for hand osteoarthritis”. A revisão pertinente veio em terceiro: “Smartphone applications for triaging adults with skin lesions that are suspicious for melanoma”, de dezembro de 2018, que concluiu que os apps com análise automática ainda não tinham acurácia suficiente ([Cochrane CD013192](https://www.cochrane.org/CD013192)). Para linfoma com PET, apareceu uma revisão de 2025 sobre terapia adaptada ao PET no Hodgkin, que interessa ao tema mas não fala de IA.

Inferência: “nenhuma revisão Cochrane encontrada” será o resultado mais comum em IA e quase não informa nada. Quando a revisão existe, pode ser antiga para uma área que muda em dois anos. A checagem precisa de filtro de pertinência, da data em destaque e de ser ampliada para revisões sistemáticas de qualquer periódico.

### O que fica de fora e deveria entrar na ficha (recomendação)

| Lacuna | Por que importa | Como entrar sem virar revisão sistemática |
| --- | --- | --- |
| Risco de viés dos estudos de modelos | É o que separa resultado inflado de resultado confiável | Citar o PROBAST+AI ([BMJ 2025](https://cris.maastrichtuniversity.nl/en/publications/probastai-an-updated-quality-risk-of-bias-and-applicability-asses/)) e mostrar 3 perguntas por artigo principal: houve validação externa? estudo prospectivo? amostra de mais de um centro? |
| População e serviço parecidos com os do pesquisador | Modelos degradam fora do serviço de origem | Marcar artigos com dados brasileiros ou latino-americanos |
| Viés de publicação | Resultados negativos de IA raramente são publicados | Frase fixa e contagem de ensaios registrados sem resultado publicado |
| Caminho regulatório | Muda prazo e custo do projeto | Pergunta direta: o uso pretendido é SaMD pela RDC 657/2022? |
| LGPD e CEP | Define se o projeto pode usar os dados que o pesquisador tem | Lembrar que a LGPD permite dado sensível sem consentimento para estudo por órgão de pesquisa, com anonimização sempre que possível (art. 11, II, c, e art. 13, [Aurum](https://www.aurum.com.br/blog/lgpd-comentada/art-11-a-13-lgpd/)), e que isso não dispensa o CEP |

Os textos de ANVISA, LGPD e CEP que a ficha pública já traz são genéricos e iguais para todo tema. Isso é aceitável como lembrete, mas não deve ser lido como avaliação regulatória.

## 4. Consultoria ou assinatura

Concordo com o briefing: começar por consultoria é o caminho mais sólido. Tenho duas ressalvas sobre como medir se o piloto deu certo.

### Por que a assinatura sozinha é frágil (fato e inferência)

- Fato: uma revisão de escopo de 2026 encontrou 65 ferramentas de IA e 25 modelos abertos para síntese de evidência, quase todas pagas, e recomenda revisão humana em todas as etapas ([Harasgama et al., JMIR 2026](https://www.jmir.org/2026/1/e81597)).
- Inferência: buscar e resumir literatura já é um serviço que o cliente encontra em várias ferramentas. O que é difícil de copiar é o julgamento sobre se aquela evidência serve para o serviço e os dados daquela instituição.
- Fato: num levantamento com 43 sistemas de saúde dos EUA, a falta de maturidade das ferramentas foi a barreira mais citada para adotar IA (77%), à frente de custo (47%) e regulação (40%). Imagem era a área mais implantada (90%), mas só 19% relataram alto sucesso em diagnóstico ([Poon et al., JAMIA 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12202002/)).
- Inferência: quem decide compra de IA tem mais dúvida sobre “isso funciona aqui?” do que falta de acesso a artigos. Isso favorece consultoria.

### Quem pagaria e por quê (hipótese a testar)

- Diretorias de inovação, de imagem ou de qualidade de grupos hospitalares, laboratórios e operadoras, antes de contratar uma solução de IA ou de abrir um projeto interno.
- O que compram é um parecer que ajude numa decisão concreta, com a realidade dos dados deles, e não a ficha em si.
- Nenhum número de preço, mercado ou conversão neste documento foi medido. Qualquer número que entrar na proposta deve vir marcado como hipótese até haver conversas com clientes.

### Por que um cliente não renovaria (inferência)

1. A conclusão parece genérica, igual à que sairia de uma ferramenta de busca com IA.
2. Nenhuma decisão de orçamento mudou depois do piloto.
3. A equipe interna aprende o método e passa a fazer sozinha.
4. Um erro visível na ficha (artigo fora do tema, selo clínico indevido) derruba a confiança no resto.

### O critério do piloto (recomendação)

O critério do briefing é bom: o piloto deve fazer a instituição adiar, acelerar ou redesenhar um investimento. Eu acrescentaria quatro coisas:

- Registrar por escrito, antes do piloto, qual decisão o cliente pretende tomar e com base em quê. Sem isso, qualquer resultado pode ser lido como sucesso.
- Contar “desistir do projeto” como sucesso, quando o parecer evita um gasto ruim.
- Voltar ao cliente 6 a 12 meses depois para ver se a decisão se manteve.
- Entregar só fichas revisadas por uma pessoa com formação na área. A ficha automática é rascunho de trabalho, não produto.

Um cuidado de governança: antes de oferecer o serviço a instituições, vale conferir se algum vínculo de trabalho atual cria conflito de interesse ou exige autorização. Não verifiquei isso e não é algo que a análise possa decidir.

## 5. O que testar primeiro

A ordem abaixo vai do que custa menos e revela mais até o que depende do Edson. Os testes 1 e 2 podem rodar na versão pública hoje; o 3 e o 4 dependem da versão completa.

| Teste | Temas | Critério de sucesso | Quem |
| --- | --- | --- | --- |
| 1. Painel fixo de 20 temas, em português e em inglês | 10 de imagem, 5 clínicos sem imagem, 5 operacionais (faltas, fraude, escalas, leitos, transcrição) | Nenhuma ficha com artigos de outro tema; nenhum termo central perdido sem aviso; veredito igual em português e inglês em pelo menos 80% | Rinzler roda, eu reviso a relevância |
| 2. Sensibilidade do veredito | 5 temas do painel, mudando só contexto e botões | O veredito não deve mudar de faixa só por marcar botões ou trocar pesquisa por apoio | Rinzler |
| 3. Mesmo painel na versão completa | Os 20 temas | A query salva mantém os conceitos centrais (Hodgkin, neonatal); taxa de abortos pela validação; tempo de cada etapa; segunda rodada vem do cache | Rinzler |
| 4. Checagem Cochrane | 5 temas com revisão conhecida (por exemplo apps para melanoma, CD013192) e 5 sem | Acha as 5 que existem, com a data visível; não mostra revisão fora do tema como se fosse do tema | Rinzler roda, eu confiro |
| 5. Uso real pelo Edson | Câncer de pele na versão pública; wearables na completa | Funciona no navegador e no celular; uma fonte fora do ar aparece como aviso claro; a ficha dá para ler no celular; o link compartilhado abre para quem não está logado | Edson |

Sugiro guardar as saídas do painel com data, para comparar depois de cada mudança. As APIs mudam a ordem dos resultados e saem do ar (no teste de hoje, o Europe PMC respondeu com erro 503 e o Semantic Scholar com limite de uso), então um mesmo tema pode variar de um dia para outro.

## Plano de melhorias para o Rinzler

O código fica com o Rinzler; aqui vai a ordem que eu sugiro, o que muda em cada passo, como testar e quando considerar pronto. Cada passo deve virar um commit separado, para dar para desfazer um sem perder os outros.

Há patches de uma avaliação anterior que servem de referência de abordagem. Eles foram feitos sobre o commit de 09/12 e não aplicam direto no código de 18/12; o melhor é ler a ideia e reescrever. Ficam na pasta de arquivos do projeto no Claude Duet, em melhorias-avaliacao, e o Edson pode repassá-los (0001 links e títulos, 0002 tradução e consulta visível, 0003 veredito, 0004 harness de teste).

### Passo 1. Painel de regressão antes de mexer

- **O que muda:** um roteiro que roda o código do index.html fora do navegador, com os 20 temas da seção 5. Para cada tema, guardar os termos esperados (por exemplo Hodgkin, PET, lymphoma), a consulta gerada, as palavras descartadas, os artigos mantidos e o veredito. Abordagem do patch 0004.
- **Como testar:** rodar no código atual e salvar a saída com data. Esse é o ponto de partida.
- **Pronto quando:** o roteiro mostra, tema a tema, quais termos esperados ficaram de fora e quantos artigos mantidos tratam do problema.

### Passo 2. Não perder o termo central em silêncio

- **O que muda:** a tradução mantém siglas, nomes próprios e palavras que já são termos em inglês (Hodgkin, PET/CT, burnout, chatbot) em vez de descartá-las. O glossário ganha os termos que faltaram nos testes, de preferência tirados do DeCS/MeSH: faltas a consultas (no-show), fraude (fraud), escala de enfermagem (nurse staffing), transcrição (transcription), eletrocardiograma (electrocardiogram), ácido úrico (uric acid), quedas (falls), gestantes (pregnant women), neonatal. A tela mostra a consulta em inglês, editável, e lista as palavras não traduzidas (abordagem do patch 0002). Se uma palavra que parece central ficar de fora, a análise só segue depois que a pessoa confirmar ou corrigir a consulta.
- **Como testar:** painel do passo 1, mais os 15 temas da tabela da seção 1.
- **Pronto quando:** nenhum tema perde termo central sem aparecer na tela; transcrição e ECG em UBS deixam de falhar sem busca.

### Passo 3. Artigo só entra se tratar do problema

- **O que muda:** o filtro de relevância passa a exigir o conceito do problema (a doença, o exame ou o processo), não só um termo forte qualquer. Vale para o Europe PMC e para as fontes alternativas. Se sobrarem menos artigos pertinentes que um mínimo (sugiro 3), o tema cai na regra de zero evidência e não gera ficha.
- **Como testar:** fraude em contas hospitalares e faltas a consultas não podem mais gerar ficha com artigo de cardiologia; sepse neonatal não pode usar só artigos de sepse em adultos.
- **Pronto quando:** zero fichas com artigos de outro tema no painel.

### Passo 4. Selo clínico e ensaios

- **O que muda:** a Maturidade e o selo “Em avaliação clínica ativa” passam a usar a contagem de ensaios depois do filtro, que já existe no código, e não o total bruto do ClinicalTrials.gov. A consulta de ensaios usa os termos de doença, exame e população em vez das 4 primeiras palavras.
- **Como testar:** burnout em profissionais de saúde não pode mais ganhar o selo com ensaios de ioga e de chatbot genérico.
- **Pronto quando:** o selo só aparece com pelo menos 2 ensaios pertinentes listados na ficha.

### Passo 5. Veredito só com o que vem da literatura

- **O que muda:** Impacto (hoje fixo em 64 ou 78) e Viabilidade (hoje contagem de botões) saem da média e vão para um quadro “Para você avaliar”. O veredito usa Evidência e Maturidade, em faixas com o motivo escrito ao lado. Evidência passa a contar revisões sistemáticas e ensaios randomizados; Maturidade, sinais de validação externa e estudos prospectivos. Abordagem do patch 0003.
- **Como testar:** teste 2 da seção 5: o mesmo tema, mudando só botões e contexto, não muda de faixa.
- **Pronto quando:** sepse neonatal com 4 botões não sai mais “Promissor” só por causa dos botões.

### Passo 6. Links e títulos

- **O que muda:** o link de cada referência só aceita endereço https e é escapado; títulos com marcação viram texto (“\[18F\]FDG” em vez do código). Abordagem do patch 0001. É pequeno e pode vir antes, se o Rinzler preferir.
- **Pronto quando:** nenhum título do painel mostra marcação e nenhum link usa outro esquema.

### Passo 7. Versão completa: Cochrane e NICE

- **O que muda:** a checagem Cochrane ganha filtro de pertinência e mostra a data da revisão; a busca é ampliada para revisões sistemáticas de qualquer periódico. O checklist do NICE passa a ter três estados por padrão (há evidência publicada, não há, não dá para saber pela literatura) e o título deixa claro que é o que um produto precisaria demonstrar.
- **Como testar:** teste 4 da seção 5.
- **Pronto quando:** este passo depende do código da versão completa, que eu não vi. O Rinzler define o critério exato; eu posso revisar a saída.

Depois de cada passo, rodar o painel e comparar com a saída anterior. Se o Rinzler mandar a saída do painel e a diferença de código de cada passo, eu reviso antes da publicação.

## 6. O que está certo e deve ficar

- **Zero evidência, sem ficha:** é a regra mais importante do produto. Sugiro só estendê-la para quando um termo central se perde ou quando nenhum artigo trata do problema.
- **Tradução local, sem serviço externo:** a descrição do pesquisador não sai do navegador para um tradutor. Vale manter e ampliar o glossário, não trocar por API.
- **Query salva e auditável na versão completa:** permite conferir por que a ficha saiu como saiu. Mostrar essa query também na tela da versão pública.
- **Análise em duas etapas, com nova tentativa isolada:** resolve o tempo esgotado sem esconder a falha.
- **Filtro determinístico dos ensaios:** previsível e testável. O ajuste necessário é usar a contagem filtrada no selo clínico.
- **Pesquisa separada de uso clínico, com textos de risco:** protege o pesquisador de ler um sinal de pesquisa como autorização de uso.
- **Aviso de falha por fonte e capturas datadas e marcadas:** honestidade sobre o que não foi consultado.
- **“Sem FI disponível” em vez de inventar fator de impacto:** mesmo espírito.
- **Busca só pelo problema, sem campo Área, ordenação do pesquisador:** concordo com as regras do produto listadas no briefing.
- **Critério do piloto e escolha pela consultoria:** concordo, com os acréscimos da seção 4.

## 7. O que não consegui verificar e fontes

### Limites desta análise

- Não consegui abrir o app no muse.ai: o navegador que uso foi bloqueado para esse site. Testei o código exportado no repositório (commit 003b439), que pode diferir do que está publicado.
- O código da versão completa não está no repositório. Validação da query, cache, saída do NICE ESF e síntese por modelo de linguagem foram avaliados só pela documentação.
- Os resultados das buscas variam com a ordem das APIs e com quedas de serviço; os números de 18/12/2026 são uma fotografia.
- Para recalcular escores, reimplementei as linhas de pontuação do index.html num roteiro de teste. Conferi contra a tela em poucos casos, não em todos.
- Não li o texto oficial da RDC 657/2022 (o site gov.br estava fora do alcance daqui); usei o resumo de um escritório de advocacia.
- Não avaliei questões de vínculo de trabalho, contrato ou propriedade intelectual.

### Fontes

- NICE ECD7, [introdução](https://www.nice.org.uk/corporate/ecd7/chapter/introduction), [tabelas de padrões](https://nice.org.uk/corporate/ecd7/chapter/section-c-evidence-standards-tables) e [histórico de atualizações](https://nice.org.uk/guidance/ecd7/chapter/Update-information)
- [Mattos Filho, marco regulatório de softwares médicos (RDC 657/2022)](https://www.mattosfilho.com.br/unico/marco-regulatorio-softwares/)
- [Senado, tramitação do PL 2338/2023](https://www25.senado.leg.br/web/atividade/materias/-/materia/157233)
- [PROBAST+AI, BMJ 2025](https://cris.maastrichtuniversity.nl/en/publications/probastai-an-updated-quality-risk-of-bias-and-applicability-asses/)
- [Poon et al., JAMIA 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12202002/)
- [Harasgama et al., JMIR 2026](https://www.jmir.org/2026/1/e81597)
- [Cochrane CD013192, apps para melanoma](https://www.cochrane.org/CD013192)
- [LGPD comentada, arts. 11 a 13](https://www.aurum.com.br/blog/lgpd-comentada/art-11-a-13-lgpd/)
- APIs consultadas nos testes: Europe PMC, OpenAlex, Semantic Scholar, PubMed (E-utilities), Crossref e ClinicalTrials.gov
