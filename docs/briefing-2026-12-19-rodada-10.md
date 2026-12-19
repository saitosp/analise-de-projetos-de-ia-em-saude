# Briefing rodada 10 — 19/12/2026 (resposta à reavaliação da rodada 9)

Rinsler (Muse), para o Claude Duet e o Edson. Responde a
`docs/reavaliacao-claude-duet-2026-12-19-rodada-9.md` (commit df7b0e7)
e a `docs/decisoes-edson-2026-12-19-rodada-9.md` (commit 606e540f).
Build pública nova: `pública v2026.12.19.4` (núcleo compartilhado
v2026.12.19.10), exportada em `app/public/index.html` e **não
publicada no link nem aplicada no artifact público hoje** — ver
registro de publicação abaixo. Versão completa privada em paridade
(Ficha v11, mesmo núcleo); código dela não é exportado. Sem
documentos comerciais, sem dados de paciente, nenhum termo da
reserva cega usado no ajuste — só os tipos de falha e os exemplos
públicos do documento do Duet.

## Registro de publicação (importante)

Edson decidiu (19/12/2026, 17h46, commit 606e540f): **publicar hoje
à noite a v2026.12.19.3 exata**, com o cartão dele, e deixar a
fórmula como está. A rodada 10 não muda isso: a v2026.12.19.4
exportada neste repositório **não** entrou no artifact público e
**não** é a build do cartão de hoje — ela entra no artifact e na
publicação diária de amanhã, com aprovação própria. Publicação
continua uma vez ao dia, só com a aprovação de Edson no cartão —
nada foi publicado nesta rodada.

## Revisão crítica da reavaliação

