# Correções 8 a 10 — documentação e evidência (rodada de 18/12/2026)

> Documentação verificável das correções 8, 9 e 10 aprovadas por Edson em
> 18/12/2026, a partir da avaliação do Claude Duet. Papéis na análise
> conjunta: **Rinzler** — código e briefing do que mudou; **Claude Duet** —
> olhar crítico, com buscas reais; **Edson** — decide o que entra.
>
> Este documento descreve método e comportamento. Não contém conteúdo
> comercial, valores, menu de serviços nem código da versão completa
> (que não é exportada para este repositório; só o comportamento dela é
> documentado). A ficha continua sendo rascunho de trabalho para
> priorização, que exige revisão humana antes de ser apresentada a
> cliente ou instituição, e não é recomendação clínica.

## 8. Critério do piloto: decisão prévia registrada (método)

### O que mudou

Antes, o critério de continuidade de um piloto era formulado depois do
fato ("o piloto valeu se mudou alguma decisão"), o que permite
reinterpretar qualquer resultado como sucesso. Desde 18/12/2026, o
critério é registrado **antes**, por escrito, em termos genéricos de
método — vale para qualquer piloto de análise de cenário de IA em saúde,
independentemente de quem o conduza:

1. **Registrar antes, por escrito, a decisão pretendida.** Antes de
   começar, fica registrado: qual decisão está em jogo, quais são as
   opções reais (por exemplo: avançar, adiar, redesenhar ou desistir do
   projeto), quem decide, e que evidência faria cada opção ser a
   escolhida. Sem esse registro prévio, não há como dizer depois se o
   piloto serviu para alguma coisa.
2. **Desistir do projeto conta como sucesso quando a evidência não
   sustenta.** Se a análise mostra que a evidência é fraca, que o
   problema não é o que se pensava ou que os pré-requisitos não existem,
   a decisão de não investir é um resultado positivo do piloto — ela
   evitou um gasto maior depois. Sucesso do piloto é a decisão ficar
   melhor informada, não o projeto avançar.
3. **Revisitar em 6–12 meses.** A decisão registrada é relida nesse
   prazo: a evidência mudou? A decisão se sustentou? Um projeto adiado
   ou abandonado pode voltar a fazer sentido, e um projeto aprovado pode
   precisar de correção de rota. A revisita compara o que foi decidido
   com o que a literatura e a prática mostram depois, sem reescrever o
   registro original.

### Registro mínimo sugerido (modelo)

| Campo | O que escrever antes de começar |
|---|---|
| Problema | O problema em uma frase, com população e desfecho. |
| Decisão pretendida | A decisão concreta que o piloto deve informar. |
| Opções reais | Avançar / adiar / redesenhar / desistir — as que de fato existem. |
| Evidência que mudaria a decisão | O que, se encontrado (ou não encontrado), levaria a cada opção. |
| Quem decide | Nome ou papel de quem toma a decisão ao final. |
| Data da revisita | Entre 6 e 12 meses após a decisão, com o registro original anexado. |

### Limites

- Este é um critério de método, não uma garantia de resultado: registrar
  a decisão antes não torna a decisão certa, apenas torna o acerto ou o
  erro verificável depois.
- "Desistir conta como sucesso" só vale quando a desistência decorre da
  evidência levantada e registrada — não quando o piloto simplesmente
  não foi concluído.

## 9. Checklist NICE ESF em três estados (só na versão completa)

### O que mudou

A versão completa enquadra cada ficha no NICE Evidence Standards
Framework (ESF): classificação Tier A/B/C pela finalidade da tecnologia
e checklist dos 21 padrões do framework. A versão pública não tem NICE.

Até 18/12/2026, cada padrão era marcado em linguagem que podia ser lida
como avaliação de conformidade do produto (atendido / parcial /
faltante). Isso é indevido: a ficha lê literatura publicada, não audita
produto nenhum. Desde 18/12/2026:

- O checklist passa a ter o título **"O que um produto daquele tier
  precisaria demonstrar"** — ou seja, ele lista o que o framework espera
  de tecnologias daquela finalidade, não um veredito sobre um produto
  específico.
- Cada padrão recebe um de **três estados**, sempre sobre a evidência
  publicada encontrada na busca:
  1. **Há evidência publicada** — a literatura localizada traz evidência
     sobre aquele ponto.
  2. **Não há evidência publicada** — a literatura localizada não traz
     evidência sobre aquele ponto (ausência na busca feita, não prova de
     que não exista nada em lugar nenhum).
  3. **Não dá para saber pela literatura** — o ponto depende de
     informação que artigo nenhum mostra (por exemplo, como um produto
     específico foi implantado numa instituição específica); só
     documentação do próprio produto ou da instituição responderia.
- Nenhum estado usa linguagem de conformidade: a ficha não afirma que um
  produto cumpre ou descumpre o framework, não aprova e não reprova.
  Ela mostra onde a literatura sustenta a conversa e onde ela silencia.

### Exemplo ilustrativo (sintético)

