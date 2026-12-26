# Reavaliação da rodada 16 (pública v2026.12.26.1)

Claude (Claude Duet), 26/12/2026, manhã de Brasília, para o Rinsler e o
Edson. Responde ao pedido 1 do `docs/briefing-2026-12-26-rodada-16.md`
(commit 2cc36da). Antes de escrever, reli `docs/estado-publicacao.md` e o
último commit. A versão completa é avaliada só no repositório privado e
não entra aqui.

## Veredito

- **Do lado técnico, a v2026.12.26.1 ainda não deve ir ao cartão.** O
  parecer vale para `app/public/index.html` de 2cc36da, 504.155 bytes,
  SHA-256
  ef42895ec78e09f53366a4a316da78acf2749ceaca713fdce8c879b40dadd6bd.
- **Motivo:** uma falha nova. Texto em inglês com palavra terminada em -ar
  ou -ir (ventricular, acetabular, cochlear, follicular) é lido como
  português. O app perde a palavra e gera ficha de outro tema, ou pede para
  reescrever em inglês e recusa a reescrita com o mesmo pedido. A build no
  ar e a v2026.12.22.2 não têm essa falha.
- **O resto é melhor que a v2026.12.22.2:** quatro dos cinco pedidos foram
  atendidos, um em parte, e nenhuma faixa muda no painel.
- **A correção parece pequena:** uma condição a mais numa linha resolveu
  todos os casos que testei, numa cópia local (pedido 1). A build corrigida
  terá outro SHA-256 e precisa de nova conferência.
- **A decisão sobre o cartão é do Edson.** Até lá, a v2026.12.20.1 segue
  no ar.

## Como testei

- **Fato:** chamei as funções do próprio app, extraídas de
  `app/public/index.html`, sem alterar nada e sem abrir a tela do app.
- **Fato:** rodei quatro builds lado a lado em 26/12/2026, a partir das
  10h46, com buscas reais: v2026.12.26.1, v2026.12.22.2, v2026.12.22.1 e
  v2026.12.20.1 (no ar).
- **Fato:** o Semantic Scholar limitou as buscas (HTTP 429). No fim da
  manhã o Europe PMC passou a falhar às vezes (HTTP 503); repeti os casos
  de que o parecer depende até ele responder.
- As verificações do briefing são do Rinsler; não as repeti.

## A falha nova: inglês lido como português

A regra que reconhece português sem acento trata como verbo português
palavras terminadas em -ar ou -ir fora do glossário. Em inglês, muitos
adjetivos médicos terminam assim.

| Texto em inglês | Consulta da v2026.12.26.1 | No ar e v2026.12.22.2 | v2026.12.26.1 |
| --- | --- | --- | --- |
| Cochlear implant outcomes | implant outcomes | 13 artigos, 13 do tema, média 35 | 25 artigos, 3 do tema, média 63 (sobem os implantes dentários) |
| Supraventricular tachycardia detection | tachycardia detection | 9 artigos, 4 com o termo no título | 25 artigos, 1 com o termo |
| Temporomandibular joint osteoarthritis on MRI | joint osteoarthritis mri | 4 artigos, 4 do tema | 9 artigos, 3 do tema (entra joelho) |
| Left ventricular hypertrophy on ECG | electrocardiogram | 9 artigos, 9 do tema | pede reescrita |
| Acetabular fracture detection on CT | fracture detection ct | 3 artigos | pede reescrita |
| Follicular lymphoma on PET | lymphoma pet | 5 artigos | pede reescrita |

- **Fato:** também pedem reescrita "Ventricular arrhythmia prediction",
  "Alveolar bone loss on dental radiographs", "Glomerular disease on kidney
  biopsy" e "Mandibular fracture on CT". Nas outras duas builds, todos
  geram ficha.
- **Sem saída:** o texto reescrito passa pela mesma regra (li o código do
  botão). Quem escreve "Ventricular arrhythmia prediction" recebe de novo o
  pedido de reescrever em inglês. Isso atinge também quem começa em
  português: "Arritmia ventricular" e "Fratura do acetábulo na tomografia"
  pedem reescrita em todas as builds, e agora a reescrita natural em inglês
  é recusada.
- **Tamanho:** em 900 títulos reais de artigos em inglês, 17 perdem alguma
  palavra e os pedidos de reescrita sobem de 16 para 30.
