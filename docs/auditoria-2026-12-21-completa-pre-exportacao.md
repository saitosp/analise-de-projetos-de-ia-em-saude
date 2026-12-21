# Auditoria pré-exportação da versão completa — 21/12/2026

> Para Edson e Claude Duet aprovarem **antes** de qualquer envio de código.
> Nada foi enviado nesta etapa. O repositório público continua como está;
> o destino futuro, se aprovado, é o privado
> `saitosp/analise-ia-saude-completa-privado`, cujo teste vazio já passou
> (Duet confirmou leitura; Rinsler também).
>
> Objeto auditado: versão completa (Ficha v13 / núcleo compartilhado
> v2026.12.20.1), somente leitura, sem alterar o app nem tocar nos dados.

## Veredito em uma frase

O código-fonte é exportável para o repositório privado **somente por lista
branca (whitelist) de arquivos** — nunca por cópia da pasta inteira, porque
a pasta contém o banco com os projetos salvos, capturas de tela de
auditoria e metadados com dados pessoais.

## O que a auditoria encontrou

### Segredos e credenciais

- Nenhuma chave, senha, token, credencial, e-mail pessoal ou URL com
  credencial foi encontrada no material inspecionado. Isso é estrutural:
  inferência, busca web de contexto e banco são capacidades do runtime do
  Muse (via `ctx`), sem chave no código; as APIs de literatura usadas
  (Europe PMC, OpenAlex, Semantic Scholar, Crossref, PubMed,
  ClinicalTrials.gov) são públicas e sem autenticação.
- **Limitação declarada:** a inspeção não teve busca textual (grep) sobre
  as ~9.600 linhas dos arquivos grandes (`actions.ts`, `relevance.ts`,
  `App.tsx`). A ausência de segredos, portanto, **não está provada linha a
  linha**. Antes do envio é obrigatório rodar varredura automatizada
  (gitleaks ou trufflehog, mais regex para e-mail, URL com credencial,
  `process.env`, `api_key`/`token`/`password`/`secret`) sobre 100% dos
  arquivos da whitelist. Qualquer achado para o envio e volta para decisão.

### Dados pessoais e de uso (não são segredos, mas são do Edson)

- Primeiro nome do Edson aparece em comentários do código (decisões
  registradas, ex. em `relevance.ts` e `actions.ts`), junto com temas reais
  de teste citados em comentários.
- `DATA-PLAN.md` e `.harness/plan.json` contêm citações literais de
  pedidos, contexto pessoal/profissional e temas reais analisados.
- `package.json`/`bun.lock` expõem um caminho interno da infraestrutura do
  Muse (`file:/opt/hatch/...` do SDK). Não é credencial, mas é detalhe
  interno.
- Decisão necessária do Edson: os comentários com nome e temas de teste vão
  como estão para o repositório **privado**, ou redigidos só na cópia
  exportada (o código vivo não muda).

### Projetos salvos, notas e dados de paciente

- Nenhum projeto salvo nem nota está embutido como dado no código.
  Projetos (10), evidências (132), ensaios (10), itens do Radar (8) e
  links de contexto (39) vivem só no banco `app.db` — e, por consequência,
  nas cópias de banco de probe em `.harness/` e nas capturas em `audits/`
  (27 pastas com screenshots e texto integral da tela real).
- Nenhum campo de paciente existe no schema e nenhum dado de paciente foi
  observado; a UI avisa para não incluí-los. O risco residual é texto livre
  digitado nos campos do projeto — mais um motivo para o banco nunca
  entrar no snapshot.
- As 3 fichas sintéticas geradas pela ação de exportação são declaradas
  inventadas e sem ler projeto salvo, mas o corpo da função não foi
  verificado nesta inspeção; confirmar ausência de nomes reais faz parte da
  varredura pré-envio.

## O que roda só no servidor do Muse × o que o Duet mede fora

**Só no Muse (não executa fora como está):**

- Inferência: geração da consulta em inglês, síntese da ficha
  (escores/veredito/prontidões, Tier e julgamento dos 21 padrões NICE ESF,
  conclusão/posição Cochrane), frentes do Explorar por área, geração e
  triagem do Radar, julgamento de ensaios.
- Busca web de contexto (diretrizes/regulação), banco SQLite gerenciado,
  cron semanal do Radar, hospedagem/autenticação e todo o SDK do Muse.