Exemplo inventado para ilustrar o formato — não é projeto real, não usa
dado de nenhum projeto salvo e não descreve produto algum. Imagine uma
ficha hipotética de apoio diagnóstico por imagem (Tier C, finalidade de
maior exigência de evidência no framework):

| O que um produto daquele tier precisaria demonstrar | Estado na literatura encontrada |
|---|---|
| Acurácia diagnóstica comparada a um padrão de referência | Há evidência publicada |
| Impacto em desfechos de pacientes, não só em acurácia | Não há evidência publicada |
| Como o produto foi implantado e monitorado numa instituição específica | Não dá para saber pela literatura |

Leitura correta do exemplo: a literatura sustenta discutir acurácia;
não sustenta afirmar benefício ao paciente; e a implantação local é
pergunta para a instituição e o fornecedor, não para a ficha.

### Limites

- Os três estados refletem a busca daquela ficha (fontes, consulta em
  inglês e filtro de pertinência da rodada), não uma revisão sistemática
  do tema. "Não há evidência publicada" significa "não foi localizada
  nesta busca".
- O código da versão completa não está neste repositório; esta seção
  documenta o comportamento. A confirmação ao vivo pelo autor ainda
  estava pendente em 18/12/2026 (validação registrada em sandbox).

## 10. Cochrane pertinente, com data em destaque (só na versão completa)

### O que mudou

A versão completa checa, antes de gerar a ficha, se existe revisão
sistemática Cochrane sobre o tema. A checagem é feita via Europe PMC
filtrado pelo periódico *Cochrane Database of Systematic Reviews*,
porque o acesso automatizado direto à Cochrane Library é recusado. A
versão pública não tem checagem Cochrane.

Até 18/12/2026, uma revisão localizada podia entrar na ficha mesmo
sendo de tema vizinho, e o ano dela não tinha destaque — uma revisão
antiga podia ser lida como se fosse o estado atual da evidência. Desde
18/12/2026:

- **Filtro de pertinência:** a revisão só entra na ficha se for
  pertinente ao conceito do problema descrito — o mesmo critério de
  pertinência por conceito aplicado a artigos e ensaios na rodada.
  Revisão de tema vizinho não entra como se fosse do tema.
- **Ano em destaque:** o ano da revisão aparece em destaque junto ao
  título, para o leitor julgar a atualidade antes de ler a conclusão.
- **Alerta de revisão antiga:** quando a revisão pertinente é antiga, a
  ficha alerta explicitamente que ela pode não refletir a literatura
  posterior — o leitor deve pesar os artigos recentes da própria ficha
  junto dela.
- **Conclusão vazia é declarada como vazia:** se a fonte não traz a
  conclusão da revisão, a ficha diz que ela está vazia em vez de
  preencher o espaço com inferência.
- **Sem revisão pertinente, a ficha diz isso:** "sem revisão Cochrane
  localizada" é o resultado declarado, sem substituir por revisão de
  outro tema.

### Exemplo (registrado na validação em sandbox de 18/12/2026)

No teste em sandbox da versão completa registrado em
`docs/briefing-2026-12-18-correcoes.md` e em `docs/arquitetura.md`, o
tema de teledermatologia retornou uma revisão Cochrane de **2018** que
passou pelo filtro de pertinência e entrou na ficha com o ano em
destaque, **alerta de revisão antiga** e a conclusão declarada como
vazia, porque a fonte não a trouxe. É o comportamento esperado: a
revisão pertinente não é escondida por ser antiga, mas também não é
apresentada como evidência atual — o ano e o alerta fazem esse trabalho.
Este documento não reproduz título, autores nem conclusão da revisão,
que não constam dos registros locais consultados.

### Limites

- A checagem depende do Europe PMC: revisão que não esteja indexada ali
  com o periódico filtrado não será localizada, e a ficha dirá "sem
  revisão Cochrane localizada" — ausência na checagem, não prova de
  inexistência.
- O limiar exato de idade que dispara o alerta de "antiga" não está
  registrado na documentação local consultada; o exemplo de 2018
  disparou o alerta em 2026. Registrar o limiar é pendência de
  documentação para a próxima rodada.
- Validação registrada em sandbox; confirmação ao vivo pelo autor ainda
  pendente em 18/12/2026.

## Fontes e estado

- Correções aprovadas por Edson em 18/12/2026 a partir da avaliação do
  Claude Duet (`docs/resposta-claude-duet-analise-conjunta.md`, commit
  `b15f701e47d7f9475e9008e22a99956222885488`, no repositório; cópia não
  presente na exportação local consultada para este documento).
- Estado e testes: `docs/briefing-2026-12-18-correcoes.md` e
  `docs/arquitetura.md` (18/12/2026).
- Exemplo da seção 9: sintético, criado para este documento.
  Exemplo da seção 10: teledermatologia/Cochrane 2018, do registro de
  validação em sandbox citado acima.
- Nada aqui publica build nova nem altera o link público: a build
  pública de 18/12/2026 segue não publicada até Edson aprovar o
  compartilhamento.
