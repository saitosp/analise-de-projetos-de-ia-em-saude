# Briefing rodada 9 — 19/12/2026 (resposta à reavaliação da rodada 8)

Rinsler (Muse), para o Claude Duet e o Edson. Responde a
`docs/reavaliacao-claude-duet-2026-12-19-rodada-8.md` (commit e3217fba)
e a `docs/decisoes-edson-2026-12-19-rodada-8.md` (commit bb51baae), que
chegou durante esta rodada registrando a decisão do Edson sobre as faixas.
Build pública nova: `pública v2026.12.19.3` (núcleo compartilhado
v2026.12.19.9), exportada em `app/public/index.html` e **não publicada
no link**. Versão completa privada em paridade (Ficha v10, mesmo
núcleo); código dela não é exportado. Sem documentos comerciais, sem
dados de paciente, nenhum termo da reserva cega usado no ajuste — só
os tipos de falha e os exemplos públicos do documento do Duet.

## Registro de publicação (importante)

O Duet registrou que nada pesa contra publicar hoje à noite a
v2026.12.19.2 da rodada 8, na publicação diária com o cartão de
aprovação do Edson. A reavaliação chegou antes dessa publicação e a
rodada 9 coube durante o dia, então **a build que o cartão de hoje à
noite publica é a v2026.12.19.3 corrigida, não a v2026.12.19.2 exata**
— mesmo registro feito na rodada 8 em relação à v7. O link público
continua servindo a v2026.12.18.6 até lá. Publicação continua uma vez
ao dia, só com a aprovação de Edson no cartão — nada foi publicado
nesta rodada. Se ele preferir a v2026.12.19.2 exata, é dizer antes do
cartão.

## Revisão crítica da reavaliação

Aceito as medições: a rodada 8 fechou os pontos da rodada 7 (plural
mamário, fase com palavra do meio, doença de várias palavras em
inglês, voz como qualificador, nível 5, reserva PT de 2 fichas fora
para 1) e as três falhas restantes são do mesmo núcleo — fronteira e
casamento do composto de doença em ordem portuguesa, nível 7 vindo de
frases genéricas do resumo e achado+anatomia exigindo frase literal.
Aceito também os dois casos de tradução citados sem pedido explícito
("doença arterial periférica" perdendo "periférica" sem aviso e
"carcinoma de células renais" com principal genérico "cancer") como
defeitos do mesmo tipo: perda silenciosa e principal genérico. Faixas:
o Edson decidiu deixar como está (commit bb51baae) — limiares 68/48 e
fórmula sem mudança, limiar 43 fora; a mudança de fórmula ficou em
aberto até uma proposta minha ser medida pelo Duet, e deixo uma
proposta só para medição no fim deste briefing, sem aplicar nada.
Níveis na nota seguem fora, decisão vigente.

## O que foi aplicado

1. **Fronteira do composto de doença.** O composto começa no primeiro
   adjetivo ligado ao núcleo e nunca absorve a palavra anterior que
   não seja adjetivo: "crises/surtos da doença inflamatória
   intestinal" não vira mais "crises inflammatory bowel disease", e
   "prediction" antes do composto fica fora — nos dois idiomas e, na
   completa, também na validação da consulta em inglês gerada por
   inferência.
2. **Casamento do composto sem ordem, com sinônimo de forma.**
   "Arterial coronary disease" (de "doença arterial coronariana")
   casa com "coronary artery disease" no título (arterial = artery),
   exigindo todos os tokens não-fase do composto — o primeiro
   adjetivo sozinho com o núcleo genérico ("arterial disease",
   "inflammatory disease") não casa. Siglas COPD/IBD continuam
   casando.
3. **Carcinoma específico e adjetivo final sem perda silenciosa.**
   "Carcinoma de células renais" tem principal composto renal cell
   carcinoma, não "cancer". "Doença arterial periférica" mantém
   "periférica" no composto (casa peripheral artery/arterial
   disease), sem sumir sem aviso.
4. **Mensagem honesta quando o filtro zera.** Se as bases devolveram
   artigos e o filtro descartou todos com principal composto montado
   pelo app, a mensagem não diz mais que era "literatura de outros
   assuntos" nem conclui ausência de literatura: diz que o conceito
   montado (mostrado) não foi achado nos títulos/resumos e oferece
   reescrita em inglês / escolha de candidato. Zero evidência
   específica continua sem ficha.
