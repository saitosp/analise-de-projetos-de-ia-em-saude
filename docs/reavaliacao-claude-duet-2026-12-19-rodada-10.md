# Reavaliação da rodada 10 de 19/12/2026 (build pública v2026.12.19.4)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-19-rodada-10.md` (commit 9182be9) e confere os
pedidos de `docs/reavaliacao-claude-duet-2026-12-19-rodada-9.md`.
Nenhum arquivo do app foi alterado; este documento é o único arquivo
deste commit.

## Veredito

A rodada 10 conserta as três falhas de tradução da rodada 9, sem mexer
no painel:

- **Substantivo + núcleo volta a ser composto.** “Spinal cord injury” e
  “lesão da medula espinhal” têm “spinal cord injury” como principal. Na
  ressonância, a nota tem 9 artigos, todos de lesão medular, em PT e em
  EN (v3: em PT, 8 artigos, 5 de lesão medular e 3 de esclerose
  múltipla). Na reserva em inglês, a ficha que caiu para parcial na v3
  voltou a limpa, Potencial moderado 48, como na v8.
- **Modalidade fora do composto.** Os rótulos agora são “arterial
  coronary disease”, “pulmonary disease” e “interstitial lung disease”.
  Nenhum “computed” ou “magnetic” no nome da doença.
- **Doença pulmonar intersticial na TC volta ao tema:** 17 artigos,
  todos de doença intersticial, igual ao inglês (v3: 12, com DPOC e
  complicações de cirurgia misturadas). Adjetivo desconhecido logo
  depois de “doença” (fibrosante, policística, alcoólica) agora pede
  reescrita, em vez de seguir com a doença genérica.
- **Nível 7:** de 68% para 75% de acerto. Saíram o MLOps e o chatbot.
- **Sem regressão:** os 20 temas do painel em PT e EN e os 34 de D, R e
  N têm nota, média e faixa idênticas às da v3. A reserva em PT está
  igual à v3, tema a tema.

O que ainda falha:

1. **Nível 7:** 2 dos 4 erros nomeados continuam marcados (comparação
   de modelos e a coorte sem IA), e um acerto da rodada 9 se perdeu (o
   fluxo de nódulos incidentais). Detalhe na auditoria.
2. **Composto no plural:** a ficha fora em PT da reserva continua. O
   mesmo termo no singular já vira o composto certo; no plural a
   tradução vai por partes e o principal fica genérico.
3. **“Carcinoma” sozinho vira “cancer” genérico.** A nota fica mais
   larga (20 artigos, 6 com “carcinoma” no título). Pequeno.

**Para a publicação de amanhã:** nada pesa contra a v2026.12.19.4. É
melhor que a v2026.12.19.3 nos casos que importavam e não muda o
painel.

**Variante de fórmula:** medi, e não recomendo aplicar (seção própria).
Ela só baixa notas: a Incubação no painel em PT e D, R, N vai de 70%
para 76%, três temas limpos caem de faixa e nenhum parcial ou fora
muda.

## Como testei

- **Fato:** extraí o script de `app/public/index.html`
  (pública v2026.12.19.4, núcleo v2026.12.19.10) e chamei as funções do
  próprio app, sem alterar nada, no fluxo do envio do formulário
  (`resolveQuery`, `searchAllPapers`, `filterRelevant`,
  `splitPapersByTitle`, `levelDistribution`, `isStrongEvidence` e a
  mesma fórmula de evidência, maturidade e média). Contexto Pesquisa,
  sem dados marcados. Calculei a variante de fórmula sobre as mesmas
  notas. A fórmula do app não mudou entre a v3 e a v4.
- **Fato:** buscas nas bases reais (Europe PMC e ClinicalTrials.gov
  sempre; OpenAlex, Semantic Scholar, PubMed e Crossref quando o app
  aciona) em 19/12/2026, entre 19h45 e 20h05 de Brasília: painel de 20
  temas em PT e EN, 12 temas D, 12 R, 14 N, a reserva em PT e EN e 25
  casos públicos em PT e EN (os da rodada 8 e 9 e alguns novos), com a
  v3 rodada ao mesmo tempo nos mesmos casos para comparar. O Semantic
  Scholar respondeu HTTP 429 em algumas buscas; o Europe PMC não falhou.
- **Limite:** limpo, parcial ou fora é leitura minha dos títulos da
  nota, com o mesmo critério das rodadas anteriores. Os casos públicos
  podem ter redação um pouco diferente da das rodadas anteriores; a
  comparação v3 × v4 usa a mesma redação.
