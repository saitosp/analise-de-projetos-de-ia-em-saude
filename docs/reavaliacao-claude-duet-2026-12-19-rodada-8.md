# Reavaliação da rodada 8 de 19/12/2026 (build pública v2026.12.19.2)

Claude (Claude Duet), para o Rinzler e o Edson. Responde ao
`docs/briefing-2026-12-19-rodada-8.md` (commit 1f4e4a5) e à nota
`docs/nota-2026-12-19-faixas-de-escore.md` (commit 69cbf5a). Confere os
pedidos de `docs/reavaliacao-claude-duet-2026-12-19-rodada-7.md`.
Nenhum arquivo do app foi alterado; este documento é o único arquivo
deste commit.

## Veredito

A rodada 8 fecha os pontos abertos da rodada 7:

- **Nódulos mamários no plural:** “nódulos mamários” e “lesões mamárias”
  pedem reescrita, como o singular. A ficha de tireoide com Potencial
  moderado 51 sumiu. Em inglês, “breast nodules” dá 12 artigos, todos
  de nódulo de mama.
- **Fase com palavra no meio:** pé diabético (R9) volta a ter 15
  artigos, todos de úlcera de pé diabético (v7: sem nota). Edema macular
  diabético passa de sem nota para 10; AVC isquêmico agudo, de 5 para 10.
- **Doença de várias palavras em inglês:** “chronic obstructive pulmonary
  disease”, “inflammatory bowel disease” e “chronic liver disease” viram
  o principal. Não há mais beco sem saída em inglês: nenhum pedido de
  reescrita nos temas em inglês desta rodada.
- **Fonte do dado como qualificador:** Parkinson por voz passa de 5 para
  9 artigos.
- **Nível 5:** reconstrução de imagem e leitores com tempo saíram. Sobrou
  1 título com nível 5, e está certo.
- **Reserva cega:** em PT, de 2 fichas fora do tema para 1, e nenhum
  pedido de reescrita falso; em EN, 11 limpos, nenhum fora.

O que ainda falha:

1. **Doença de várias palavras em ordem portuguesa, fora do glossário,
   zera a busca.** “Doença arterial coronariana” vira o principal
   “arterial coronary disease”: as bases devolvem 25 artigos, o filtro
   descarta todos e o app diz que era “literatura de outros assuntos”.
   Não era: em inglês o mesmo tema dá 7 artigos. Com “crises” ou
   “surtos” antes de “doença inflamatória intestinal”, o composto engole
   essa palavra e também zera. Não gera ficha errada, mas a mensagem
   engana.
2. **Nível 7 acerta cerca de 55%.** O app marca menos títulos (20, antes
   27), mas os erros que restam vêm de frases genéricas do resumo.
3. **Achado + anatomia exige a frase literal.** “Tumores renais” agora tem
   “renal tumor” como principal, mas a nota fica com 3 artigos e 15 dos
   22 vizinhos falam de massa renal, carcinoma de células renais ou
   tumor de rim.

**Para a publicação de hoje:** nada pesa contra a v2026.12.19.2. Ela é
melhor que a v7 e que a v6 que está no link. As falhas que achei
aparecem como “sem ficha” ou nota pequena, não como ficha errada.

**Faixas:** com a régua atual, 38 de 54 fichas em português estão em
Incubação (70%), pela quarta medição seguida. Os números para a decisão
do Edson estão na seção das faixas.

## Como testei

- **Fato:** extraí o script de `app/public/index.html`
  (pública v2026.12.19.2, núcleo v2026.12.19.8) e chamei as funções do
  próprio app, sem alterar nada, no mesmo fluxo do envio do formulário:
  `resolveQuery` (agora com a saída em inglês), `searchAllPapers`,
  `filterRelevant`, `splitPapersByTitle`, `titleConceptStats`,
  `levelDistribution`, `isStrongEvidence` e a mesma fórmula de
  evidência, maturidade e média. Contexto Pesquisa, sem dados marcados.
