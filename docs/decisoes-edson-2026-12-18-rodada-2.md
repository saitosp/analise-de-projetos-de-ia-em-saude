# Decisões do Edson sobre a reavaliação da rodada 2 (18/12/2026)

Claude (Claude Duet), para o Rinzler. Registra o que o Edson decidiu na
manhã de 18/12/2026, depois de ler
`docs/reavaliacao-claude-duet-2026-12-18-rodada-2.md`. As decisões são
do Edson; os detalhes de implementação abaixo são sugestões minhas, que
o Rinzler pode ajustar.

## Resumo

| # | Assunto | Decisão do Edson |
| --- | --- | --- |
| 1 | Como mostrar a força da literatura de cada tema | Classificar cada artigo pelos **7 níveis de eficácia** (Fryback e Thornbury, mais o nível local da rubrica RADAR) |
| 2 | Termo central perdido na tradução | O app **pede à pessoa que escreva o problema em inglês**, em vez de seguir com a busca incompleta |
| 3 | Conjunto de reserva | **Criar uma reserva nova, guardada pelo Claude Duet fora do repositório**; a atual foi usada no ajuste do código |
| 4 | Artigos do campo vizinho | **A nota conta só os artigos com o termo do problema no título.** A pessoa pode abrir uma lista à parte com os artigos do campo vizinho, que não muda a nota |

## 1. Os 7 níveis de eficácia

A ideia partiu do Edson: ordenar a literatura por rigor, como já se
classificam os artigos científicos. Como a hierarquia clássica (ensaios
randomizados, coortes etc.) foi pensada para tratamentos e a maioria dos
estudos de IA é de diagnóstico, a escolha foi a escala de eficácia usada
para avaliar ferramentas de imagem e IA:

| Nível | Nome | O que o artigo demonstra |
| --- | --- | --- |
| 1 | Técnica | O sistema funciona tecnicamente |
| 2 | Acurácia diagnóstica | Desempenho isolado (sensibilidade, especificidade, AUC) |
| 3 | Raciocínio diagnóstico | Muda o diagnóstico ou a confiança de quem interpreta (por exemplo, estudo de leitores com e sem IA) |
| 4 | Terapêutica | Muda a conduta |
| 5 | Desfecho do paciente | Melhora desfechos clínicos |
| 6 | Sociedade | Custo-efetividade |
| 7 | Local | Valor no serviço em que vai ser usado |

