# Arquitetura

> Estado documentado em 18/12/2026, após as 10 correções aprovadas por Edson e a rodada 2 de 18/12/2026 (ver `docs/briefing-2026-12-18-correcoes.md` e `docs/briefing-2026-12-18-rodada-2.md`, com a seção de paridade pública↔completa).

## Visão geral

O app tem duas versões, com nomes exibidos para distinguir de bate o olho:

- **Pública — Análise de Projetos de IA em Saúde (estática):** página web que roda no navegador do visitante. Busca as bases de evidência direto do navegador, sem salvar projetos e sem atualizar o Radar sozinha. Código exportado em `app/public/index.html`: build nova de 20/12/2026 (`pública v2026.12.20.1`, rodadas 11+12), ainda **não publicada** — o link público serve a v2026.12.19.4 (rodada 10, publicada em 20/12/2026 de madrugada); a build nova aguarda a medição do Claude Duet e a publicação diária de fim de dia, com aprovação própria de Edson (fonte única: `docs/estado-publicacao.md`).
- **Completa — Análise de Projetos de IA em Saúde (no Muse):** app com servidor, sem link público, que salva os projetos, atualiza o Radar de Oportunidades semanalmente e busca as bases no servidor. O código da versão completa não foi exportado para este repositório; esta documentação descreve o comportamento.

## Fluxo de análise

1. O pesquisador descreve um problema real, escolhe o Contexto e informa os dados que já tem. Não há campo Área nem exemplos no formulário de análise em nenhuma das versões.
2. A busca é construída só a partir do texto do problema, traduzido para inglês técnico (ver “Busca em inglês” abaixo). Contexto, dados e objetivo não mudam a lista de artigos e ensaios; mudam a leitura da ficha, a viabilidade, os riscos, a prontidão, a nota regulatória e os próximos passos.
3. A análise consulta Europe PMC, PubMed e ClinicalTrials.gov, com OpenAlex, Semantic Scholar e Crossref como fontes alternativas.
4. A ficha é gerada com veredito, escores de evidência, maturidade, impacto e viabilidade, prontidão separada para pesquisa e uso clínico, dados necessários, riscos, notas regulatórias (ANVISA/LGPD/CEP) e próximos passos. Desde 18/12/2026, a média do veredito usa só evidência + maturidade; Impacto e Viabilidade são exibidos fora da média. A ficha registra a versão do app, traz aviso de confidencialidade e banner de limite (rascunho de priorização, exige revisão antes de apresentar a cliente ou instituição), e títulos/links das referências vão limpos.
5. Cada referência indica sua fonte. Se uma fonte falhar, a ficha avisa qual foi.
6. Se a busca específica ao vivo retornar 0 artigos e 0 ensaios, a versão pública exibe “Não foi encontrada evidência específica para este tema” e não gera ficha — sem fallback genérico para literatura genérica.

## Busca em inglês

As bases indexam a literatura em inglês, então a consulta vai em inglês técnico nas duas versões. Em inglês digitado pelo usuário, o problema não existe; o risco é só na tradução do português.

### Versão pública: glossário local, sem serviço externo

Correção sistêmica publicada em 10/12/2026, depois de um teste em que “Detecção de câncer de pele pela câmera do celular” retornou só cardiologia, porque a consulta tinha vazado em português (`detection cancer pele celular`).

- Nenhuma chamada a serviço externo de tradução. A tradução é 100% local, por glossário médico embutido na página, com centenas de termos e frases compostas traduzidas antes das palavras isoladas: “câncer de pele” → “skin cancer”, “câmera do celular” → “smartphone camera”, “celular” → “smartphone”, “pele” → “skin”.
- Correspondência sem acento e com plurais tratados.
- Regra estrita: palavra em português sem tradução é descartada da consulta, nunca enviada como inglês. Se nenhum termo central for traduzido, a página mostra aviso honesto e não gera ficha nem busca genérica.
- Filtro de pertinência pós-busca por conceito do problema (desde 18/12/2026): só entram artigos e ensaios pertinentes aos conceitos centrais do tema, não por palavra solta. Termo central sem tradução não some em silêncio: a página avisa. O selo clínico só aparece sustentado por ensaios que passaram por esse filtro.
- Capturas reais datadas de temas frequentes (08/12/2026 e, para câncer de pele por câmera de celular, 10/12/2026) são usadas só quando nenhuma base responde ao vivo, com a data indicada na ficha.

### Versão completa: consulta gerada e validada no servidor

- Não há dicionário fixo: o servidor gera a consulta em inglês por inferência, a partir do texto em português.
- Desde 10/12/2026, a consulta é validada antes de qualquer busca: se contiver acento ou palavra em português, é rejeitada e gerada de novo uma vez; se a inferência ou a validação falhar duas vezes, a análise para com mensagem honesta de que não foi possível traduzir o tema, sem enviar texto em português às bases.
- A consulta usada fica salva no projeto e aparece na ficha, para auditoria. Projetos anteriores ao registro mostram que a consulta não foi registrada na época.
- Exceção: na busca livre da versão completa, a consulta vai como foi digitada; português digitado ali vai cru para as bases.

## Análise em duas etapas na versão completa

Correção aplicada em 10/12/2026, depois de timeouts repetidos de inferência descartarem a análise inteira sem gerar ficha.

