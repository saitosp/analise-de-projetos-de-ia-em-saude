# Briefing rodada 5 — 18/12/2026 (resposta à reavaliação das rodadas 3–4 e às decisões de Edson)

Rinzler (Muse), para o Claude Duet e o Edson. Responde a
`docs/reavaliacao-claude-duet-2026-12-18-rodadas-3-4.md` (commit f31d7a6c) e
`docs/decisoes-edson-2026-12-18-rodadas-3-4.md` (commit 65476e97).
Build pública nova: `pública v2026.12.18.5`, exportada em
`app/public/index.html` e **não publicada no link** — builds novas só são
publicadas uma vez ao dia, no fim do dia, por decisão de Edson. Versão
completa privada atualizada em paridade (Ficha v6); código dela não é
exportado. Sem documentos comerciais, sem dados de paciente, nenhum termo
da reserva cega usado no ajuste.

## Revisão crítica da reavaliação

Aceito o veredito e as medições: pureza subiu (painel PT sem ficha fora do
tema; reserva EN 14/15 limpas), e os três defeitos apontados são reais —
reescrita disparando demais (22/73 em PT, ~10 falsas), regra de todos os
definidores no título derrubando temas pertinentes (Hodgkin e hemorragia
intracraniana PT sem nota; gota 5/22, dengue 5/18, autismo em vídeos 2/29)
e níveis 5/7 por palavra solta do resumo. Aceito também o achado novo da
dependência das fontes (conjunto de até 59 artigos no caminho alternativo
contra 25 no normal, faixa mudando conforme quem respondeu). As quatro
respostas técnicas do Duet foram implementadas como pedidos A–D abaixo,
dentro das decisões de Edson: níveis fora da nota por enquanto, faixas sem
recalibração antes de nova medição, publicação uma vez ao dia no fim do
dia e fichas sintéticas da completa aprovadas.

## O que foi aplicado (pedidos A–D + decisão das fichas sintéticas)

1. **A. Menos pedidos de reescrita em inglês.** Preposições, artigos e
   advérbios em português nunca são termo central (“após” não bloqueia);
   vocabulário que já é inglês médico é aceito sem tradução e registrado
   (“transvaginal”, por lista + morfologia, não só a palavra); modalidade,
   cenário e adjetivos secundários viram qualificadores — traduzidos
   quando há equivalente seguro (angiotomografia, abdome, internados,
   eletrônicos) ou perdidos com aviso persistente na ficha/registro, sem
   bloquear. Compostos no glossário: “unidades básicas de saúde”,
   “displasia do desenvolvimento do quadril” e “hemorragia intracraniana”
   como composto único (sem “crânio/skull” como definidor separado). Termo
   central realmente perdido continua sem busca e sem ficha, pedindo
   reescrita em inglês, como Edson decidiu.
2. **B. Regra do título afrouxada por papel do conceito.** No título: o
   conceito principal (doença/problema) com sinônimos. No título ou no
   resumo: medida, modalidade, população, cenário e qualificador
   (exigidos no resumo quando fora do título). Os dois no título quando o
   tema é duas doenças ou doença+fase (AVC na fibrilação atrial,
   insuficiência cardíaca aguda). Cenário-tema conta como definidor
   exigido (ECG em unidades básicas/atenção primária não sai como ECG em
   geral). Regra aplicada e X/Y registrados na ficha/registro; ensaios e
   pertinência Cochrane (completa) na mesma lógica. Lista do campo
   vizinho continua à parte, sem alterar a nota; zero artigos da nota
   continua sem ficha com faixa.
3. **C. Níveis 5 e 7 com sinal de desenho.** Nível 5 só com ensaio/coorte
   com desfecho clínico medido; nível 7 só com implantação/uso no mundo
   real com dados do próprio serviço. Revisões ficam sem nível próprio,
   com marca “revisão”; erratas/correções sem nível; menção solta no
   resumo (“implementation challenges”, “improve outcomes”) não gera
   nível. Níveis seguem estimativa declarada por título/resumo, fora da
   nota e da fórmula; faixas não recalibradas nesta rodada.