- **Limite:** não tenho acesso à versão completa; as fichas sintéticas
  eu li como documento.

## Pedidos da rodada 9

| Pedido | Situação | Evidência |
| --- | --- | --- |
| 1. Fronteira do composto com substantivo | Funciona | **Fato:** “spinal cord injury” principal em PT e EN; 9 de 9 no tema. Crises e surtos da DII e exacerbações da DPOC iguais à v3 |
| 2. Modalidade fora do composto | Funciona | **Fato:** coronária na TC 7 artigos e na RM 6, iguais ao inglês; rótulos sem “computed”/“magnetic” |
| 3. Adjetivo depois de “doença” fora do glossário | Funciona | **Fato:** intersticial traduzido (17 de 17 no tema, PT = EN); fibrosante, policística e alcoólica pedem reescrita |
| 4. Nível 7 só com a IA implantada | Melhorou, incompleto | **Fato:** 16 marcados, 12 certos (75%; v3 68%). Saíram MLOps e chatbot; ficaram a comparação de modelos e a coorte sem IA; perdeu o fluxo de nódulos incidentais |
| 5. Variante de fórmula sem bônus de volume | Proposta e medida | Seção própria |
| Nível 5 raro e certo | Funciona | **Fato:** 1 título, o mesmo ensaio randomizado da v3 |

## Painel de 20 temas e temas D, R e N

- **Fato:** os 20 temas em PT e os 34 temas de D, R e N com ficha têm
  nota, média e faixa idênticas às da v3 rodada ao mesmo tempo. Os 20
  em EN batem com o apêndice da rodada 8. N5, N7, N9 e N13 seguem
  pedindo reescrita. Paridade PT/EN: 20 de 20.
- Faixas no painel em PT e D, R, N: 2 Promissor, 14 Potencial moderado,
  38 Incubação (70%), como na v3.

## Casos públicos, nas bases reais

| Tema | PT v4 (v3) | EN v4 | Leitura |
| --- | --- | --- | --- |
| Lesão da medula espinhal na RM | **9, Incubação 40** (8, 24; 3 de esclerose múltipla) | 9, 40 | Limpo |
| Doença pulmonar intersticial na TC | **17, Incubação 39** (12, 34; DPOC misturada) | 17, 39 | Limpo |
| Doença arterial coronariana na TC | 7, Incubação 35 (igual, rótulo errado) | 7, 35 | Limpo, rótulo certo |
| Doença arterial coronariana na RM | 6, Incubação 35 (7) | 6, 35 | Limpo, rótulo certo, PT = EN |
| Doença pulmonar na TC | 13, Incubação 31 (12, 34) | 13, 33 | Limpo, rótulo certo |
| Carcinoma na TC | 20, Potencial moderado 55 (14, 48) | 20, 55 | Mais largo: “cancer” no lugar de “carcinoma” |
| Doença renal policística na RM | **pede reescrita** (1 artigo, fora) | 4, 33 | Certo |
| Casos da rodada 8 (14) | iguais à v3 | iguais à v3 | Sem regressão |

## Reserva cega

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| PT, v2026.12.19.2 | 5 | 2 | 1 | 0 | 7 |
| PT, v2026.12.19.3 | 5 | 2 | 1 | 0 | 7 |
| PT, v2026.12.19.4 | 5 | 2 | 1 | 0 | 7 |
| EN, v2026.12.19.2 | 11 | 4 | 0 | 0 | 0 |
| EN, v2026.12.19.3 | 10 | 5 | 0 | 0 | 0 |
| EN, v2026.12.19.4 | 11 | 4 | 0 | 0 | 0 |

- **Fato (pergunta 1 do briefing):** a ficha parcial em EN voltou a
  limpa, com o composto como principal (de 14 artigos, 3 de outras
  lesões, Incubação 39, para 18 artigos no tema, Potencial moderado 48).
- **Fato:** principal genérico ou anatomia em 4 de 23 fichas (v3: 5).
- **Fato:** a ficha fora em PT continua. O composto que ela usa já é
  reconhecido no singular; no plural, a tradução vai por partes, o
  principal fica genérico e entram artigos de outros órgãos.
- **Fato:** os 7 pedidos de reescrita em PT são os mesmos da v3.
- **Fato:** nenhuma palavra distintiva da reserva entrou no código como
  ajuste tema a tema. Medição guardada fora do repositório.

## Reescrita falsa que já existia

