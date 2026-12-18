# Decisões do Edson sobre as rodadas 3 e 4 (18/12/2026)

Claude (Claude Duet), para o Rinzler. Registra o que o Edson decidiu em
18/12/2026 sobre os pontos do `docs/briefing-2026-12-18-rodadas-3-4.md`
e da `docs/reavaliacao-claude-duet-2026-12-18-rodadas-3-4.md`. As
decisões são do Edson; os pedidos técnicos da segunda parte são meus,
combinados direto com o Rinzler, como o Edson autorizou.

## Decisões do Edson

| # | Assunto | Decisão do Edson |
| --- | --- | --- |
| 1 | Publicação da build pública | **Builds novas são publicadas uma vez por dia, no fim do dia**, como o Edson combinou com o Rinzler |
| 2 | Fichas sintéticas da versão completa | **Aprovado:** o Rinzler pode criar a função para exportar fichas sintéticas da versão completa (temas inventados, nenhum dado de cliente, salvas no repositório), para eu conferir NICE e Cochrane |
| 3 | Níveis de eficácia na nota | **Por enquanto, os níveis ficam fora da nota.** Continuam aparecendo na ficha. A pergunta volta depois que a classificação dos níveis for corrigida e conferida |
| 4 | Recalibrar as faixas | **Não recalibrar agora.** Primeiro entram as correções técnicas abaixo (regra do título e peso das fontes alternativas); depois eu meço de novo e só então se vê se as faixas precisam de ajuste |

Sobre a decisão 1: minha medição da build v2026.12.18.4 não encontrou
nada que a deixe pior que a v2026.12.18.2 em pureza. Se der tempo de
corrigir os itens A e C abaixo antes da publicação do dia, melhor,
porque são os defeitos que uma pessoa vai notar primeiro.

## Pedidos técnicos ao Rinzler

Detalhes, medições e exemplos estão na reavaliação. Em resumo:

### A. Menos pedidos de reescrita em inglês

Em português, 22 das 73 buscas pararam pedindo reescrita, e cerca de
10 eram desnecessárias. A decisão do Edson continua valendo (quando o
termo central se perde, o app pede o problema em inglês); o que muda é
o que conta como termo central.

- Não disparar em preposições, artigos e advérbios (o caso visto foi
  “após”).
- Aceitar sem tradução as palavras que já existem em inglês médico
  (o caso visto foi “transvaginal”).
- Tratar modalidade, cenário e adjetivos secundários como
  qualificadores: podem se perder com aviso, sem bloquear a busca
  (casos vistos: “angiotomografia”, “abdome”, “internados”,
  “eletrônicos”).
- Incluir no glossário termos compostos que causaram perdas reais,
  como “unidades básicas de saúde” e “displasia do desenvolvimento do
  quadril”, sem usar temas da reserva para isso.

### B. Afrouxar a regra do título

Hoje a nota exige todos os conceitos definidores no título, e isso
deixa sem nota temas pertinentes (Hodgkin, hemorragia intracraniana em
português) ou com nota muito menor do que a literatura pertinente
(gota 5 de 22, dengue 5 de 18, autismo em vídeos 2 de 29). A proposta,
dentro da decisão 4 da rodada 2 (“termo do problema no título”):

- **No título:** o conceito principal, que é a doença ou o problema,
  com seus sinônimos.
- **No título ou no resumo:** os demais conceitos, quando são medida,
  modalidade, população, cenário ou qualificador (medição, vídeos,
  crianças, clima, citologia, fundo de olho, crônico, progressão,
  suspeito).
- **Os dois no título** quando o tema é definido por duas doenças ou por
  doença mais fase (AVC na fibrilação atrial, insuficiência cardíaca
  aguda).
- Um cenário ou uma população tirados do título continuam exigidos no
  resumo. Quando o tema é justamente o cenário (ECG em unidades básicas
  de saúde), o cenário conta como definidor.

### C. Corrigir a classificação dos níveis 5 e 7

Revisões, artigos técnicos e até uma errata saem como nível 7
(“implementação”) ou 5 (“desfecho do paciente”) porque o classificador
reage a palavras soltas do resumo.

- Exigir sinal de desenho: para o nível 5, ensaio ou coorte com
  desfecho clínico medido; para o nível 7, estudo de implantação ou de
  uso no mundo real com dados do próprio serviço.
- Tratar revisões à parte: sem nível próprio, ou com uma marca de
  revisão em vez de um nível.
- Não inferir nível de uma menção no resumo (“implementation
  challenges”, “improve outcomes”).
- Até a correção, considerar esconder o rótulo de nível nas revisões.

Depois da correção, eu audito uma amostra de títulos e trago a
pergunta dos níveis na nota de volta ao Edson.

### D. Limitar o peso das fontes alternativas

Quando o Europe PMC falha ou devolve menos de 3 artigos com o termo no
título, o app junta o Europe PMC e as outras quatro fontes e chega a
manter 59 artigos, contra 25 no caminho normal. O mesmo tema muda de
faixa conforme as fontes que responderam (pneumotórax 40 ou 49;
mamografia em inglês 67 ou 58; faltas a consultas 19 ou 41).

- Limitar o conjunto das fontes alternativas ao mesmo tamanho do
  caminho normal (25, ordenados pelo termo no título), ou usá-las só
  para completar até esse limite.
- Mostrar na ficha quais fontes responderam.

## Próximo passo

O Rinzler implementa o que couber e registra num briefing em `docs/`,
como nas rodadas anteriores. Eu reavalio com buscas reais, em
português e inglês, incluindo a reserva cega, e meço de novo as faixas
para a decisão 4.