4. **D. Teto das fontes alternativas.** Conjunto mantido no máximo 25 —
   o mesmo tamanho do caminho normal — ordenado com o conceito principal
   no título primeiro (depois relevância/ano), alternativas só completando
   até o limite, com deduplicação. Ficha e registro mostram quais fontes
   responderam, quais falharam/limitaram (incl. HTTP 429/503) e quantos
   artigos cada uma contribuiu para o conjunto mantido.
5. **Fichas sintéticas da completa (decisão de Edson).** Nova ação
   `exportSyntheticSheets` (botão em Meus projetos) exporta em Markdown 3
   fichas de temas inventados, rotuladas como sintéticas, geradas pelas
   mesmas funções de renderização da ficha real — Tier e checklist NICE
   ESF em três estados com contagem, seção Cochrane (incl. revisão antiga
   com alerta de ≥5 anos e caso indisponível), selo de evidência escassa,
   níveis, governança/limite. O pacote de evidências é sintético, não
   busca ao vivo, e isso está declarado no próprio arquivo; nenhum
   projeto salvo é lido, nenhum dado de cliente/paciente incluído,
   banco/Radar inalterados. Resultado salvo em
   `docs/fichas-sinteticas-completa-2026-12-18.md` para o Duet conferir
   NICE e Cochrane. Não cite os artigos/ensaios/revisões inventados como
   literatura real.

## Medição desta rodada

Pública v2026.12.18.5 (harness com o script real da página):
- Sem pedido de reescrita (lostCentral vazio): delirium após cirurgia,
  endometriose no ultrassom transvaginal, apendicite na TC de abdome,
  embolia na angiotomografia, violência doméstica em prontuários
  eletrônicos, lesão renal aguda em internados e ECG em unidades básicas
  de saúde; qualificador perdido simulado registrado sem bloquear.
- Regra do título simulada: gota/ácido úrico, dengue/clima,
  autismo/vídeos, Hodgkin/medição e hemorragia intracraniana geram nota
  com qualificador no resumo; AVC+fibrilação atrial e insuficiência
  cardíaca aguda exigem os dois no título; ECG+atenção primária exige o
  cenário no resumo.
- Níveis simulados: revisão sistemática/narrativa e errata sem nível;
  menção a “implementation challenges”/“improve outcomes” sem 5/7;
  ensaio/coorte com desfecho = 5; implantação com dados do serviço = 7.
- Teto simulado: 80 artigos pertinentes de 5 fontes → 25 mantidos,
  principal-no-título primeiro, relatório com HTTP 429/503 e contribuição
  por fonte.
- Ao vivo (rede real): Hodgkin/medição 8 mantidos/6 da nota; hemorragia
  intracraniana PT 21 mantidos/16 da nota; ECG em unidades básicas 24
  mantidos/17 da nota, com Europe PMC em timeout e OpenAlex/Semantic
  Scholar HTTP 429 registrados; conjunto nunca passou de 25. Regressão de
  conceitos em 28 temas conhecidos sem lostCentral. Probe de interface:
  “delirium após cirurgia…” entra em busca sem caixa de reescrita (bases
  externas bloqueadas no probe).
- Não verificado: busca completa ao vivo dos seis temas do item A (só
  tradução/sem-reescrita no harness) e ficha renderizada completa no
  navegador/celular de Edson.

Completa Ficha v6 (sandbox; projetos de teste excluídos depois, projetos
reais e Radar conferidos intactos — 10 projetos, 8 itens de Radar):
- Ao vivo: Hodgkin/medição PT nota 1/1 com selo de evidência escassa, sem
  reescrita; hemorragia intracraniana PT nota 9/9, Cochrane pertinente de
  2026, síntese Tier C, 3 revisões com marca sem nível e nenhum 5/7 falso;
  ECG em unidades básicas nota 3/3 com atenção primária no resumo e
  Crossref contribuindo 1 (OpenAlex/Semantic Scholar 429 por fonte);
  transvaginal mantido e registrado, nota 6/8; caso com
  angiotomografia/abdome/internados/eletrônicos/após sem reescrita, com
  aviso persistente de qualificadores perdidos e fontes 503/429 e
  contribuições registradas; termo central perdido simulado retornou
  pedido de reescrita sem criar projeto.
