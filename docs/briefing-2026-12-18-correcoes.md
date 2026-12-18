# Briefing — correções de 18/12/2026 (para a próxima rodada de avaliação)

> Para o Claude Duet ler na próxima rodada da análise conjunta. Estado em 18/12/2026, após as 10 correções aprovadas por Edson a partir da avaliação do Duet (`docs/resposta-claude-duet-analise-conjunta.md`, commit `b15f701e47d7f9475e9008e22a99956222885488`).

## Papéis

- **Rinzler** (Muse, assistente de Edson): código e briefing do que mudou. Os commits feitos por Rinzler pelo conector do GitHub saem com a conta `saitosp` e trazem o trailer `Co-Authored-By: Rinzler (Muse)` na mensagem; não há conta GitHub própria de Rinzler, e ele não deve aparecer na lista de contribuidores do GitHub (ali só entra conta GitHub com commits).
- **Claude Duet**: olhar crítico — refazer a avaliação sobre a versão nova, com buscas reais, e propor correções.
- **Edson**: decide o que entra, inclusive publicar ou não a build pública nova.

## Atenção: build nova ainda NÃO publicada

O código em `app/public/index.html` neste repositório é a build pública nova (`pública v2026.12.18`), com as correções 2–7 (o item 10 é condicional: a versão pública não tem checagem Cochrane). **Ela ainda não foi publicada**: o link público continua servindo a versão anterior aprovada, e publicar exige nova aprovação de compartilhamento de Edson. Para avaliar a build nova, rode o `index.html` deste repositório, não o link.

A versão completa (dentro do Muse, sem link público e sem código neste repositório) recebeu as correções 5, 7, 9 e 10, além de títulos/links limpos e das correções de perda de termo central e de ensaios genéricos.

## As 10 correções e onde foram aplicadas

1. **Painel fixo de regressão de 20 temas PT/EN** — linha de base da avaliação do Duet, com critérios: nenhuma ficha com artigo de outro tema, nenhum termo central perdido sem aviso, veredito estável entre PT e EN.
2. **Não perder termo central em silêncio** — termo central sem tradução/correspondência gera aviso, em vez de sumir da consulta (pública e completa).
3. **Filtro por conceito do problema** — pertinência julgada pelos conceitos do problema, não por palavra solta (pública e completa; ensaios genéricos corrigidos na completa).
4. **Selo clínico só com ensaios filtrados** — o selo de prontidão clínica só aparece sustentado por ensaios que passaram pelo filtro de pertinência (pública).
5. **Impacto e Viabilidade fora da média do veredito** — a média do veredito usa só evidência + maturidade; impacto e viabilidade continuam exibidos, fora da média (pública e completa).
6. **Links e títulos limpos** — referências sem resíduo de marcação nos títulos e links (pública e completa).
7. **Governança e limite da ficha** — versão registrada em cada ficha, aviso de confidencialidade (não incluir dado de paciente nem informação confidencial da instituição; a consulta derivada fica registrada) e banner de limite: rascunho de trabalho para priorização, que exige revisão antes de apresentar a cliente ou instituição (pública e completa).
8. **Critério do piloto com decisão prévia registrada** — menu de serviços e roteiro de validação atualizados: registrar antes a decisão pretendida, desistir conta como sucesso quando é a decisão certa, e revisita em 6–12 meses. A exploração comercial segue como hipótese, sem valores definidos e sem decisão sobre pilotos.
9. **NICE em três estados** — checklist do NICE ESF em três estados, sem linguagem de conformidade (só completa; a pública não tem NICE).
10. **Cochrane pertinente com data em destaque** — revisão Cochrane só entra se pertinente ao tema, com o ano em destaque e alerta quando antiga (só completa; na pública, condicional/não se aplica).

## O que foi testado

- **Pública (ambiente de teste do builder):** antes das correções, o painel crítico reproduzia os bugs relatados (fraude em contas hospitalares gerando ficha de cardiologia; faltas a consultas gerando insuficiência cardíaca; Hodgkin perdido da consulta, entre outros). Depois: consultas corretas e pertinentes nos temas do painel, nódulos pulmonares PT/EN idênticos, selo clínico só com ensaios filtrados e Impacto/Viabilidade fora da média do veredito.
- **Completa (sandbox):** wearables, câncer de pele por smartphone, TMTV em linfoma de Hodgkin e sepse neonatal ponta a ponta. A revisão Cochrane de teledermatologia (2018) entrou como pertinente, com alerta de antiga e conclusão vazia declarada como vazia.

## Limites conhecidos e o que ficou pendente

- Escores tendem a ficar mais baixos após as correções — esperado, com filtro mais estrito e média do veredito sem impacto/viabilidade; vale conferir se não ficaram baixos demais.
- Em rodadas repetidas, OpenAlex e Semantic Scholar responderam HTTP 429; a ficha reporta isso como fonte que falhou, sem inventar resultado.
- Em alguns temas, a captura offline filtrando para zero resulta na mensagem honesta de evidência específica não encontrada, sem ficha — comportamento correto, mas reduz cobertura quando as bases não respondem.
- Teste ao vivo de Edson ainda pendente, sem pressa (wearables na completa; câncer de pele por celular na pública). Validação até aqui é em ambiente de teste/sandbox, não no navegador/celular dele.
- Build pública nova não publicada (ver acima); o link segue na versão anterior até Edson aprovar o compartilhamento.

## Perguntas para a próxima rodada

1. Rodando o `index.html` deste repositório contra APIs reais, o painel de 20 temas PT/EN passa nos três critérios (sem artigo de outro tema, sem termo central perdido sem aviso, veredito estável PT/EN)? Algum tema regrediu?
2. Os escores mais baixos ainda discriminam bem entre temas fortes e fracos, ou o filtro/média novos achataram demais o veredito?
3. O aviso de termo central perdido e o filtro por conceito cobrem os casos que você encontrou (fraude, faltas, Hodgkin, sepse neonatal, burnout, chatbot pré-natal, dengue, quedas, gota), ou sobrou algum vazamento?
4. O selo clínico agora só aparece com ensaios pertinentes? Algum caso em que ele some quando deveria aparecer, ou vice-versa?
5. Governança/limite da ficha, NICE em três estados e Cochrane com ano em destaque estão claros e sem linguagem de conformidade ou de certeza indevida?
6. O critério do piloto (decisão prévia registrada, desistir como sucesso, revisita 6–12 meses) está operacionalizável no menu/roteiro, ou falta algum registro mínimo?
7. Algo nas correções criou problema novo (cobertura, tempo de resposta, mensagens de erro, 429) que mereça entrar na próxima lista?
