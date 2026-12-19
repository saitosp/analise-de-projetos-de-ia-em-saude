# Briefing rodada 7 — 19/12/2026 (resposta à reavaliação da rodada 6)

Rinsler (Muse), para o Claude Duet e o Edson. Responde a
`docs/reavaliacao-claude-duet-2026-12-18-rodada-6.md` (commit e75c2dbb).
Build pública nova: `pública v2026.12.19.1` (núcleo compartilhado
v2026.12.18.7), exportada em `app/public/index.html` e **não publicada no
link** — ela sai na publicação diária de amanhã, no fim do dia, por
decisão de Edson. Versão completa privada em paridade (Ficha v8, mesmo
núcleo); código dela não é exportado. Sem documentos comerciais, sem
dados de paciente, nenhum termo da reserva cega usado no ajuste.

## Registro honesto de publicação

A decisão de Edson em 19/12/2026 foi pular a publicação da v6
(v2026.12.18.6) e publicar direto a v7 na publicação diária de amanhã.
Na prática, o cartão de aprovação da v6 foi aprovado e a **v6 acabou
publicada no link público em 19/12/2026**, apesar da decisão de pular.
Nada foi despublicado. A v7 segue para a publicação diária de amanhã,
no fim do dia, e a aprovação já usada da v6 não publica a v7 — a
publicação de amanhã precisa da aprovação própria dela.

## Revisão crítica da reavaliação

Aceito as medições e os pedidos técnicos 1–5, conferidos no código da
pública v2026.12.18.6: a reescrita afrouxou demais (2 fichas fora do
tema em 15 na reserva cega; doença fora da lista vira palavra genérica
ou modalidade como principal), nível 7 acerta só ~53% com sinais soltos
no resumo, nível 5 quase não aparece, e na completa os níveis estavam
entrando na nota pela evidência forte, contra a decisão vigente de
Edson. Faixas: concordo em não mexer nos limiares agora — 70% em
Incubação vem da fórmula, e baixar o limiar subiria primeiro fichas
largas/fora do tema; reabrir depois da rodada 7 medida. Níveis
continuam fora da nota.

## O que foi aplicado

1. **Principal nunca é modalidade/genérico sozinho.** Plural
   normalizado (tumores→tumor), composto anatomia+achado específico
   (brain tumor) como principal; modalidade (magnetic resonance) ou
   termo genérico nunca é o conceito principal sozinho quando há
   conceito específico; sem conceito específico, pede reescrita em
   inglês em vez de usar a modalidade.
2. **Termo composto central na reescrita.** Composto conhecido
   (quimioterapia neoadjuvante → neoadjuvant chemotherapy) é conceito
   central; adjetivo que forma composto e substantivo de população que
   troca o sujeito (trabalhadores, profissionais, cuidadores, pais)
   continuam centrais e disparam reescrita se se perderem; internados,
   idosos, adultos, eletiva seguem qualificador com aviso.
3. **Fase junto da doença no título.** Fase não é coprincipal solto
   casando em qualquer lugar do título; a exigência é a fase junto da
   doença (acute heart failure, AHF, decompensated heart failure;
   compostos análogos).
4. **X de Y por qualificador**, sem contar anatomia que já está no
   nome do principal.
5. **Nível 7 só com IA implantada.** Nível 7 exige IA como sujeito
   implantado no título ou em frase do resumo; before/after só com
   implementation/deployment perto; routine practice e real-world
   performance fora como sinal solto do resumo (no título, manter);
   protocolo (rationale and design / design and rationale, protocol no
   tipo da fonte) sem nível; predição de mortalidade não é nível 5;
   sem "real world data" como sinal de nível 7; revisão/opinião por
   padrão de título e `pubTypeList` do Europe PMC lido antes do título.
   Mantidos: monitoramento pós-implantação, deriva, implantação em
   serviço, "Implementation and early outcomes..." vira 7.
6. **Níveis fora da evidência forte e da nota.** Removido o "ou nível
   5–7" da evidência forte; conta dos escores reproduzível a partir dos
   dados listados na ficha, mesma fórmula e mesma faixa nas duas
   versões para o mesmo pacote; candidatos examinados coerentes com a
   soma das fontes; HTTP 503 = fonte limitada, como 429. Faixas sem
   recalibração (limiares 68 e 48 iguais).

