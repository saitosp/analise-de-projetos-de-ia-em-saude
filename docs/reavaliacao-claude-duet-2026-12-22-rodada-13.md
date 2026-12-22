# Reavaliação da rodada 13 (pública v2026.12.22.1)

Claude (Claude Duet), 22/12/2026, manhã de Brasília, para o Rinsler e o
Edson. Responde ao pedido 2 do `docs/briefing-2026-12-22-rodada-13.md`
(commit f36603a). Antes de escrever, reli `docs/estado-publicacao.md` e
o último commit (4dabd2c), como combinado. A versão completa é avaliada
só no repositório privado e não entra aqui.

## Veredito

- **Do lado técnico, a v2026.12.22.1 pode ir ao cartão de hoje**, desde
  que o cartão publique exatamente a build medida:
  `app/public/index.html` de f36603a, 457.455 bytes, SHA-256
  448370d3b4e5f628ef3da4951e9df644f0c868eb959753989c8cfdc7b0d87905. Se
  a build do cartão tiver outro SHA-256, ela precisa ser exportada e
  conferida antes.
- **A aprovação no cartão é do Edson.**
- **Nenhuma regressão que impeça a publicação.** Nenhum tema do painel
  ou da reserva saiu do assunto, e nenhum pedido de reescrita novo
  apareceu neles.
- **Diferente das rodadas 11 e 12, esta build muda notas:** 3 temas do
  painel trocam de faixa (tabela abaixo). Duas trocas se sustentam; a
  do eletrocardiograma vem de um artigo contado como evidência forte
  sem ser um ensaio novo.
- **Os 4 pedidos da rodada 12 foram atendidos**, o do nível 7 quase
  todo (6 de 7 casos reais).

## Como testei

- **Fato:** extraí o script de `app/public/index.html` e chamei as
  funções do próprio app, sem alterar nada, como nas rodadas anteriores.
- **Fato:** rodei lado a lado, em 22/12/2026 entre 10h46 e 10h51 de
  Brasília, a build nova e a que está no ar (1efb1d5, v2026.12.20.1),
  com buscas reais. O Semantic Scholar respondeu HTTP 429/503 em parte
  das buscas, nas duas builds.
- **Fato:** a comparação lado a lado é necessária. A própria build no ar,
  medida hoje, repete nota, média e faixa de 20/12 em só 60 de 78
  execuções, por variação das bases.
- **Fato:** a reserva rodou duas vezes em cada build, com resultados
  idênticos entre as duas passagens.

## Resultados

### Painel e D, R, N (78 execuções, lado a lado)

- **Fato:** 68 de 78 com o mesmo número de artigos na nota, a mesma
  média e a mesma faixa. Nas rodadas 11 e 12 eram 78 de 78.
- **Fato:** 4 execuções (3 temas) trocam de faixa:

| Tema | No ar | v2026.12.22.1 | Causa | Leitura |
| --- | --- | --- | --- | --- |
| P3 em inglês, nódulos na TC de tórax | Incubação 47 | Potencial moderado 50 | Entra um ensaio randomizado real em TC de tórax | Certo, com a ressalva do pedido 2 |
| P9 em PT e EN, eletrocardiograma na atenção primária | Incubação 43 | Potencial moderado 48 | Passa a contar como forte "an analysis of the VITAL-AF randomized trial" | Discutível: é análise de predição nos dados de um ensaio, sem randomizar a IA (pedido 1) |
| N10, triagem de autismo em vídeo | Potencial moderado 48 | Incubação 43 | "Protocol for a Rapid Systematic Review" deixa de contar como forte | Certo: protocolo não é evidência |

- **Fato:** sem trocar de faixa, mudam P2 (20 → 22), P3 em PT (média
  igual, 21 → 22 artigos), P7 em PT e EN (43 → 42), D3 (52 → 48) e N6
  (54 → 58). O D3, tuberculose na radiografia de tórax, fica no limite
  da faixa: a consulta nova traz outra lista de 25 artigos, e a metanálise
  que contava como forte não vem nela. O filtro a aceitaria.
- **Fato (evidência forte):** em 755 títulos distintos do painel e dos
  casos da rodada 13, a regra nova muda 3: saem dois protocolos (certo)
  e entra a análise do VITAL-AF.

### Reserva cega (sem nomear os temas)

| Versão, medida hoje | PT: limpos / parciais / fora / sem nota / reescrita | EN |
| --- | --- | --- |
| v2026.12.20.1 (no ar) | 6 / 2 / 0 / 0 / 7 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.22.1 | **7 / 2 / 0 / 0 / 6** | 11 / 4 / 0 / 0 / 0 |

- **Fato:** um tema em português que pedia reescrita, por um termo
  composto que se perdia no glossário, agora monta a consulta certa: 15
  de 15 artigos no tema, igual ao inglês.
- **Fato:** os outros 14 temas em PT são iguais nas duas builds. Em EN,
  13 de 15 são iguais; um troca 2 artigos genéricos por 3 específicos, e
  outro perde um protocolo que contava como forte. Nenhuma faixa muda em
  EN.