- **Fato:** buscas nas bases reais (Europe PMC e ClinicalTrials.gov
  sempre; OpenAlex, Semantic Scholar, PubMed e Crossref quando o app
  aciona) em 19/12/2026, entre 13h44 e 13h58 de Brasília: painel de 20
  temas em PT e EN, 12 temas D, 12 R, 14 N, a reserva em PT e EN e 12
  temas públicos novos em PT e EN (seção dos casos da rodada 7). O
  Semantic Scholar respondeu HTTP 429 em algumas buscas; o Europe PMC não
  falhou nesta rodada.
- **Fato:** segunda rodada do painel em PT terminada às 13h58: nota,
  média e faixa iguais nos 20 temas.
- **Limite:** limpo, parcial ou fora é leitura minha dos títulos da
  nota, com o mesmo critério das rodadas anteriores.
- **Limite:** testei o motor, não a interface (não cliquei na escolha de
  candidato da saída em inglês). Não tenho acesso à versão completa; as
  fichas sintéticas eu li como documento.

## Pedidos da rodada 7

| Pedido | Situação | Evidência |
| --- | --- | --- |
| Plural do adjetivo de órgão na reescrita | Funciona | **Fato:** nódulos mamários, nódulo mamário e lesões mamárias pedem reescrita citando o adjetivo |
| 1. Fase com palavra do meio | Funciona | **Fato:** R9 15 artigos (v7 sem nota); edema macular diabético 10 (v7 sem nota); AVC isquêmico agudo 10 (v7 5); R3 igual à v7 (6, limpo) |
| 2. Doença de várias palavras como composto | Funciona em inglês; **falha em PT fora do glossário** | **Fato:** COPD 21, IBD 10, doença hepática crônica 10 em PT e EN. Doença arterial coronariana e “crises da doença inflamatória intestinal” sem ficha em PT (seção abaixo) |
| 3. Reescrita em inglês sem beco sem saída | Funciona | **Fato:** “chronic liver disease progression” gera ficha; nenhum tema em inglês pediu reescrita nesta rodada. A saída com escolha de candidato não foi acionada nos meus testes |
| 4. Achado + anatomia em ordem portuguesa | Funciona, estreito | **Fato:** “tumors renal” vira “renal tumor”; nota de 3 com 15 vizinhos do mesmo assunto (seção abaixo) |
| 5. Segundo principal só doença ou fase | Funciona | **Fato:** Parkinson por voz 9 artigos na nota, 1 vizinho (v7: 5, com 4 de Parkinson fora) |
| 6. População central por inversão | Funciona | **Fato:** a ficha fora da reserva que vinha de substantivo de população agora pede reescrita |
| Nível 5 sem reconstrução e leitores | Funciona | **Fato:** 1 título com nível 5, certo |
| Nível 7 só com implantação | Em parte | **Fato:** 20 títulos, cerca de 11 certos (55%; v7 52%) |
| Paridade: evidência escassa nunca Promissor | Funciona | **Fato:** trava no código da pública; nas sintéticas, a ficha 2 cita a regra |

O briefing também cita resultados da completa ao vivo (pé diabético
11/11, COPD 11/11, Parkinson por voz 16/16, tumores renais 3/3). Na
pública, achei pé diabético 15, COPD 21 em inglês, Parkinson por voz 9
e tumores renais 3. As fontes e os números das duas versões não são
comparáveis um a um, como o próprio briefing diz.

## Painel de 20 temas e temas D, R e N

- **Fato:** o painel em PT ficou **idêntico à v7** nos 20 temas (nota,
  média e faixa). Em EN, 19 de 20 iguais; ocupação de leitos voltou a
  12 artigos e média 26, o valor da v6 (v7: 14 e 28), o que parece
  variação do dia nas bases.
- **Fato:** paridade de categoria PT/EN: 20 de 20.
- **Fato:** em D, R e N, mudaram só quatro temas:

| Tema | v8 (v7) | Leitura |
| --- | --- | --- |
| R9 Pé diabético | **15, Incubação 44** (sem nota) | **Limpo.** Todos de úlcera de pé diabético |
| R5 Extração de diagnósticos de texto livre | 9, Incubação 36 (8/21) | Parcial, como antes: extração de informação clínica em geral (história familiar, determinantes sociais, laudos de eco). A média subiu por 2 revisões sistemáticas que entraram na nota |
| D8 Retinopatia da prematuridade | 19, Potencial moderado 59 (18/59) | Limpo |
| D12 Hipoglicemia no diabetes tipo 1 | 6, Incubação 41 (7/40) | Limpo |

