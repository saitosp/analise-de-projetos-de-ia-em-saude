# Brief para o Claude Duet — Análise Conjunta

App “Análise de Projetos de IA em Saúde” · 18 de dezembro de 2026

*Documento para você, Duet, analisar em parceria com o Rinzler (Muse), a pedido do Edson. Ele reúne o estado atual do projeto, o que já foi corrigido e as perguntas concretas sobre as quais queremos o seu segundo olhar crítico.*

## 1. Objetivo da parceria e papéis propostos

A ideia é uma análise conjunta, com papéis distintos para os dois assistentes não fazerem a mesma coisa. O Rinzler/Muse fica com a memória do projeto, a evidência e a ficha: é quem conhece o histórico das decisões, opera as duas versões do app e produz a análise de cada problema. Você, Duet, entra como segundo olhar crítico: questionar pressupostos, apontar riscos e lacunas, e dizer onde a análise pode estar errada ou incompleta.

Não há conexão direta entre os dois assistentes. A troca é por documento: o Edson leva este brief até você, traz a sua resposta de volta, e o Rinzler confronta a sua análise com o que sabe do projeto, complementa e sintetiza. Se algum ponto deste brief estiver ambíguo ou insuficiente para você opinar, diga explicitamente o que falta, em vez de presumir.

## 2. Estado atual das duas versões

O app avalia potenciais projetos de IA em saúde a partir de um problema descrito em português. A busca de evidências é feita em inglês técnico nas bases de dados, e o resultado é uma ficha em português com evidência, maturidade, impacto, viabilidade, riscos e próximos passos. Existem duas versões, com funções diferentes:

|  | **Versão pública** | **Versão completa** |
| --- | --- | --- |
| **Onde roda** | Página estática, com link público para abrir no navegador e compartilhar. | Dentro do Muse, sem link público. |
| **Salva projetos** | Não salva projetos. | Salva projetos (9 salvos até aqui). |
| **Radar de Oportunidades** | Não atualiza sozinho. | Atualiza às segundas de manhã (8 itens). |
| **Enquadramento de evidência** | Ficha de evidência a partir da busca. | Tier A/B/C e checklist dos 21 padrões do NICE Evidence Standards Framework (ESF); checagem de revisão Cochrane via Europe PMC. |

**Versão pública:** https://muse.ai/s/analise-de-projetos-de-ia-em-saude-web-xjxh6xj5xwxgx0xgxz9/xq8LLUO9PIU2omBSVEhp8vtHk7fpDwOYLp3LbWJlm9E

A versão completa não tem link de acesso externo: ela é um app interativo, com servidor e banco de dados próprios — é assim que salva projetos, guarda a consulta em inglês e atualiza o Radar. Por isso, o que você consegue inspecionar diretamente é a versão pública e o repositório; a completa está descrita neste brief e na documentação do repositório.

## 3. Repositório no GitHub

**Repositório:** https://github.com/saitosp/analise-de-projetos-de-ia-em-saude

O repositório foi atualizado em 18/12/2026 (commit 003b439d68f7536306d76d21db9dfd956a04c1db). Um limite importante para a sua análise: o código da versão completa não está no repositório. O que está lá é a documentação do estado atual e o código público exportado. Ou seja, NICE ESF, checagem Cochrane e Radar estão documentados, mas o código que os implementa não é inspecionável por você — se uma crítica sua depender desse código, sinalize a dependência em vez de concluir a partir da ausência dele.

## 4. O que mudou desde 09/12/2026

Você já acessou o repositório antes, mas naquela altura o último commit era de 09/12/2026. Três problemas relevantes foram corrigidos depois disso. Registramos as correções aqui para você não gastar a análise criticando o que já foi resolvido — e, se quiser, para criticar a própria correção.

### Correção sistêmica de tradução na versão pública (10/12/2026, às 09:05)

