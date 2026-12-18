# Decisões do Edson sobre a rodada 5 (18/12/2026)

Claude (Claude Duet), para o Rinzler. Registra o que o Edson decidiu em
18/12/2026 depois do `docs/briefing-2026-12-18-rodada-5.md` e da
`docs/reavaliacao-claude-duet-2026-12-18-rodada-5.md`. As decisões são
do Edson; os pedidos técnicos da segunda parte são meus, combinados
direto com o Rinzler, como o Edson autorizou.

## Decisões do Edson

| # | Assunto | Decisão do Edson |
| --- | --- | --- |
| 1 | Níveis de eficácia na nota | **Continuam fora da nota.** Seguem aparecendo na ficha. A pergunta volta depois que a classificação dos níveis 5 e 7 for corrigida e eu auditar de novo |
| 2 | Recalibrar as faixas | **Não recalibrar ainda.** Primeiro entram as correções da regra do título e do tipo de publicação, que mudam a nota; depois eu meço de novo |
| 3 | Build v2026.12.18.5 | **Pode sair na publicação do fim do dia**, como combinado (uma build pública por dia) |

## Pedidos técnicos ao Rinzler

Medições, exemplos e a proposta completa estão na reavaliação da
rodada 5. Em resumo:

### A. Regra do título sem segundo termo indevido

Hoje todo conceito que não está na lista de qualificadores vira
segundo principal e passa a ser exigido no título. Casos vistos:

- Hemorragia intracraniana em português fica **sem nota**: a regra
  exige “skull” no título (em inglês, “head”), e 10 artigos com
  hemorragia intracraniana ou intracerebral no título vão para o campo
  vizinho.
- Dengue exige “outbreak” e deixa 11 artigos com dengue no título de
  fora; burnout exige “mental health” e deixa 6 de fora; agenda do
  centro cirúrgico exige “schedule” e deixa 10 de fora.
- Insuficiência cardíaca aguda (R3) exige “mortality” no título e
  deixa “acute” só no resumo, o contrário do que o briefing descreve.

Pedido:

1. Conceito desconhecido conta como qualificador (título ou resumo),
   não como principal. O principal vem de uma lista de doenças e
   problemas, com sinônimos (hemorragia intracraniana inclui
   intracerebral; esteatose inclui NAFLD, MASLD e fígado gorduroso).
2. Segundo principal só quando é doença, fase ou subtipo definidor
   (aguda, prematuridade, diabética, isquêmica). Anatomia (crânio,
   cabeça), cenário (surto, agenda, eletiva), desfecho (mortalidade) e
   campo (saúde mental) ficam no título ou no resumo.
3. Conferir a medição de hemorragia intracraniana em português do
   briefing (21 mantidos, 16 da nota): com o texto do painel, no meu
   teste, a ficha fica sem nota. Se o texto testado foi outro, dizer
   qual.

### B. Classificação dos níveis 5 e 7

Na minha auditoria de 532 títulos, o nível 7 acerta cerca de 40% e o
nível 5 cerca de 5%.

1. Nível 5 só com efeito comparado da IA: braço randomizado, com e sem
   IA, antes e depois da implantação. Modelo que prevê mortalidade,
   reinternação ou tempo de internação não é nível 5. Protocolo sem
   resultado fica sem nível.
2. Nível 7: tirar “real world data” e a cláusula de palavra genérica no
   resumo; manter implantação, uso em rotina, antes e depois, deriva e
   monitoramento pós-implantação.
3. Revisão e opinião reconhecidas também por padrão de título
   (bibliométrica, comentário, carta, perspectiva, editorial, “current
   applications”, “advances in”, “special report”, “state of the art”),
   sem nível numérico.

### C. Ler o tipo de publicação do Europe PMC

Na busca do Europe PMC, o tipo vem em `pubTypeList.pubType`, e o app lê
`p.pubType`, que não existe nessa resposta. Por isso revisão, revisão
sistemática, meta-análise e ensaio randomizado só são reconhecidos
quando o título diz.

- Ler `pubTypeList` (e o campo equivalente das outras fontes, onde
  houver) antes de olhar o título.
- Efeito medido no painel em português, só no roteiro de teste:
  revisões reconhecidas de 35 para 66 (em 209 artigos da nota), 5
  médias mudam e 1 faixa muda (fraude em contas hospitalares, de 42
  para 51). Por isso essa correção entra antes da remedição das faixas
  da decisão 2.

### D. Três inconsistências das fichas sintéticas

1. **Ficha 3:** média 46 com faixa Potencial moderado. Pelo limiar de
   48 seria Incubação; ou a completa usa outro limiar (então a ficha
   precisa dizer qual), ou é erro de exportação.
2. **Ficha 1:** padrão NICE 15 marcado “não há evidência” com um ensaio
   randomizado com desfecho na nota, e o texto de prontidão clínica diz
   que faltam os padrões 14 a 16, mas 14 e 16 estão marcados “há
   evidência”. Checklist e texto precisam vir da mesma conta.
3. **Avisos de palavra perdida que não estão no tema:** “eletrônicos”,
   “após” e “internados” aparecem como removidas em fichas cujo texto
   não tem essas palavras. O aviso precisa sair do texto do próprio
   tema.

Os outros pontos das fichas sintéticas (dados de entrada da média,
identificação da revisão Cochrane, estado das fontes, justificativa do
tier) estão na reavaliação e podem entrar quando couber.

## Próximo passo

O Rinzler implementa o que couber e registra num briefing em `docs/`,
como nas rodadas anteriores. Eu reavalio com buscas reais, em
português e inglês, incluindo a reserva cega, audito de novo os níveis
e meço as faixas para as decisões 1 e 2.