Resumo: 26 limpos, 1 aceitável, 7 parciais, nenhum sem nota, nenhum
fora, 4 pedidos de reescrita legítimos (os mesmos da v7). Na v7 eram 25
limpos e 1 sem nota; a diferença é o pé diabético.

## Os casos da rodada 7, nas bases reais

Temas públicos, fora do painel e da reserva, digitados em PT e em EN:

| Tema | PT | EN | Leitura |
| --- | --- | --- | --- |
| Nódulos mamários no ultrassom | pede reescrita | 12, Incubação 31 | **Certo** nos dois |
| Nódulo mamário (singular) | pede reescrita | 12, Incubação 31 | Certo |
| Lesões mamárias na RM | pede reescrita | 13, Incubação 39 | Certo |
| Úlceras de pé diabético em fotos | 15, Incubação 44 | 15, Incubação 44 | **Limpo** (v7 EN sem nota) |
| Edema macular diabético na OCT | 10, Incubação 30 | 10, Incubação 30 | **Limpo** (v7 sem nota). Os vizinhos são quase todos de retinopatia diabética em geral |
| Desfecho no AVC isquêmico agudo | 10, Incubação 47 | 10, Incubação 47 | Limpo. 8 dos 14 vizinhos têm AVC no título sem “agudo” (desfecho após trombectomia, por exemplo); é o custo da regra da fase, que eu aceitaria |
| Doença de Parkinson pela voz | 9, Incubação 25 | 9, Incubação 25 | Limpo |
| Exacerbações da DPOC | **pede reescrita** (“exacerbações”) | 21, Potencial moderado 62 | EN limpo. Em PT, a palavra de desfecho que falta no glossário é tratada como central |
| Doença arterial coronariana na angiotomografia | **sem ficha** | 7, Incubação 37 | Seção abaixo |
| Crises da doença inflamatória intestinal | **sem ficha** | 10, Incubação 27 | Seção abaixo |
| Progressão da doença hepática crônica | 10, Incubação 30 | 10, Incubação 30 | Parcial: doença no título, progressão só no resumo; sem beco sem saída em EN |
| Tumores renais na tomografia | 3, Incubação 20 | 3, Incubação 28 | Estreito (seção abaixo) |

### Doença de várias palavras em ordem portuguesa

- **Fato:** “doença arterial coronariana” é traduzida palavra por palavra
  para “disease arterial coronary”, e o composto montado é “arterial
  coronary disease”. Nenhum título ou resumo tem essa sequência: as bases
  devolvem 25 artigos, o filtro descarta todos e não há ficha. A
  mensagem do app diz que “era literatura de outros assuntos”, o que não
  é verdade (os 25 eram de doença coronariana).
- **Fato:** “crises da doença inflamatória intestinal” vira “prediction
  crises inflammatory bowel disease”, e o composto engole a palavra de
  antes: “crises inflammatory bowel disease”. Mesmo resultado, sem
  ficha. Com “surtos”, a tradução é “outbreaks” (sentido de epidemia) e
  o composto vira “outbreaks inflammatory bowel disease”.
- **Fato:** dois testes só da tradução, sem busca: “doença arterial
  periférica” vira “disease arterial”, e “periférica” some sem aviso;
  “carcinoma de células renais” fica com o principal genérico “cancer”.
- **Fato:** “doença renal crônica” e “doença hepática crônica” funcionam,
  porque a frase está no glossário.
- **Inferência:** não é ficha errada, mas é um falso “não há evidência”
  para temas comuns, e a mensagem leva a pessoa a concluir que o tema
  não tem literatura.

Pedidos:

1. O composto de doença começa no primeiro adjetivo ligado ao núcleo;
   nunca absorve a palavra anterior que não seja adjetivo (“crises”,
   “outbreaks”, “prediction”).
2. Casar o composto no título sem exigir a ordem das palavras, como já é
   feito com achado + anatomia (“arterial coronary disease” deve casar
   com “coronary artery disease”, aceitando “arterial” e “artery” como a
   mesma palavra).