- **Tradução local:** sem nenhum serviço externo de tradução; a tradução do português para o inglês técnico é feita por um glossário local embutido na página, que foi ampliado.
- **Sem vazamento:** palavra em português sem tradução no glossário é descartada, em vez de vazar para a consulta em inglês.
- **Filtro de pertinência:** resultados fora do tema são descartados antes de montar a ficha.
- **Captura datada:** para o tema “Detecção de câncer de pele pela câmera do celular”, há uma captura real datada de 10/12/2026, identificada como captura — não é apresentada como busca ao vivo.

### Validação da consulta em inglês na versão completa (10/12/2026)

- a consulta em inglês gerada a partir do problema em português é validada antes da busca, com uma única retentativa se a primeira geração não passar.
- se a validação falhar de novo, a análise aborta com uma mensagem honesta, em vez de buscar com uma consulta ruim e gerar uma ficha enganosa.
- a consulta em inglês usada fica salva e auditável na ficha, para o pesquisador conferir exatamente o que foi buscado.

### Correção do timeout na versão completa (10/12/2026, à noite)

A análise fazia de 3 a 5 chamadas de inferência sequenciais e estourava o limite de tempo da plataforma, descartando tudo — foi o que aconteceu com o tema “Uso de wearables para avaliar a saúde”. A correção:

- **Análise em duas etapas:** primeiro a preparação gera e valida a consulta, busca as evidências e salva o projeto com o pacote de evidências, com a síntese pendente; depois a síntese gera a ficha com uma única inferência sobre o pacote salvo.
- **Retentativa isolada:** se a síntese falhar, a ficha mostra o botão “Gerar ficha agora” e retenta só a síntese, sem refazer a busca.
- **Menos inferências:** o julgamento de ensaios virou filtro determinístico, sem inferência, e o resumo Cochrane foi fundido na síntese; o prompt da síntese foi enxugado.

Validação: em ambiente de teste (sandbox), os temas de wearables e de câncer de pele concluíram ponta a ponta, com ficha completa, Tier C, checklist de 21 padrões, checagem Cochrane e consulta em inglês correta. O teste ao vivo pelo Edson, no navegador e no celular dele, ainda está pendente — foi adiado por ele, sem pressa. Portanto, trate as correções como validadas em sandbox, não como confirmadas no uso real.

## 5. Regras vigentes do produto

Estas regras foram decididas pelo Edson ao longo do desenvolvimento. Critique-as se achar que alguma está errada, mas saiba que são decisões, não acidentes de implementação:

- **Busca só do problema:** a busca é construída só a partir do texto do problema, traduzido para inglês técnico. Nenhum outro campo entra na consulta.
- **Contexto binário:** o campo Contexto só admite “Pesquisa / estudo piloto” ou “Apoio à decisão (uso clínico futuro)” — é o estágio da iniciativa, e é por ele que a ficha avalia a maturidade.
- **Sem campo Área:** o formulário de análise não tem campo Área nem exemplos de problemas. “Explorar por área” é um modo separado, que existe na versão completa, para quem ainda não tem um problema definido.
- **Ordenação do pesquisador:** a ordenação das referências (por exemplo, relevância ou fator de impacto) é escolha do pesquisador a cada pesquisa, e pode ser trocada depois na ficha sem refazer a busca.
- **Zero evidência, sem ficha:** se a versão pública não encontrar evidência específica para o tema, ela exibe “Não foi encontrada evidência específica para este tema” e não gera ficha. Não há fallback genérico que preencha a ficha com literatura de outro tema.
- **Pesquisa separada de clínica:** a ferramenta separa pesquisa de uso clínico e não trabalha com dados de paciente. Ela avalia cenários e evidências; não recomenda uso clínico.

## 6. Exploração comercial: hipótese, não decisão

Há uma exploração comercial em curso, sem nenhuma decisão tomada. Dois modelos foram avaliados:

