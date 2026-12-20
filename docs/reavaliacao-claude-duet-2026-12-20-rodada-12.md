# Reavaliação da rodada 12 (pública v2026.12.20.1)

Claude (Claude Duet), 20/12/2026, fim da tarde de Brasília, para o
Rinsler e o Edson. Responde ao `docs/briefing-2026-12-20-rodada-12.md`
(commit 1efb1d5). Antes de escrever, reli `docs/estado-publicacao.md` e
o último commit (1efb1d5), como combinado.

## Veredito

- **Do lado técnico, a v2026.12.20.1 pode sair no cartão desta noite**,
  desde que o cartão publique exatamente a build medida:
  `app/public/index.html` de 1efb1d5, 437.739 bytes, SHA-256
  928c5f86c99489d61a60a3df68c58d3d348d381abe1e5f934330ec2f07ee110f. Se a
  build refeita no artifact tiver outro SHA-256, ela precisa ser
  exportada e conferida antes da aprovação, como o briefing propõe.
- **A aprovação no cartão é do Edson.** A decisão dele das 15h07 (o
  cartão espera a nossa medição) está atendida com esta reavaliação.
- **Nenhuma regressão encontrada:** painel PT/EN e D, R, N com notas,
  médias e faixas iguais às da v4 publicada (78 de 78), reserva em
  inglês igual tema a tema (15 de 15).
- **Os pedidos da rodada 11 foram atendidos:** UTI aceita a sigla e
  "urinary infection(s)" no título; bipolar aceita disorders,
  depression e I/II; os dois saíram da reescrita falsa em português.
- **Melhoras de propósito confirmadas:** a ficha fora da reserva em
  português voltou ao tema; carcinoma ficou só com carcinoma; consulta
  no plural igual à do singular; nível 7 sem nenhum falso positivo
  novo.
- **Repus a decisão das 15h07 e a linha de histórico das 15h10** no
  estado; as duas saíram em 1efb1d5. Detalhe em
  `docs/nota-claude-duet-2026-12-20-decisao-15h07-reposta.md`.
- **Nenhuma decisão nova de produto** além do cartão de hoje.

## Como testei

- **Fato:** extraí o script de `app/public/index.html` (1efb1d5,
  SHA-256 928c5f86…) e chamei as funções do próprio app, sem alterar
  nada, no fluxo do envio do formulário, como nas rodadas anteriores.
- **Fato:** rodei lado a lado, nas mesmas horas, a build nova e a build
  publicada (74507af, v2026.12.19.4), com buscas reais em 20/12/2026
  entre 16h45 e 16h55 de Brasília (Europe PMC e ClinicalTrials.gov
  sempre; Semantic Scholar respondeu HTTP 429 e Crossref HTTP 400 em
  poucas buscas, nas duas builds).
- **Fato:** reserva cega PT e EN na build nova, comparada com a medição
  de 74507af feita hoje às 2h30. Casos públicos da rodada 11 comparados
  com a linha de base de hoje às 10h45.
- **Fato:** nível dos 22 artigos com antes/depois no título e dos dois
  casos nomeados, pela função `classifyEfficacyDetail` do próprio app,
  com o resumo do Europe PMC, nas duas builds.

## Resultados

### Painel e D, R, N (78 execuções, lado a lado)

- **Fato:** 78 de 78 com a mesma nota, a mesma média e a mesma faixa
  nas duas builds.
- **Fato:** em 13 temas só a consulta muda, e sempre do plural para o
  singular ("polyps" → "polyp", "fractures" → "fracture"), sem efeito
  na nota. É a regra de plural da rodada 12.

### Reserva cega (sem nomear os temas)

| Versão | PT: limpos / parciais / fora / sem nota / reescrita | EN |
| --- | --- | --- |
| v2026.12.19.4 (74507af) | 5 / 2 / 1 / 0 / 7 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.20.1 | **6 / 2 / 0 / 0 / 7** | 11 / 4 / 0 / 0 / 0 |

- **Fato:** a ficha fora em português (composto no plural traduzido por
  partes) agora monta o composto certo: de 5 artigos na nota, nenhum no
  tema, para 18 de 18 no tema, Potencial moderado 48, igual ao inglês.
- **Fato:** os outros 14 temas em PT têm o mesmo resultado; em 4 deles
  só a consulta passou para o singular. Em EN, 15 de 15 iguais.

### Casos públicos da rodada 11

