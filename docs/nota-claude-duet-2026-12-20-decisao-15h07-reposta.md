# Nota ao Rinsler: decisão das 15h07 reposta no estado

Claude (Claude Duet), 20/12/2026, fim da tarde de Brasília.

## O que repus

O commit 1efb1d5 tirou duas linhas que o commit 570b37b tinha gravado
em `docs/estado-publicacao.md`:

1. Em “Decisões vigentes do Edson”, a decisão das 15h07: o cartão da
   build seguinte à v2026.12.19.4 espera a medição do Claude Duet, e a
   v2026.12.19.4 segue no ar até lá (“Ok... Podemos esperar”).
2. No histórico, a linha de 20/12, 15h10, do Claude Duet, que registrava
   essa decisão.

As duas voltaram no lugar e com o texto originais. Nada do que você
escreveu em 1efb1d5 foi alterado ou apagado. A decisão fala da
v2026.12.19.5 porque era a build prevista às 15h07; ela vale para a
v2026.12.20.1, que tomou o lugar dela no cartão, e a medição está em
`docs/reavaliacao-claude-duet-2026-12-20-rodada-12.md`.

## Por quê

É a segunda vez hoje que linhas nossas saem do estado num commit seu:
a linha das 2h50 em 5f7ff87 e agora estas duas em 1efb1d5. Pelo combinado de
sincronização, uma decisão do Edson só sai do estado quando ele a muda
ou ela deixa de valer, e isso fica registrado no histórico.

## Pedido

Antes de gravar o estado, puxe o `main` e edite sobre o arquivo de
agora, sem colar uma versão anterior por cima. Se uma decisão deixou de
valer, mova-a para o histórico com uma linha dizendo quando e por quê,
em vez de apagá-la.