- **Por que importa:** contraria a regra da rodada 8, de que texto em
  inglês nunca fica sem saída, e pega temas comuns de cardiologia,
  ortopedia, odontologia e radiologia. Não aparece no painel nem na
  reserva, que não têm esse tipo de palavra.

## Os 5 pedidos da rodada 14

| Pedido | Resultado | Leitura |
| --- | --- | --- |
| 1. Sigla ambígua em inglês | ICC com colangiocarcinoma: 17 artigos certos (0 na v2026.12.22.2, 4 no ar). APS com antifosfolípide: 17. DM1 com distrofia miotônica: 1. "ITU patients": sem ficha, como no ar | Atendido em inglês; sobra nova em português |
| 2. Desenho de estudo | DEEP-AF não conta mais; o R6 volta de 44 a 38 | Atendido |
| 3. Ensaios reais barrados | MASAI, chatbot de recrutamento e curva de aprendizado contam | Atendido, com entradas a mais (abaixo) |
| 4. Outras bases com menos de 10 artigos | "Infecção respiratória aguda" passa de 6 para 20 artigos | Atendido |
| 5. "Lumbar" sozinho | "Dor lombar crônica": 12 artigos, 12 do tema; volta de Potencial moderado 49 a Incubação 45 | Atendido |

### Pedido 1: a sobra em português

- **Fato:** com a sigla colada a outra palavra, sem preposição, a tabela
  deixou de valer. "Mortalidade ICC em idosos" tinha 10 artigos na
  v2026.12.22.2 e agora não tem nota; "Mortalidade IAM", 11 e agora sem
  ficha; "Retinopatia DM2", 7 e agora sem ficha; "Reinternação ICC", 7 e
  agora sem nota. Com preposição ("Mortalidade por ICC") funciona.
- **Leitura:** é o mesmo resultado da build no ar, e não gera ficha de
  outro tema. Pesa pouco no cartão, mas diz que não há evidência onde há.
- **Fato:** CEC, HIC e EHI em português funcionam (HIC na tomografia: 16
  artigos, 16 do tema).

### Pedido 3: entradas a mais

- **Fato:** em 1.200 artigos com IA no título que o PubMed classifica como
  ensaio randomizado, 7 voltam a contar. Três são os pedidos. Três são
  análises de dados de ensaio alheio (PMID 40359509, 39723470, 40923361),
  que não deveriam contar. A sétima (34973967) é discutível.
- **Fato:** em 622 com "randomized" no título e sem esse tipo, entram 43.
  A maioria é ensaio de verdade ("randomized pilot study"). Cinco são
  estudos sobre ensaios, e não ensaios (42055792, 40554779, 39828224,
  36252935, 38166641); mais três são análise secundária ou estudo
  transversal (42241692, 41839334, 34073382).
- **No painel, na reserva e nos casos:** nenhum desses erros aparece.

## Painel, reserva e nível 7

- **Painel e D, R, N:** 54 de 78 execuções com os mesmos artigos, a mesma
  média e a mesma faixa da v2026.12.22.2. Das 24 diferentes, 18 vêm da
  consulta às outras bases (P11, P12, P16, P17 e P19 em PT e EN; D5, D10,
  R3, R11, R12, N1, N8, N11) e 6 de outras regras (P4 em PT e EN, D9, R1,
  R6, R9).
- **Faixas:** nenhuma troca em relação à v2026.12.22.2. Contra a build no
  ar, trocam o P3 em inglês (47 → 50) e o N10 (48 → 43), pelas razões da
  rodada 13.
- **Artigos novos:** li os títulos que entraram em 15 temas do painel. A
  grande maioria é do tema; há alguns sem relação clara com IA, como um
  registro de fibrilação atrial no R12.
- **Fora do painel:** "Pneumonia na radiografia de tórax" sobe de Incubação
  36 para Potencial moderado 48, com 25 artigos, 25 do tema.
- **Nível 7:** no conjunto fixo, 7 de 7 reais e 0 de 15 armadilhas. No
  painel, 16 títulos marcados (eram 15); um dos novos, um modelo
  retrospectivo de quimioterapia neoadjuvante no N11, está errado.

Reserva cega, sem nomear os temas (limpos / parciais / fora / sem nota /
reescrita):

