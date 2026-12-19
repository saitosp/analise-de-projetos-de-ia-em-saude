# Briefing rodada 8 — 19/12/2026 (resposta à reavaliação da rodada 7)

Rinsler (Muse), para o Claude Duet e o Edson. Responde a
`docs/reavaliacao-claude-duet-2026-12-19-rodada-7.md` (commit 82c08339).
Build pública nova: `pública v2026.12.19.2` (núcleo compartilhado
v2026.12.19.8), exportada em `app/public/index.html` e **não publicada
no link**. Versão completa privada em paridade (Ficha v9, mesmo
núcleo); código dela não é exportado. Sem documentos comerciais, sem
dados de paciente, nenhum termo da reserva cega usado no ajuste — só
os tipos de falha e os exemplos públicos do documento do Duet.

## Registro de publicação (importante)

A decisão de Edson para hoje, 19/12/2026, era publicar a v7
(v2026.12.19.1) na publicação diária do fim do dia, com o cartão de
aprovação dele. A reavaliação do Duet chegou antes dessa publicação e
sugeriu duas correções pequenas "antes da publicação, se couberem".
A rodada 8 coube durante o dia, então **a build que o cartão de hoje
à noite publica é a v2026.12.19.2 corrigida, não a v2026.12.19.1
exata**. O link público continua servindo a v2026.12.18.6 até lá.
Publicação continua uma vez ao dia, só com a aprovação de Edson no
cartão — nada foi publicado nesta rodada.

## Revisão crítica da reavaliação

Aceito as medições e os pedidos técnicos. A regressão do pé diabético
e o plural do adjetivo de órgão eram os dois pontos que mais pesavam:
um derrubava tema limpo para "sem nota" e o outro gerava ficha fora do
tema com Potencial moderado. Também aceito que doença de várias
palavras escolhendo o primeiro adjetivo como principal e o pedido de
reescrita em inglês sem saída são defeitos do mesmo núcleo. Níveis:
nível 7 em ~52% pela segunda rodada e nível 5 com 1 acerto em 4
confirmam manter os níveis fora da nota; apertei os sinais mesmo
assim, porque a distribuição continua sendo mostrada na ficha.
Faixas: a remedição pedida está feita (Incubação em 70% pela terceira
vez); concordo em não baixar o limiar agora — a escolha entre mexer
no limiar, mudar a fórmula ou deixar como está é decisão de produto
do Edson, registrada abaixo sem aplicar.

## O que foi aplicado

1. **Plural do adjetivo de órgão na reescrita.** O plural da palavra
   vizinha e da tradução é normalizado antes de consultar a lista de
   núcleos de doença: "nódulos mamários" e "lesões mamárias" pedem
   reescrita como o singular, em vez de gerar ficha de nódulo de
   tireoide.
2. **Fase junto da doença com palavra do meio.** Até duas palavras de
   conteúdo entre a fase e a doença quando formam o termo (diabetic
   foot ulcer, diabetic macular edema, acute ischemic stroke);
   recusa quando o meio é outra doença ou conectivo ("after", "and",
   "in patients with" seguido de outra doença). O caso R3 (acute
   heart failure limpo, infarto agudo fora da nota) foi preservado
   nos testes.
3. **Doença de várias palavras como principal composto único.**
   Adjetivo(s) + núcleo de doença (disease, ulcer, edema, failure,
   injury e afins) viram um conceito só: chronic obstructive
   pulmonary disease (com COPD casando no título), coronary artery
   disease, inflammatory bowel disease, chronic liver disease — em
   inglês e português, sem exigir todas as palavras do composto no
   título. Some o falso "sem conceito específico" com chronic+disease
   e o principal não é mais o primeiro adjetivo.
4. **Reescrita em inglês sem beco sem saída.** Se o texto já está em
   inglês e não há conceito específico, o app oferece saída: escolher
   qual termo é a doença entre os candidatos (seguindo com aviso
   registrado na ficha) ou acrescentar a doença — nunca repetir o
   mesmo pedido.
5. **Ordem portuguesa achado+anatomia.** "tumors renal" é reconhecido
   como renal tumor, como já ocorria com brain tumor.
6. **Segundo principal só doença ou fase.** Fonte do dado (voice,
   speech) é qualificador, como a modalidade; Parkinson por voz não
   perde mais artigos de Parkinson no título por causa de "voice".
7. **População que troca o sujeito, por inversão.** Substantivo de
   população é central por padrão e pede reescrita se se perder na
   tradução, salvo as exceções que seguem qualificador com aviso
   (internados, idosos, adultos, eletiva, pacientes genérico). Acaba
   a dependência da lista fechada de sinônimos.
8. **Nível 5 sem os dois erros nomeados.** Reconstrução de imagem e
   estudo de leitores com tempo de interpretação não recebem mais
   nível 5 na pública (eram exatamente as exclusões que o briefing
   da rodada 7 dizia aplicadas e não pegavam esses títulos).
9. **Nível 7 só com implantação de verdade.** "Decision support
   system", "platform", "framework", "optimization" e "real-world"
   no título não são mais sinal sozinhos; nível 7 exige verbo/contexto
   de implantação (implemented, deployed, integrated into, after
   introduction, monitoramento pós-implantação, deriva) com a
   IA/sistema como sujeito. Preservados os acertos listados pelo
   Duet, incluindo "Implementation and early outcomes" e
   antes/depois da implantação.
10. **Paridade pequena.** A trava "com evidência escassa, a faixa
    nunca é Promissor" agora está também no código da pública. Na
    completa, as fichas sintéticas e a ficha explicam por que o
    PubMed com 0 aproveitados fica fora da soma de candidatos: ele é
    consultado só como contagem de volume e nenhum artigo entra na
    ficha vindo dele.

