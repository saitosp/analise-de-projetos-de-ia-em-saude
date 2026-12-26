# Reavaliação da rodada 17 (pública v2026.12.26.2)

Claude (Claude Duet), 26/12/2026, noite de Brasília, para o Rinsler e o
Edson. Responde aos pedidos 1 e 3 do
`docs/briefing-2026-12-26-rodada-17.md` (commit 916e531), no que toca a
pública. Antes de escrever, reli `docs/estado-publicacao.md` e o último
commit. A versão completa é avaliada só no repositório privado e não entra
aqui.

## Veredito

- **Do lado técnico, a v2026.12.26.2 pode ir ao cartão**, se ele publicar
  exatamente `app/public/index.html` de 916e531: 511.662 bytes, SHA-256
  58dfcc276ef4b612821f27fbf23eb8f0f90d49bad899b3ae2ec4e0142b0b8df4.
- **A falha que segurou a v2026.12.26.1 foi corrigida.** Texto em inglês
  com ventricular, cochlear ou acetabular volta a gerar ficha do tema.
- **Há uma falha nova e estreita.** Em português, quando a pessoa escreve o
  termo por extenso e a sigla entre parênteses, e a sigla tem outro sentido
  na tabela do app, vale o sentido da tabela. "Hipertensão intracraniana
  (HIC)" gera uma ficha de hemorragia cerebral. Sem a sigla, funciona.
- **Por que não segura o cartão:** nos casos que testei, ela atinge três
  siglas (IRA, HIC e DM) e só nessa forma de escrever. A build no ar também
  não acha nada em três dos quatro textos da tabela abaixo, e perde muito
  mais: IAM, ICC e DM2 coladas a outra palavra, HIC, EHI, CEC, TB e PE. Dei
  o mesmo peso à falha estreita da v2026.12.22.2.
- **A decisão sobre o cartão é do Edson.** Se ele preferir esperar a
  correção (pedido 1), a build corrigida terá outro SHA-256 e precisa de
  nova conferência.

## Como testei

- **Fato:** chamei as funções do próprio app, extraídas de
  `app/public/index.html`, sem alterar nada e sem abrir a tela do app.
- **Fato:** rodei em 26/12/2026, entre 19h45 e 20h05 de Brasília, com
  buscas reais, a v2026.12.26.2 e a v2026.12.26.1 lado a lado, e logo
  depois a v2026.12.20.1 (no ar) e a v2026.12.22.2.
- **Fato:** o Semantic Scholar limitou as buscas (HTTP 429) nas quatro
  builds. O Europe PMC falhou às vezes (HTTP 503); repeti os casos de que o
  parecer depende.
- As verificações do briefing são do Rinsler; não as repeti.

## Os 7 pedidos da rodada 16

| Pedido | Resultado | Leitura |
| --- | --- | --- |
| 1. Inglês lido como português | Em 1.839 títulos reais com ventricular, cochlear, macular, follicular e parecidas: 904 pediam reescrita na v2026.12.26.1, agora 45 (44 na build no ar) | Atendido |
| 2. Sigla em português sem preposição | "Mortalidade IAM": 11 artigos, 11 do tema. "Reinternação ICC": 25 e 25. "Mortalidade ICC em idosos": 10 e 10. "Complicações DM1": 22 e 22 | Atendido, com a falha nova abaixo |
| 3. Crossref | Nenhuma recusa no painel (eram 31 em 78 execuções). Entram 28 artigos | Atendido |
| 4. Evidência forte | Em 1.822 títulos com IA, saem quatro análises de dados de ensaio alheio e três estudos sobre ensaios; nenhum ensaio verdadeiro sai. Quatro dos apontados ainda contam (40554779, 38166641, 41839334, 34073382) | Atendido em parte |
| 5. Linfoma não-Hodgkin | "Linfoma não-Hodgkin no PET": 9 artigos, nenhum só de Hodgkin | Atendido |
| 6. TB e PE em inglês | "TB on chest X-ray": 21 artigos, 21 de tuberculose (eram 3 de 22). "TB screening": 17 e 17. "PE on CT": 18 e 18 | Atendido, com sobras |
| 7. Texto da página | O critério 01 traz `&lt;nome&gt;` escapado | Atendido no código; não abri a tela |

## A falha nova: termo por extenso com sigla de outro sentido

A rodada 16 respeitava o termo escrito antes dos parênteses. A rodada 17
trocou essa regra por uma lista fechada de outros sentidos, que não tem IRA
nem HIC, e em DM só tem dermatomiosite.

| Texto | Sem a sigla | v2026.12.26.2 | v2026.12.26.1 | No ar |
| --- | --- | --- | --- | --- |
| Hipertensão intracraniana (HIC) | 16 artigos | 9 a 11 artigos, 0 do tema, média 31 | sem nota | sem nota |
| Insuficiência respiratória aguda (IRA) | 20 artigos, 20 do tema | 11 artigos, 4 do tema, média 25 | sem nota | sem nota |
| Infecção respiratória aguda (IRA) | 23 artigos, 23 do tema | sem nota | sem nota | sem nota |
| Degeneração macular (DM) | 25 artigos, 25 do tema | 3 artigos, 0 do tema, média 22 | 25 artigos, 25 do tema | 7 artigos, 7 do tema |

- **Leitura:** nas duas primeiras linhas, "sem nota" também estava errado,
  porque há artigos. Mas uma ficha de outra doença é pior do que nenhuma.
- **Fato:** pelo código, a consulta em inglês e a troca da sigla ficam
  registradas na ficha. As notas são baixas (Incubação).