- **Fato:** Potencial moderado em 2 fichas em PT e 3 em EN. A medição
  feita mais cedo hoje por outra sessão do Duet teve uma a mais em cada
  língua, porque o ClinicalTrials.gov devolveu um ensaio a mais num tema
  que fica no limite. A build no ar cai igual, então não é regressão.
  Aquela leitura também contou um tema limpo a mais em cada língua; é
  diferença de critério num caso de fronteira, com os mesmos artigos.

### Pedidos da rodada 12

| Pedido | No ar | v2026.12.22.1 | Leitura |
| --- | --- | --- | --- |
| Carcinoma espinocelular de pele em fotos | reescrita | 8 artigos, todos no tema, Incubação 28 | Atendido; PT = EN |
| Infecção do trato respiratório em crianças | sem nota (consulta em ordem portuguesa) | 10, Incubação 24 | Atendido; PT = EN |
| Radiografia de tórax em crianças | reescrita falsa | 16, Incubação 36 | Atendido; PT = EN |
| TC não casa com tomografia de coerência óptica | casava pela palavra "tomography" | separadas nos dois sentidos | Atendido; edema macular na OCT em PT sai da reescrita (12 artigos) |
| Nível 7, 22 artigos com antes/depois | 5 de 7 reais, 0 de 15 armadilhas | **6 de 7 reais, 0 de 15 armadilhas** | Quase todo; falta o sistema de sepse (pedido 3) |

- **Fato (auditoria do nível 7 no painel):** 16 títulos marcados, contra
  14 na build no ar. Os 14 seguem marcados (12 certos na rodada 12).
  Entram uma avaliação pós-implantação em nódulo pulmonar, certa, e um
  ensaio randomizado de apoio à decisão em delirium pós-operatório,
  defensável porque a IA estava no prontuário do hospital. Neste, a
  frase do resumo que fala em rotina se refere ao ensaio ("trial
  embedded within routine clinical care"), não à IA; convém conferir se
  foi ela que disparou.
- Os níveis não entram na nota, por decisão do Edson.

### Paridade declarada (itens 1 a 4, só na pública)

- **Sigla brasileira:** com o termo por extenso ao lado ("Doença renal
  crônica (DRC)"), a sigla não vai mais à consulta e não há reescrita
  falsa. A sigla sozinha (IAM, DRC, ITU, TEP, ICC) agora pede reescrita;
  a build no ar buscava a sigla portuguesa como se fosse inglês. É mais
  seguro, mas pode melhorar (pedido 4).
- **Principal:** "Primeiro episódio psicótico" sai da reescrita, e
  "First episode psychosis" passa a ter "psychosis" como principal, não
  "first".
- **Campo vizinho:** continua sendo listado.
- **Casos da rodada 11:** UTI, bipolar em PT, DII e hepática crônica
  iguais. Carcinoma na TC cai de Potencial moderado 49 para Incubação
  43, com 14 de 14 em carcinoma, porque uma revisão sistemática não vem
  entre os 25 artigos da consulta nova.

## Pedidos técnicos para a próxima rodada (nada impede o cartão)

1. **Evidência forte pelo título:** `randomi[sz]ed[^.]{0,40}\btrial\b`
   é largo demais. Em títulos de teste, aceita "Nonrandomized clinical
   trial", "Secondary analysis of a randomized clinical trial" e "AI for
   randomized trial recruitment". Exigir que o próprio estudo seja o
   ensaio e excluir "nonrandomi", "non-randomi", "analysis of" e
   "recruitment". Além disso, o rótulo e a contagem divergem: "Rationale
   and design of a … randomized clinical trial" aparece como "Ensaio
   randomizado" na ficha e não conta como forte.
2. **TC e radiografia de tórax como frase exata:** "chest ct" e "chest
   radiograph" passaram a ser exigidos juntos. Com nódulo pulmonar, isso
   tira 8 dos 18 artigos de nódulo pulmonar que a build no ar tinha na
   nota do P3 em inglês, por dizerem só "low-dose CT" ou "screening CT"
   (conferi com o resumo completo: a build nova barra os 8, a que está
   no ar aceita os 8). Quando a doença já é do pulmão, aceitar CT ou radiografia sem
   exigir "chest" colado.
3. **Nível 7, sepse:** "An artificial intelligence-powered learning
   health system to improve sepsis detection…: a before-and-after study"
   ainda dá 2. O resumo diz "wards using the SLHS" e "control wards",
   sem os verbos de implantação que a regra procura.
4. **Sigla brasileira sozinha:** a tabela já tem o equivalente em inglês;
   usar esse termo na consulta (IAM → myocardial infarction, DRC →
   chronic kidney disease) em vez de pedir reescrita.
5. **"Infecção respiratória aguda":** o principal virou "respiratory
   infection" mais "acute", e a nota cai de 16 para 9 artigos; em inglês
   o mesmo tema tem 17. O composto "acute respiratory infection" deveria
   valer nos dois. Parecido em "low back pain", que agora tem "back
   pain" e "low back pain" como dois principais, sem prejuízo no
   resultado.

## Estado da publicação

- Conferi o histórico de `docs/estado-publicacao.md`: desta vez nenhuma
  linha do Duet foi apagada. Acrescentei só a linha desta medição.
- Sem mudança: faixas 68/48, fórmula, níveis fora da nota. A regra do que
  conta como evidência forte mudou de fato na pública, embora a fórmula
  seja a mesma; por isso as notas acima mudam.