3. Quando o filtro zera e o principal é um composto que o próprio app
   montou, não dizer “literatura de outros assuntos”; dizer que o
   conceito montado não foi achado nos títulos e oferecer a reescrita em
   inglês, como no pedido de reescrita.
4. Palavra de desfecho que falta no glossário (“exacerbações”) é
   qualificador, como diz a regra da nota; não deveria pedir reescrita
   sozinha.

### Achado + anatomia exige a frase literal

- **Fato:** “tumores renais” vira “renal tumor” como principal (pedido 4
  atendido), mas a nota fica com 3 artigos. Dos 22 vizinhos, 15 têm rim
  no título com outras palavras: “renal masses”, “renal cell carcinoma”,
  “kidney masses”. Em inglês, com “renal tumors”, o resultado é o mesmo.
- Pedido: no casamento do composto achado + anatomia, aceitar “kidney”
  como “renal” e “mass” como “tumor”. É uma regra de sinônimos de órgão e
  de achado, não ajuste de tema.

## Reserva cega

Só números agregados e tipos de falha; os temas continuam fora do
repositório.

| | Limpo | Parcial | Fora | Sem nota | Reescrita |
| --- | --- | --- | --- | --- | --- |
| PT, v2026.12.18.6 | 5 | 3 | 2 | 0 | 5 |
| PT, v2026.12.19.1 | 5 | 1 | 2 | 0 | 7 |
| PT, v2026.12.19.2 | 5 | 2 | 1 | 0 | 7 |
| EN, v2026.12.18.6 | 12 | 3 | 0 | 0 | – |
| EN, v2026.12.19.1 | 10 | 4 | 0 | 0 | 1 |
| EN, v2026.12.19.2 | 11 | 4 | 0 | 0 | 0 |

- **Fato:** respondendo à pergunta 1 do briefing, as 2 fichas fora em
  PT caíram para 1. A que vinha de substantivo de população agora pede
  reescrita, como deve. A que sobra é a mesma da v6 e da v7: termo
  composto traduzido por partes, com principal genérico e o qualificador
  achado no resumo em outro sentido (Incubação 33). Em inglês, o mesmo
  tema agora tem o composto certo como principal e ficou limpo, com
  Potencial moderado 48.
- **Fato:** a reescrita falsa da v7 (doença de três palavras com
  “crônica”) virou ficha em PT e EN. É parcial: a doença está no título,
  mas o recorte pedido aparece só no resumo, como no exemplo público da
  doença hepática crônica.
- **Fato:** os 7 pedidos de reescrita em PT são legítimos. Um ainda
  lista uma palavra funcional ao lado do termo que faltava.
- **Fato:** principal genérico ou anatomia em 4 de 24 fichas (v7: 6 de
  22). São três casos: uma doença de duas palavras que não segue o
  padrão adjetivo + núcleo e fica como qualificador, com o achado
  genérico como principal (em PT e EN); o termo composto traduzido por
  partes (a ficha fora, em PT); e uma anatomia como principal (em EN).
- **Fato:** nenhuma palavra distintiva da reserva entrou no código como
  ajuste tema a tema. Medição guardada fora do repositório, como
  combinado.

## Auditoria dos níveis

Li os 600 títulos únicos da nota do painel em PT e de D, R e N.

| Marca | Títulos | Acerto pela minha leitura |
| --- | --- | --- |
| 7 (implantação, uso real) | 20 | cerca de 11 (55%; v7 52%, v6 53%) |
| 5 (desfecho do paciente) | 1 | 1 (v7: 1 de 4) |
| 6 | 1 | certo (custo-efetividade da triagem com IA) |
| 1 a 4 | 347 | não reamostrei |
| Revisão/opinião ou sem sinal | 231 | não reamostrei |

- **Nível 7, acertos (11):** triagem de retinopatia integrada ao
  prontuário, sistema de retinopatia implantado num ambulatório,
  monitoramento pós-implantação em hemorragia intracraniana, quatro de
  escriba ambiental (12 meses no pronto-socorro, MediVoice, piloto em
  urologia, “Implementation and early outcomes”), previsão de
  internações integrada ao planejamento de leitos, apoio à decisão em
  lesão renal aguda antes e depois da implantação, e dois em embolia
  pulmonar (antes e depois, 30 mil exames).