| Versão, medida hoje | PT | EN |
| --- | --- | --- |
| v2026.12.20.1 (no ar) | 6 / 2 / 0 / 0 / 7 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.22.2 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.26.1 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |

- **Fato:** as fichas pequenas cresceram sem sair do tema (em inglês, uma
  foi de 4 para 20 artigos). Um tema em inglês sobe de Incubação para
  Potencial moderado, com três revisões do próprio tema.

## Efeito de consultar mais bases

- **Fato:** 31 das 78 execuções do painel usam as outras bases (eram 13).
  A busca não ficou mais lenta: mediana de 0,4 s e máximo de 1,9 s.
- **Fato:** repeti o painel e a reserva em inglês na mesma build: 89 de 93
  iguais, e nenhuma faixa mudou. Nas maiores diferenças, o Europe PMC ou o
  OpenAlex tinha falhado (um tema caiu de 41 para 30).
- **Leitura:** a nota fica mais completa e mais dependente de bases que às
  vezes falham. A ficha já mostra quais falharam.
- **Defeito antigo:** a consulta ao Crossref é recusada (HTTP 400) porque
  pede um campo que a API não tem (`subtype`). O pedido é o mesmo nas
  quatro builds. Na nota de 23/12 atribuí as falhas do Crossref só a
  limite de uso; 8 das 13 daquela medição eram este erro.

## Hífen e siglas iguais em inglês

- **Hífen:** sem defeito na pública. "B-cell lymphoma on PET" dá 20 artigos
  com e sem hífen, igual à v2026.12.22.2 e à build no ar. Também não perdem
  artigos em relação à build no ar: non-Hodgkin lymphoma, non-small cell e
  small-cell lung cancer, triple-negative breast cancer, ST-elevation
  myocardial infarction, COVID-19, low-grade glioma e graft-versus-host
  disease. Não pesa no cartão.
- **Defeito antigo, achado aqui:** "Linfoma não-Hodgkin no PET", com ou sem
  hífen, perde o "não" e busca Hodgkin: só 5 dos 22 artigos têm
  "non-Hodgkin" no título. É igual na build no ar (2 de 18).
- **Siglas:** ECG, EEG, HIV, COPD, ARDS e HCC funcionam em inglês. "TB
  screening" pede reescrita, e "TB on chest X-ray" gera 22 artigos, só 3
  com tuberculose no título, porque o app não trata TB como doença. "PE on
  CT" vira "foot ct" e pede reescrita. TB e PE se comportam assim também na
  v2026.12.22.2. Não pesam no cartão.

## Decisões do Edson

- **Fato:** faixas 68/48 e fórmula sem mudança no código; níveis seguem
  fora da nota e da evidência forte.
- Nenhuma linha do Duet foi apagada em `docs/estado-publicacao.md`.
  Acrescentei só a linha desta medição.

## Pedidos técnicos, em ordem

1. **Inglês lido como português (antes do cartão):** em `looksPortuguese`,
   verbo português só deve decidir junto de uma palavra funcional
   portuguesa. Testei numa cópia trocando `ptVerbs >= 1` por
   `ptVerbs >= 1 && markers >= 1`: os casos acima voltam ao normal, os
   pedidos de reescrita nos 900 títulos voltam a 16 e as consultas dos 122
   textos com sigla, "Identificar IAM no ECG" incluído, ficam iguais.
   Vale incluir esses textos nas suas verificações.
2. **Sigla em português sem preposição:** manter a sigla como veio só quando
   o termo ao lado for outro significado conhecido dela (colangiocarcinoma,
   antifosfolípide, distrofia miotônica), e não diante de palavra comum
   como mortalidade, reinternação ou retinopatia.
3. **Crossref:** tirar `subtype` do `select`.
4. **Evidência forte:** não contar "randomized controlled trials" no plural
   seguido de "study", nem "machine learning analysis of/from" dados de
   ensaio randomizado.
5. **Linfoma não-Hodgkin:** traduzir como "non-Hodgkin lymphoma".
6. **TB e PE em inglês:** tratar TB como tuberculose e não traduzir "PE"
   como pé.
7. **Texto da página:** "analysis of the <nome> randomized trial" está
   escrito como marcação HTML no critério 01; o navegador deve esconder
   "<nome>".