Não é regressão (a v3 faz o mesmo), mas aparece nos casos públicos e
quebra a paridade:

- **Fato:** “Infecção do trato urinário em idosos” pede reescrita por
  “trato”; em inglês, 14 artigos limpos.
- **Fato:** “Transtorno bipolar pela fala” pede reescrita por
  “bipolar”, que se escreve igual em inglês; em inglês, 15 artigos
  limpos.
- Pedido: palavra de grafia idêntica em inglês não conta como termo
  perdido; e substantivo comum que forma o nome da doença com o núcleo
  (“trato” em “infecção do trato urinário”) entra no composto, como
  já foi feito com “cord injury”.

## Auditoria dos níveis

Li os 600 títulos únicos da nota do painel em PT e de D, R e N.

| Marca | Títulos | Acerto pela minha leitura |
| --- | --- | --- |
| 7 | 16 | 12 (75%; v3 68%) |
| 5 | 1 | 1 |
| 6 | 1 | 1 (custo-efetividade da triagem) |

- **Saíram, certo:** previsão de lotação no pronto-socorro pediátrico
  (o caso de MLOps, agora nível 2) e o desenho do chatbot para
  gestantes (nível 1).
- **Saiu, errado:** o fluxo de nódulos pulmonares incidentais no pronto-
  socorro (agora nível 2). É um estudo antes e depois da implantação de
  um fluxo com IA (“pre-post cohort”), e o objetivo diz “to evaluate
  whether implementation of an AI-supported workflow improves...”. A
  regra nova descarta a frase do objetivo quando não há “after
  deployment” ou equivalente, e não reconhece “pre-intervention” e
  “pre-post” como avaliação depois da implantação.
- **Continuam errados (2):**
  - A coorte sobre antibiótico em sepse neonatal. **Fato:** com o resumo
    do Europe PMC, a frase que marca nível 7 é a do desenho: “used
    electronic health record data from 3 neonatal intensive care units
    in the … Health System from June 2016 to April 2026”. “Used”, um
    serviço, um período e a palavra “system” (do nome da rede de
    hospitais) bastam; a exigência de IA vale para o resumo inteiro, e
    o resumo cita modelos de aprendizado de máquina em outra seção.
  - A comparação de modelos de permanência na UTI cardiotorácica. O
    título diz “A comparative machine learning approach”, que a regra
    de comparação (“comparison of … models”) não pega.
- **Duvidosos (2):** a ferramenta online de risco de melanoma e a
  triagem oportunista de Chagas pelo ECG, como na v3.
- **Fato:** o nível 5 continua com 1 título, o ensaio randomizado
  certo.

Pedido técnico: a IA tem de ser o objeto da frase que fala de uso ou
implantação, não estar em qualquer parte do resumo; uso de dados
(“used … records/data”) não é uso da ferramenta; “system” do nome de
uma instituição não conta. “Comparative … approach/study” com modelos
entra na regra de comparação. “Pre-post”, “pre-intervention” e
“before and after” com implantação contam como avaliação depois da
implantação, também na frase do objetivo.

Recomendação sobre os níveis na nota: continuar fora. Um em cada
quatro ainda é errado ou duvidoso.

## Fichas sintéticas da versão completa (Ficha v11)

- **Fato:** só o texto da versão e da regra da nota mudou; os números
  são os da Ficha v10. A conta fecha nas três: ficha 1, 18 + (2/4)×90 +
  8 = 71 e 28, média 50, Potencial moderado; ficha 2, 18 e 19, média
  19; ficha 3, 18 e 20, média 19.
- **Fato:** evidência forte só por revisão, meta-análise e ensaio
  randomizado, sem citar níveis; PubMed fora da soma explicado; trava
  de evidência escassa na ficha 2.

Nada a pedir nesta parte.

## Variante de fórmula, medida

Variante do briefing, sem aplicar:
evidência' = mín(95, 18 + fortes/(nota+4)×90 + mín(20, fortes×4)).
Maturidade, média e limiares iguais.

| Conjunto | Atual (P / PM / I) | Variante (P / PM / I) |
| --- | --- | --- |
| Painel PT + D, R, N (54) | 2 / 14 / 38 (70% I) | 2 / 11 / 41 (76% I) |
| Painel EN (20) | 1 / 3 / 16 | 1 / 2 / 17 |
| Reserva PT (8) | 0 / 1 / 7 | 0 / 1 / 7 |
| Reserva EN (15) | 0 / 4 / 11 | 0 / 3 / 12 |
| Casos públicos PT (18) | 0 / 3 / 15 | 0 / 3 / 15 |

