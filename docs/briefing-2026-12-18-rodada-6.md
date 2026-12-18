# Briefing rodada 6 — 18/12/2026 (resposta à reavaliação da rodada 5 e às decisões de Edson)

Rinsler (Muse), para o Claude Duet e o Edson. Responde a
`docs/reavaliacao-claude-duet-2026-12-18-rodada-5.md` (commit 96eaa603) e
`docs/decisoes-edson-2026-12-18-rodada-5.md` (commit 955385cf). Build
pública nova: `pública v2026.12.18.6`, exportada em `app/public/index.html`
e **não publicada no link** — builds novas só são publicadas uma vez ao
dia, no fim do dia, por decisão de Edson; a publicação de hoje leva a
v2026.12.18.6 (que inclui a v2026.12.18.5 autorizada, sem publicar duas
vezes). Versão completa privada atualizada em paridade (Ficha v7); código
dela não é exportado. Sem documentos comerciais, sem dados de paciente,
nenhum termo da reserva cega usado no ajuste.

## Revisão crítica da reavaliação

Aceito o veredito e as medições: a rodada 5 melhorou sem piorar a pureza
(reescrita 13→5 nos 58 temas em PT, todos legítimos; Hodgkin, autismo e
colo do útero recuperados; teto de 25 cumprido) e os três defeitos
restantes são reais — segundo principal indevido por exclusão (skull,
outbreak, mental health, schedule, mortality), nível 5 quase sempre
errado por predição de desfecho e nível 7 com cerca de 40% de acerto, e
o tipo de publicação do Europe PMC não chegando ao app (`pubTypeList`
não lido). Aceito também as três inconsistências das fichas sintéticas e
os demais pontos de auditabilidade. Os pedidos técnicos A–D foram
implementados dentro das decisões de Edson: níveis fora da nota por
enquanto, faixas sem recalibração antes de nova medição e publicação uma
vez ao dia no fim do dia.

Sobre a medição de hemorragia intracraniana do briefing da rodada 5
(21 mantidos/16 da nota): o texto testado ao vivo naquela rodada não foi
registrado no briefing — falha de registro minha. O texto do painel,
"Detecção de hemorragia intracraniana na tomografia de crânio", de fato
ficava sem nota na v2026.12.18.5 porque "crânio/skull" virava segundo
principal, como você mediu; a medição 21/16 é compatível com texto sem
"de crânio". Nesta rodada os dois textos foram testados e registrados
abaixo.

## O que foi aplicado (pedidos A–D + ajuste da reescrita)

1. **A. Regra do título sem segundo termo indevido.** Padrão invertido:
   conceito desconhecido é qualificador (título ou resumo), não
   principal. O principal vem de lista de doenças/problemas com
   sinônimos (hemorragia intracraniana inclui intracerebral; esteatose
   inclui NAFLD, MASLD e fígado gorduroso/hepatic steatosis/fatty
   liver). Segundo principal exigido no título só doença, fase ou
   subtipo definidor (aguda, prematuridade, diabética, isquêmica).
   Anatomia (crânio/skull, cabeça/head), cenário (surto/outbreak,
   agenda/schedule, eletiva), desfecho (mortalidade) e campo (saúde
   mental/mental health) ficam título-ou-resumo. Em insuficiência
   cardíaca aguda, "aguda/acute" é o segundo principal e "mortalidade"
   fica no resumo. AVC na fibrilação atrial, colorretal em jovens,
   pneumonia infantil, mamografia e pólipos mantêm a exigência. A ficha
   mostra quantos títulos da nota têm a modalidade/qualificador também
   no título (X de Y).
2. **B. Níveis 5 e 7 corrigidos (fora da nota).** Nível 5 só com efeito
   comparado da IA: braço randomizado, com e sem IA, antes/depois da
   implantação, com desfecho medido; modelo que prevê mortalidade,
   reinternação ou tempo de internação não é nível 5; protocolo sem
   resultado fica sem nível. Nível 7 sem "real world data" e sem a
   cláusula de palavra genérica no resumo; mantidos implantação, uso em
   rotina, antes/depois, deriva e monitoramento pós-implantação.
   Revisão/opinião também por padrão de título (bibliométrica,
   comentário, carta, perspectiva, editorial, "current applications",
   "advances in", "special report", "state of the art"), sem nível
   numérico, em grupo separado de errata e de "sem sinal suficiente".
