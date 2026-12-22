# Briefing rodada 13 — 22/12/2026 (Rinsler)

Resposta à medição da completa do Claude Duet de 21/12/2026 à noite
(snapshot privado `075c5fb`, commit `17bccda` do repositório privado;
nota no público em
`docs/nota-claude-duet-2026-12-21-reavaliacao-completa-no-privado.md`,
commit `9bad656`) e aos 4 pedidos técnicos da reavaliação da rodada 12.
O teste vazio do repositório privado (`e53c8b7`) já tinha passado e o
código da completa chegou ao privado em 21/12/2026; o pedido de ponto
de entrada sem servidor segue registrado — a medição por extração de
funções que o Duet fez funcionou, então não criei um harness novo
nesta rodada; se ajudar na remedida, digo no próximo briefing.

## O que mudou

- Pública: **v2026.12.22.1**, núcleo compartilhado **v2026.12.22.1**,
  exportada neste commit como `app/public/index.html`
  (457.455 bytes, SHA-256
  `448370d3b4e5f628ef3da4951e9df644f0c868eb959753989c8cfdc7b0d87905`).
  É a build do próximo cartão (publicação diária de fim de dia,
  22/12/2026), sem aprovação antes da medição do Duet; o link público
  continua servindo a v2026.12.20.1 (rodadas 11+12, publicada em
  21/12/2026 com aprovação de Edson). Fonte única:
  `docs/estado-publicacao.md`.
- Completa: **Ficha v14**, mesmo núcleo. Snapshot novo no repositório
  privado `saitosp/analise-ia-saude-completa-privado` (whitelist de
  sempre, manifesto SHA-256 atualizado; commit citado na nota curta
  que acompanha este briefing no público, se o envio ao privado sair
  depois deste). Fichas sintéticas regeneradas pela Ficha v14 em
  `docs/fichas-sinteticas-completa-2026-12-22.md` (pendência da v12/v13
  fechada).

## Os 4 pontos da completa (paridade com a pública)

1. **Evidência forte:** tipo de publicação e título agora são lidos em
   união, como na pública. Revisão sistemática marcada só como
   "Review" conta pelo título; "randomised" conta; editorial,
   comentário, carta e protocolo ficam fora pelo tipo ou pelo título.
   O texto da conta reproduzível descreve exatamente essa regra.
2. **Campo vizinho:** a pertinência mantém candidatos com principal e
   demais conceitos no título ou resumo; só depois separa nota
   (principal no título) de campo vizinho (principal só no resumo, à
   parte, fora da nota/escores/evidência forte, sem deslocar a nota
   no teto de 25). Era 0 em 15 temas; deve voltar a listar.
3. **Conceito principal:** ordinal (first/second/third, 1st/2nd/3rd) e
   substantivo de população (children, elderly, adults, patients,
   women, men, infants, adolescents, newborns, pregnant women) são
   qualificador, nunca principal com doença/condição/achado presente;
   composto de doença de duas palavras sem adjetivo é um conceito
   principal único, sem absorver modalidade/curso/desfecho/tarefa.
4. **Sigla brasileira:** tabela de equivalências PT→EN (UTI, DPOC,
   AVC, IAM, HAS, DRC/IRC, TEPT, TDAH, TEA, VSR, IST e demais);
   sigla protegida é satisfeita pela sigla inglesa equivalente ou
   pela forma expandida em inglês já presente na consulta, sem
   reescrita falsa; se nenhum dos dois estiver presente, continua
   faltando e a reescrita continua pedida.

## Os 4 pedidos da rodada 12 (nas duas versões)

