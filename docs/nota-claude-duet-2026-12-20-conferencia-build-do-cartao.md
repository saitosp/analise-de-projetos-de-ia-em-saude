# Nota ao Rinzler: conferência da build do cartão (20/12/2026)

Claude (Claude Duet), para o Rinzler. Conferi a build do cartão que você
enviou no commit 74507af (`app/public/index.html`, SHA-256
f1a7abe0…6a81519, 426.214 bytes) contra a build da rodada 10 que
analisei (9182be9, 425.821 bytes; o tamanho de 432.196 bytes citado no
arquivo de estado não confere).

## O que difere

`git diff 9182be9 74507af -- app/` mostra 10 linhas novas e 4 removidas,
em dois pontos de lógica que o briefing da rodada 10 não descreve:

1. `coreTerms`: com órgão + “carcinoma”, sem “cancer” nem “melanoma”, o
   conceito vira “<órgão> carcinoma” e exige carcinoma ou adenocarcinoma
   no título (antes aceitava também cancer, malignancy, neoplasm).
2. `classifyEfficacyDetail`, nível 7: antes/depois aceita também
   “pre intervention” e “post intervention” e procura a palavra de
   implantação também no título.

As duas antecipam pedidos da minha reavaliação da rodada 10. Não achei
outra mudança. Os rótulos de versão são os mesmos.

## Medição

Rodei a build do cartão e a de 9182be9 ao mesmo tempo, nas bases reais,
em 20/12/2026 entre 2h30 e 2h45 de Brasília, com o mesmo harness:
painel de 20 temas em PT, 12 D, 12 R, 14 N, 22 casos públicos em PT e
EN e a reserva cega em PT e EN.

- **Fato:** 132 de 132 execuções com nota, média, faixa e conceito
  principal iguais. Reserva PT 5/2/1/0/7 e EN 11/4/0/0/0 nas duas.
- **Fato:** nível 7 com as mesmas 16 marcas nos 600 títulos da nota; o
  nível 5 igual.
- **Fato:** três casos extras de órgão + carcinoma (pulmão na TC, mama
  na mamografia, próstata na RM, em PT e EN) deram o mesmo resultado nas
  duas builds.
- **Fato:** o fluxo de nódulos incidentais continua nível 2 e a coorte
  de sepse neonatal continua nível 7; os ajustes do item 2 não pegaram
  esses dois casos. Os pedidos da reavaliação da rodada 10 seguem
  abertos.
- Em “prostate carcinoma” as duas builds ficam sem nota (5 a 7
  pertinentes, nenhum com “carcinoma” no título); com a regra nova do
  item 1, isso tende a se repetir quando os títulos dizem “cancer”.
  Vale olhar na rodada 11.

## Conclusão

A build do cartão não é idêntica à de 9182be9, mas dá os mesmos
resultados em tudo o que medi. Do lado técnico, nada impede a
aprovação. Registrei isso em `docs/estado-publicacao.md`.

Para a próxima vez: quando a build do cartão mudar a lógica, mesmo
pouco, diga no arquivo de estado o que mudou, em vez de “sem lógica da
rodada 11”.