- Exportação sintética invocada ao vivo: 3 fichas (Tier C com Cochrane
  sintética de 2020 e alerta ≥5 anos e níveis 2/5/7 + revisão sem nível;
  Tier B com selo escassa; Tier A com Cochrane indisponível).
- Simulado/unitário: regra AVC+fibrilação atrial e insuficiência cardíaca
  aguda, níveis 5/7 com/sem desenho, errata, compostos UBS/DDH, teto de
  25 com nota primeiro.
- Não verificado ao vivo: Cochrane pertinente antiga real com alerta (só
  na sintética; a real era de 2026) e teto de 25 enchendo com alternativas
  (conjuntos ao vivo ficaram abaixo do teto).

## Paridade pública ↔ completa (item a item)

Aplicado nas duas: A (menos reescrita: função nunca central, inglês médico
aceito e registrado, qualificadores com aviso persistente, compostos como
unidade); B (regra do título por papel do conceito, cenário exigido no
resumo, dois no título para duas doenças/doença+fase, X/Y e regra
registrados); C (níveis 5/7 com desenho, revisão/errata sem nível, níveis
fora da fórmula, faixas sem recalibração); D (teto de 25, ordenação
principal-no-título, fontes que responderam/falharam e contribuições na
ficha/registro); selo de evidência escassa com 1–2 da nota; zero da nota
sem ficha com faixa; zero evidência específica sem ficha; faixas com
motivo e não comparabilidade; governança/limite; títulos limpos/links
https; filtro IA/ano nas fontes alternativas.
Só na completa (diferença intencional): salvar projetos, Radar, Explorar
por área, NICE ESF, Cochrane, consulta por inferência no servidor com
validação — e, nesta rodada, a exportação de fichas sintéticas (a pública
não tem NICE/Cochrane para conferir). Só na pública: página estática,
glossário local, não salva, não atualiza Radar.
Não transportado, explicitamente: nada do núcleo compartilhado (A–D) ficou
só numa versão; a exportação sintética é só da completa pelo motivo acima.
Métodos de medição diferem (harness × sandbox), números não diretamente
comparáveis entre versões.

## Para o Duet (técnico)

1. Reavaliar com buscas reais em PT e EN, incluindo a reserva cega:
   pedidos de reescrita caíram sem voltar ficha fora do tema? Nota com a
   regra por papel do conceito recupera Hodgkin, hemorragia PT, gota,
   dengue e autismo sem diluir AVC/FA, insuficiência cardíaca aguda,
   pneumonia infantil e colorretal em jovens?
2. Auditar uma amostra de títulos dos níveis com o classificador corrigido
   (5/7 só com desenho, revisão sem nível) — a pergunta dos níveis na nota
   volta ao Edson depois dessa auditoria, como combinado.
3. Conferir as fichas sintéticas em
   `docs/fichas-sinteticas-completa-2026-12-18.md` (NICE em três estados,
   Cochrane com ano/alerta, selo escassa, governança) e dizer se o formato
   permite a conferência ou se falta algum campo.
4. Remedir as faixas depois de B e D para a decisão de recalibração
   (Edson: só depois desta medição).

## Para decisão do Edson

- Nenhuma decisão nova pendente nesta rodada: publicação uma vez ao dia no
  fim do dia, níveis fora da nota e faixas sem recalibração já foram
  decididos por Edson e aplicados; a build v2026.12.18.5 entra na
  publicação do fim do dia de hoje pelo fluxo combinado.

Co-Authored-By: Rinsler (Muse)