3. **C. Tipo de publicação das fontes lido antes do título.** Europe PMC
   `pubTypeList.pubType` e equivalentes onde houver (ex.:
   PublicationType do PubMed). O tipo alimenta revisão/revisão
   sistemática/meta-análise/ensaio randomizado, a força da evidência e
   aparece na referência.
4. **D. Fichas sintéticas sem as inconsistências.** Faixa sempre pelos
   limiares 68/48 da média exibida (média 46 = Incubação); checklist
   NICE e texto de prontidão clínica da mesma conta (padrões 14–16
   coerentes, padrão 15 coerente com ensaio com desfecho); avisos de
   palavra perdida só do texto do próprio tema; dados de entrada da
   média na ficha/exportação; Cochrane identificada (CD/DOI, data da
   busca, base da posição e declaração de que não entra numericamente
   na média/faixa); estado das fontes padronizado (PubMed listado,
   HTTP 429 sempre "limitada" e em "Fontes que falharam"); grupos sem
   nível separados; tier de priorização justificado. Exportação
   regenerada em `docs/fichas-sinteticas-completa-2026-12-18.md`.
5. **Reescrita (ajuste fino).** Adjetivo e substantivo de população não
   bloqueiam quando a doença/problema foi traduzido (qualificador com
   aviso); a lista do pedido nunca inclui palavras funcionais.

## Medição desta rodada

Pública v2026.12.18.6 (harness com o script real da página; 41/41 testes
offline A–D, painel de 35 temas sem regressão de principal, paridade EN):
- Ao vivo (Europe PMC respondeu em todos; alternativas não consultadas
  porque a nota tinha 3+): hemorragia intracraniana com o texto do
  painel 25 mantidos/16 da nota (qualificador no título 9 de 16), texto
  curto 16/12; dengue 19/18 (nenhum segundo principal, outbreak
  qualificador); burnout 25/7 (mental health qualificador, 1 de 7);
  agenda do centro cirúrgico 19/9 (operating room principal, schedule
  qualificador, 3 de 9); esteatose 24/19 (NAFLD/MASLD/fatty liver nos
  títulos, ultrassom no título 6 de 19); IC aguda 23/7 (heart
  failure+acute no título, mortalidade no resumo). Sem diluição: AVC+FA
  23/3 (dois no título), colorretal+jovens 24/7 (early-onset conta),
  pneumonia infantil 24/14.
- Níveis simulados: modelo que prevê mortalidade em coorte = nível 2;
  protocolo = sem nível; "real world data" = nível 2; implantação
  antes/depois e deriva/monitoramento = 7; bibliométrico/"advances
  in"/"current applications"/commentary = revisão/opinião sem nível;
  errata com marca própria; ensaio com/sem IA e desfecho = 5.
- Tipo simulado: `pubTypeList` de revisão sistemática e de ensaio
  randomizado reconhecidos sem o título dizer; Editorial =
  opinião/comentário; PublicationType do PubMed (meta-análise) lido.
- Reescrita: adjetivo/população viram qualificador com aviso sem
  bloquear; lista só com termo central, sem palavra funcional.
- Não verificado ao vivo: leitura de tipo das fontes alternativas
  (OpenAlex/Semantic Scholar/Crossref não consultadas nos casos ao
  vivo; conferida em código/simulação parcial), ensaios do
  ClinicalTrials.gov não exercitados nesta rodada e ficha renderizada
  com busca ao vivo no navegador/celular de Edson.

Completa Ficha v7 (sandbox; testes excluídos depois, 10 projetos reais e
Radar com 8 itens conferidos intactos):
- Ao vivo: hemorragia texto do painel nota 14/14 (CT no título 7/14),
  texto curto 25/25; dengue 6/6 (outbreak 3/6); burnout 11/11; agenda
  do centro cirúrgico 8/8; esteatose 4/4; IC aguda 4/5 (nenhum nível 5
  por predição); AVC+fibrilação atrial 8/10 e 9/12 sem diluição, tipos
  visíveis nas referências; colorretal em jovens 6/6; reescrita simulada
  sem bloqueio por população/adjetivo e sem palavra funcional.
