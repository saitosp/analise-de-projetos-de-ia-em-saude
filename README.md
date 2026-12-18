# Análise de Projetos de IA em Saúde

App web para analisar projetos promissores de inteligência artificial para problemas reais em medicina e saúde, sempre com base em evidências científicas atualizadas e confiáveis.

Versão pública para abrir no navegador e compartilhar:

https://muse.ai/s/analise-de-projetos-de-ia-em-saude-web-xjxh6xj5xwxgx0xgxz9/xq8LLUO9PIU2omBSVEhp8vtHk7fpDwOYLp3LbWJlm9E

> Estado documentado em 18/12/2026. Este repositório traz o código exportado da versão pública e a documentação das duas versões. O código da versão completa não foi exportado para este repositório.

## O que o app faz

- **Analisar um problema:** descreva um problema real — população, exame ou desfecho — e receba uma ficha de projeto com nível de evidência, maturidade, impacto potencial, dados necessários, riscos e próximos passos. Pesquisa e uso clínico são avaliados separadamente, sempre.
- **Explorar por área:** só na versão completa. Escolha uma área, sem descrever um problema, e veja as frentes de IA mais promissoras nela, com evidência e escore de oportunidade.
- **Radar de Oportunidades:** só na versão completa, frentes promissoras da literatura recente, atualizadas semanalmente.
- **Buscar evidências:** busca livre na literatura, com a fonte de cada referência.
- **Ordenar referências por:** Relevância (padrão), Fator de impacto, Mais recentes, Mais citadas e Tipo de estudo. A escolha é feita a cada nova pesquisa. O fator de impacto usa o OpenAlex como proxy aberto; periódicos sem métrica aparecem como “sem FI disponível”, sem valor inventado.

## Duas versões

- **Pública — Análise de Projetos de IA em Saúde:** página estática, abre no navegador, pode ser compartilhada pelo link acima, não salva projetos e o Radar não atualiza sozinho. Código em `app/public/index.html`, exportado em 18/12/2026 a partir da build publicada em 10/12/2026.
- **Completa — Análise de Projetos de IA em Saúde:** app com servidor dentro do Muse, sem link público. Salva projetos, atualiza o Radar semanalmente, gera a consulta em inglês no servidor com validação, e enquadra a ficha no NICE Evidence Standards Framework (Tier A/B/C e checklist de 21 padrões), com checagem de revisão Cochrane.

## Fontes de evidência e busca em inglês

A análise consulta Europe PMC, PubMed e ClinicalTrials.gov, com OpenAlex, Semantic Scholar e Crossref como fontes alternativas quando uma base falha. Cada referência indica de qual fonte veio, e a ficha avisa por fonte quando uma busca falha.

A busca nas bases é feita em inglês técnico, porque essas bases indexam a literatura em inglês. A busca é construída só a partir do texto do problema:

- **Na versão pública**, a tradução do português para o inglês técnico é feita por um glossário médico embutido na página, sem nenhum serviço externo de tradução. Frases compostas são traduzidas primeiro (por exemplo, “câncer de pele” vira “skin cancer” e “câmera do celular” vira “smartphone camera”), a correspondência ignora acentos e plurais, e palavra em português sem tradução no glossário é descartada, nunca enviada como se fosse inglês. Se nenhum termo central for traduzido, a página avisa e não gera ficha. Depois da busca, um filtro de pertinência descarta resultados cujo título ou resumo não contenha um termo central do tema.
- **Na versão completa**, a consulta em inglês é gerada no servidor e validada antes da busca: se contiver acento ou palavra em português, é gerada de novo uma vez; se falhar de novo, a análise para com mensagem honesta, sem buscar em português cru. A consulta usada fica salva e aparece na ficha, para auditoria.

## Regras vigentes

- Sem campo Área nem exemplos no formulário de análise; “Explorar por área” é um modo separado, só na versão completa.
- O Contexto é só o estágio da iniciativa: “Pesquisa / estudo piloto” ou “Apoio à decisão (uso clínico futuro)”.
- Se a busca específica retornar zero evidência específica, a versão pública exibe “Não foi encontrada evidência específica para este tema” e não gera ficha — sem fallback genérico.
- Pesquisa e uso clínico são separados sempre; sem dados de paciente.

## Escopo

Amplo: medicina e saúde em geral, com destaque para medicina nuclear e PET/CT, segmentação em CT e MRI, DICOM e MONAI, e ferramentas abertas como MOOSE, autoPET e TMTV-Net.

## Aviso importante

- Só para pesquisa. Os escores são uma leitura transparente da literatura e não substituem revisão sistemática, avaliação de comitê nem decisão clínica.
- Nenhum dado de paciente é coletado pela versão pública.
- Testes ao vivo no navegador do autor, com os temas de câncer de pele por câmera de celular (versão pública) e wearables (versão completa), ainda estavam pendentes em 18/12/2026; a validação registrada até aqui foi em ambiente de teste.

## Licença

Conteúdo deste repositório: a definir pelo autor.