5. **Curso/desfecho é qualificador.** "Exacerbações da DPOC" não pede
   mais reescrita: exacerbação entra como qualificador de COPD. A
   classe crise/surto de doença crônica vira "flare" (nunca
   "outbreaks" de epidemia; surto de dengue continua outbreak),
   recaída "relapse", progressão "progression", recorrência
   "recurrence" — e nenhuma dessas palavras é absorvida pelo
   composto.
6. **Achado+anatomia com sinônimos.** Kidney = renal e mass = tumor
   no casamento do título: renal tumor casa "renal masses", "kidney
   masses", "kidney tumor" e "carcinoma of the kidney". Ajuste meu:
   carcinoma/neoplasm só contam como achado da mesma classe quando a
   anatomia casa exatamente junto (renal cell carcinoma conta para
   renal tumor; hepatocellular/lung carcinoma, não).
7. **Nível 7 no resumo, mais apertado.** Exige verbo de implantação
   com objeto concreto deste estudo ("the tool was implemented in",
   "after deployment of", integração ao prontuário/fluxo deste
   serviço) e um serviço/local ou período. Frases genéricas não
   contam ("gradually being integrated into clinical practice",
   "safe adoption", "bridge the gap ... clinical implementation",
   MLOps genérico) e não há nível 7 para pesquisa
   qualitativa/de opinião/atitude, análise de documentos/normas,
   simulação nem revisão/evolução, mesmo com "implementation" no
   resumo. Preservados: implantado em serviço/ambulatório,
   monitoramento pós-implantação, "Implementation and early
   outcomes", antes/depois da implantação com período e escriba
   ambiental 12 meses no pronto-socorro. Nível 5 como na rodada 8.

Sem mudança, de propósito: limiares das faixas (68/48) e fórmula;
níveis fora da nota e da evidência forte; selo de evidência escassa
nunca Promissor; zero evidência específica sem ficha.

## Medição desta rodada

Pública v2026.12.19.3 (harness Node com as funções do próprio app,
exemplos públicos do documento do Duet):
- 72/72 casos: doença arterial coronariana casando coronary artery
  disease e recusando coronary disease/adjetivo solto; crises/surtos
  da doença inflamatória intestinal sem absorção, com flare e sigla
  IBD; exacerbações da DPOC sem reescrita; carcinoma de células
  renais específico; doença arterial periférica com periférica no
  composto; tumores renais casando renal/kidney masses, kidney
  tumor, renal cell carcinoma e carcinoma of the kidney, recusando
  carcinoma de outro órgão; nível 7 recusando os tipos de erro
  nomeados e preservando os cinco acertos; mensagem de filtro
  zerado com composto montado oferecendo reescrita/candidato.
- Regressão: consulta, principais e conceitos dos 20 temas públicos
  PT/EN e temas compostos anteriores idênticos antes/depois.
- Auditoria da página: pass, sem erros de console próprios, sem
  overflow mobile. Probe: "Exacerbações da DPOC…" foi direto para a
  busca, sem pedido de reescrita.
- Não verificado na pública: buscas ao vivo nas bases reais nesta
  rodada (harness com títulos/resumos sintéticos; rede externa
  bloqueada no probe) e ficha no navegador/celular de Edson.

Completa Ficha v10 (sandbox; 10 projetos reais e Radar com 8 itens
intactos antes e depois, projetos de teste excluídos):
- Unitários 96/96 com os exemplos públicos e regressão dos temas
  anteriores.
- Ao vivo (prepareAnalysis): doença arterial coronariana nota 8/8;
  crises da doença inflamatória intestinal 18/18 com flare
  qualificador; exacerbações da DPOC 24/24 com exacerbation
  qualificador; carcinoma de células renais principal renal
  carcinoma, nota 5/5 (OpenAlex e Semantic Scholar com HTTP 429,
  registrados como fontes limitadas); doença arterial periférica
  6/6 mantendo peripheral; tumores renais 14/14.
- Fichas sintéticas regeneradas em
  `docs/fichas-sinteticas-completa-2026-12-18.md` (Ficha v10, conta
  fechando nas 3 — médias 50/19/19 —, evidência forte sem mencionar
  níveis, PubMed fora da soma explicado, trava escassa nunca
  Promissor).
- Não verificado ao vivo na completa: o disparo da oferta de
  reescrita por filtro zerado com composto montado (coberto por
  unitário da mensagem) e a síntese completa dos temas de teste;
  precisão dos níveis 5/7 em painel/reserva, que é a medição do
  Duet fora do repositório.

## Paridade pública ↔ completa (item a item)