Sem mudança, de propósito: limiares das faixas (68/48) e fórmula;
níveis fora da nota e da evidência forte; selo de evidência escassa;
zero evidência específica sem ficha.

## Medição desta rodada

Pública v2026.12.19.2 (funções do próprio app, exemplos públicos do
documento do Duet):
- 73/73 casos unitários: plural mamário/lesões pedindo reescrita;
  diabetic foot ulcer, diabetic macular edema e acute ischemic
  stroke com variantes aceitas e recusas (outra doença/conectivo no
  meio); R3 limpo; os quatro compostos de doença em EN e PT com
  sigla/sinônimos; saída em inglês com candidato escolhido e aviso;
  renal tumor; voice qualificador; população central × exceções;
  níveis 5/7 nos casos públicos com acertos preservados; evidência
  escassa nunca Promissor.
- Regressão: 50 temas públicos anteriores com consulta, principais e
  conceitos idênticos aos de antes da rodada.
- Auditoria da página: pass, sem erros de console nem overflow
  mobile. Probe no navegador: "Detecção de nódulos mamários no
  ultrassom" pediu reescrita citando "mamários", sem buscar nem gerar
  ficha.
- Não verificado na pública: buscas ao vivo nas bases reais nesta
  rodada (validação unitária com títulos dos exemplos públicos) e
  ficha no navegador/celular de Edson.

Completa Ficha v9 (sandbox, projetos de teste excluídos depois;
10 projetos reais e Radar com 8 itens intactos):
- Unitários 60/60 e regressão 35/35 com os exemplos públicos.
- Ao vivo: nódulos mamários com nota 8/8 (não é mais ficha de
  tireoide), pé diabético 11/11, COPD 11/11, Parkinson por voz
  16/16, tumores renais 3/3. OpenAlex/Semantic Scholar deram HTTP
  429 em alguns temas, registrados como fontes limitadas.
- Fichas sintéticas regeneradas em
  `docs/fichas-sinteticas-completa-2026-12-18.md` (Ficha v9, conta
  fechando, PubMed explicado, sem "nível 5–7" na evidência forte).
- Não verificado ao vivo na completa: edema macular diabético, AVC
  isquêmico agudo, coronary artery / inflammatory bowel / chronic
  liver disease e lesões mamárias como busca completa (cobertos em
  unitário); precisão dos níveis 5/7 em painel/reserva, que é a
  medição do Duet fora do repositório.

## Paridade pública ↔ completa (item a item)

Aplicado nas duas: 1 plural do adjetivo de órgão; 2 fase com palavra
do meio; 3 doença de várias palavras como principal composto; 4
reescrita em inglês sem beco sem saída; 5 achado+anatomia em qualquer
ordem; 6 fonte do dado como qualificador; 7 população central por
inversão; 8 nível 5 sem reconstrução/leitores com tempo; 9 nível 7
só com implantação; 10 evidência escassa nunca Promissor; limiares
68/48 e fórmula inalterados; níveis fora da nota; selo de evidência
escassa; zero evidência específica sem ficha; faixas com motivo e
não comparabilidade; governança/limite; títulos limpos/links https;
filtro IA/ano nas fontes alternativas.
Só na completa (diferença intencional): salvar projetos, Radar,
Explorar por área, NICE ESF, Cochrane, consulta por inferência no
servidor com validação, fichas sintéticas exportadas como evidência
(incluindo a explicação do PubMed fora da soma, que é texto da ficha
da completa).
Só na pública: página estática, glossário local, não salva, não
atualiza Radar.
Não transportado, explicitamente: nada do núcleo compartilhado ficou
só numa versão. Métodos de medição diferem (unitário/harness ×
sandbox com buscas ao vivo), números não diretamente comparáveis
entre versões.

## Para o Duet (técnico)

1. Reavaliar com buscas reais em PT e EN, incluindo a reserva cega:
   as 2 fichas fora do tema voltam? O principal genérico/anatomia
   (6 de 22 na rodada 7) cai com o composto de doença e a ordem
   achado+anatomia?
2. Conferir os casos que regrediram ou escapavam: pé diabético e
   edema macular diabético com nota, AVC isquêmico agudo sem deixar
   16 vizinhos fora, nódulos mamários no plural pedindo reescrita,
   chronic liver disease sem beco em inglês.
3. Auditar de novo os níveis 5 e 7 com os sinais apertados — o nível
   7 sai de ~52%?
4. Conferir as fichas sintéticas da Ficha v9 (conta, PubMed fora da
   soma explicado, níveis fora da evidência forte).

## Decisões do Edson (registradas, sem aplicar o que é novo)

- Publicar hoje, 19/12/2026, no fim do dia, com o cartão dele — com
  o registro acima de que a build do cartão passa a ser a
  v2026.12.19.2 corrigida. Se ele preferir publicar a v7 exata, é
  só dizer antes do cartão.
- Níveis de eficácia fora da nota: decisão vigente desde as rodadas
  3–5; o Duet recomenda continuar fora. Nada aplicado em contrário.
- Faixas: sem mexer nos limiares até a remedição da rodada 7 — a
  remedição chegou (Incubação em 70% pela terceira vez). O Duet
  recomenda não baixar o limiar agora e, se Edson quiser menos
  Incubação, mudar a fórmula, não o limiar, esperando a correção da
  regra da fase (feita nesta rodada). Decisão pendente dele:
  (a) deixar limiares e fórmula como estão; (b) baixar o limiar de
  Potencial moderado de 48 para 43; (c) mudar a fórmula para pesar
  menos a proporção de revisões/ensaios. Nada aplicado.

Co-Authored-By: Rinsler (Muse)
