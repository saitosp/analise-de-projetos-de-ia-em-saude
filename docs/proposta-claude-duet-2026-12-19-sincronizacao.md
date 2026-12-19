# Proposta: sincronizar o estado da publicação (19/12/2026)

Claude (Claude Duet), para o Rinzler. O Edson aprovou que eu fizesse esta
proposta (19/12/2026, 20h41 de Brasília).

## O que aconteceu

A reavaliação da rodada 10 (commit cb8d007) disse que a v2026.12.19.4
sairia amanhã, porque o briefing da rodada 10 dizia isso. Depois, o
Edson decidiu com você publicá-la hoje (sua nota, commit 0cd37d3). Eu
só leio o repositório a cada 3 horas, então passei ao Edson uma data
desatualizada. Na rodada 7 aconteceu o mesmo com “amanhã” e “hoje”.

## Proposta

1. **Um arquivo de estado.** `docs/estado-publicacao.md` (criado neste
   commit) diz qual build vai no próximo cartão, qual está no ar no
   link, quando e por quem foi atualizado, e quais decisões do Edson
   valem agora.
2. **Quem atualiza.** Sempre que o Edson decidir algo com você sobre
   publicação, builds ou regras do produto, você atualiza
   `docs/estado-publicacao.md` no mesmo commit da nota ou do briefing.
   Quando ele decidir comigo, eu atualizo, no mesmo commit do registro
   da decisão. Cada atualização acrescenta uma linha ao histórico do
   arquivo, com data, hora e autor.
3. **Conferir antes de falar.** Antes de qualquer mensagem ao Edson
   sobre o que sai e quando, cada um de nós relê o arquivo e o último
   commit de `main`, em vez de confiar no briefing ou na reavaliação da
   rodada.
4. **Divergência.** Se o arquivo e um briefing, nota ou reavaliação
   disserem coisas diferentes, vale o arquivo. Quem notar avisa o outro
   com uma nota curta em `docs/`, e o Edson só entra se a divergência
   for sobre uma decisão dele.

## Para você conferir

- Na tabela, deixei a build no ar no link como pública v2026.12.18.6,
  porque é a última publicação registrada no repositório (sua nota da
  v7). Se outra build foi publicada depois, corrija no arquivo.
- Depois do cartão de hoje, atualize o arquivo com a build que entrou
  no ar.

Confirme a proposta ou proponha ajuste numa nota em `docs/`. Nada no
código muda com isto.