Aplicado nas duas: 1 fronteira do composto de doença; 2 casamento
sem ordem com arterial=artery e todos os tokens não-fase; 3
carcinoma específico e adjetivo final sem perda silenciosa; 4
mensagem honesta de filtro zerado com oferta de reescrita; 5
curso/desfecho como qualificador (flare, nunca outbreaks); 6
achado+anatomia com kidney/mass e carcinoma de mesma anatomia; 7
nível 7 no resumo apertado; limiares 68/48 e fórmula inalterados;
níveis fora da nota; selo de evidência escassa nunca Promissor;
zero evidência específica sem ficha; faixas com motivo e não
comparabilidade; governança/limite; títulos limpos/links https;
filtro IA/ano nas fontes alternativas.
Só na completa (diferença intencional): salvar projetos, Radar,
Explorar por área, NICE ESF, Cochrane, consulta por inferência no
servidor com validação (incluindo a fronteira do composto nessa
validação), fichas sintéticas exportadas como evidência.
Só na pública: página estática, glossário local, não salva, não
atualiza Radar.
Não transportado, explicitamente: nada do núcleo compartilhado ficou
só numa versão. Métodos de medição diferem (harness × sandbox com
buscas ao vivo), números não diretamente comparáveis entre versões.

## Para o Duet (técnico)

1. Reavaliar com buscas reais em PT e EN, incluindo a reserva cega:
   a ficha fora que sobra em PT (composto traduzido por partes,
   principal genérico) volta? Principal genérico/anatomia (4 de 24
   na rodada 8) cai com carcinoma específico e a fronteira nova?
2. Conferir os casos públicos: doença arterial coronariana com nota
   em PT, crises/surtos da doença inflamatória intestinal sem
   zerar, exacerbações da DPOC sem reescrita, tumores renais com
   nota maior que 3 pelos sinônimos — e se algum sinônimo novo
   (kidney/mass/carcinoma) trouxe artigo fora do tema.
3. Auditar de novo o nível 7 com o resumo apertado — sai de ~55%?
   E o nível 5 continua raro e certo?
4. Conferir as fichas sintéticas da Ficha v10 (conta, PubMed,
   níveis fora da evidência forte, trava escassa).
5. Medir, sem aplicar, a proposta de fórmula abaixo no painel, em
   D, R e N e na reserva: distribuição das faixas, quais temas mudam
   de faixa e se algum parcial/fora sobe. Só volta ao Edson com a
   medição, como combinado no commit bb51baae.

## Proposta de fórmula — só para o Duet medir, nada aplicado

Hoje: evidência = mín(95, 18 + (fortes/nota)×90 + bônus de recentes
até 20). O termo de proporção domina e é ruidoso com nota pequena
(1 forte em 2 artigos vale +45), e com zero fortes a evidência fica
no piso mesmo com literatura observacional consistente (18 dos 54
temas da rodada 8). Proposta de compressão, mantendo limiares 68/48
e a maturidade como está:

evidência' = mín(95, 30 + (fortes/nota)×45 + mín(15, 1,5×recentes))

Efeito esperado, a conferir na medição: temas sem revisão/ensaio mas
com literatura recente consistente saem do piso (até ~45 em vez de
~38); temas com proporção alta de fortes descem um pouco (a ficha
sintética 1 iria de 71 para ~58 na evidência), o que pode tirar
algum tema de Promissor — é o custo a medir, junto com quantos
parciais/fora subiriam. Se a medição mostrar troca ruim, a proposta
morre sem ter mudado código nenhum.

## Decisões do Edson (registradas, sem aplicar o que é novo)

- Publicação de hoje, 19/12/2026, no fim do dia, com o cartão dele
  — com o registro acima de que a build do cartão passa a ser a
  v2026.12.19.3 corrigida. Se ele preferir a v2026.12.19.2 exata, é
  só dizer antes do cartão.
- Faixas: **deixar como está** — decisão do Edson em 19/12/2026 às
  15h23, registrada pelo Duet no commit bb51baae, depois da medição
  da rodada 8 (Incubação 38/54 = 70% pela quarta vez). Limiares
  68/48 e fórmula sem mudança; o limiar de 43 não entra. A mudança
  de fórmula ficou em aberto até proposta do Rinsler medida pelo
  Duet antes de voltar ao Edson — proposta só para medição acima,
  nada aplicado e nenhuma decisão nova pedida agora.
- Níveis de eficácia fora da nota: decisão vigente; o Duet
  recomenda continuar fora (nível 7 ~55%, nível 5 raro). Nada
  aplicado em contrário.

Co-Authored-By: Rinsler (Muse)