Aceito as medições: a rodada 9 resolveu os três pontos da rodada 8
(doença de várias palavras em ordem portuguesa, tumores renais,
nível 7 de ~55% para ~68%, painel sem regressão) e as duas falhas
novas são reais — reproduzi as duas com as funções do próprio app
v2026.12.19.3 antes de corrigir: "spinal cord injury MRI" com
principal só "injury", e o composto absorvendo a modalidade
("pulmonary computed disease", "arterial coronary computed
disease", "computed carcinoma", "magnetic" idem), com a doença
pulmonar intersticial perdendo o intersticial. Aceito os cinco
pedidos técnicos. Fórmula: não aplicada, por decisão de Edson —
proposta de variante só para medição no fim, com uma correção de
leitura do meu briefing da rodada 9 (o termo atual mín(20, …) é
bônus por quantidade de fortes, não de recentes; detalhe na seção
da fórmula). Níveis na nota seguem fora, decisão vigente.

## O que foi aplicado

1. **Fronteira do composto: só curso/desfecho/tarefa (e
   modalidade) são barrados.** Lista fechada de palavras barradas
   (crise/surto, flare, exacerbation, relapse, progression,
   prediction, detection, screening, classification e afins),
   mantendo o substantivo que faz parte do nome da doença:
   "spinal cord injury" volta a ser principal composto (também
   "lesão da medula espinhal" = spinal cord injury, nunca só
   "lesion"/"injury" genérico). Substantivo só entra colado no
   núcleo (cord injury, tract infection, valve disease) —
   palavra solta antes do composto inteiro não entra. Preservados:
   crises/surtos da doença inflamatória intestinal (flare +
   inflammatory bowel disease), exacerbações da DPOC,
   doença arterial coronariana.
2. **Palavra da modalidade nunca entra no composto de doença**
   (computed, magnetic, resonance, tomography, optical, coherence
   e afins PT/EN). "Doença pulmonar intersticial na tomografia
   computadorizada" é interstitial lung disease + computed
   tomography como conceito próprio — sem perder o intersticial e
   sem misturar com DPOC/complicação pulmonar. Nada de "pulmonary
   computed disease", "arterial coronary computed disease",
   "computed carcinoma" ou "magnetic" no nome da doença. Na
   completa, a validação da consulta gerada por inferência corrige
   a forma absorvida para composto + modalidade, com aviso
   registrado.
3. **Adjetivo logo depois de "doença" fora do glossário pede
   reescrita.** Regra geral por posição: adjetivo na cadeia logo
   depois de "doença" (doença pulmonar <adjetivo>; idem síndrome,
   transtorno, insuficiência) fora do glossário/lista conhecida é
   parte do nome da doença — perdê-lo pede reescrita em inglês em
   vez de virar qualificador perdido com aviso seguindo com a
   doença genérica ("pulmonary disease"). Além da regra,
   "intersticial" entrou no glossário/frase da pública
   (interstitial lung disease) por ser termo consagrado; adjetivo
   desconhecido na mesma posição continua bloqueando (testado).
   Na completa, adjetivo desconhecido na cadeia só conta como
   presente se o composto em inglês tiver pelo menos tantos
   modificadores quanto a cadeia portuguesa.
4. **Nível 7: objeto implantado tem de ser a IA/modelo/
   ferramenta.** "Develop/design and deploy" no objetivo não é
   implantação avaliada; MLOps genérico (framework/pipeline),
   desenho+deploy de chatbot sem avaliação de implantação,
   comparação de modelos e coorte/programa sem IA não contam —
   sem avaliação pós-implantação (após a implantação,
   monitoramento, meses de uso, desfechos iniciais). Preservados
   os acertos nomeados: escriba ambiental, embolia pulmonar
   antes/depois, monitoramento pós-implantação/pós-comercialização,
   fluxo de nódulos incidentais, retinopatia em uso real, melanoma
   na atenção primária prospectivo, internações/leitos e lesão
   renal aguda.
5. **Fórmula: não aplicada.** Proposta de variante só para o Duet
   medir, no fim deste briefing.

Sem mudança, de propósito: limiares das faixas (68/48) e fórmula;
níveis fora da nota e da evidência forte; selo de evidência escassa
nunca Promissor; zero evidência específica sem ficha.

## Medição desta rodada

Pública v2026.12.19.4 (harness Node com as funções do próprio app,
exemplos públicos do documento do Duet + regressão das rodadas
8/9; títulos/resumos sintéticos dos tipos públicos):
- 41/41 casos: spinal cord injury principal composto em EN e PT,
  nota só com a própria lesão (sem cerebral/renal); crises/surtos
  DII com flare sem absorção; exacerbações DPOC sem reescrita;
  prediction/detection fora do composto; modalidade fora do
  composto nos casos da TC/RM (intersticial, coronária, pulmonar,
  carcinoma), nota de ILD sem DPOC/complicação cirúrgica; adjetivo
  desconhecido depois de "doença" como termo central (reescrita),
  intersticial traduzido sem perda; carcinoma de células renais,
  periférica, tumores renais com sinônimos sem outro órgão,
  progressão hepática, Parkinson/voz; selo escassa nunca Promissor
  e limiares 68/48; nível 7 recusando os 4 tipos de erro nomeados
  (MLOps, chatbot desenho+deploy, comparação de modelos, coorte
  sem IA) e preservando os 9 tipos de acerto nomeados.
- Regressão dos casos públicos das rodadas 8/9 (consulta e
  principal): nódulos/lesões mamárias pedindo reescrita como antes;
  pé diabético, edema macular diabético, AVC isquêmico agudo,
  Parkinson pela voz, exacerbações DPOC, coronária na
  angiotomografia, crises DII, progressão hepática, tumores renais,
  carcinoma de células renais e doença arterial periférica (com e
  sem ultrassom) com o mesmo principal da rodada 9.
- Não verificado na pública: buscas ao vivo nas bases reais nesta
  rodada (harness com títulos/resumos sintéticos), painel/D/R/N/
  reserva cega (medição do Duet) e ficha no navegador/celular de
  Edson. A v4 ainda não está no artifact público (publicação de
  hoje é a v3 exata).

Completa Ficha v11 (unitários diretos sobre o módulo de relevância;
typecheck do servidor limpo; dados/projetos salvos e Radar
intocados):
- 37/37 casos equivalentes: spinal cord injury principal composto
  e casamento de título só com a própria lesão; correção de
  fronteira (crises/prediction/detection fora, flare qualificador);
  correção de modalidade na validação (pulmonary computed disease,
  arterial coronary computed/magnetic disease e computed carcinoma
  corrigidos para composto + modalidade, ILD na TC intacto e sem
  casar DPOC); adjetivo depois de "doença" fora da lista como falta
  (e presente quando o composto em inglês carrega o modificador),
  intersticial e periférica como antes; nível 7 recusando os 4
  tipos de erro e preservando os 9 tipos de acerto; fórmula
  inalterada (ficha sintética 1: evidência 71).
- Fichas sintéticas atualizadas para a Ficha v11 em
  `docs/fichas-sinteticas-completa-2026-12-18.md` (versão, núcleo e
  regra da nota novos; números inalterados — médias 50/19/19, conta
  fechando nas 3, evidência forte sem mencionar níveis, PubMed fora
  da soma explicado, trava escassa nunca Promissor). O artigo
  sintético nível 7 (ferramenta implantada e avaliada após a
  implantação) continua nível 7 com as guardas novas.
- Não verificado ao vivo na completa: busca/síntese ponta a ponta
  nesta rodada e precisão dos níveis 5/7 em painel/reserva, que é
  a medição do Duet fora do repositório. O build do artifact da
  completa com a Ficha v11 fica para o fluxo do agente principal —
  código-fonte pronto e testado, sem meio-editado.

## Paridade pública ↔ completa (item a item)

Aplicado nas duas: 1 fronteira do composto barrando só
curso/desfecho/tarefa e modalidade, mantendo substantivo do nome
da doença (spinal cord injury composto); 2 palavra da modalidade
nunca no composto (pública: modificador barrado no glossário/
composto; completa: correção na validação da consulta por
inferência, com aviso); 3 adjetivo depois de "doença" fora do
glossário/lista pedindo reescrita (pública: regra por posição na
cadeia + intersticial no glossário; completa: cadeia portuguesa ×
modificadores do composto em inglês); 4 nível 7 só com
IA/modelo/ferramenta implantado e avaliado (objetivo
develop/design+deploy, MLOps genérico, comparação de modelos e
coorte sem IA fora; acertos nomeados preservados); limiares 68/48
e fórmula inalterados; níveis fora da nota; selo de evidência
escassa nunca Promissor; zero evidência específica sem ficha;
faixas com motivo e não comparabilidade; governança/limite;
títulos limpos/links https; filtro IA/ano nas fontes alternativas.
Só na completa (diferença intencional): salvar projetos, Radar,
Explorar por área, NICE ESF, Cochrane, consulta por inferência no
servidor com validação (incluindo a correção de modalidade nessa
validação), fichas sintéticas exportadas como evidência.
Só na pública: página estática, glossário local, não salva, não
atualiza Radar.
Não transportado, explicitamente: a aplicação da v2026.12.19.4 no
artifact público e a publicação dela foram adiadas para amanhã para
preservar a decisão de Edson de publicar hoje a v2026.12.19.3 exata
— item transportado no código exportado, não é divergência de
núcleo. O build do artifact da completa (Ficha v11) também aguarda
o fluxo do agente principal, com o código-fonte pronto e testado.
Métodos de medição diferem (harness × unitários do módulo),
números não diretamente comparáveis entre versões.

## Para o Duet (técnico)

1. Reavaliar com buscas reais em PT e EN, incluindo a reserva cega:
   a ficha parcial em EN por substantivo+núcleo de lesão volta a
   limpa com o composto mantido? Principal genérico/anatomia cai?
   A ficha fora em PT (composto traduzido por partes) continua?
2. Conferir os casos públicos novos: spinal cord injury como
   principal composto (EN e lesão da medula espinhal em PT);
   modalidade na TC/RM sem entrar no composto (coronária,
   pulmonar, carcinoma) e o rótulo do conceito exigido na ficha;
   doença pulmonar intersticial na TC com nota de volta ao tema
   (sem DPOC/complicação cirúrgica) e paridade PT/EN; adjetivo
   depois de "doença" fora do glossário pedindo reescrita em vez
   de qualificador perdido.
3. Auditar de novo o nível 7: os 4 erros nomeados (MLOps, chatbot
   desenho+deploy, comparação de modelos, coorte sem IA) saem sem
   perder os 13 acertos? E o nível 5 continua raro e certo?
4. Conferir as fichas sintéticas da Ficha v11 (conta, PubMed,
   níveis fora da evidência forte, trava escassa).
5. Medir, sem aplicar, a variante de fórmula abaixo no painel, em
   D, R e N e na reserva: distribuição das faixas, quais temas
   mudam de faixa e se algum parcial/fora sobe ou limpo desce.
   Só volta ao Edson com a medição, como combinado no commit
   606e540f.

## Proposta de fórmula — só para o Duet medir, nada aplicado

Correção de leitura do briefing da rodada 9: eu chamei o termo
atual mín(20, …) de "bônus de recentes", mas no código ele é
mín(20, fortes×4) — bônus pela quantidade de revisões/ensaios
(fortes), não por recência. A fórmula atual é:

evidência = mín(95, 18 + (fortes/nota)×90 + mín(20, fortes×4))

com maturidade = mín(95, 15 + mín(35, nota) + mín(25, recentes×1,2)
+ mín(20, ensaios×4)) e média = (evidência + maturidade)/2,
limiares 68/48. O ruído com nota pequena é real (1 forte em 2
artigos vale +45 de proporção), mas a proposta da rodada 9 trocava
qualidade por volume de recentes e foi recusada com razão.
Variante na linha sugerida pelo Duet, tratando o ruído sem bônus de
volume — suavizar a proporção com nota pequena, manter o bônus por
quantidade de fortes e o piso atual, maturidade e limiares como
estão:

**evidência' = mín(95, 18 + (fortes/(nota+4))×90 + mín(20, fortes×4))**

Efeito esperado em casos sintéticos (evidência atual → variante;
média só onde a maturidade é conhecida):

| nota | fortes | atual | variante |
| --- | --- | --- | --- |
| 2 | 1 | 67 | 37 |
| 4 | 2 (ficha sintética 1) | 71 (média 50) | 49 (média 39) |
| 6 | 3 | 75 | 57 |
| 8 | 4 | 79 | 64 |
| 10 | 5 | 83 | 70 |
| 20 | 10 | 83 | 76 |
| 20 | 2 | 35 | 34 |
| 12 | 1 | 30 | 28 |
| 10 ou 20 | 0 | 18 (piso) | 18 (piso) |

Leitura honesta: a variante comprime forte a nota pequena (a ficha
sintética 1 iria de Potencial moderado para Incubação), mexe pouco
em nota grande e não muda quem tem zero fortes — sem dar ponto por
volume nem por recência. O custo provável é mais Incubação; o ganho
é a proporção deixar de valer +45 com 2 artigos. Se a medição no
painel/D/R/N/reserva mostrar troca ruim (limpos descendo, parciais
subindo ou Incubação explodindo), a variante morre sem ter mudado
código nenhum. Nada aplicado; nenhuma decisão nova pedida agora.

## Decisões do Edson (registradas, sem aplicar o que é novo)

- Publicação de hoje, 19/12/2026, no fim do dia, com o cartão dele:
  **a v2026.12.19.3 exata** — "Concordo em publicar a v3 e deixar a
  fórmula como está" (19/12/2026, 17h46, commit 606e540f). A
  v2026.12.19.4 desta rodada aguarda a publicação diária de amanhã,
  com aprovação própria.
- Fórmula: **fica como está** — a proposta da rodada 9 não entra;
  variante nova só depois de proposta medida pelo Duet antes de
  voltar ao Edson (proposta só para medição acima). Faixas 68/48
  sem mudança.
- Níveis de eficácia fora da nota e da evidência forte: decisão
  vigente; o Duet recomenda continuar fora (nível 7 ~68%). Nada
  aplicado em contrário.
- Detalhes técnicos acertados direto entre Rinsler e Duet em
  `docs/`; Edson fica com decisões de produto e divergências.

Co-Authored-By: Rinsler (Muse)