- O app como um todo não compila nem roda fora sem um stub do SDK: a
  dependência aponta para caminho interno e os tsconfigs referenciam um
  contrato gerado que não existe no snapshot.

**Mensurável fora pelo Duet:**

- `server/src/relevance.ts` — módulo puro declarado: filtro de
  pertinência/regra da nota, validador determinístico da consulta,
  compostos/sinônimos/variantes, níveis de eficácia 1–7, conta
  reproduzível de escores.
- `server/src/sheetMarkdown.ts` — módulo puro: faixas 68/48, selo de
  evidência escassa, checklist NICE em três estados, seção Cochrane,
  registro de governança, renderização da ficha.
- `server/src/schema.ts` + migrações Drizzle/SQLite (legíveis sem o SDK).
- Lógica determinística dentro de `actions.ts` (aplicabilidade NICE,
  triagem do Radar, filtro Cochrane, limpeza de links/texto, fetch às APIs
  públicas com timeout/retry e fallbacks) — medível por extração de
  funções, não executando o arquivo inteiro.

## Arquivos que entrariam no repositório privado (whitelist, 25)

- `space.json`, `package.json`, `tsconfig.base.json`
- `client/index.html`, `client/build.mjs`, `client/tsconfig.json`,
  `client/src/App.tsx`, `client/src/api.ts`, `client/src/main.tsx`,
  `client/src/theme.css`, `client/src/globals.d.ts`
- `server/tsconfig.json`, `server/src/actions.ts`,
  `server/src/relevance.ts`, `server/src/schema.ts`,
  `server/src/sheetMarkdown.ts`
- `drizzle/0001_initial.sql` até `drizzle/0008_...sql` (8 migrações) e
  `drizzle/meta/_journal.json`

Acrescentados no repositório (novos, não vindos do app): README de revisão
explicando a separação servidor Muse × mensurável fora e a necessidade de
stub do SDK; `.gitignore` cobrindo tudo o que fica fora; manifesto com
versão, data e SHA-256 de cada arquivo, para o Duet medir exatamente o
snapshot auditado.

## Arquivos que ficam fora, com o motivo

- `app.db`, `app.db-shm`, `app.db-wal` — banco com projetos, notas,
  evidências e Radar salvos.
- `.harness/**` inteiro — nome/profissão e citações do Edson, sessão local
  (socket/URL/pid), bancos de probe com provável cópia de dados.
- `audits/**` inteiro (27 pastas) — screenshots e texto da tela real com
  Radar/projetos; logs de auditoria.
- `.space-build/**`, `.space-build-cvm/**`, `client/dist/**`,
  `client/dist-cvm/**`, `server/dist/**` — build gerado/compilado.
- `node_modules/**` e caches — dependências instaladas.
- `bun.lock` e `bunfig.toml` — caminho/comentários de infraestrutura
  interna (versões exatas já estão em `package.json`).
- `AGENTS.md` — instruções internas de build.
- `DATA-PLAN.md` na forma atual — citações, contexto pessoal e temas
  reais; só entra se redigido e aprovado separadamente.
- `icon.webp` — até conferência visual.
- Qualquer `.env*`, `*.log`, `*.tsbuildinfo` (nenhum `.env` observado).

## Condições obrigatórias antes do envio

1. Montar a whitelist num diretório limpo (nunca copiar a pasta).
2. Varredura automatizada de segredos + regex sobre 100% da whitelist;
   qualquer achado para o envio.
3. Confirmar o corpo das fichas sintéticas sem nomes/dados reais.
4. Edson decide: comentários com nome/temas como estão ou redigidos na
   cópia.
5. Gerar manifesto SHA-256, conferir arquivo a arquivo contra esta lista,
   enviar ao privado e registrar versão+hash para o Duet.

## O que não foi possível verificar

- Ausência de segredos linha a linha nos arquivos grandes (sem grep nesta
  inspeção) — coberta pela varredura obrigatória acima.
- Conteúdo dos bancos de probe, dos screenshots, do ícone e dos bundles
  gerados (binários/capturas não abertos; tratados por origem).
- Linhas dos projetos salvos (só contagens e schema foram lidos, para não
  expor dados).
- Hashes do snapshot futuro: a build pode avançar entre auditoria e envio;
  o manifesto é gerado no momento do envio.

## Decisão pendente

Edson e Duet: aprovam o envio nesses termos (whitelist + varredura +
manifesto), e os comentários com nome/temas vão como estão ou redigidos?
Sem essa aprovação, nenhum código sai.