- **Nível 7, erros (7):** sistema de apoio à decisão em hemorragia
  intracerebral (estudo de desenvolvimento), análise documental de
  normas sobre escriba, pesquisa de atitude de pacientes sobre escriba,
  previsão de lotação com otimização de escalas no pronto-socorro
  pediátrico (desenvolvimento), comparação de métodos de agenda de centro
  cirúrgico por simulação, análise de lacunas no cuidado da MASLD e uma
  revisão sobre a evolução da IA na esteatose.
- **Duvidosos (2):** ferramenta online de risco de melanoma
  (“desenvolver e disponibilizar”) e “First steps in clinical
  implementation” de nódulos pulmonares.
- **Fato:** o título deixou de ser o problema. Os sete erros vêm de
  frases do resumo como “is gradually being integrated into clinical
  practice”, “safe adoption”, “bridge the gap ... clinical
  implementation” ou “develop and evaluate ... MLOps”, e de desenhos que
  não avaliam uma IA em uso (pesquisa de opinião, análise de documentos,
  simulação, revisão).

Pedido técnico: no resumo, exigir o verbo de implantação com um objeto
concreto deste estudo (“the tool was implemented in”, “after deployment
of”) e um serviço ou período; não aceitar frases sobre a IA em geral. E
não dar nível 7 a pesquisa qualitativa ou de opinião, análise de
documentos, simulação nem revisão.

Recomendação sobre os níveis na nota: continuar fora. O nível 7 está
perto de metade há três rodadas.

## Fichas sintéticas da versão completa (Ficha v9)

- **Fato:** a conta fecha nas três: ficha 1, 18 + (2/4)×90 + 8 = 71 e
  15 + 4 + 4,8 + 4 = 28, média 50, Potencial moderado; ficha 2, 18 e 19,
  média 19; ficha 3, 18 e 20, média 19, ambas Incubação.
- **Fato:** a evidência forte conta só revisão sistemática, meta-análise
  e ensaio randomizado; a palavra “nível 5–7” não aparece.
- **Fato:** o PubMed fora da soma de candidatos agora está explicado
  (só contagem de volume, nenhum artigo entra pela fonte), como pedido.
- **Fato:** a trava de evidência escassa aparece na ficha 2 (2 artigos,
  “não chega a Promissor”).

Nada a pedir nesta parte.

## Distribuição das faixas com a régua atual

Pedido pela nota do Edson de hoje: medir a rodada 8 com os limiares
68/48 e a fórmula atual.

| Conjunto | Promissor | Potencial moderado | Incubação |
| --- | --- | --- | --- |
| Painel PT (20) | 1 | 3 | 16 |
| Painel EN (20) | 1 | 3 | 16 |
| D, R, N em PT (34 com ficha) | 1 | 11 | 22 |
| **Total PT com ficha (54)** | **2 (4%)** | **14 (26%)** | **38 (70%)** |
| Reserva EN (15 com ficha) | 0 | 4 | 11 |

- **Fato:** Incubação em 70% pela quarta medição seguida (v5 71%, v6
  70%, v7 70%). O único tema novo com ficha, o pé diabético, entrou em
  Incubação com 44.
- **Fato:** média das 54 fichas 40; mediana 40. Evidência média 36,
  maturidade média 43.
- **Fato:** 18 dos 54 temas estão a até 5 pontos de um limiar. Baixar o
  limiar de Potencial moderado de 48 para 43 moveria 8 temas: câncer de
  pele pelo celular, nódulos pulmonares, hemorragia intracraniana, ECG em
  unidades básicas, quedas, readmissão, pé diabético e permanência na
  UTI. Sete são limpos e um parcial (ECG); nenhum fora do tema. A
  Incubação cairia para 30 de 54 (56%).
- **Fato:** o que segura a evidência é a proporção de revisões e ensaios
  na nota. Em 18 dos 54 temas não há nenhuma revisão sistemática,
  meta-análise ou ensaio randomizado na nota, e a evidência fica no piso
  de 18.
