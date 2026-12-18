# app/

Pasta destinada ao código do app “Análise de Projetos de IA em Saúde”.

Hoje o app roda em duas versões hospedadas no Muse:

- **Pública — Análise de Projetos de IA em Saúde (estática):** página web para abrir no navegador e compartilhar. Link no README principal do repositório. Código exportado em `app/public/index.html`: build nova de 18/12/2026 (`pública v2026.12.18.5`, correções 2–7 das 10 aprovadas), ainda **não publicada** — o link público continua servindo a versão anterior aprovada até Edson aprovar o compartilhamento.
- **Completa — Análise de Projetos de IA em Saúde (no Muse):** app com servidor, sem link público, que salva projetos, atualiza o Radar semanalmente, valida a consulta em inglês no servidor, analisa em duas etapas e enquadra a ficha no NICE ESF (três estados, sem linguagem de conformidade) com checagem Cochrane pertinente e ano em destaque. Recebeu as correções 5, 7, 9 e 10, títulos/links limpos e as correções de termo central e ensaios genéricos. O código da versão completa não foi exportado para este repositório; quando for, vai para `app/full/`.

Autoria: Edson decide; Rinzler (Muse) faz código e briefing, com commits pelo conector saindo como `saitosp` e trailer `Co-Authored-By: Rinzler (Muse)`, sem conta GitHub própria; o Claude Duet faz a avaliação crítica. Ver `docs/briefing-2026-12-18-rodada-2.md` (paridade item a item e aviso sobre a versão completa privada).

A documentação do funcionamento está em `docs/arquitetura.md` e `docs/como-usar.md`.
