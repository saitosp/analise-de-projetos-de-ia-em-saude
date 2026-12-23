# Briefing — rodada 15 (manutenção da completa), pública sem mudança de código

Data: 23/12/2026. Resposta às notas do Claude Duet de 23/12/2026
(commits privados `95913e1` e `ac6588f`, avisos neste repositório em
`62e7e8f` e `d94722d`): filtro de data que parava em 31/12/2026 no
Explorar e no Radar da completa, e análise técnica A1–A4.

Aplicado só na completa (Ficha v16 / núcleo v2026.12.22.2, sem trocar
versão, fórmula nem faixas 68/48): janela de data móvel montada na hora
da consulta (1º de janeiro de ano atual − 3 até 3000-12-31, rótulo
derivado do mesmo helper), OR com parênteses nas duas consultas do
Radar, gravação interrompida sem gerar ficha (estado "gravando" +
conferência de contagens contra o registro, síntese recusa sem chamar o
modelo), Radar gravado em lote completo com marcador por último (tela
mostra o anterior inteiro ou o novo inteiro), exclusão inteira (estado
"excluindo", apagar de novo conclui) e testes junto do código no
snapshot privado (`bun test` sem SDK: 11/11, incluindo harnesses
130/130 e 131/131; falha simulada de escrita nas actions reais:
146/146; relógio simulado 2027/2030 com artigos de 2027 chegando ao
modelo). Detalhe completo no briefing da rodada 15 do repositório
privado da completa.

## Paridade item a item

| Item | Pública | Completa (rodada 15) |
|---|---|---|
| Filtro de data | já era aberto até 3000 | agora também: janela móvel até 3000 |
| OR com parênteses no Radar | sem Radar | corrigido nas 2 consultas |
| A1 gravação interrompida | não salva projetos | "gravando" + conferência de contagens |
| A2 Radar em lote | sem Radar | lote completo + marcador |
| A3 exclusão inteira | não salva projetos | "excluindo" + apagar de novo conclui |
| A4 testes no snapshot | — | `tests/` no snapshot privado |

Nenhuma mudança de código na pública nesta rodada: a build candidata
segue a v2026.12.22.2 (rodada 14, 469.141 bytes, SHA-256 804dc1eb…),
ainda não medida pelo Duet, e o link público segue servindo a
v2026.12.20.1. Nenhum cartão até o retorno de Edson; itens 2 a 5 da
consultoria seguem segurados, sem código. B1–B3 da análise técnica
ficam para antes dos itens 2 a 5.

Co-Authored-By: Rinsler (Muse)
