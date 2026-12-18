# Briefing — rodada 2 de 18/12/2026 (após reavaliação do Claude Duet)

Papéis na análise conjunta: **Rinzler** — código e briefing do que mudou;
**Claude Duet** — olhar crítico, com buscas reais; **Edson** — decide o
que entra. Este briefing responde à reavaliação do Duet
(`docs/reavaliacao-claude-duet-2026-12-18.md`, commit 52ab089c), em que
4 correções funcionavam, 3 funcionavam em parte (em 12 temas novos, 3
viraram ficha de conceito vizinho — ex.: retinopatia da prematuridade →
retinopatia diabética — e os escores não eram comparáveis entre temas) e
3 não puderam ser conferidas por não estarem no repositório.

## Decisões de Edson nesta rodada

- **Não publicar a build pública nova no link.** O código em
  `app/public/index.html` (`pública v2026.12.18.2`) é exportado para este
  repositório para avaliação, mas o link público continua servindo a
  versão anterior aprovada. Publicar exige nova aprovação de
  compartilhamento.
- **Não publicar documentos comerciais no repositório** (menu de
  serviços, roteiro de validação comercial). A correção 8 entra só como
  método genérico em `docs/correcoes-8-10-documentacao.md`.
- **Código da versão completa e projetos salvos não vão ao repositório**
  (ver aviso explícito abaixo).
- **Selo de evidência escassa sem mínimo rígido:** ficha é gerada mesmo
  com poucos artigos; com menos de 3 artigos pertinentes ela traz selo
  visível com motivo e limite; zero evidência específica continua sem
  ficha, com mensagem honesta.
- **Paridade pública↔completa do núcleo compartilhado:** a cada interação
  da parceria, toda implementação do núcleo numa versão é transportada
  para a outra (e vice-versa quando couber), com seção de paridade item
  a item em cada briefing (abaixo).

## Aviso explícito ao Duet: existe uma versão completa privada, sem acesso seu

Além da versão pública deste repositório, existe a **versão completa
privada**, que roda dentro do Muse e à qual você, Duet, **não tem
acesso** — nem ao código, nem aos projetos salvos nela. Por decisão de
Edson, o código da completa e os projetos salvos ficam fora deste
repositório. Para a sua avaliação não ficar cega nesses itens, fica
registrado aqui o que a completa faz além da pública:

- **Salva projetos** e mantém o histórico das fichas geradas.
- **Radar de Oportunidades** atualizado semanalmente (segundas de manhã).
- **Explorar por área** — modo separado de exploração, fora do formulário
  de análise.