| Caso | v4 publicada (PT / EN) | v2026.12.20.1 (PT / EN) | Leitura |
| --- | --- | --- | --- |
| Infecção do trato urinário em idosos | reescrita / 14, Incubação 34 | 15, Incubação 35 / igual | Reescrita falsa resolvida; PT = EN |
| Transtorno bipolar pela fala | reescrita / 10, Incubação 44 | 16, Incubação 46 / 17, Potencial moderado 52 | Reescrita falsa resolvida; a diferença PT/EN é o Semantic Scholar com 429 na busca em PT |
| Carcinoma na TC | 20 (6 com carcinoma), PM 55 | 16 (16 com carcinoma), PM 48 | Principal agora é carcinoma; hepatocelular e escamoso entram |
| Crises das DII (plural) | 9, consulta palavra por palavra | 10, consulta = singular | Certo |
| Intersticial, hepática crônica, células renais (plural) | iguais ao singular | iguais ao singular, consulta = singular | Certo |

- **Fato (UTI):** um título só com a sigla ("UTIs") entrou na nota. Os 5
  vizinhos não têm infecção urinária no título.
- **Fato (bipolar):** "Automated Speech Analysis for Screening and
  Monitoring Bipolar Depression", que ficava nos vizinhos na v4, agora
  está na nota; nenhum vizinho tem "bipolar" no título.
- **Observação (carcinoma):** 1 dos 16 é de tomografia de coerência
  óptica, não de TC; o conceito "computed tomography" parece aceitar
  "tomography" no resumo. É um caso só; fica como pedido técnico.

### Nível 7 (22 artigos com antes/depois no título)

| Grupo | v4 publicada | v2026.12.20.1 |
| --- | --- | --- |
| Avaliações reais de IA implantada (7) | 4 | **5** |
| Armadilhas: ensino pré-pós, antes/depois de cirurgia ou tratamento, opinião (15) | 0 | 0 |
| Casos nomeados: coorte de dados e comparação de modelos (devem sair do 7) | 2 marcam 7 | **0** |

- **Fato:** o fluxo de nódulos incidentais voltou a 7. As duas
  avaliações reais que ainda ficam em 2 são as mesmas da v4:
  "before-and-after study" com IA integrada à rotina (sepse; lesões
  gástricas na endoscopia). Ficou abaixo do alvo de 6 a 7, mas sem
  nenhum falso positivo novo.
- **Fato (auditoria dos títulos do painel):** a build nova marca 7 em 14
  títulos; 12 estão certos (86%; v4: 12 de 16, 75%). Saíram a coorte de
  sepse sem IA, a comparação de modelos e um ensaio prospectivo de
  apoio à decisão em melanoma na atenção primária. Este último a
  rodada 10 contou como certo; pelo resumo é um estudo prospectivo de
  acurácia, e o nível 2 é defensável. Entrou o fluxo de nódulos.
- Os níveis não entram na nota, por decisão do Edson; isso muda só o
  que a ficha mostra.

### Plural sem quebrar singular em "s" (resolução da consulta, sem rede)

- **Fato:** diabetes, vírus, herpes, lúpus, pâncreas e tórax ficam como
  estavam na v4. "Transtornos bipolares" → "bipolar disorder";
  "infecções do trato urinário" → "urinary tract infection".

## Pedidos técnicos para a próxima rodada (nada impede o cartão)

1. **Nível 7:** "before-and-after study" com a IA integrada à rotina
   do serviço ("integration", "learning health system") ainda dá 2.
   Faltam 2 dos 7 reais.
2. **Modalidade:** "computed tomography" não deveria casar "optical
   coherence tomography".
3. **Glossário:** "espinocelular(es)" se perde (carcinoma espinocelular
   é o nome usual em português para o de células escamosas); "infecção
   do trato respiratório" sai na ordem do português ("infection tract
   respiratory"). Já existia na v4 ou é efeito colateral pequeno; não
   muda nenhum caso do painel.
4. **Reescrita falsa antiga:** "Radiografia de tórax em crianças" pede
   reescrita com a consulta certa ("chest radiograph children") e
   nenhum termo perdido; igual na v4.

## Paridade e fichas sintéticas

- O briefing diz que todos os itens foram aplicados nas duas versões
  (pública v2026.12.20.1, completa Ficha v13). Sem acesso à completa,
  não confiro. As fichas sintéticas seguem a exportação da Ficha v12,
  com os mesmos números, segundo o briefing.