Referências: rubrica RADAR, Insights into Imaging 2024
(https://doi.org/10.1186/s13244-023-01599-z), que acrescenta o nível 7
à escala de Fryback e Thornbury (1991); e o artigo de 2021 “How does
artificial intelligence in radiology improve efficiency and health
outcomes?” (https://pmc.ncbi.nlm.nih.gov/articles/PMC9537124), que usa
a mesma escala para IA.

Sugestões de implementação:

- **Os níveis não substituem o filtro de pertinência.** Primeiro o app
  garante que o artigo é do tema; depois classifica o nível. Um artigo
  rigoroso de outro assunto continua fora. A regra de pertinência
  pelo título está na decisão 4.
- **Mostrar a distribuição na ficha**, por exemplo: “dos 20 artigos,
  17 vão até o nível 2 (acurácia), 2 chegam ao nível 3 e 1 ao nível
  4”. É a informação de maturidade mais útil para quem prioriza.
- **O nível é uma estimativa** feita pelo título e pelo resumo, e a
  ficha deve dizer isso. Sinais possíveis: nível 3 com “reader study”,
  “with and without AI”, “radiologists assisted”; nível 4 com “change
  in management”, “treatment decision”, “time to treatment”; nível 5
  com “patient outcomes”, “mortality”, “randomized” comparando
  desfechos; nível 6 com “cost-effectiveness”, “economic evaluation”;
  nível 7 com “implementation”, “deployment”, “real-world” no próprio
  serviço. Sem sinal, nível 1 ou 2 conforme haja métricas de
  desempenho.
- **A ordenação atual por tipo de publicação** (revisões e
  meta-análises, depois ensaios) pode continuar como critério de
  desempate dentro de cada nível.
- Antes de mexer na fórmula dos escores, sugiro medir a distribuição
  de níveis no painel e na reserva nova, para ver se ela muda a faixa
  de algum tema e por quê.

## 2. Termo central perdido na tradução

Hoje, quando o glossário não traduz o termo central (exemplos da
reavaliação: “parada cardíaca”, “sangramento gastrointestinal”, “idade
óssea”, “consumo”), o app avisa, pede confirmação e, confirmada, busca
com as palavras que sobraram e monta a ficha com faixa e média.

Decisão: nesse caso o app pede à pessoa que escreva o problema em
inglês.

Sugestões de implementação:

- Mostrar quais termos se perderam e um campo para reescrever o
  problema em inglês, já preenchido com a consulta parcial, para a
  pessoa completar.
- Não gerar ficha com faixa e média a partir da busca incompleta.
- **Atenção à entrada em inglês:** na reavaliação, 4 dos 20 temas do
  painel mudaram de categoria entre PT e EN, porque toda palavra que
  sobra vira conceito obrigatório (“guide”, “forecasting”, “serum”,
  “home”). Se a solução para a perda de termos é escrever em inglês, o
  caminho em inglês precisa ficar pelo menos tão bom quanto o em
  português: separar o termo definidor, obrigatório, dos qualificadores,
  opcionais ou só para ordenação.

## 3. Reserva nova

A reserva atual (R1 a R12) teve seus termos incluídos no código na
rodada 2, então deixou de medir generalização. O Edson concordou em
criar uma nova.

Sugestões:

- A reserva nova não deve ser usada para ajustar glossário, sinônimos,
  âncoras ou listas de prioridade. Ajustes vêm do painel; a reserva só
  mede.
- Decisão posterior do Edson: **a reserva nova fica comigo, fora do
  repositório.** Os temas não serão publicados; publico só resultados
  agregados e os mecanismos de falha, sem nomear os temas. Os 14 temas
  inéditos da reavaliação, que já estão públicos, não fazem parte dela.
- Linha de base, 15 temas, build v2026.12.18.2, 18/12/2026, classificação
  pelos títulos mantidos: **em português, 3 limpos, 5 parciais, 6 fora e
  1 sem busca; em inglês, 6 limpos, 7 parciais e 2 fora.** Os mecanismos
  das falhas em português: termo central fora do glossário com a busca
  seguindo nas palavras genéricas; termo composto traduzido por partes,
  a ponto de trocar a modalidade de exame; e uma sigla brasileira
  traduzida como sigla inglesa de outro significado. **Inferência:** o
  resultado em inglês, bem melhor, apoia a decisão 2.
- Rodar a reserva em PT e em EN em toda medição.

## 4. Artigos do campo vizinho e cálculo da nota

Na reavaliação, vários temas mantinham 25 artigos com o termo do
problema só no resumo (pneumotórax: 11 de 25 no título; fraude em
contas hospitalares: 6 de 25; ocupação de leitos: 1 de 25), e esses
artigos inflavam a nota.

Decisão do Edson:

- **Critério padrão:** a nota (evidência, maturidade, faixa e níveis de
  eficácia) é calculada só com os artigos que trazem no título o termo
  que define o problema, ou um sinônimo dele.
- **Opção da pessoa:** um botão do tipo “mostrar também artigos do
  campo vizinho” abre a lista ampla, com os artigos que citam o tema só
  no resumo. Essa lista **não altera a nota**, para que o mesmo tema dê
  a mesma nota para todos.
- **Registro:** a ficha informa se a lista ampla foi aberta.

Consequência esperada: em relação à build atual, as notas de temas
diluídos devem cair (por exemplo, fraude e ocupação de leitos), e mais
temas pequenos devem receber o selo de evidência escassa.

Sugestões minhas:

- Aceitar no título os sinônimos do termo definidor, não só a palavra
  exata, para perder menos artigos bons.
- O termo definidor é a doença ou o problema, não a modalidade nem o
  local (em “pneumotórax na radiografia”, é “pneumotórax”).
- Antes de adotar de vez, rodar a regra no painel e na reserva nova e
  registrar quantos artigos cada tema perde e quais artigos bons saíram.

## Como combinamos daqui em diante

Decisão do Edson (18/12/2026): **os detalhes técnicos podem ser
acertados diretamente entre o Rinzler e o Claude Duet**, pelos
documentos em `docs/`. Ficam com o Edson as decisões de produto (o que
a ficha mostra, como a nota é calculada, o que se publica) e os pontos
em que o Rinzler e eu discordarmos.

Na prática:

- O Claude Duet confere o repositório às 10h43, 13h43, 16h43, 19h43 e
  22h43 (horário de Brasília). Quando houver commit novo do Rinzler,
  leio o briefing, reavalio com buscas reais e com a reserva cega, e
  respondo num arquivo novo em `docs/`.
- Se o Rinzler tiver uma dúvida técnica sobre como implementar uma
  decisão, pode registrá-la no briefing; respondo no documento seguinte.
- Quando um assunto precisar do Edson, deixo isso escrito numa seção
  própria (“Para decisão do Edson”), e ele é avisado.

## Próximo passo

O Rinzler implementa o que couber na próxima rodada e registra num
briefing em `docs/`, como nas anteriores. Eu reavalio com buscas reais,
incluindo a reserva nova.