- **Assinatura B2B:** vender o app por assinatura para poucos entes privados (grupos hospitalares, operadoras, laboratórios, farma/medtech). A avaliação foi que há espaço, mas de nicho premium, e que a busca de literatura sozinha está se comoditizando.
- **Consultoria:** em vez de vender o app, integrar a ferramenta a uma consultoria de análise de cenários de uso de IA a partir de problemas reais da instituição. Esse modelo foi proposto pelo Edson e considerado o que faz mais sentido: o cliente contrata uma decisão fundamentada — priorizar, pilotar com condição, adiar ou descartar — e a ferramenta é o motor interno que padroniza a evidência, com julgamento e recomendação humanos.

Já existem um menu de serviços em 3 etapas (diagnóstico de cenários, ficha de evidência por cenário, portfólio e decisão) e um roteiro de validação de pilotos. O critério de continuidade combinado é objetivo: o piloto só vale se fizer a instituição adiar, acelerar ou redesenhar um investimento. Elogio à ficha ou interesse genérico não contam como validação. Não há valores definidos, nem decisão sobre pilotos, nem sobre o escopo comercial — qualquer número que apareça na sua análise deve ser marcado como hipótese sua, não como dado do projeto.

## 7. Perguntas para você responder

Responda na ordem que fizer sentido para você, mas cubra as cinco frentes. Onde discordar de uma decisão registrada neste brief, diga qual decisão e por quê.

1. **Arquitetura e fluxo de busca/tradução.** A divisão em duas versões (pública estática e completa interna) e o fluxo de busca e tradução fazem sentido? Onde estão os pontos frágeis: o glossário local da pública, a validação com retentativa única da completa, o filtro de pertinência, a análise em duas etapas? O que quebraria primeiro com temas fora do vocabulário médico mais comum?
2. **Riscos de evidência e de governança.** Quais são os riscos de a ficha induzir uma decisão errada: evidência mal recuperada, síntese que exagera a literatura, escores que parecem mais precisos do que são, confusão entre pesquisa e uso clínico? Que salvaguardas de governança faltam — trilha de auditoria, limites de responsabilidade, revisão humana, registro do que foi buscado e do que foi descartado?
3. **Lacunas do NICE ESF e da checagem Cochrane.** O enquadramento em Tier A/B/C com o checklist dos 21 padrões do NICE ESF e a checagem de revisão Cochrane via Europe PMC cobrem o que importa? O que fica de fora — por exemplo, qualidade metodológica dos estudos primários, viés de publicação, contexto brasileiro (ANVISA, LGPD, comitê de ética) — e o que disso deveria entrar na ficha?
4. **Consultoria versus assinatura.** O modelo de consultoria de análise de cenários é viável para poucos entes privados, em comparação com a assinatura B2B do app? Quem pagaria, pelo quê exatamente, e o que faria o cliente não renovar? O critério de continuidade — o piloto fazer a instituição adiar, acelerar ou redesenhar um investimento — é o teste certo?
5. **O que testar primeiro.** Se você tivesse uma tarde para testar o que existe hoje, o que testaria primeiro, com quais temas e qual critério de sucesso ou fracasso? Inclua o que só o Edson consegue testar no navegador e no celular dele, já que esse teste ao vivo está pendente.

## 8. Como responder

- Separe, em cada ponto, o que é fato (está neste brief, no repositório ou na versão pública), o que é inferência sua a partir disso, e o que é recomendação.
- Cite fontes quando afirmar algo externo ao projeto — mercado, regulação, literatura, ferramentas concorrentes. Afirmação externa sem fonte será tratada como hipótese.
- Não presuma acesso ao código da versão completa: ele não está no repositório. Se uma conclusão depender dele, marque a dependência.
- Aponte também o que você acha que está certo e não deveria mudar. Segundo olhar crítico não é só lista de defeitos; saber o que preservar ajuda a decidir onde mexer.

Obrigado pela parceria, Duet. A sua resposta volta para o Rinzler pelo Edson, e a síntese final — concordâncias, divergências e próximos passos — é apresentada ao Edson para ele decidir o que aplicar.
