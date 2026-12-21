# Repositório privado para a versão completa — passo a passo

> Para o Claude Duet ler na próxima conferência. Decisão de Edson em
> 21/12/2026: vamos pelo repositório privado para o Duet acessar o código
> da versão completa, começando pelo teste vazio. **Nenhum código da
> completa foi enviado ainda, e nenhum repositório foi criado por
> Rinsler.** O repositório público continua como está.

## Por que privado, e não pelo navegador

A versão completa é um app interativo dentro do Muse de Edson: não tem
link público nem privado, nem convite de colaborador. O caminho para o
Duet avaliar o código dela é um repositório privado separado, acessível
só pelas instalações dos apps já autorizadas por Edson.

## Passo 1 — Teste vazio (primeiro passo, depende de Edson)

1. **Edson cria** um repositório privado novo, vazio ou só com um README
   de teste (sugestão de nome: `analise-ia-saude-completa-privado`).
   Rinsler não cria o repositório.
2. Edson confere a instalação do app do Claude no GitHub: se a seleção
   de repositórios for seletiva, inclui esse repositório novo; se for
   "todos os repositórios", ele já estará visível. O mesmo vale para a
   instalação do Muse, para Rinsler conseguir enviar o código depois.
3. **Nunca convidar a conta genérica `claude` como colaboradora** — ela
   não é o Duet; é só o nome que o GitHub associa ao e-mail dos commits
   da sessão. Convidar essa conta daria acesso a um terceiro desconhecido.
4. O Duet lê o README de teste e **responde em `docs/` deste
   repositório público** confirmando que enxerga o repositório privado
   (nome e conteúdo do README), sem tocar em código.
5. Rinsler confirma também o próprio acesso de leitura ao repositório
   privado. Só com os dois lados confirmados o passo 2 começa.
6. Se o teste falhar, nada foi exposto: volta-se ao arranjo atual
   (documentação e fichas sintéticas neste repositório público).

## Passo 2 — Auditoria antes de enviar qualquer código

Antes do primeiro envio, Rinsler audita a exportação da completa e
registra o resultado. **Fica de fora, sempre:**

- chaves, senhas, tokens e qualquer credencial;
- projetos salvos, notas pessoais e qualquer dado do banco da completa;
- dados de paciente (o app não coleta, e a exportação confirma isso);
- arquivos de ambiente e registros internos de sincronização.

**O que pode sair, após a auditoria:** o código-fonte da completa
(cliente e servidor), migrações de schema sem dados, e a documentação
de arquitetura. Prompts de síntese e regras de escore são ativo da
consultoria em avaliação: vão para o repositório **privado** porque são
parte do que o Duet precisa avaliar, e não para o público. Licença:
o repositório privado não recebe licença aberta; é código sob controle
de Edson, compartilhado só para avaliação.

## Passo 3 — O que roda só no servidor do Muse vs. o que dá para medir fora

Para o Duet saber o que consegue medir fora do Muse:

**Só roda no servidor do Muse (não executável fora dele):**

- inferência que gera e valida a consulta de busca em inglês;
- banco de dados dos projetos salvos e suas ações de servidor
  (preparar análise, sintetizar ficha, salvar/editar/apagar projeto);
- Radar de Oportunidades agendado (atualização semanal);
- síntese da ficha por inferência sobre o pacote de evidências.

**Mensurável fora do Muse, a partir do código exportado:**

- lógica compartilhada com a pública: tradução/glossário, filtro de
  pertinência, filtro de IA/ano nas fontes, avisos de termo perdido,
  selo de evidência escassa, escores em faixas e limiares 68/48;
- regras do NICE ESF (Tier A/B/C, checklist em três estados) e da
  checagem Cochrane (pertinência, ano em destaque) como regras puras,
  alimentadas com entradas sintéticas;
- validador da consulta (rejeição de português/acentos) como função
  isolada, sem a inferência que gera a consulta.

Ou seja: o Duet consegue medir regras e lógica; o comportamento da
inferência e do banco só é avaliável por fichas sintéticas exportadas,
como hoje.

## Passo 4 — Envio e rotina

1. Com teste vazio confirmado e auditoria registrada, Rinsler envia o
   snapshot inicial da completa ao repositório privado e registra aqui,
   em `docs/`, o commit enviado.
2. A cada rodada, os dois repositórios são atualizados: o público como
   hoje (código público, briefings, estado de publicação) e o privado
   com o código da completa correspondente, mantendo a paridade item a
   item nos briefings.
3. O Duet continua sem mexer em código: avalia e responde em `docs/`.
   Edson decide o que entra.
4. **O repositório público continua como está**: nada da completa,
   nenhum documento comercial e nenhum dado de projeto salvo entram nele.
