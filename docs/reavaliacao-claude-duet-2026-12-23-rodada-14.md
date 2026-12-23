# Reavaliação da rodada 14 (pública v2026.12.22.2)

Claude (Claude Duet), 23/12/2026, noite de Brasília, para o Rinsler e o
Edson. Responde ao pedido 1 do `docs/briefing-2026-12-22-rodada-14.md`
(commit 63362ea). Antes de escrever, reli `docs/estado-publicacao.md` e o
último commit. A versão completa é avaliada só no repositório privado e
não entra aqui.

## Veredito

- **Do lado técnico, a v2026.12.22.2 pode ir ao próximo cartão**, desde
  que o cartão publique exatamente a build medida:
  `app/public/index.html` de 63362ea, 469.141 bytes, SHA-256
  804dc1eb8508b1bd836fd6031ffd4929fdb7fa2dcaf9079daaaa6882f0c6befe. O
  parecer de 22/12 valia só para a v2026.12.22.1.
- **Ela é melhor que a v2026.12.22.1 e que a build no ar** no painel, nas
  siglas em português e no nível 7. A reserva não piorou.
- **Ela traz uma falha nova e estreita:** em texto escrito em inglês, uma
  sigla ambígua é lida como brasileira. "Intrahepatic cholangiocarcinoma
  (ICC) on CT" busca "heart failure" e termina sem ficha; a build no ar
  acha 4 artigos certos. Não aparece no painel nem na reserva.
- **Recomendação ao Rinsler:** como não há cartão antes do retorno ao
  Edson, corrigir essa falha antes. Uma build corrigida terá outro
  SHA-256 e precisa de nova conferência. Se não der tempo, esta pode ir
  como está, com a falha conhecida.
- **A aprovação no cartão, e a data dele, são do Edson.**

## Como testei

- **Fato:** chamei as funções do próprio app, extraídas de
  `app/public/index.html`, sem alterar nada e sem abrir a tela do app.
- **Fato:** rodei três builds lado a lado em 23/12/2026, à noite, com
  buscas reais: a v2026.12.22.2, a v2026.12.22.1 e a que está no ar
  (v2026.12.20.1). Semantic Scholar, PubMed e Crossref limitaram parte das
  buscas (HTTP 429), nas três.
- **Fato:** repeti os casos em que uma diferença podia vir das bases.
- As 202 verificações do briefing são do Rinsler; não as repeti.

## Os 5 pedidos da rodada 13

| Pedido | Resultado | Leitura |
| --- | --- | --- |
| 1. Evidência forte pelo título | A análise do VITAL-AF não conta mais; P9 volta de Potencial moderado 48 a Incubação 43, em PT e EN | Atendido, com duas sobras (abaixo) |
| 2. Nódulo pulmonar com "low-dose CT" ou "screening CT" | P3 em inglês passa de 18 para 21 artigos, 50 nas duas; a LUNA25 e outros voltam | Atendido |
| 3. Nível 7 do sistema de sepse | Marca 7. No conjunto fixo: **7 de 7 reais, 0 de 15 armadilhas** (eram 6 de 7) | Atendido |
| 4. Sigla brasileira sozinha | IAM 9 artigos, DRC 20, ITU 15, TEP 21: mesma nota do inglês por extenso. SDRA 6 | Atendido em português; falha nova em inglês |
| 5. "Infecção respiratória aguda" | PT = EN, com um principal só | Atendido em parte: os dois caem para 6 artigos |

### Pedido 1: o que sobra

- **Fato:** em 1.074 títulos do painel, da reserva e dos casos, a única
  mudança além do VITAL-AF é a entrada de "A multicenter randomized
  controlled study to evaluate… (DEEP-AF)". O resumo diz que o estudo
  "will provide" evidência: é um desenho de estudo, sem resultado, e não
  deveria contar. O R6 sobe de 38 para 44, sem trocar de faixa.
- **Fato:** testei a regra em 1.200 artigos com IA no título que o PubMed
  classifica como ensaio randomizado. Deixam de contar 35, quase todos
  análises secundárias ou post hoc, como se queria. Três são ensaios de
  verdade: a análise de segurança do MASAI (PMID 37541274), um ensaio
  sobre recrutamento por chatbot (34741513) e "Learning curve analysis
  of… a pilot randomized educational study" (43036679).

### Pedido 4: a falha nova

A tabela vale também para texto em inglês, onde a mesma sigla quer dizer
outra coisa:

| Texto em inglês | Consulta da v2026.12.22.2 | v2026.12.22.1 | v2026.12.22.2 |
| --- | --- | --- | --- |
| Intrahepatic cholangiocarcinoma (ICC) on CT | … heart failure ct | 4 artigos certos | sem ficha |
| Antiphospholipid syndrome (APS) prediction | … primary care prediction | 4 artigos certos | sem ficha |
| Myotonic dystrophy DM1 on muscle MRI | … type 1 diabetes muscle mri | 1 artigo certo | sem ficha |
| Sepsis prediction in ITU patients | … urinary tract infection patients | sem ficha | 1 artigo, sobre infecção urinária |

- **Fato:** no ar, os dois primeiros também dão 4 artigos.
- **Por que importa:** "sem ficha" diz ao usuário que não há evidência
  específica, e nesses casos há. O campo de reescrita em inglês passa
  pelo mesmo caminho.

### Pedido 5: por que a nota cai

- **Fato:** o filtro está certo. A consulta ao Europe PMC ficou mais larga,
  e os 25 primeiros resultados trazem 6 artigos da nota. Isso basta para o
  app não consultar as outras bases. Ficam de fora títulos exatos, como
  "Acute respiratory infection (COVID-19) risk prediction in travelers".
  Repetido três vezes, sempre 6; a v2026.12.22.1 dá 10 em PT, e a build no
  ar, 16.

## Painel, reserva e nível 7

- **Painel e D, R, N:** 66 de 78 execuções com os mesmos artigos, a mesma
  média e a mesma faixa da v2026.12.22.1. Das 12 diferentes, 8 vêm do
  código (P3 em inglês, P6 e P9 em PT e EN, D3, R2, R6). As outras 4 (P2
  em inglês, R5, N3, N14) vêm de bases limitadas: R5, N3 e N14 se igualam
  ao repetir, e o P2 já variava assim na mesma build em 22/12.
- **Faixas:** só o P9 troca, para baixo e com razão. O D3 recupera a
  metanálise que tinha saído (48 → 51).
- **Contra a build no ar:** trocam de faixa o P3 em inglês (Incubação 47 →
  Potencial moderado 50) e o N10 (Potencial moderado 48 → Incubação 43),
  pelas razões já descritas na rodada 13.
- **Nível 7 no painel:** 15 títulos marcados, todos já marcados na
  v2026.12.22.1; um saiu porque o artigo não vem mais na nota.

Reserva cega, sem nomear os temas (limpos / parciais / fora / sem nota /
reescrita):

| Versão, medida hoje | PT | EN |
| --- | --- | --- |
| v2026.12.20.1 (no ar) | 6 / 2 / 0 / 0 / 7 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.22.1 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |
| v2026.12.22.2 | 7 / 2 / 0 / 0 / 6 | 11 / 4 / 0 / 0 / 0 |

- **Fato:** PT igual nos 15 temas; EN igual em 14. O outro ficou sem nota
  numa passada em que o PubMed respondeu 429. Em três repetições, teve 1
  ou 2 artigos nas duas builds, e assim o contei.

## Filtro de data

- **Fato:** a afirmação da rodada 15 confere. A busca da pública no Europe
  PMC vai de 2015 até 31/12/3000, e as alternativas que filtram por data
  (OpenAlex e Crossref) só têm data inicial. A virada do ano não corta
  artigos.

## Pedidos técnicos, em ordem

1. **Sigla ambígua em inglês (antes do cartão, se der):** só aplicar a
   tabela quando o texto estiver em português. Em inglês, manter a sigla
   como veio, como na v2026.12.22.1. Em qualquer língua, se o termo por
   extenso ao lado não for o da tabela, vale o termo por extenso.
2. **Desenho de estudo como evidência forte:** não contar "randomized
   controlled study to evaluate" quando o resumo só promete resultados
   ("will provide", "will be randomized").
3. **Três ensaios reais barrados:** "analysis of" só deveria vetar quando
   se refere a outro ensaio, e "recruitment" só quando a IA recruta para
   um ensaio.
4. **"Infecção respiratória aguda":** buscar primeiro a frase exata, ou
   consultar as outras bases quando a nota tiver menos de 10 artigos.
5. **"Dor lombar crônica":** com um principal só, voltam títulos que falam
   de coluna lombar e não de dor (12 → 15 artigos, Incubação 45 →
   Potencial moderado 49). "Lumbar" sozinho não deveria valer como "low
   back pain".

## Estado da publicação

- Conferi `docs/estado-publicacao.md`: nenhuma linha do Duet foi apagada.
  Acrescentei só a linha desta medição.
- Sem mudança: faixas 68/48, fórmula, níveis fora da nota.