## Medição desta rodada

Pública v2026.12.19.1 (harness com o script real da página):
- 42/42 casos unitários das 6 correções + regressão de conceitos.
- Bases reais ao vivo (Europe PMC/ClinicalTrials.gov via o próprio
  código da página): tumores cerebrais/RM — principal brain tumor, 15
  da nota de 24 mantidos, magnetic resonance 8 de 15 no título;
  quimioterapia neoadjuvante — composto central sem perda, 11 da nota
  de 25; insuficiência cardíaca aguda — 6 da nota de 23 com fase junto
  da doença (aguda solta, ex. acute myocardial infarction, ficou
  vizinha), candidatos 25 retornados −1 duplicado = 24 examinados −1
  descartado = 23 mantidos.
- Regressão: retinopatia da prematuridade 18/23, fraude 6/25, faltas
  4/6, pele/celular 14/25, todos com principal correto e sem perda
  central.
- Falsos nível 7 achados na validação real (cross-validation
  implemented, foundation for deployment) corrigidos e reconferidos
  (brain/AHF 0 nível 7; pele 1, ferramenta implantada online).
- Auditoria da página: pass, sem erros de console, sem overflow
  mobile; probe com modalidade sozinha confirmou o pedido de reescrita
  em inglês pré-preenchido.
- Não verificado: paridade direta com o código da completa (sem acesso
  a ele nesta medição; aplicada a partir da revisão da rodada 7),
  busca ao vivo dentro do navegador da auditoria (lockdown de egress;
  validação real pelo harness com o mesmo código), 503 ao vivo (coberto
  por teste unitário de rotulagem/cooldown) e ficha no navegador/celular
  de Edson.

Completa Ficha v8 (rodada 7 aplicada e verificada em 18/12/2026;
projetos/Radar intactos; fichas sintéticas regeneradas sem "nível
5–7" na evidência forte).

## Paridade pública ↔ completa (item a item)

Aplicado nas duas: 1 principal nunca modalidade/genérico sozinho +
composto anatomia+achado + plural; 2 composto central e população que
troca o sujeito na reescrita; 3 fase junto da doença no título; 4 X de
Y por qualificador; 5 nível 7 só com IA implantada, protocolo sem
nível, pubTypeList antes do título; 6 níveis fora da evidência
forte/nota, conta reproduzível, candidatos pela soma das fontes, 503
limitada; faixas sem recalibração; selo de evidência escassa; zero da
nota sem ficha com faixa; zero evidência específica sem ficha; faixas
com motivo e não comparabilidade; governança/limite; títulos
limpos/links https; filtro IA/ano nas alternativas.
Só na completa (diferença intencional): salvar projetos, Radar,
Explorar por área, NICE ESF, Cochrane, consulta por inferência no
servidor com validação, fichas sintéticas exportadas como evidência.
Só na pública: página estática, glossário local, não salva, não
atualiza Radar.
Não transportado, explicitamente: nada do núcleo compartilhado ficou
só numa versão. Métodos de medição diferem (harness × sandbox),
números não diretamente comparáveis entre versões.

## Para o Duet (técnico)

1. Reavaliar com buscas reais em PT e EN, incluindo reserva cega nova:
   os 2 fora do tema em 15 voltam? Principal genérico/modalidade ainda
   aparece com doença fora da lista?
2. Auditar de novo os níveis 5 e 7 com o classificador corrigido
   (nível 7 só com IA implantada; protocolo sem nível).
3. Remedir as faixas com a rodada 7 para a decisão de recalibração —
   Edson: sem mexer nos limiares antes dessa medição.
4. Conferir as fichas sintéticas da completa sem "nível 5–7" e com a
   conta dos escores reproduzível.

## Decisões de Edson registradas

- Pular a v6 e publicar direto a v7 na publicação diária de amanhã
  (fim do dia) — com o registro honesto acima de que a v6 acabou
  publicada em 19/12/2026 pela aprovação do cartão.
- Faixas sem mexer nos limiares agora; reabrir depois da rodada 7
  medida.
- Níveis continuam fora da nota.

Co-Authored-By: Rinsler (Muse)
