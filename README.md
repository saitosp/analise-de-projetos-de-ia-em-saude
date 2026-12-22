# Análise de Projetos de IA em Saúde

App web para analisar projetos promissores de inteligência artificial para problemas reais em medicina e saúde, sempre com base em evidências científicas atualizadas e confiáveis.

Versão pública para abrir no navegador e compartilhar:

https://muse.ai/s/analise-de-projetos-de-ia-em-saude-web-xjxh6xj5xwxgx0xgxz9/xq8LLUO9PIU2omBSVEhp8vtHk7fpDwOYLp3LbWJlm9E

> Estado documentado em 18/12/2026, após as 10 correções aprovadas por Edson a partir da avaliação crítica do Claude Duet. Este repositório traz o código exportado da versão pública e a documentação das duas versões. O código da versão completa não foi exportado para este repositório.
>
> **Atenção:** o código em `app/public/index.html` é a build pública nova (`pública v2026.12.22.1`, rodada 13, núcleo compartilhado v2026.12.22.1), exportada e ainda **não publicada**: o link público acima serve a `v2026.12.20.1` (rodadas 11+12), publicada em 21/12/2026 com aprovação de Edson. A build nova aguarda a medição do Claude Duet e a publicação diária de fim de dia, com aprovação própria de Edson no cartão — fonte única em `docs/estado-publicacao.md`, detalhe em `docs/briefing-2026-12-22-rodada-13.md`.

## O que o app faz

- **Analisar um problema:** descreva um problema real — população, exame ou desfecho — e receba uma ficha de projeto com nível de evidência, maturidade, impacto potencial, dados necessários, riscos e próximos passos. Pesquisa e uso clínico são avaliados separadamente, sempre.
- **Explorar por área:** só na versão completa. Escolha uma área, sem descrever um problema, e veja as frentes de IA mais promissoras nela, com evidência e escore de oportunidade.
- **Radar de Oportunidades:** só na versão completa, frentes promissoras da literatura recente, atualizadas semanalmente.
- **Buscar evidências:** busca livre na literatura, com a fonte de cada referência.
- **Ordenar referências por:** Relevância (padrão), Fator de impacto, Mais recentes, Mais citadas e Tipo de estudo. A escolha é feita a cada nova pesquisa. O fator de impacto usa o OpenAlex como proxy aberto; periódicos sem métrica aparecem como “sem FI disponível”, sem valor inventado.

## Duas versões

- **Pública — Análise de Projetos de IA em Saúde:** página estática, abre no navegador, pode ser compartilhada pelo link acima, não salva projetos e o Radar não atualiza sozinho. Código em `app/public/index.html`: build nova de 22/12/2026 (`pública v2026.12.22.1`, rodada 13), exportada para este repositório mas ainda não publicada no link (o link serve a v2026.12.20.1); aguarda medição do Duet e a publicação diária de fim de dia, com aprovação própria de Edson (fonte única: `docs/estado-publicacao.md`).
- **Completa — Análise de Projetos de IA em Saúde:** app com servidor dentro do Muse, sem link público. Salva projetos, atualiza o Radar semanalmente, gera a consulta em inglês no servidor com validação, e enquadra a ficha no NICE Evidence Standards Framework (Tier A/B/C e checklist de 21 padrões em três estados, sem linguagem de conformidade), com checagem de revisão Cochrane pertinente e ano em destaque.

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

## Correções de 18/12/2026

Dez correções aprovadas por Edson após a avaliação do Claude Duet (`docs/resposta-claude-duet-analise-conjunta.md`); detalhe e perguntas para a próxima rodada em `docs/briefing-2026-12-18-correcoes.md`:

1. Painel fixo de regressão de 20 temas PT/EN (sem ficha de outro tema, sem termo central perdido sem aviso, veredito estável PT/EN).
2. Termo central nunca some em silêncio: sem tradução/correspondência, há aviso (pública e completa).
3. Filtro de pertinência por conceito do problema, não por palavra solta (pública e completa).
4. Selo clínico só sustentado por ensaios que passaram pelo filtro (pública).
5. Média do veredito só com evidência + maturidade; Impacto e Viabilidade exibidos fora da média (pública e completa).
6. Títulos e links das referências limpos (pública e completa).
7. Governança e limite da ficha: versão registrada, aviso de confidencialidade e banner de limite — rascunho de priorização que exige revisão antes de apresentar a cliente ou instituição (pública e completa).
8. Critério do piloto com decisão prévia registrada, desistir como sucesso quando a evidência não sustenta e revisita em 6–12 meses (método genérico documentado em `docs/correcoes-8-10-documentacao.md`; documentos comerciais não são publicados neste repositório).
9. NICE ESF em três estados, sem linguagem de conformidade (só completa).
10. Cochrane só se pertinente, com ano em destaque e alerta de antiga (só completa; na pública não se aplica).