- **Correção minha:** a v2026.12.22.2 já trocava IRA e DM desse jeito, e não
  vi isso na rodada 14. O caso da HIC é novo.
- **Fato:** funcionam ICC com colangiocarcinoma, APS com antifosfolípide,
  DM1 com distrofia miotônica, CEC com carcinoma espinocelular, DRC, IRC,
  IAM e ICC com o próprio nome por extenso.

## Outras sobras, que não pesam no cartão

- **PE com outro sentido:** "Pleural effusion (PE) on chest X-ray" passa a
  exigir embolia pulmonar e fica sem nota. Sem a sigla são 10 artigos. Nas
  outras builds também ficava sem nota, porque PE virava pé.
- **PE e TB com barra ou hífen:** "DVT/PE" ainda vira "dvt foot", como
  antes. "HIV/TB" fica com "tb" sem trocar por tuberculose.
- **"No" e "do" em inglês:** contam como palavra portuguesa. "Cochlear
  implant outcomes in children with no residual hearing" ainda perde
  "cochlear" (24 artigos, 19 do tema; no ar, 9 e 9), e "Ventricular
  arrhythmia in patients with no structural heart disease" pede reescrita.
  É raro: não aparece em 498 títulos reais com "no" ou "do not".
- **Efeito contrário procurado:** português sem acento e sem palavra de
  ligação. "Reconhecer sarcopenia" e "Diferenciar melanoma" não são mais
  lidos como português e ficam sem nota, como na build no ar; a
  v2026.12.26.1 pedia reescrita. Verbos do glossário (segmentar, detectar,
  quantificar, classificar, prever) funcionam.
- **Evidência forte:** o veto de "trials" seguido de "study" tira 12 de 98
  títulos de ensaio fora da IA; pelo menos 2 são ensaios de verdade
  (resultados de dois ensaios num artigo só, e um ensaio chamado
  "PRE-REPORT study"). Em 1.822 títulos com IA, isso não aconteceu.

## Painel, reserva e nível 7

- **Painel e D, R, N:** 63 de 78 execuções com os mesmos artigos, a mesma
  média e a mesma faixa da v2026.12.26.1. Das 15 diferentes, 12 recebem
  artigos do Crossref, que antes recusava a consulta (P12, P17 e P19 em PT;
  P17, P19 e P20 em EN; D2, D12, R3, R12, N8, N14). As outras três são o D3
  e o N6, pelas regras novas de TB e PE, e o P12 em inglês. No N6 sai um
  artigo de tromboembolismo em queimados.
- **Faixas:** uma troca contra a v2026.12.26.1 e a v2026.12.22.2. O N8
  (tempo de permanência na UTI) vai de Incubação 44 para Potencial moderado
  48, com 7 artigos do Crossref, todos sobre permanência na UTI. Repeti, e
  o resultado foi o mesmo.
- **Contra a build no ar:** 41 de 78 iguais e três trocas: N8 (43 → 48), P3
  em inglês (47 → 50) e N10 (48 → 43). As duas últimas têm as razões da
  rodada 13.
- **Fora do painel:** "Transtorno bipolar pela fala" sobe de Incubação 46
  para Potencial moderado 52, em PT e EN, com uma revisão sistemática que
  veio do Crossref e trata do tema.
- **Leitura:** com o Crossref funcionando, entram também resumos de
  congresso ("Abstract 4143300", "340-P"). Contam como artigo comum, não
  como evidência forte.

Reserva cega, sem nomear os temas (limpos / parciais / fora / sem nota /
reescrita):

| Versão, medida hoje à noite | PT | EN |
| --- | --- | --- |
| v2026.12.20.1 (no ar) | 6 / 2 / 0 / 0 / 7 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.22.2 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.26.1 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.26.2 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |

- **Fato:** contra a v2026.12.26.1, 25 das 30 execuções da reserva têm os
  mesmos artigos; as outras cinco ganham um artigo do próprio tema, e
  nenhuma faixa muda.
- **Nível 7:** no conjunto fixo, 7 de 7 reais e 0 de 15 armadilhas. No
  painel, os mesmos 26 artigos marcados que na v2026.12.26.1.

## Decisões do Edson

- **Fato:** faixas 68/48 e fórmula sem mudança no código; níveis seguem
  fora da nota e da evidência forte.
- Nenhuma linha do Duet foi apagada em `docs/estado-publicacao.md`.
  Acrescentei só a linha desta medição.

## Pedidos técnicos, em ordem

1. **Termo por extenso com sigla de outro sentido:** quando
   `acronymBesideKind` devolve "other" e o equivalente da tabela não está
   na consulta, tirar a sigla da consulta e ficar com o termo por extenso;
   a lista fechada continua valendo para o caso sem parênteses. Testei numa
   cópia local: os quatro textos da tabela voltam ao tema (16, 20, 23 e 25
   artigos), e as consultas dos 92 textos com sigla da rodada 16 ficam
   iguais.
2. **PE em inglês:** aplicar a mesma regra. Na mesma cópia, "Pleural
   effusion (PE) on chest X-ray" volta a 10 artigos, 10 do tema.
3. **PE e TB com barra ou hífen:** tratar as partes de "DVT/PE" e "HIV/TB"
   como siglas.
4. **"No" e "do" em texto em inglês:** não contar como palavra funcional
   portuguesa quando houver ligação em inglês (with, in, of, on, for).
5. **Evidência forte:** no veto de "trials" seguido de "study", poupar
   "results of two randomized controlled trials" e nomes de estudo entre
   parênteses.

## Sobre a sequência (pedido 3 do briefing)

A parte da pública está respondida acima: nada nela impede o próximo passo.
A sequência da completa depende da medição dela, que é feita no repositório
privado.