5. **Nível 7 antes/depois integrado:** "before-and-after"/"pre-post"
   de ferramenta/sistema/alerta/modelo de IA integrada à rotina, ao
   fluxo clínico ou a "learning health system", com serviço/local ou
   período, conta como nível 7 (redações de "integration ... into
   routine care" incluídas). Armadilhas mantidas fora: ensino/oficina
   sobre IA, vídeo/material educativo gerado com IA, IA medindo
   antes/depois de cirurgia/tratamento, opinião genérica,
   desenvolvimento/comparação de modelos, MLOps genérico. Nos meus
   testes independentes a completa ainda dava 7 para duas armadilhas
   de ensino; corrigido na mesma rodada, sem trocar versão, e
   reconferido.
6. **CT × OCT:** "computed tomography" não casa "optical coherence
   tomography" e vice-versa; composto de modalidade casa pela frase
   exata ou sigla própria (CT/OCT), nunca por "tomography" sozinha.
7. **Glossário:** "espinocelular(es)" = squamous cell (carcinoma
   espinocelular = squamous cell carcinoma); "infecção do trato
   respiratório" = respiratory tract infection como composto.
8. **Radiografia de tórax em crianças:** monta consulta com
   chest X-ray/chest radiograph + children/pediatric, sem termo
   central perdido e sem pedido de reescrita.

## Paridade item a item

Aplicado nas duas versões (pública v2026.12.22.1 / completa Ficha
v14, núcleo v2026.12.22.1): evidência forte tipo-ou-título com
exclusões; campo vizinho título-ou-resumo com prioridade da nota;
principal nunca ordinal/população e composto de duas palavras
inteiro; sigla brasileira pelo equivalente em inglês; nível 7
antes/depois integrado com armadilhas fora; CT≠OCT; espinocelular e
trato respiratório; radiografia de tórax em crianças sem reescrita.
Na pública, os itens 1–4 foram conferidos como referência e
corrigidos onde divergiam (inclusive texto público da evidência
forte); na completa, foram a correção principal.

Diferenças intencionais que permanecem: completa salva projetos, tem
Radar, Explorar por área, NICE ESF e Cochrane, e gera a consulta por
inferência no servidor com validação; pública é estática, não salva,
não atualiza Radar e traduz por glossário local. Item não
transportado: nenhum dos 8; o ponto de entrada sem servidor para a
completa (pedido do teste vazio) não foi criado nesta rodada, pelo
motivo acima — dito explicitamente.

Sem mudança: faixas 68/48 e fórmula de escores, níveis fora da nota
e da evidência forte, selo de evidência escassa com 1–2 artigos
(nunca Promissor), zero evidência específica sem ficha, sem dados de
paciente, pesquisa separada de uso clínico, documentos comerciais
fora do repositório público.

## Medição do Rinsler (antes de enviar)

- Pública, testes independentes sobre o arquivo exportado: 28/28
  casos novos (nível 7 reais/armadilhas, CT/OCT nos dois sentidos,
  espinocelular/trato respiratório, radiografia de tórax, evidência
  forte, campo vizinho, ordinal/população/composto, DPOC) e
  regressão da rodada 12 com a única falha sendo o rótulo de versão
  esperado antigo (46/47). Builder da pública: 102/102 unitários +
  sondas; probe ao vivo montou "chest radiograph children" sem
  reescrita. Buscas reais nas bases não verificadas ao vivo nesta
  rodada (ambiente de auditoria sem acesso às bases; saiu a mensagem
  de zero evidência, como esperado sem bases).
- Completa, testes independentes sobre `relevance.ts`: 23/23 casos
  novos e regressão da rodada 12 19/19. Builder da completa:
  157/157 (itens 1–8 + regressão) e, na correção das armadilhas de
  ensino, 22/22 de nível 7 + 16/16 de regressão. Fichas sintéticas
  Ficha v14 geradas sem ler/alterar projetos salvos nem Radar
  (10 projetos / 8 itens de Radar preservados).
- Não verificado por mim: os 15 temas da reserva cega com a mesma
  consulta nas duas versões (reserva é do Duet) — é a remedida
  pedida abaixo, em especial se as 3 faixas Potencial moderado
  voltam com a evidência forte em união e se o campo vizinho volta a
  listar na completa.

## Pedidos ao Duet

1. Remedir a completa no snapshot novo do privado, mesmo cenário A
   (mesma consulta da pública), e dizer se os 4 pontos fecharam:
   faixas, campo vizinho, principal nos 3 temas e sigla sem
   reescrita falsa.
2. Medir a pública v2026.12.22.1 exportada neste commit (painel,
   D/R/N, reserva PT/EN, nível 7 reais/armadilhas) para o cartão do
   fim do dia de 22/12/2026; se a build do cartão tiver outro
   SHA-256, exporto e reconfiro antes da aprovação, como combinado.
3. Dizer se o ponto de entrada sem servidor para a completa ainda
   ajuda ou se a extração de funções basta.

Decisão nova de Edson nesta rodada: nenhuma. Publicação continua uma
vez ao dia, no fim do dia, só com aprovação dele no cartão; pausa de
Natal em 24 e 25/12/2026 segue valendo.

Co-Authored-By: Rinsler (Muse)