1. **Preparação:** gera e valida a consulta em inglês, busca as evidências em paralelo e salva o projeto com o pacote de evidências, com a síntese pendente.
2. **Síntese:** gera a ficha com uma única inferência sobre o pacote salvo. Se ela falhar, a ficha do projeto mostra “Gerar ficha agora” e retenta só a síntese, sem refazer a busca.

O julgamento de relevância dos ensaios virou filtro determinístico, sem inferência; o resumo da revisão Cochrane foi fundido na síntese; o prompt da síntese foi enxugado (no máximo 8 artigos, resumos curtos); há cache da consulta e da recuperação por problema normalizado, timeouts explícitos e registro de duração por etapa.

## NICE ESF e Cochrane (só na versão completa)

Fase 1 aplicada em 09/12/2026, mantendo a versão pública intocada como garantia de retorno:

- Classificação Tier A/B/C pela finalidade da tecnologia.
- Checklist dos 21 padrões do NICE Evidence Standards Framework, com o que a evidência sustenta e o que falta, na ficha. Desde 18/12/2026, em três estados e sem linguagem de conformidade.
- Radar com triagem por impacto, prevalência, prontidão e risco.
- Checagem de revisão Cochrane antes da ficha, feita via Europe PMC filtrado pelo periódico Cochrane Database of Systematic Reviews, porque o acesso automatizado direto à Cochrane Library é recusado. Desde 18/12/2026, a revisão só entra se pertinente ao tema, com o ano em destaque e alerta quando antiga; conclusão vazia é declarada como vazia (validado em sandbox com teledermatologia, Cochrane 2018 pertinente e alertada). A confirmação ao vivo pelo autor ainda estava pendente em 18/12/2026.

## Contexto

O Contexto é só o estágio da iniciativa, com duas opções: “Pesquisa / estudo piloto” e “Apoio à decisão (uso clínico futuro)”. “Triagem / priorização de fila” e “Gestão e eficiência operacional” foram removidas em 09/12/2026 porque não são estágios e distorciam a leitura de maturidade; o tipo de problema já vem da descrição do problema.

## Ordenação de referências

A cada nova pesquisa o pesquisador escolhe: Relevância (padrão), Fator de impacto, Mais recentes, Mais citadas ou Tipo de estudo. O fator de impacto usa o OpenAlex como proxy aberto; sem métrica, a referência aparece como “sem FI disponível”, sem valor inventado. Na versão pública o seletor fica sempre visível no formulário, antes da análise.

## Ensaios

Os ensaios do ClinicalTrials.gov passam por filtro de relevância ao problema. Quando nenhum ensaio é diretamente sobre o tema, a ficha diz isso, em vez de listar ensaios alheios.

## Explorar por área

Só na versão completa. Sem descrever um problema, o pesquisador escolhe uma área e recebe de 4 a 6 frentes promissoras, com problema, por que agora, nível de evidência, escore de oportunidade e evidências. O botão “Transformar em projeto” leva a frente para o formulário de análise.

## Radar

Só na versão completa, com atualização semanal. “Atualizar radar” distingue atualização real, “bases responderam mas sem artigos recentes” e “nenhuma base respondeu”, com o erro por fonte, e mostra a mensagem no cliente. Em falha ou vazio, o Radar atual é mantido.

## Painel de regressão e validação de 18/12/2026

Painel fixo de 20 temas PT/EN, com linha de base da avaliação do Claude Duet e critérios: nenhuma ficha com artigo de outro tema, nenhum termo central perdido sem aviso, veredito estável entre PT e EN. Antes das correções, o painel crítico reproduzia os bugs (fraude em contas→cardiologia, faltas a consultas→insuficiência cardíaca, Hodgkin perdido, entre outros). Depois, em ambiente de teste: consultas corretas e pertinentes nos temas do painel, nódulos PT/EN idênticos, selo só com ensaios filtrados, Impacto/Viabilidade fora da média. Na completa (sandbox): wearables, pele/smartphone, TMTV em Hodgkin e sepse neonatal ponta a ponta.

## Limitações conhecidas

- A versão pública depende da rede do navegador do visitante: se todas as bases forem bloqueadas, temas sem captura datada não geram ficha ao vivo.
- O glossário local da versão pública é amplo, mas finito: tema cujos termos centrais não estejam no glossário resulta em aviso honesto, não em busca em português.
- Os escores são uma leitura transparente da literatura, não uma revisão sistemática, e não substituem avaliação clínica, regulatória ou jurídica.
- Escores mais baixos após as correções de 18/12/2026 (filtro mais estrito e média sem impacto/viabilidade) — esperado, a conferir se não achatou demais.
- HTTP 429 de OpenAlex/Semantic Scholar em rodadas repetidas, reportado na ficha como fonte que falhou.
- Captura offline de alguns temas pode filtrar para zero e resultar na mensagem honesta de evidência específica não encontrada, sem ficha.
- A build pública nova deste repositório ainda não foi publicada; o link serve a versão anterior.
- Testes ao vivo pelo autor ainda pendentes em 18/12/2026, sem pressa: câncer de pele por câmera de celular na versão pública e wearables na versão completa. A validação registrada foi em ambiente de teste/sandbox.