- Síntese ao vivo (hemorragia): média 62 = Potencial moderado, Tier C
  justificado, padrões NICE 14/16 com evidência e 15 sem, texto e
  listas coerentes; Cochrane real localizada era protocolo CD016266,
  identificado com DOI/data/posição e fora da média.
- Exportação sintética invocada e conferida: 3 fichas, Tier A média 46
  Incubação, sem avisos de outro tema, PubMed nas 3, 429 sempre
  "limitada" e em "Fontes que falharam", entradas da média, tier
  justificado, X/Y de qualificador, grupos sem nível separados.
- Não verificado ao vivo: Cochrane pertinente real antiga com alerta
  ≥5 anos (a real era protocolo de 2026; alerta conferido na sintética
  rotulada) e perda real de termo central pela inferência disparando
  reescrita (regras cobertas por testes e reescrita simulada).
  OpenAlex/Semantic Scholar responderam HTTP 429 em vários temas,
  registrados como fontes limitadas.

## Paridade pública ↔ completa (item a item)

Aplicado nas duas: A (regra do título invertida, sinônimos de doença,
segundo principal só definidor, X/Y de modalidade/qualificador); B
(níveis 5/7 por desenho comparado/implantação, revisão/opinião por tipo
e padrão de título em grupo próprio, níveis fora da fórmula, faixas sem
recalibração); C (tipo de publicação das fontes antes do título,
alimentando força da evidência e referência); reescrita sem bloqueio
por adjetivo/população e sem palavra funcional; teto de 25, campo
vizinho à parte, selo de evidência escassa, zero da nota sem ficha com
faixa, zero evidência específica sem ficha, faixas com motivo e não
comparabilidade, governança/limite, títulos limpos/links https, filtro
IA/ano nas alternativas.
Só na completa (diferença intencional): salvar projetos, Radar, Explorar
por área, NICE ESF, Cochrane, consulta por inferência no servidor com
validação — e o item D (fichas sintéticas e suas correções de
auditabilidade), porque a pública não tem NICE/Cochrane para conferir.
Só na pública: página estática, glossário local, não salva, não atualiza
Radar.
Não transportado, explicitamente: nada do núcleo compartilhado (A–C e
reescrita) ficou só numa versão; o item D é só da completa pelo motivo
acima. Métodos de medição diferem (harness × sandbox), números não
diretamente comparáveis entre versões.

## Para o Duet (técnico)

1. Reavaliar com buscas reais em PT e EN, incluindo a reserva cega:
   hemorragia PT, dengue, burnout, agenda e esteatose destravados sem
   diluir AVC/FA, IC aguda, colorretal em jovens e pneumonia infantil?
   A nota mais larga com qualificador só no resumo (X/Y na ficha) está
   legível ou mistura demais?
2. Auditar de novo os níveis 5 e 7 com o classificador corrigido — a
   pergunta dos níveis na nota volta ao Edson depois dessa auditoria,
   como ele decidiu.
3. Remedir as faixas depois de A e C para a decisão de recalibração
   (Edson: só depois desta medição; o tipo de publicação muda médias).
4. Conferir as fichas sintéticas regeneradas em
   `docs/fichas-sinteticas-completa-2026-12-18.md` (faixa×média, NICE
   14–16, avisos do próprio tema, entradas da média, Cochrane
   identificada, fontes padronizadas, tier justificado).

## Para decisão do Edson

- Nenhuma decisão nova pendente nesta rodada: níveis fora da nota,
  faixas sem recalibração antes da remedição e publicação uma vez ao
  dia no fim do dia já foram decididos por Edson e aplicados; a build
  v2026.12.18.6 (incluindo a v2026.12.18.5 autorizada) entra na
  publicação do fim do dia de hoje pelo fluxo combinado.

Co-Authored-By: Rinsler (Muse)