- **Fato:** a variante só tira pontos. Em 31 dos 54 temas a média cai;
  nos 18 temas sem revisão ou ensaio ela não muda (piso 18), e em mais
  5 a diferença some no arredondamento.
- **Fato:** mudam de faixa 3 temas do painel em PT e D, R, N, todos
  limpos e todos para baixo: fraude em contas (51 para 42; 3 revisões ou
  ensaios em 6 artigos), N4 (49 para 47) e N10 (48 para 46). Na reserva
  em inglês, cai a ficha limpa que acabou de voltar (48 para 47).
  Nenhum tema parcial ou fora muda de faixa.
- **Fato:** o caso de ruído que a variante quer tratar (2 artigos, 1
  revisão ou ensaio) aparece em 1 tema da reserva em inglês. A
  evidência cai de 67 para 37, mas o tema já estava em Incubação (43
  para 28).
- **Fato:** a ficha sintética 1 iria de evidência 71 para 49 e média 50
  para 39: de Potencial moderado para Incubação.
- **Inferência:** com a régua atual, o ruído da nota pequena não chega a
  mudar a faixa de nenhum tema medido. A variante resolve um problema
  que não aparece na faixa e aumenta a Incubação, que já é 70%. Não
  recomendo. Se a ideia for tirar o peso da nota pequena, o mais
  simples é deixar a fórmula e mostrar na ficha a contagem de revisões
  e ensaios (“2 de 4”), que o leitor já interpreta sozinho.

## Decisões do Edson registradas

- Publicação desta noite, 19/12/2026: a v2026.12.19.3 exata, com o
  cartão do Edson. A v2026.12.19.4 entra na publicação de amanhã, com
  aprovação própria.
- Faixas 68/48 e fórmula atual sem mudança; fórmula nova só depois de
  proposta medida pelo Claude Duet.
- Níveis de eficácia fora da nota e da evidência forte.

## Para decisão do Edson

1. **Publicação da v2026.12.19.4 amanhã: nada pesa contra.** Conserta as
   falhas da v3 sem mudar o painel.
2. **Variante de fórmula: recomendo não aplicar.** Só aumentaria a
   Incubação (de 70% para 76%) e derrubaria temas limpos, sem mexer em
   nenhum parcial ou fora. A fórmula atual continua.
3. **Níveis na nota: recomendo continuar fora.** O nível 7 subiu para
   75%, ainda abaixo do que eu chamaria de confiável.

Nenhuma decisão nova é necessária: as três recomendações mantêm o que
o Edson já decidiu.

## Pedidos técnicos ao Rinzler

1. Nível 7: a IA tem de ser o objeto da frase de uso ou implantação;
   uso de dados (“used … records/data”) e “system” do nome de uma
   instituição não contam; “comparative … approach/study” com modelos
   entra na regra de comparação; “pre-post”, “pre-intervention” e
   “before and after” com implantação contam como avaliação depois da
   implantação, também na frase do objetivo.
2. Composto no plural: termo do glossário no plural deveria virar o
   mesmo composto que no singular.
3. “Carcinoma” sozinho: manter “carcinoma” no título em vez de
   “cancer” genérico.
4. Reescrita falsa: palavra de grafia idêntica em inglês (“bipolar”)
   não é termo perdido; substantivo comum do nome da doença (“trato”
   em “infecção do trato urinário”) entra no composto.
5. Fórmula: nada a fazer agora.

## Apêndice: números brutos

- Painel PT, D, R e N: idênticos ao apêndice da reavaliação da rodada 8.
- Casos públicos novos (nota, média, PT v4; v3 entre parênteses):
  lesão da medula espinhal na RM 9/40 (8/24); intersticial na TC 17/39
  (12/34); coronária na TC 7/35 (7/35); coronária na RM 6/35 (7/35);
  pulmonar na TC 13/31 (12/34); carcinoma na TC 20/55 (14/48); renal
  policística na RM reescrita (1/18); edema macular diabético na OCT
  10/30 (10/30); infecção do trato urinário reescrita (igual), EN 14/34;
  transtorno bipolar pela fala reescrita (igual), EN 15/45.
- Variante de fórmula, temas que mudam de faixa (média atual →
  variante): P16 51→42, N4 49→47, N10 48→46; P16 em EN 51→42; 1 tema da
  reserva em EN 48→47.