### Rodada 2 (18/12/2026, após a reavaliação do Duet)

A reavaliação do Duet (`docs/reavaliacao-claude-duet-2026-12-18.md`) achou 4 correções funcionando, 3 em parte (ficha de conceito vizinho em temas novos; escores não comparáveis) e 3 não conferíveis por não estarem no repositório. A rodada 2 respondeu com: filtro exigindo todo conceito central do problema (com sinônimos e âncora de centralidade) e busca por conceitos; filtro de IA + ano mínimo 2015 em todas as fontes, com HTTP 429 registrado sem repetição; glossário/avisos corrigidos; selo de evidência escassa com menos de 3 artigos pertinentes (zero sem ficha, sem mínimo rígido); faixas com motivo, números auditáveis e aviso de não comparabilidade entre temas; governança expandida; paridade pública↔completa do núcleo compartilhado, item a item no briefing; e documentação conferível das correções 8–10. Detalhe, decisões de Edson, paridade e aviso sobre a versão completa privada em `docs/briefing-2026-12-18-rodada-2.md`.

Medição com o mesmo método da linha de base (painel 20 + 3 críticos + reserva 12; detalhe em `docs/painel-regressao-e-reserva-2026-12-18.md`): painel 13 limpos/6 parciais/1 fora → 6/14/0; críticos 0/0/3 → 2/1/0; reserva 1/6/5 → 2/8/2. O recorte deixou de se perder (prematuridade sem retinopatia diabética; hanseníase 3/3; gota sem artigos de 1899–1986), mas temas antes limpos com poucos mantidos agora diluem no título com até 25 pertinentes, e cancelamento de cirurgias eletivas e extração de diagnósticos seguem fora do recorte nos títulos. A v2026.12.18.6 foi publicada em 19/12/2026 pela aprovação do cartão, apesar da decisão de pulá-la; a rodada 10 (`pública v2026.12.19.4`) foi publicada em 20/12/2026 de madrugada, após conferência do Duet (132/132) e aprovação de Edson; a build das rodadas 11+12 (`pública v2026.12.20.1`) foi publicada em 21/12/2026 com aprovação de Edson; a build da rodada 13 (`pública v2026.12.22.1`) está exportada neste repositório e **não publicada** — aguarda medição do Duet e aprovação própria na publicação diária (ver `docs/estado-publicacao.md` e `docs/briefing-2026-12-22-rodada-13.md`); testes ao vivo dele adiados, sem pressa.

Validação em ambiente de teste: na pública, os temas do painel que antes geravam fichas de outro assunto (fraude→cardiologia, faltas→insuficiência cardíaca, Hodgkin perdido) passaram a gerar consultas corretas e pertinentes, com nódulos PT/EN idênticos. Na completa, wearables, pele/smartphone, TMTV em Hodgkin e sepse neonatal rodaram ponta a ponta em sandbox, com a Cochrane de teledermatologia (2018) pertinente e alertada como antiga. Limites: escores mais baixos, HTTP 429 de OpenAlex/Semantic Scholar em rodadas repetidas reportado como fonte que falhou, e captura offline de alguns temas filtrando para zero com mensagem honesta e sem ficha. Teste ao vivo de Edson pendente, sem pressa.

## Autoria

- **Edson Saito** (`saitosp`): autor e decisor — aprova o que entra e se a build pública nova é publicada.
- **Rinsler** (Muse, assistente de Edson): código e briefing do que mudou. Commits feitos por Rinsler pelo conector do GitHub saem com a conta `saitosp` e trailer `Co-Authored-By: Rinsler (Muse)`; Rinsler não tem conta GitHub própria e não aparece na lista de contribuidores (ali só entra conta GitHub com commits).
- **Claude Duet**: olhar crítico — avaliação que originou as 10 correções e próxima rodada de avaliação sobre a versão nova.

## Escopo

Amplo: medicina e saúde em geral, com destaque para medicina nuclear e PET/CT, segmentação em CT e MRI, DICOM e MONAI, e ferramentas abertas como MOOSE, autoPET e TMTV-Net.

## Aviso importante

- Só para pesquisa. Os escores são uma leitura transparente da literatura e não substituem revisão sistemática, avaliação de comitê nem decisão clínica.
- Nenhum dado de paciente é coletado pela versão pública.
- Testes ao vivo no navegador do autor, com os temas de câncer de pele por câmera de celular (versão pública) e wearables (versão completa), ainda estavam pendentes em 18/12/2026, sem pressa; a validação registrada até aqui foi em ambiente de teste/sandbox. A build pública nova deste repositório ainda não foi publicada no link.

## Licença

Conteúdo deste repositório: a definir pelo autor.