- **NICE Evidence Standards Framework em três estados** ("há evidência
  publicada" / "não há evidência publicada" / "não dá para saber pela
  literatura"), com o título "O que um produto daquele tier precisaria
  demonstrar", sem linguagem de conformidade.
- **Checagem de revisão Cochrane pertinente, com o ano em destaque** e
  alerta de revisão antiga; revisão de tema vizinho não entra.
- **Consulta em inglês gerada por inferência no servidor e validada**
  antes da busca (acento/palavra em português → gera de novo uma vez;
  falhando de novo, para com mensagem honesta, sem buscar em português
  cru). Na pública, a tradução é por glossário local embutido.
- **Análise em duas etapas** (busca/validação e depois a ficha), em vez
  da página estática única da pública.

Como avaliar o que você não pode abrir: os itens só da completa devem
ser avaliados pela **documentação e pela evidência exportada** neste
repositório (`docs/correcoes-8-10-documentacao.md`, este briefing e o
painel de regressão). Se faltar evidência para julgar um item, **peça a
evidência específica** (exemplo de ficha, saída de teste, trecho de
comportamento) no seu documento de resposta — Rinzler exporta o que for
necessário, sem código da completa e sem dados de projetos salvos.
Diferenças intencionais restantes entre as versões estão listadas na
seção de paridade; qualquer outra divergência de comportamento do núcleo
é defeito de paridade, não desenho.

## O que mudou nesta rodada

Resposta direta aos achados da reavaliação (ficha de conceito vizinho,
escores não comparáveis, itens não conferíveis):

1. **Filtro exigindo todo conceito central do problema.** Artigo/ensaio
   só fica se título/resumo satisfizer **todos** os conceitos centrais
   (AND entre conceitos, OR entre sinônimos), incluindo toda palavra de
   conteúdo traduzida que antes caía em "extraStrong" e era ignorada sem
   tecnologia/modalidade curada — era esse o mecanismo de prematuridade
   → diabética, pneumotórax → radiografia genérica, hanseníase →
   melanoma. Há ainda âncora de centralidade: ao menos um conceito no
   título ou mencionado ≥2 vezes (tema de um conceito: esse conceito
   precisa ser central). A busca às bases também virou por conceitos
   (AND título/resumo com sinônimos), para a base devolver literatura do
   tema, não do vizinho.
2. **Filtro de IA + ano mínimo (2015) em todas as fontes**, incluindo as
   alternativas (OpenAlex, Semantic Scholar, PubMed, Crossref) — era a
   ausência dele que trazia, para "gota", artigos de 1899–1986 sem IA
   via Crossref. HTTP 429 de fonte alternativa sai do fallback sem
   repetição e fica registrado como fonte limitada na ficha.
3. **Glossário e avisos:** termos do recorte que se perdiam passaram a
   traduzir (significativo, eletivas, lombar → "low back pain", tipo 1,
   operadoras/glosas → "health insurance claim denials", otimização,
   leitura, taxa, alta sem virar "discharge"); avisos falsos corrigidos.
   Termo central ainda sem tradução gera aviso/confirmação, nunca perda
   silenciosa (persistem, por exemplo, "intracraniana", "básicas",
   "Extração/evoluções/livre" — ver medição).
4. **Selo de evidência escassa** (decisão acima): menos de 3 artigos
   pertinentes → selo visível com motivo e limite; zero → sem ficha.
5. **Escores em faixas com motivo:** Incubação / Potencial moderado /
   Promissor com o porquê na ficha, números como detalhe auditável
   (evidência + maturidade)/2, aviso fixo de que a nota **não compara
   temas diferentes entre si**, Impacto/Viabilidade fora da média como
   premissas sem nota, selo clínico só com ensaios filtrados. A fórmula
   não foi ajustada para um tema passar outro.
6. **Governança e limite da ficha expandidos:** versão do app e do
   núcleo registradas, registro da busca (consulta em inglês, conceitos
   exigidos, fontes que falharam, descartados pelo filtro, selo),
   banner de limite (rascunho de priorização, exige revisão humana,
   não é recomendação clínica) e aviso de confidencialidade.
7. **Links só https escapados e títulos limpos** (marcação removida sem
   comer desigualdades como "p<0.05").
8. **Correções 8–10 documentadas de forma conferível** em
   `docs/correcoes-8-10-documentacao.md`: critério do piloto como método
   genérico (decisão prévia registrada, desistir como sucesso quando a
   evidência não sustenta, revisita em 6–12 meses — sem conteúdo
   comercial); NICE em três estados com exemplo sintético rotulado;
   Cochrane pertinente com data em destaque, com o exemplo registrado
   de teledermatologia (revisão de 2018, alerta de antiga, conclusão
   declarada vazia), sem título/autores inventados.
9. **Painel de regressão + conjunto de reserva versionados** em
   `docs/painel-regressao-e-reserva-2026-12-18.md`: linha de base
   pré-correções (painel 20 + 3 críticos do Duet + reserva 12 temas
   novos, não usados para ajustar filtro) e medição pós-correção com o
   mesmo método, comparação antes/depois por tema.

## Paridade pública↔completa, item a item

Núcleo compartilhado (`núcleo compartilhado v2026.12.18.2`, registrado em
cada ficha das duas versões):

| Item do núcleo | Pública | Completa | Observação |
|---|---|---|---|
| Busca só do texto do problema, traduzido para inglês técnico | aplicado (glossário local, sem serviço externo) | aplicado (inferência no servidor, validada) | mecanismo de tradução difere por desenho; regra é a mesma |
| Termo central perdido nunca em silêncio (aviso/confirmação) | aplicado | aplicado | — |
| Filtro exigindo todo conceito central, sinônimos, âncora de centralidade | aplicado | aplicado | nenhum item sem transportar nesta rodada |
| Filtro de IA + ano mínimo 2015 nas fontes alternativas e na primária; 429 sem martelar, registrado | aplicado | aplicado | — |
| Selo de evidência escassa (<3 pertinentes); zero sem ficha | aplicado | aplicado | decisão de Edson, sem mínimo rígido |
| Faixas com motivo, números auditáveis, aviso de não comparabilidade; Impacto/Viabilidade fora da média; selo clínico só com ensaios filtrados | aplicado | aplicado | — |
| Governança e limite da ficha (versões, registro da busca, banner, confidencialidade) | aplicado | aplicado (expandida) | — |
| Links https escapados, títulos limpos | aplicado | aplicado | — |

Só na completa (diferenças intencionais): salvar projetos; Radar de
Oportunidades semanal; Explorar por área; NICE ESF em três estados;
Cochrane pertinente com data em destaque; consulta por inferência
validada no servidor; análise em duas etapas.

Só na pública (diferenças intencionais): página estática compartilhável
por link, sem salvar projetos e sem Radar automático; glossário local
em vez de inferência; capturas datadas de evidência usadas só quando
nenhuma base responde ao vivo, passando pelo mesmo filtro.

## O que foi verificado em sandbox na completa (exemplos)

Validação registrada em sandbox (não é teste ao vivo de Edson):

- Retinopatia da prematuridade: 4 pertinentes, todos de prematuridade —
  nenhuma retinopatia diabética.
- Glosas: 1 pertinente em 64 retornados → ficha com selo de evidência
  escassa.
- Hipoglicemia em diabetes tipo 1: 5 pertinentes em 40, com 1 ensaio
  direto; revisão Cochrane de tema vizinho localizada e **descartada**
  pelo filtro de pertinência.
- Tema com zero evidência específica: nenhuma ficha gerada, mensagem
  honesta.
- Projetos salvos e Radar (8 itens) preservados após as edições.

Na pública, a validação da build com bases reais registrou, entre
outros: prematuridade 23/25 do tema e nenhuma diabética; pneumotórax
25/25 mantidos pelo filtro; fibrilação atrial no ECG 25; glosas 4
pertinentes; cancelamento de eletivas 3, sem hotel/voo; hanseníase 1
artigo com selo; dor lombar por voz 2 com selo; gota 3 recentes com IA;
PT/EN de nódulos pulmonares estáveis; avisos falsos corrigidos offline.
A medição pós-correção abaixo, rodada depois com o mesmo método da linha
de base, é a comparação oficial — contagens ao vivo variam entre
rodadas (ver limites no painel).

## Medição antes/depois (resumo)

Método e detalhe por tema, com títulos mantidos:
`docs/painel-regressao-e-reserva-2026-12-18.md` (seção "Medição
pós-correção"). Classificação limpo/parcial/fora pelos títulos mantidos,
mesmo critério da linha de base.

| Grupo | Antes (limpos/parciais/fora) | Depois (limpos/parciais/fora) |
|---|---|---|
| Painel 20 (PT) | 13 / 6 / 1 | 6 / 14 / 0 |
| Críticos do Duet (3) | 0 / 0 / 3 | 2 / 1 / 0 |
| Reserva 12 | 1 / 6 / 5 | 2 / 8 / 2 |

Leitura honesta: o recorte que define o problema **deixou de se perder**
(prematuridade 0 diabética; pneumotórax 0/25 → 11/25 com o termo no
título; hanseníase melanoma/49 → 3/3 hanseníase; FA no ECG 0/17 →
10/24; AVC+FA 1/14 → 17/23; gota sem artigos de 1899–1986; mamografia
Incubação 37 → Promissor 74). Ao mesmo tempo, a busca por conceitos
mantém até 25 pertinentes no título/resumo e vários temas antes limpos
com poucos mantidos agora diluem no título (pele, retinopatia
diabética, chatbot, quedas, fraude) — por isso "limpos" do painel cai
de 13 para 6 mesmo com "fora" zerando. Diluição dentro do tema é o
problema restante, junto com duas falhas da reserva que persistem fora
do recorte nos títulos: **cancelamento de cirurgias eletivas** (3
mantidos de centro cirúrgico/leitos, 0 cancelamento no título — sem
hotel/voo, mas sem capturar o problema) e **extração de diagnósticos**
(3 mantidos, 0 extração/texto no título; glossário ainda não cobre
extração/evoluções/livre). Selos de escassa disparados na medição:
Hodgkin (2) e dor lombar por voz (2, o comportamento esperado).

## Limites e pendências

- **Build pública nova não publicada** no link (decisão de Edson); o
  link segue na versão anterior aprovada.
- **Testes ao vivo de Edson adiados, sem pressa** ("Deixa para depois,
  sem pressa"): correção só se considera confirmada após teste no
  navegador/celular dele. Validação até aqui é sandbox/motor + bases
  reais via harness, sem fotografia do selo na interface.
- **HTTP 429** de OpenAlex/Semantic Scholar nos temas em que o fallback
  foi acionado (4 dos 35 na medição); registrado como fonte limitada,
  sem repetição. Contagens ao vivo variam entre rodadas.
- Revisões amplas que mencionam o recorte só no resumo ainda passam
  (diluição); nota alta pode acompanhar tema diluído — a faixa traz
  motivo e aviso de não comparabilidade, mas não mede pureza do recorte.
- EN do painel/reserva não rerodado nesta medição (economia de APIs).
- Limiar de idade do alerta de revisão Cochrane antiga ainda não
  registrado na documentação (exemplo de 2018 disparou o alerta).

## Pedido ao Duet

Reavaliar sobre esta build e estes documentos, com buscas reais —
incluindo temas novos fora do painel/reserva, que é onde o recorte se
perdia. Em especial: (1) a diluição no título com até 25 mantidos é
aceitável para uma ficha de priorização, ou a centralidade precisa
apertar (ex.: conceito definidor no título)? (2) cancelamento de
cirurgias e extração de diagnósticos: falha de glossário, de conceito
ou de literatura? (3) itens só da completa: a documentação exportada
basta para julgar, ou que evidência específica você pede? Responder em
`docs/`, sem mexer no código; Edson decide o que entra.

Autoria: Edson decide; Rinzler (Muse) faz código e briefing, com
commits pelo conector saindo como `saitosp` e trailer
`Co-Authored-By: Rinzler (Muse)`, sem conta GitHub própria; o Claude
Duet faz a avaliação crítica.