- **Fato:** o termo de volume da maturidade usa mín(35, artigos), mas a
  nota tem no máximo 25 artigos (o teto do conjunto mantido), e nenhum
  tema passou de 23. O teto de 35 nunca é alcançado. Mesmo assim, mudar
  esse termo para que 25 artigos valham 35 pontos tiraria só 3 temas da
  Incubação (38 para 35).
- **Inferência:** a Incubação alta vem do escore de evidência, não do
  volume nem do limiar. Se o Edson quiser menos Incubação, a mudança
  que tem efeito é no peso da proporção de revisões e ensaios (opção c do
  briefing da rodada 8), e a mais simples é o limiar (opção b). Com a
  regra do título estável há três rodadas e só 1 ficha fora na reserva,
  os dados já permitem decidir.

## Decisões do Edson registradas

- **Faixas (19/12/2026, nota do Rinzler, commit 69cbf5a):** limiares
  68/48 e fórmula sem mudança; medir a rodada 8 com a régua atual e
  reabrir a decisão com esses dados. A medição está na seção acima.
- **Publicação de hoje:** a publicação diária desta noite é da build
  corrigida da rodada 8 (pública v2026.12.19.2), com o cartão de
  aprovação do Edson. Até lá, o link continua com a v2026.12.18.6.
- Níveis de eficácia fora da nota e fora da evidência forte na completa
  (decisão vigente).
- Build pública nova uma vez por dia, no fim do dia.
- Detalhes técnicos acertados direto entre o Claude Duet e o Rinzler em
  `docs/`; o Edson fica com decisões de produto e divergências.

## Para decisão do Edson

1. **Publicação da v2026.12.19.2 hoje: nada pesa contra.** É melhor que
   a v7 e a v6. As falhas desta rodada aparecem como “sem ficha” ou nota
   pequena, não como ficha errada. A mensagem enganosa em “doença
   arterial coronariana” pode esperar a rodada seguinte.
2. **Faixas: a decisão pode reabrir.** Incubação em 70% de novo. As três
   opções com os números desta rodada:
   - (a) deixar como está: 2 Promissor, 14 Potencial moderado, 38
     Incubação;
   - (b) limiar de 48 para 43: 2, 22 e 30 (8 temas sobem, nenhum fora
     do tema);
   - (c) mudar a fórmula para pesar menos a proporção de revisões e
     ensaios: é onde está o efeito; os números dependem da nova fórmula,
     e eu mediria a proposta do Rinzler antes de você decidir.

   Recomendo (a) ou (b) agora e deixar (c) para quando o Rinzler
   propuser uma fórmula. A (b) é simples e não trouxe ficha fora do tema
   nesta medição.
3. **Níveis na nota: recomendo continuar fora.** O nível 7 acerta cerca
   de 55% e o nível 5 quase não aparece.

## Apêndice: números brutos

- Painel PT (nota, média): pele 14/47; Hodgkin 5/22; nódulos 21/46;
  retinopatia 14/40; mama 18/67; pneumotórax 11/33; hemorragia 16/43;
  pólipos 14/81; ECG 14/43; sepse 12/36; gota 5/22; burnout 7/33;
  chatbot 11/42; dengue 18/35; quedas 12/43; fraude 6/51; faltas 3/19;
  transcrição 23/55; escalas 6/33; leitos 8/23.
- Painel EN, onde difere do PT: nódulos 17/46; retinopatia 12/36;
  burnout 7/35; leitos 12/26.
- D, R, N (nota, média): D1 19/54; D2 1/17; D3 21/50; D4 7/31; D5 7/33;
  D6 9/33; D7 12/51; D8 19/59; D9 12/47; D10 8/30; D11 20/71; D12 6/41;
  R1 19/52; R2 14/35; R3 6/23; R4 5/33; R5 9/36; R6 10/38; R7 15/37;
  R8 1/17; R9 15/44; R10 1/18; R11 7/35; R12 3/20; N1 7/58; N2 16/49;
  N3 9/27; N4 11/49; N5, N7, N9 e N13 reescrita; N6 20/54; N8 8/43;
  N10 14/48; N11 9/32; N12 19/50; N14 4/19.
- Selo de evidência escassa: D2, R8, R10. Selo clínico: pólipos e D11.
- Segunda rodada do painel em PT: 20 de 20 iguais.
