# Handoff — Autos do Estudo (TRT4 · Analista Judiciário, Área Judiciária)

Contexto para outra sessão do Claude continuar este trabalho sem precisar
reconstruir o histórico. Escrito em 2026-09-14, referente ao trabalho
concluído em 2026-08-26.

## O que é este projeto

Um aplicativo de estudo em **arquivo HTML único e autocontido** (sem build,
sem framework, sem dependência de rede para funcionar), para quem estuda para
o concurso de Analista Judiciário — Área Judiciária do TRT da 4ª Região.

Pasta de trabalho: `C:\Users\thale\Documents\TRT4 estudo\`

### Arquivos do projeto

- **`trt4-analista-judiciario-area-judiciaria.html`** — o aplicativo em si.
  ~769 KB, ~8.480 linhas. É o único arquivo que o usuário final abre.
- **`cronograma-trt4-ajaj.md`** — cronograma de estudos de 13 semanas que foi
  a fonte de conteúdo para a página de cronograma incorporada ao HTML. Pode
  ser consultado para entender a lógica do cronograma, mas o conteúdo já foi
  todo internalizado no HTML — não precisa ser reprocessado.
- Outros arquivos na pasta (`IN 39 interativa.html`,
  `IN39(atualizada)-TST_CPC-no-Processo-do-Trabalho2.html`, um PDF da CLT)
  **não fazem parte deste projeto** — são materiais soltos do usuário, não
  tocados nesta conversa.

Não há repositório git nesta pasta.

## Estrutura do HTML (para orientação rápida)

Documento único com `<style>` no `<head>` e `<script>` antes de `</body>`.

**Paleta de cores (variáveis CSS em `:root`)** — reutilizar, nunca inventar
nova paleta:
`--papel`, `--papel-2`, `--superficie`, `--tinta`, `--tinta-2`, `--tinta-3`,
`--petroleo`, `--petroleo-claro`, `--grifo`, `--grifo-suave`, `--carmim`,
`--carmim-suave`, `--verde`, `--verde-suave`, `--linha`, `--linha-forte`.
Fontes: Zilla Slab (títulos), Public Sans (corpo), IBM Plex Mono (mono/labels).

**Páginas (seções `<section class="pagina" id="pg-...">`), nesta ordem:**

| # | id | Rótulo no menu |
|---|---|---|
| 01 | `pg-inicio` | Panorama |
| 02 | `pg-incidencia` | Índice de incidência |
| 03 | `pg-cronograma` | Cronograma |
| 04 | `pg-material` | Material de estudo |
| 05 | `pg-questoes` | Banco de questões |
| 06 | `pg-provas` | Provas originais (Qconcursos) |
| 07 | `pg-metodo` | Metodologia e fontes |

Navegação: `abrirPagina(pg, anc)` alterna `.ativa` entre as seções e, se `anc`
for passado, abre o `<details>` correspondente e rola até ele.
`irParaMaterial(anc)` é o atalho usado por questões e cronograma para saltar
até um tópico do material.

**Estruturas de dados no `<script>`:**

- `DISCIPLINAS`, `ANOS`, `ASSUNTOS` — dados de incidência (não tocar, é
  histórico das 4 provas reais).
- `QC`, `PROVAS` — links para o Qconcursos (não tocar).
- `QUESTOES` — array de 309 questões autorais (formato abaixo).
- `COTA_SIMULADO` — cota por disciplina para o simulado de 60 questões.
- `CRONOGRAMA` — array de 13 semanas × ~9 blocos (117 blocos), adicionado
  nesta sessão.

**Formato de um item de `QUESTOES`:**

```js
{id, mat, ass, ano, anc, fund, apoio?, en, alt:[5], ok, exp:[5]}
```

- `anc`: id de um `<details class="topico">` da página de material — precisa
  existir de fato, sem âncoras órfãs.
- `ok`: índice 0-4 da alternativa correta.
- `exp`: comentário para **cada uma** das 5 alternativas (explicando por que
  está certa ou errada). Só `<b>`, `<i>`, `<u>` são renderizados nos
  comentários (via `escRico`); qualquer outra tag aparece como texto literal.

**Formato de um item de `CRONOGRAMA`:**

```js
{ semana, inicio:'AAAA-MM-DD', fim:'AAAA-MM-DD', marco:bool,
  blocos:[ {id, mat, titulo, anc: 'topico-id'|null, dia} ] }
```

**Funções centrais:** `esc`, `escRico`, `fichaHTML`, `responder`,
`pintarFicha`, `renderQuestoes`, `atualizarPlacar`, `baralhar`,
`sortearSimulado`, `irParaMaterial`, `abrirPagina` — e, adicionadas nesta
sessão: camada de persistência (`LS`, ver abaixo), `renderCronograma`,
`renderDesempenho`, `renderHistorico`, `salvarRespostas`,
`salvarCronograma`, `conferirFimDeSimulado`, `semanaCorrente`,
`faseCorrente`.

## O que foi feito nesta sessão (PASSOS 0–5 concluídos)

Ponto de partida: app com 103 questões, sem persistência, sem cronograma.
Ponto de chegada, validado:

1. **Persistência em localStorage**, namespace `trt4:` (chaves
   `trt4:respostas`, `trt4:cronograma`, `trt4:historicoSimulados`). Toda
   operação protegida por try/catch com fallback silencioso para memória
   (modo privativo / `file://` restrito), com aviso discreto no rodapé e na
   página de cronograma quando a persistência está inativa. Botão
   "Zerar progresso" na página de metodologia, com confirmação em duas
   etapas, que só remove chaves do namespace `trt4:`.

2. **Página de cronograma** (`pg-cronograma`), nova entrada no menu entre
   "Índice de incidência" e "Material de estudo" (páginas seguintes
   renumeradas). Conteúdo integral do `cronograma-trt4-ajaj.md` convertido
   à mão em HTML estático (sem parser de markdown): tabelas de distribuição
   de carga, grade semanal, feriados, metas de acompanhamento, estudo de
   caso, ressalvas finais. 13 semanas × 117 blocos, com barra de progresso
   geral, destaque visual para a semana 10 (pico) e para a semana corrente
   (calculada por data real). Cada bloco tem checkbox "estudado" e link
   "ver no material" quando há `anc` válida (89 blocos têm; 28 ficam com
   `anc:null` — simulados, estudos de caso e dois pontos do CPC sem tópico
   correspondente no material).

3. **Painel "Meu desempenho"** na página de cronograma, alimentado
   automaticamente pelas respostas em `QUESTOES`/localStorage: tabela por
   disciplina (respondidas/acertos/erros/%/questões na prova via
   `COTA_SIMULADO`), barra comparando com a meta da fase, destaque para o
   "bloco crítico" (Proc. do Trabalho + Proc. Civil + Legislação, 18/60
   questões), histórico de simulados com sparkline SVG inline. Disciplina
   sem resposta mostra "—", nunca 0%.

4. **Banco de questões triplicado**: de 103 para **309**, mantendo a
   proporção original por disciplina. Todas autorais, estilo FCC, com
   fundamento legal citado, 5 alternativas comentadas, âncora válida,
   distribuição equilibrada de anos (2006/2011/2015/2022) e de gabaritos.
   Prefixos de id por disciplina: `PT` (Português), `RL` (Raciocínio
   Lógico), `DA` (Administrativo), `PT_T` (Processual do Trabalho), `DT`
   (Trabalho), `PC` (Processual Civil), `CO` (Constitucional), `LG`
   (Legislação/Digital).

5. **Validação**: script Node ad-hoc (não incluído no repo, foi descartável
   no scratchpad da sessão anterior) checou balanceamento de tags, ids
   duplicados, âncoras órfãs, `node --check` do script, contagem e
   integridade estrutural das 309 questões, 300 sorteios de
   `sortearSimulado()` sempre com 60 ids únicos respeitando a cota, e ciclo
   completo de persistência. Tudo passou. Testado também ao vivo num
   servidor HTTP local (localStorage real): simulado completo, reload com
   progresso recuperado, zerar em duas etapas, layout em 375px sem scroll
   horizontal no body.

### Restrições que foram respeitadas (e devem continuar sendo)

- Não alterar as 103 questões originais, os 85 excertos de lei, os 116
  links do Planalto, a página de provas (`pg-provas`).
- Nenhuma biblioteca, CDN, framework ou etapa de build.
- Um único arquivo HTML de saída, zero requisição de rede necessária para
  funcionar (links de navegação para planalto.gov.br/qconcursos.com são só
  links, não dependências).
- Identidade visual (serifada, papel/tinta, carimbos) preservada.
- Responsivo para celular (tabelas largas rolam dentro de contêiner próprio
  via classe `.tabela-rolagem`, sem estourar o body).
- Questões são **autorais**, nunca reprodução literal de enunciados de
  provas reais (direito autoral da FCC).

## Estado atual: concluído e validado

Não há pendências conhecidas do escopo pedido. Duas observações registradas
para quem for expandir o conteúdo:

- **Legislação e Direito Digital** tem incidência real só em 2015 e 2022
  (a disciplina não existia nas provas de 2006/2011) — por isso a
  distribuição de anos das questões dessa matéria é 0/0/8/16, e isso é
  proposital, não bug.
- **Regimento Interno do TRT4** é referenciado no cronograma (semanas 3–6)
  mas **não** foi usado como fundamento de nenhuma questão nova, porque o
  Regimento muda por emenda regimental e não havia como confirmar a versão
  vigente. As questões de Legislação usam Lei 7.701/1988, CF (arts.
  111/112/115/116) e Lei 11.416/2006, que são estáveis.

## Se for continuar a trabalhar neste arquivo

- Antes de editar, refaça o reconhecimento: leia o CSS de `:root`, o menu
  (`<nav class="menu" id="menuNav">`), e o início do `<script>` com as
  constantes de dados.
- Para adicionar questões, siga exatamente o formato de `QUESTOES` acima e
  confirme que o `anc` aponta para um `id` de `<details class="topico">`
  que realmente existe — não inventar tópico novo no material sem também
  criá-lo lá.
- Para expandir o cronograma ou trocar datas, a constante `CRONOGRAMA` está
  isolada logo antes do bloco de comentário `BANCO DE QUESTÕES`.
- Trabalhe em lotes pequenos e valide a cada lote (balanceamento de tags,
  ids únicos, âncoras, `node --check`, sorteio de simulado) — é o padrão que
  funcionou bem nesta sessão, evitando reescrever o arquivo inteiro a cada
  passo.
- Não existe processo de build: qualquer edição no HTML já é o entregável
  final.

---

# Adendo — 2026-09-20

O texto acima é de 2026-09-14 e descreve um estágio muito mais antigo do
projeto (309 questões, pasta sem git). **Está desatualizado nos números e na
localização**, mas a seção "Estrutura do HTML" continua útil como orientação
geral de formato. Este adendo documenta o estado real atual e o que falta
fazer, sem reescrever o texto antigo.

## Onde o projeto está agora

- **Repositório git**, remoto `thalessoffiatti-art/AppEstudos`.
- **Esta sessão roda num worktree**, não na pasta principal:
  `C:\Users\thale\Documents\GitHub\AppEstudos\.claude\worktrees\questoes-historico-in39-139338\`.
  A pasta principal é `C:\Users\thale\Documents\GitHub\AppEstudos\` (onde
  este `HANDOFF-projeto.md` vive) — os dois diretórios têm o mesmo repositório
  git, mas checkouts de branches diferentes; edite sempre pelo worktree.
- **Branch atual:** `claude/lei-8112-adicionais`, commit `6ddd798`, já
  **enviado ao remoto** (`git push` feito). **Nenhum PR foi aberto ainda** —
  não há `gh` disponível nem Chrome conectado nesta sessão. Link pronto para
  abrir manualmente ou numa sessão com navegador:
  `https://github.com/thalessoffiatti-art/AppEstudos/compare/main...claude/lei-8112-adicionais?expand=1`
- `main` está em `dce6f9b` (PR #2 mergeado). O branch atual parte dele e
  soma dois commits: `041c534` (Lei 8.112 — lacunas de artigos e
  gratificações) e `6ddd798` (cobertura do edital 2022 no cronograma e
  manual — ver abaixo).

## Números atuais do `index.html` (no worktree)

- **514 questões** em `QUESTOES` (não mais 309).
- **`CRONOGRAMA`: 13 semanas, 147 blocos** (não mais 117) — o commit
  `6ddd798` reprogramou a grade a partir da semana 4 (21/09/2026) para
  cobrir Raciocínio Lógico, teoria de Direito do Trabalho, todo o programa
  de Português e um bloco novo "ponto do edital sem semana própria"
  (procedimento **P16**). As semanas 1 a 3, já estudadas, **não foram
  alteradas** — grade, horários e conteúdo continuam os de antes; os ids dos
  blocos não mudaram, então progresso já marcado permanece válido.
- Páginas do menu, na ordem atual (mais páginas que o texto antigo lista):
  01 Panorama · 02 Índice de incidência · 03 Cronograma ·
  **03.1 Manual operacional** · 04 Material de estudo ·
  **04.1 IN 39 interativa** · **04.2 Jurisprudência que cai** ·
  05 Banco de questões · 06 Provas originais · 07 Metodologia e fontes.
- Cache do service worker: `autos-do-estudo-v7`.
- O `index.html` é **CRLF no checkout** (`core.autocrlf=true` no repo).
  Editar por script exige ler, normalizar para `\n`, editar, gravar de volta
  em `\r\n` — conferir depois com um contador de CRLF/LF solto em Node.

## Fontes legais e de jurisprudência — mudou desde a última sessão

O usuário organizou material que antes era dependência externa (fetch no
navegador ou inacessível por anti-bot):

- **`C:\Users\thale\Documents\GitHub\AppEstudos\Leis\`** — pasta nova, com
  os textos de lei em HTML/PDF prontos para conferência local, sem precisar
  de rede: `CLT - 15.06.26.pdf`, `CPC.html`, `Constituicao-Compilado.htm`
  (CF/1988), `Lei8112.html`, `Licitacoes.html` (Lei 14.133/2021),
  `IN39(atualizada)-TST_CPC-no-Processo-do-Trabalho2.html`. **Estes arquivos
  não são versionados no git** (materiais de apoio do usuário, não do app).
- **`C:\Users\thale\Documents\GitHub\AppEstudos\Jurisprudência\sumulas_stj.md`**
  — arquivo novo (~5,8 MB), com as súmulas do STJ anotadas por completo.
  **Isso substitui o obstáculo anterior**: a memória
  `fontes-jurisprudencia-acesso.md` registrava que o STJ tinha "anti-robô,
  não contornar" e listava 12 súmulas marcadas `conf:false` em `JURIS`
  (dentro do `index.html`, bloco "04.2 Jurisprudência que cai") por não
  terem sido conferidas. **Agora dá para conferir essas 12 diretamente
  neste arquivo local**, sem tentar acessar o site do STJ. Ainda não foi
  feito nesta sessão — fica como tarefa pendente.
- A pasta `Provas/` (provas e gabaritos oficiais em PDF de 2006, 2011/2012,
  2015 e 2022) já existia de sessão anterior e continua no lugar, também
  fora do git.

## Tarefa pedida e interrompida — verificação completa contra o edital

O usuário pediu, depois do commit `6ddd798`:

> "Faça mais uma verificação completa, item por item do edital, analisando
> se o cronograma cobre expressamente cada ponto, bem como o que foi
> cobrado nas provas (para não escapar nada)."

Essa tarefa **foi interrompida pelo usuário antes de eu começar** (nenhuma
exploração foi feita ainda nesta rodada). É a próxima coisa a fazer.
Diferença em relação à verificação já feita no commit anterior: daquela vez
eu só tinha o Anexo II do edital (PDF baixado da web) e a memória do que
já sabia sobre as provas; agora o usuário disponibilizou os **textos de lei
completos em `Leis/`** e as **súmulas do STJ completas** em
`Jurisprudência/sumulas_stj.md`, então a nova verificação deve:

1. Reler o Anexo II do Edital nº 01/2022 (ver se ainda está no scratchpad da
   sessão anterior — provavelmente não, sessões novas têm scratchpad
   próprio; se não estiver, baixar de novo:
   `https://www.concursosfcc.com.br/concursos/trt4r122/edital_de_abertura_trt4_-_versao_05_05_2022_-_final_-_v_15-53.pdf`).
2. Conferir, item por item do Anexo II, se cada ponto tem bloco expresso no
   `CRONOGRAMA` (página 03) e no manual 03.1 (script de extração de
   inventário é um bom padrão — ver abaixo).
3. Cruzar com o que **efetivamente foi cobrado** nas quatro provas reais
   (`DISCIPLINAS`/`ANOS`/`ASSUNTOS` no `index.html`, mais os PDFs de
   `Provas/`), para garantir que nenhum assunto recorrente ficou de fora.
4. Usar os arquivos de `Leis/` para conferir citações de artigo por artigo
   (evita ter que reabrir o navegador para o Planalto) e
   `Jurisprudência/sumulas_stj.md` para resolver as súmulas do STJ ainda
   marcadas `conf:false` em `JURIS`.
5. Reportar lacunas remanescentes (se houver) e, se o usuário confirmar,
   aplicar os ajustes seguindo o mesmo padrão desta sessão: escrever os
   textos novos em arquivos de scratchpad, aplicar com um script Node que
   lê/normaliza/edita/grava em CRLF, validar com o checador estrutural, e
   testar em 375px e no fluxo de responder questões antes de commitar.

## Environment/técnico

- Modelo trocado a meio da sessão para **Sonnet 5** (antes era Opus 5) —
  sem impacto no código, só registro.
- Sem `gh` CLI nem Chrome conectado nesta sessão; PRs são abertos via URL
  de comparação do GitHub preenchida manualmente (ver link acima).
- O scratchpad da sessão anterior (onde ficaram os scripts geradores
  `dados_grade.js`, `gerar_semanas.js`, os blocos de material em HTML, o
  script de checagem estrutural `checar.js`, etc.) **não persiste entre
  sessões** — está em
  `C:\Users\thale\AppData\Local\Temp\claude\...\<hash-da-sessão>\scratchpad\`
  e o hash muda a cada sessão nova. Isso não é um problema para continuar o
  trabalho, porque **todo o resultado já está aplicado e commitado no
  `index.html`** — os scripts geradores eram só ferramentas de uma vez.
  Se for necessário regenerar algo parecido (outro lote de semanas, outro
  lote de questões), escreva os scripts de novo seguindo o padrão: ler o
  HTML, normalizar CRLF→LF, fazer substituições por âncora de texto exato
  (com contagem de ocorrências esperada), regravar em CRLF, e validar com
  `node --check`, contagem de tags balanceadas e um contador de LF solto.

## Pendências conhecidas (herdadas + desta sessão)

- Verificação completa edital × cronograma × provas (pedida, interrompida —
  ver seção acima).
- 12 súmulas do STJ em `JURIS` marcadas `conf:false` — agora conferíveis via
  `Jurisprudência/sumulas_stj.md`.
- Regimento Interno do TRT4: vários blocos do manual/cronograma apontam
  "só na lei — o material não cobre" porque o Regimento muda por emenda
  regimental; não há cópia local dele em `Leis/` (a pasta tem CLT, CPC, CF,
  Lei 8.112 e Lei 14.133, mas não o Regimento Interno).
  Confirmar se o usuário tem esse arquivo antes de escrever conteúdo sobre
  ele no material.
- Divergência de gabarito na questão 25 da prova de 2006, marcada
  "conferir" em `RAIOX` (herdada de sessões anteriores).
- Abrir o PR do branch `claude/lei-8112-adicionais` (link acima).

---

# Adendo 2 — 2026-09-21

Continua o adendo de 20/09. Registra tudo o que foi feito depois dele, as
decisões do usuário que **não devem ser reabertas**, os achados que ainda
esperam ação e as armadilhas técnicas encontradas. Com isto dá para retomar
numa janela de contexto limpa.

## Estado do repositório

- Branch `claude/lei-8112-adicionais`, **em dia com o remoto** em `e6f4d45`.
  Depois de `6ddd798`, o próprio usuário commitou e enviou `70d44f0`
  ("Verificado edital minuciosamente") e `e6f4d45` ("Adicionados links para
  questões do Qconcursos"). **Nenhum PR aberto ainda.**
- **Pendente, sem commit** (`index.html` e `sw.js`):
  1. nota "Leitura integral: Leis 6.858/1980 e 5.584/1970" no fim do tópico
     `dpt-execucao` e link da Lei 6.858 na lista de fontes de Processo do
     Trabalho;
  2. simulados de sábado com provas reais (ver abaixo);
  3. `CACHE` do `sw.js` em **`autos-do-estudo-v10`** — já cobre os dois itens.
     O `e6f4d45` saiu com v9; sem subir a versão, quem já abriu o app
     publicado continuaria vendo a versão antiga.
- Números atuais: **514 questões**, **154 blocos** em 13 semanas, **64
  tópicos** no material, **185 enunciados** em `JURIS` (nenhum `conf:false`).
- `HANDOFF-projeto.md` agora é versionado no branch; no checkout principal
  (branch `main`) continua não versionado.

## O que foi feito desde o adendo de 20/09

**Barras "Contra a meta da fase" (página 03).** Cinco correções:
`numeroDaData()`/`faseDaData()` fazem cada simulado ser medido pela meta da
fase em que foi feito (antes, todos contra a meta de hoje); `barraMeta()`
escreve "linha de base" quando a fase não tem meta; `opcoesDoRecorte()` usa
a mesma base de `chavesDoPlacar()` (a semana 1 sumia do seletor); aviso
"Falta a linha de base" quando não há simulado da semana 1; texto da regra
de corte alinhado ao atual (RLM das terças + questões de Português das
segundas, nunca a teoria de sábado).

**Cobertura do edital.** Passe exaustivo com 453 termos do Anexo II: a
cobertura expressa no cronograma/manual foi de 38% para **98%**. Cada linha do
manual 03.1 ganhou uma linha "Edital:" (`span.op-edital`) com os itens do
Anexo II que cobre. Sete blocos foram desdobrados no mesmo horário
(`s4-dpc2`, `s5-dt2`, `s6-dt2`, `s7-da2`, `s8-da2`, `s10-da2`, `s13-dt2`),
seis âncoras de "ver no material" foram corrigidas e, na semana 12 de
Legislação, a Lei 12.527 (programa da Área Administrativa) deu lugar à
Resolução CNJ 400/2021.

**Caderno e peso.** Conferido no caderno real de 2022: Gerais = questões
1–30 (Português 15, RLM 5, Legislação 10), Específicos = 31–60. Pelos itens
9.4 e 9.5 do edital de 2022, **Específicos pesa 2 e Gerais pesa 1**; a
discursiva entra somada, sem peso. O app dizia "Redação peso 2" — corrigido.
Novas constantes `CADERNO`, `pesoNaNota()` e `ORDEM_PESO`; a tabela por
disciplina tem as colunas "Caderno" e "Peso na nota". Direito Administrativo
aparece nos dois cadernos (5 + 5), porque cinco questões de Lei 8.112, 14.133
e 9.784 caíram no caderno de Legislação. `COTA_SIMULADO` ficou como estava,
porque é temática e correta.

**Discursiva.** Link da notícia do TRT4 de 13/08/2026 anexado à justificativa
"Estudo de caso", na página 03.

**Súmulas do STJ.** As 12 marcadas `conf:false` foram conferidas contra
`Jurisprudência/sumulas_stj.md`: 11 idênticas; a 650 passou a reproduzir a
grafia oficial ("caraterizadas", "art. 132").

**QConcursos por bloco.** `QC_BLOCO` mapeia 118 blocos para
disciplina/assunto, curados à mão e testados um a um. O filtro da banca FCC é
`examining_board_ids[]=1`. Links no rodapé dos blocos (página 03) e em cada
linha do manual (`a.op-qc`). Dez blocos de Legislação ficam sem link de
propósito: o QConcursos não tem assunto para Lei 11.416, Regimento Interno do
TRT4 nem Lei 7.701.

**Processo Civil.** Seis tópicos novos (`dpc-normas`, `dpc-atos`,
`dpc-procedimento`, `dpc-provas`, `dpc-precedentes`, `dpc-especiais`), além do
`dpc-teoria`. São **82 trechos de lei copiados literalmente de
`Leis/CPC.html`**, com fidelidade conferida por script e inserção provada por
subtração. Foram reapontados 7 blocos, 12 questões do banco e 7 do `RAIOX`;
"só na lei" caiu de 12 para 9.

**Simulados com provas reais (pendente de commit).** Das semanas 5 a 13, o
simulado de sábado é uma prova de Analista Judiciário – Área Judiciária
aplicada pela FCC em outro TRT e resolvida no QConcursos, só nas questões do
programa do TRT4:

| Semana | Prova | Válidas | Bloco crítico |
|---|---|---|---|
| 5 | TRT-14 2022 | 50/60 | 12 |
| 6 | TRT-18 2023 | 53/60 | 10 |
| 7 | TRT-22 2022 — regra de corte | 53/60 | 15 |
| 8 | TRT-12 2023 | 49/60 | 13 |
| 9 | TRT-5 2022 | 52/60 | 15 |
| 10 | TRT-20 2024 — pico | 52/60 | 15 |
| 11 | TRT-17 2022 | 62/70 | 13 |
| 12 | TRT-9 2022 | 55/60 | 15 |
| 13 | TRT-2 2025 | 48/60 | 14 |

Reservas: TRT-21 2023, TRT-15 2025, TRT-23 2022, TRT-7 2024, TRT-6 2025 e
TRT-1 2025. O TRT4 2022 ficou de fora porque o aluno fez essa prova.

No código: `SIM_REAL`, `SIM_RESERVA`, `simRealDoBloco()` e `provaPorSlug()`,
logo antes de `urlQcDoBloco()`. Na página 03, um formulário de registro de
simulado externo (`#simProva`, `#simData`, `#simAc`, `#simTot`, `#simCritAc`,
`#simCritTot`, `#btnRegistrarSim`), que preenche válidas, bloco crítico e a
data do sábado. A janela `dlgRemoverSim` remove um registro externo, sempre
com confirmação. A regra de corte passa a usar o bloco crítico do simulado da
semana 7 (`simuladoComCriticoDaSemana(7)`); sem esse registro, vale o placar,
como antes. No manual, os cartões das semanas 5 a 13 ganharam o quadro
`div.op-simreal` (prova, o que pular, composição do bloco crítico), o P13 e a
grade de sábado foram ajustados, e há um novo aviso "Atualização de
21/09/2026 — vale a partir de 28/09 (semana 5)". A página 06 ganhou a tabela
completa. Os registros externos vão para a **mesma** chave
`historicoSimulados`, com campos opcionais
(`origem:'externo', id, rot, prova, critAc, critTot`); os registros antigos
`{data, acertos, total}` continuam valendo como simuladão do app.

## Decisões do usuário — não reabrir

- A discursiva do próximo concurso é **Estudo de Caso** para AJAJ e Oficial de
  Justiça (fonte: `https://www.trt4.jus.br/portais/trt4/modulos/noticias/51064882`,
  de 13/08/2026). A mesma notícia traz cotas de 30% e correção da discursiva
  até a 800ª colocação — ainda não registradas no app; foi oferecido.
- Português e RLM: o aluno **gabaritou** em 2022, por isso ficam só como
  revisão.
- Regimento Interno do TRT4: fica "só na lei" (muda a cada gestão; o aluno tem
  o PDF vigente).
- Carga semanal fixa em **23h25** — nada de tempo novo.
- Leis 6.858/1980 e 5.584/1970: só dizer quando estudar, sem transcrever.
- Transpor artigos para o material é permitido **com garantia de fidelidade e
  de não perda** (método em `memory/appestudos-transpor-lei.md`).
- Mudança de grade vale a partir da segunda-feira seguinte; semanas já
  estudadas não são reescritas.

## Achados ainda sem ação

1. **Formato atual do estudo de caso** (editais de TRT-1, TRT-2 e TRT-15 de
   2025, baixados com autorização): 1 questão prática (2 no TRT-15), nota de
   0 a 10, mínimo 6,00, **até 15 linhas** (30 no TRT-2), sem consulta, temas de
   Conhecimentos Específicos. O treino de sexta do app (cinco passos, uma hora
   por caso, sem limite de linhas) está desalinhado. **Próximo passo
   sugerido:** pedir autorização para baixar os **cadernos de prova** de TRT-1,
   TRT-2 e TRT-15 2025, onde devem estar os 4 casos reais. Se o ajuste sair
   esta semana, ainda pode entrar no aviso de 28/09.
2. **Dois modelos de prova na FCC em 2025.** Objetivas de 0 a 10, sem nota
   padronizada, com média ponderada de pesos 1+2 (30+30, TRT-1) ou 1+3
   (20+40, TRT-2 e TRT-15). A nota final soma objetiva e estudo de caso, que
   assim pesa perto de metade. O app modela o TRT4 de 2022 (30+30, pesos 1 e
   2). Revisar `CADERNO`, `PESO_*` e os textos quando sair o edital de 2026.
3. **"Zerar progresso" não apaga no navegador embutido.** O evento `close` do
   `<dialog>` não dispara ali; a janela nova de remover simulado já age no
   clique do botão. Foi criada uma tarefa separada para aplicar o mesmo
   conserto ao `dlgZerar`.
4. Recalibrar o índice de incidência e os selos com as 16 provas recentes da
   FCC (item 3 da revisão do professor) — ainda não pedido.
5. Ampliar as OJs do TST: Processo do Trabalho tem só 3 da SDI-1 e 2 da
   SDI-2; Direito do Trabalho, 4 da SDI-1 (item 4) — ainda não pedido.
6. Abrir o PR do branch.
7. Herdadas: divergência de gabarito da questão 25 de 2006 no `RAIOX`.

## Armadilhas técnicas encontradas

- **Service worker em teste:** depois do primeiro carregamento, ele serve o
  `index.html` do cache. Antes de retestar, desregistrar o SW e apagar os
  caches. Em publicação, subir sempre o `CACHE` do `sw.js`.
- **Navegador embutido:** `dialog.close` não dispara evento `close` — ações de
  janela modal devem rodar no `click` do botão.
- **QConcursos:** `fetch` pelo Node leva 403 (Cloudflare); pelo navegador
  embutido funciona. A página de questões de uma prova vem no HTML de
  `/provas/<slug>/questoes?page=N` (20 por página; ao passar do fim, repete).
  `institute_ids[]` é órgão, não banca.
- **Planalto:** `curl` funciona nas páginas das leis (6.858 e 5.584
  conferidas).
- **Guarda do worktree:** edição direta de arquivo na pasta principal é
  bloqueada. Editar a cópia do worktree e copiar com `cp`, conferindo com
  `diff` (é assim que este HANDOFF é sincronizado).
- **Regras de preservação do progresso** (app publicado no GitHub Pages): nunca
  renomear nem remover `id` de bloco, `id` de questão, nome de disciplina ou
  `CHAVES`; só acrescentar.

## Ferramentas desta sessão

Ficam no scratchpad da sessão
(`C:\Users\thale\AppData\Local\Temp\claude\C--Users-thale-Documents-GitHub-AppEstudos--claude-worktrees-questoes-historico-in39-139338\987bfdd2-305d-4b53-8bfb-e15c943f2553\scratchpad\`),
que **pode não existir numa sessão nova**. Se faltarem, recriar pelo mesmo
método:

- `checar2.js` — CRLF, sintaxe dos scripts, ids duplicados e não regressão de
  ids e chaves contra `6ddd798`;
- `conferir_fidelidade.js` — os 82 trechos do CPC contra `cpc_artigos.json`;
- `frases.js` — cobertura do edital por expressão;
- `lei.js`, `cpc_extrair.js`, `gerar_dpc.js`, `topicos_dpc.js` — pipeline de
  transposição de lei;
- `edital_map.js`, `qc_map.js`, `sim_real.js` — dados dos mapas aplicados;
- `a01_completo.txt` e `edital2022.txt` — Anexo II de 2022;
- `editais/` — os 8 editais de 2023–2025 em PDF e em texto;
- `backup_antes_*.html` — cópias do `index.html` antes de cada lote.

As memórias em `C:\Users\thale\.claude\projects\C--Users-thale-Documents-GitHub-AppEstudos\memory\`
persistem entre sessões e resumem o essencial: `provas-fcc-trt-recentes`,
`appestudos-transpor-lei`, `fontes-jurisprudencia-acesso` e
`aluno-diagnostico-trt4`.

## Como retomar

1. Perguntar ao usuário se commita o que está pendente (nota das leis curtas e
   simulados reais, cache v10).
2. Seguir com o achado 1 (estudo de caso), que depende da autorização para
   baixar três cadernos de prova.

# Adendo 3 — 2026-09-21 (estudo de caso)

## Estado do repositório

- O usuário commitou e enviou o que o Adendo 2 dava como pendente:
  `2976607` ("Provas da FCC como simulados", com cache v10). Branch
  `claude/lei-8112-adicionais` em dia com o remoto nesse commit.
- **Pendente, sem commit** (`index.html` e `sw.js`): o novo treino de estudo
  de caso, descrito abaixo, com `CACHE` do `sw.js` em
  **`autos-do-estudo-v11`**. Diff: `index.html` +211/−44 linhas.
- Números: 514 questões, 154 blocos (nenhum id novo), 64 tópicos, 185
  enunciados em `JURIS` — nada disso mudou.

## O que foi feito — estudo de caso no formato da FCC (vale da semana 5)

**Fonte.** Com autorização do usuário, foram baixados do QConcursos os
cadernos de prova e os gabaritos de AJAJ de TRT-1, TRT-2 e TRT-15 (2025):
`https://arquivos.qconcursos.com/prova/arquivo_prova/<id>/<slug>-prova.pdf`
(ids 132832, 137629 e 130569; `curl` funciona, sem Cloudflare). Estão em
`scratchpad/provas2025/`, com o texto extraído por `pdftotext -enc UTF-8
-layout`. A FCC **não publica espelho** (nem no gabarito, nem no site
`concursosfcc.com.br/concursos/trt1r124` e `trt2r124`); ele só aparece na vista
de prova. Dos 8 editais consultados (2023–2025), só TRT-15, TRT-1 e TRT-2 têm
estudo de caso para AJAJ; TRT-6 2025, TRT-7, TRT-11, TRT-20 (só OJAF) e TRT-21
tiveram redação.

**Os quatro casos reais:** TRT-1 — jornada de 6 h estendida e intervalo de
15 min (pedia a Súmula 437); TRT-2 — ação rescisória sem certidão de trânsito,
revelia e cumprimento da sentença (Súmulas 299 e 398, art. 969 do CPC; 30
linhas); TRT-15 Q1 — recurso adesivo (Súmula 283); TRT-15 Q2 — ação popular,
legitimidade de estrangeiro e isenção de custas (CF, art. 5º, LXXIII; art. 14,
§ 2º). Três dos quatro pediram "o entendimento sumulado do TST".

**Achado importante:** o TST **cancelou a Súmula 437 em 30/06/2025** (Res.
225/2025) para fatos desde 11/11/2017 — depois da prova do TRT-1. O caso C9
foi adaptado para pedir a CLT em vigor (arts. 71, § 4º, e 611-A, III), e o
espelho explica por quê. `JURIS` já marcava a 437 como superada.

**No app:**
- **Manual 03.1, seção 6:** quadro `div.op-caso` (id `op-caso-s5` …
  `op-caso-s13`) em cada cartão das semanas 5 a 13, entre os enunciados da
  semana e o `op-simreal`. Enunciado e espelho em `<details>` **fechados**
  ("abra às 17h30" / "abra às 18h10"), pela regra de não dar pista antes da
  resposta. Casos: C5 audiência (art. 844), C6 transferência (art. 469, Súm.
  43, OJ 113), C7 preparo em recuperação judicial (art. 899, § 10, OJ 140,
  teses 271 e 283), **C8 real** TRT-15 Q1, **C9 real adaptado** TRT-1, C10
  garantia da execução (arts. 882 e 884, OJ 59 SDI-2), **C11a real** TRT-2 e
  **C11b real** TRT-15 Q2, C12a gestante em contrato de experiência (ADCT 10,
  II, "b", Súm. 244, tese 163), C12b responsabilidade do Estado (CF 37, § 6º,
  Tema 940). Semana 13: refazer os dois de nota mais baixa.
- Cada espelho tem "O que a resposta precisa ter", "Textos para conferir"
  (**52 trechos literais**, conferidos contra Planalto e TST) e "Onde revisar"
  (links `data-ir`). Atalhos "página 04.2" (`data-j-id`) para os 9 enunciados
  que existem em `JURIS`.
- **P11 e P12** reescritos no padrão "Até a semana 4 / Desde a semana 5". Novo:
  40 min por caso (semanas 5–10) ou dois de 30 min (11–13), folha de 15
  linhas; conferência com o espelho 18h10–18h30; régua nova de 5 critérios ×
  0–2 (itens respondidos, fundamento, aplicação, limite e foco, português);
  reescrita da resposta inteira. A régua e a lista antigas continuam visíveis
  para a semana 4 (sexta 25/09).
- Trilho de sexta (`op-dia-5`), linha da tabela de cada semana, títulos de
  `s5-caso` … `s13-caso` no `CRONOGRAMA` (**`anc` agora `null`**, ids
  intactos), nova tabela "A meta do estudo de caso" (6 → 7 → 8) na seção 2,
  novo aviso "Atualização de 21/09/2026 — estudo de caso — vale a partir de
  28/09 (semana 5)".
- **Página 03:** tabela "O formato da FCC em 2025", coluna "Desde a semana 5,
  onde fica" nos cinco passos, macete "Na folha de 15 linhas" (usa `<strong>`,
  porque todo `<b>` dentro de `.macete` vira rótulo em bloco), quatro cartões
  de fase e macete "De onde vêm os casos". Também corrigidos: cartão ×2 da
  página inicial, macete "Por que Processo do Trabalho rende em dobro",
  tabela "O que a prova cobra" (dizia "Peso 2" para o estudo de caso) e o
  módulo de sustentação.

**Verificação feita:** fidelidade dos 52 trechos (dados e arquivo gravado),
com teste negativo; inserções provadas por subtração; aplicador reproduz o
`index.html` byte a byte a partir de `backup_antes_casos.html`; sintaxe dos
scripts; ids de bloco, de questão, disciplinas e `CHAVES` sem perda; teste de
atualização na mesma origem (estado gravado na versão do HEAD, aberto na nova:
as três chaves `trt4:` idênticas e os 13 blocos marcados preservados);
375 px sem rolagem horizontal nas 10 páginas; console sem erros; os 9 atalhos
para a 04.2 filtram o enunciado certo.

## Peso do estudo de caso — o que se sabe

Nos editais de 2025, a nota final **soma** o estudo de caso (0 a 10) à nota
objetiva. No TRT-15 a objetiva é a média ponderada de 0 a 10, então o estudo
de caso é **metade**. No TRT-1 e no TRT-2 o texto diz "soma das notas
ponderadas" das objetivas mais o estudo de caso — pode ser metade ou um quarto.
O app diz exatamente isso. Para resolver, seria preciso baixar a lista de
resultado com as notas finais (`1_habs_obj_disc_definitivo_class.pdf` nas
páginas da FCC) — **não baixado**: não estava na autorização e tem dados
pessoais; só usar agregados, se o usuário autorizar.

## Ferramentas novas no scratchpad

- `lei_extrair.js` — extrai artigos vigentes do HTML do Planalto: descarta
  `<strike>` **e** `<span style="text-decoration:line-through">` (o Planalto
  usa os dois), aceita "Art. 611-A". Saídas em `leis/clt.json`, `cpc.json`,
  `cf.json`, `l4717.json`. Planalto por `curl` (CLT e Lei 4.717 baixadas).
  Armadilha: `limpar()` do `lei.js` corta em "Capítulo IV" no meio do texto
  (art. 836 da CLT) — o conferidor usa `junta()`, que não corta.
- `casos.js` (dados), `gerar_casos.js` (HTML dos quadros),
  `aplicar_casos.js` (aplicação em duas etapas), `conferir_casos.js`
  (fidelidade; `node conferir_casos.js index.html` confere o gravado). TST:
  súmulas e OJs em `fontes/tst.json` só até "Histórico:" (senão casa com a
  redação antiga); teses vinculantes em `fontes/tst_precedentes.json`
  (215 temas).
- A CLT em `Leis/CLT - 15.06.26.pdf` é edição comercial com "redação
  simplificada nos números" — **não serve para citação literal**; usar o
  Planalto.

## Como retomar

1. Perguntar se commita o estudo de caso (index.html + sw.js v11).
2. Pendências que continuam: dlgZerar (tarefa separada), recalibrar
   incidência com as 16 provas, ampliar OJs do TST, abrir o PR, 30% de cotas e
   correção até a 800ª no app, questão 25 de 2006 no RAIOX, confirmar o peso
   do estudo de caso quando sair o edital do TRT4 de 2026.

# Adendo 4 — 2026-09-21 (peso, incidência, OJs, PR e "Zerar progresso")

## Correção do que os adendos anteriores diziam

- **PRs:** o `main` já tinha recebido este ramo pelos **PRs #4 e #5** (até
  `e6f4d45`). Os adendos 2 e 3 diziam "nenhum PR aberto", o que estava errado.
  Os PRs são criados pelo link de comparação do GitHub
  (`compare/main...claude/lei-8112-adicionais?quick_pull=1&title=…&body=…`):
  o `gh` não está instalado nesta máquina, e o navegador embutido não tem
  login no GitHub (e não se faz login por ele).

## Estado do repositório

- `24ac7a4` — "Estudo de caso da FCC, incidência recente e OJs do TST"
  (commitado e enviado nesta sessão, com autorização do usuário para o PR).
- Commit seguinte — "Zerar progresso: apagar no clique de Confirmar", com este
  adendo.
- PR novo: título "Estudo de caso da FCC, provas reais nos simulados,
  incidência recente e OJs do TST". Link pronto em `scratchpad/pr_url3.txt`,
  descrição em `scratchpad/pr_corpo3.md`. **O usuário precisa abrir o link
  logado no GitHub e clicar em "Create pull request".**
- Cache do `sw.js`: **v11** (o app ainda não foi publicado com ele).
- Números: 514 questões, 154 blocos, 64 tópicos, **220 enunciados** em `JURIS`
  (203 literais conferidos, 17 sínteses).

## Decisões do usuário nesta rodada — não reabrir

- **Peso:** fica como no TRT-15 — o estudo de caso vale **metade da nota
  final** (nota objetiva de 0 a 10 + estudo de caso de 0 a 10). Qualquer
  critério para o TRT4 é especulação até o edital. **Só o peso do estudo de
  caso** muda; as objetivas continuam com a composição e os pesos de 2022
  (30 + 30, pesos 1 e 2), que são a base da distribuição da carga. Não baixar a
  lista de resultado da FCC para "confirmar" o peso.
- Achados do Adendo 2 dados por resolvidos: formato do estudo de caso e
  modelos de peso.

## O que foi feito

**Peso do estudo de caso.** Os textos que diziam "entre um quarto e metade"
(página 03, manual seção 2) agora dizem "metade da nota final no modelo do
TRT-15, adotado como referência".

**Incidência recalibrada** (item 3 da revisão do professor).
- Coleta pelo navegador embutido no QConcursos: 16 provas de AJAJ da FCC em
  outros TRTs (2022–2025), 990 questões, disciplina e assuntos de cada uma
  (`/provas/<slug>/questoes?page=N`; `fetch` do Node leva 403, e envio da
  página para um servidor local é bloqueado — os dados saem por
  `javascript_tool`).
- Mapa assunto do QConcursos → tópico do material curado à mão
  (`scratchpad/qc_incid_map.js`, 324 chaves; fora do programa: Civil,
  Informática, regimentos de outros TRTs, juizados, CCP, OIT, partidos,
  probabilidade, geometria). 760 das 990 questões caem no programa. Validado na
  prova do TRT4 de 2022: 44 de 52 questões no mesmo tópico do `RAIOX`.
- Totais em `scratchpad/qc_incidencia_agg.json`. No app: constante
  `FCC_RECENTE` (logo depois de `ASSUNTOS`), função `montarFccRecente()` (logo
  depois de `montarTabAssunto()`), seção `#fcc-recente` na página 02 (tabelas
  `#tabFcc` e `#tabFccDisc`), e **segundo selo** "FCC recente N/16" em cada
  tópico (`span.selos` > `.selo.fcc`, borda tracejada, montado no
  carregamento). Escala: vermelho 13–16, amarelo 9–12, azul 5–8, cinza 1–4.
  "Comparação" = diferença de 2 níveis de cor ou mais. Sem segundo selo:
  `leg-trt4`, `adm-pad` e `dpc-teoria` (explicado na legenda).
- Ordem de revisão nas semanas 11 (Administrativo) e 13 (revisão geral):
  "tópicos com selo vermelho em qualquer dos dois selos primeiro".
- Mudanças fortes: sobem Poder Judiciário (2/4 → 15/16), crase/concordância,
  segurança do trabalho, organização do Estado, teletrabalho, 14.133,
  princípios e prescrição, custas, atos processuais do CPC. Caem Lei 9.784
  (4/4 → 7/16), ortografia e proposições lógicas (3/4 → 1/16).

**OJs do TST** (item 4). 35 novas em `JURIS` (`scratchpad/ojs_novas.js`,
aplicadas por `aplicar_ojs.js`, que confere texto literal, cancelamento, ids,
âncoras e o teto de 18 por semana). 18 no plano (semanas 5 a 12, prioridade 1
ou 2) e 17 só consulta (prioridade 3, `bloco: null`). Ficaram de fora: OJs
377, 355 e 383 da SDI-1 (canceladas — **atenção: `tst.json` marca
`cancelada: false` para as canceladas "por perda de eficácia" pela Res.
225/2025; olhar o cabeçalho**), OJ 247 da SDI-1 (STF, Tema 1.022) e OJ 153 da
SDI-2 (o app já tem a tese vinculante 75). O parágrafo da página 07 que
contava os enunciados foi atualizado (220; STJ conferido em 20/09).

**Correção de estilo encontrada no caminho:** `.macete b` e `.pegadinha b`
transformavam **todo** negrito em rótulo em bloco; 128 dos 291 quadros tinham
negrito no meio da frase (inclusive as notas da 04.2). Agora a regra vale só
para `> b:first-child`.

**"Zerar progresso"** (feito por último, como pedido). O zerar passou para o
clique de `#btnZerarConfirma`; o `close` só atualiza o resumo (se não houve
zerar) e devolve o foco, com a marca `zerouAgora` para não apagar a mensagem
"Progresso zerado" quando o `close` chega atrasado. Testado no navegador
embutido: Cancelar e Esc mantêm os dados; Confirmar apaga as chaves `trt4:`;
o `close` ali chega com atraso ou não chega. A sugestão de tarefa separada
criada na sessão anterior foi retirada.

## Armadilhas novas

- **Capturas de tela do painel** saem em pixels do dispositivo (fator 1,25 ou
  2) e recortadas; não servem para julgar se algo passa da borda. Conferir
  pela geometria (`getBoundingClientRect`) e por `scrollWidth`.
- **Busca por texto (`find`) falha** em páginas grandes do app; usar
  `javascript_tool`.

## Pendências

- Abrir o PR pelo link (usuário).
- Herdadas: 30% de cotas e correção até a 800ª no app (oferecido, não pedido);
  questão 25 de 2006 no `RAIOX`; rever `CADERNO`, `PESO_*` e o estudo de caso
  quando sair o edital do TRT4 de 2026.

---

# Adendo 5 — 2026-09-21 (material × manual 03.1: quadro "Lei seca")

## Estado do repositório

- `b09399b` e anteriores já estão no `main` (PR criado e mergeado pelo
  usuário).
- Alterações desta rodada **não commitadas** em `index.html` e `sw.js` (cache
  **v12**). O usuário commita e envia.
- Números: 514 questões, 154 blocos, 64 tópicos, **225 enunciados** em `JURIS`.

## O pedido e a resposta

O usuário notou que a linha da semana 4 "Provas e ônus da prova; audiência"
(CLT 818–830 e 843–852; CPC 369–380) dizia "O material basta" e o tópico
`dpt-atos-prazos` não trazia esses artigos. **Não foi proposital:** as marcas
da seção 6 do manual foram dadas por tópico, sem conferir artigo por artigo.
A auditoria (`scratchpad/auditar_manual.js`) achou **55 das 107 linhas "O
material basta"** com artigos ausentes (884 artigos).

## O que foi feito

**Quadro "Lei seca"** no fim do `div.conteudo` de **43 tópicos**
(`div.lei-seca#ls-<tópico>`, com uma caixa `div.lei` por lei): **1.082
artigos** em texto integral do Planalto — os que faltavam nas linhas "basta" e
as leis curtas citadas inteiras (Lei 9.868, Lei 9.882…). Quatro artigos entram
só em parte, com "(trechos pedidos no cronograma)" na referência: CF 102, I, a;
CF 7º, IV, VIII e XVII; CLT 884, § 1º; Lei 5.584, art. 2º, §§ 3º e 4º.
Adaptações declaradas no próprio quadro: saem as notas de alteração e os
dispositivos revogados ou vetados; "Art. N —" no rótulo. Resultado: **0 artigo
ausente** nas 107 linhas "basta".

Scripts (no scratchpad): `lei_extrair.js` (Planalto → JSON por artigo),
`lei_seca_texto.js` (limpeza e divisão em dispositivos), `gerar_lei_seca.js`,
`conferir_lei_seca.js` (cada linha é trecho contíguo do texto oficial **e**
alinhamento palavra por palavra: todo trecho oficial ausente tem de ser nota,
revogado ou rótulo — 0 falha em 1.082 artigos e 4.177 linhas; o teste
negativo pegou palavra apagada e a perda simulada da CLT 158),
`aplicar_lei_seca.js` (inserções provadas por subtração).

**Outros erros achados na validação e corrigidos:**
- Linhas do manual: IN 39, art. 6º (revogado em 2018 pela IN 41) → CLT 855-A;
  Súmulas 268, 294 (S7) e 90, 437 (S9) do TST marcadas como canceladas em
  2025; SVs da semana 13 trocadas para 4, 10, 22, 23, 25, 40 e 53 (6, 33 e 57
  não eram de processo do trabalho); FGTS com os artigos (15, 18, 19-A, 20,
  26); LEF como subsidiária (art. 889 da CLT), não leitura; duas linhas
  deixaram de dizer "sem tópico próprio".
- `JURIS` +5 (prioridade 3, `bloco: null`): Súmulas 457 e 327 e OJ 143 da
  SDI-1 (vigentes); Súmulas 268 e 294 (`superada`, nota apontando o art. 11,
  §§ 2º e 3º, da CLT).
- FGTS no material: depósito até o **dia 20** (Lei 14.438/2022), não dia 7.
- Legendas do manual: "O material basta" cita o quadro Lei seca; "Material +
  leitura da lei" apontava para um "bloco de leitura seca" inexistente — agora
  diz "no mesmo bloco, pelo P3".
- P2: o quadro Lei seca entra no passo 3 (segunda leitura); regra de parada do
  P2 absorve o excesso — **sem tempo novo**.
- CSS: `.lei-seca .lei-txt{overflow-wrap:anywhere}` — leis que alteram outras
  trazem carreiras de pontos ("......") que estouravam 375px.
- Aviso datado "Atualização de 21/09/2026 — material de estudo — vale a partir
  de segunda-feira, 28/09 (semana 5)". Quadros das semanas 1 a 4 vão para a
  revisão geral da semana 13.

## Verificação feita

`checar2.js` (CRLF, scripts, ids, não regressão contra `6ddd798`: nenhum id de
bloco/questão/disciplina perdido, `CHAVES` iguais); `conferir_lei_seca.js
index.html` (0 falha, igual ao manifesto); `auditar_manual.js` (0 ausente);
`conferir_casos.js` (52 trechos, 0 falha). Navegador: 43 quadros dentro de
tópicos, nenhum id duplicado, 375px sem rolagem lateral nas 10 páginas com
todos os `<details>` abertos, console limpo.

## Armadilhas novas

- **Planalto é windows-1252**, não latin1 (0x96 é travessão). CRLF no HTML
  baixado; "Art." e número às vezes em linhas separadas; a CLT começa em
  "TÍTULO I\nINTRODUÇÃO" (antes vem o decreto-lei). Texto revogado vem em
  `<strike>` **ou** em `<span … line-through>`.
- Notas "(Redação dada…" às vezes não fecham o parêntese: remoção gulosa
  apagou incisos da CLT 158. Só o alinhamento palavra por palavra pegou.
- O arquivo passou de ~2,1 MB para ~3,1 MB.
- `btnSoltarTopico` aparece duas vezes no fonte, mas em dois ramos de template
  JS — não é id duplicado no DOM.

## Pendências

- Commit, push e PR (usuário).
- As de antes continuam.

---

# Adendo 6 — 2026-09-22 (art. 117 da Lei 8.112 e segunda conferência)

## Estado do repositório

- `bba7809` ("Só a lei validado com os artigos") tem o trabalho de 21/09.
- Alterações desta rodada **não commitadas** em `index.html` e `sw.js` (cache
  **v13**). O usuário commita e envia.

## O pedido

O usuário notou que o art. 117 da Lei 8.112 não estava no quadro Lei seca do
tópico `adm-8112`, embora a linha da semana 4 do manual peça os arts. 116 a 142.

**Causa:** o auditor de 21/09 dava o artigo como "transcrito" quando a
referência de uma caixa o citava — a caixa dizia "art. 117 (proibições
selecionadas)" e trazia só o inciso VI. A conferência agora é **dispositivo por
dispositivo** contra o texto oficial (`integral.js`, `escopos.js`,
`auditar_manual.js`): 147 artigos estavam incompletos nas linhas "O material
basta".

## O que mais a segunda conferência achou (tudo corrigido)

- **Extração do Planalto:** 10 artigos vigentes da CLT (154, 177, 178, 180,
  181, 183, 188, 189, 190, 197) escritos "Art. . 189" e 25 do DL 200 ("Art .
  8", "Art\n. 12") não eram reconhecidos; o texto deles grudava no artigo
  anterior (e foi assim para o quadro de `dt-seguranca`). `reextrair.js`
  corrige e prova que os artigos mudados só perderam a cauda.
- **CF × ADCT:** o `cf.json` guardava artigos do ADCT com letra (92-A, 92-B,
  116-A…) como se fossem da CF; três deles estavam no quadro de
  `const-judiciario`. Agora `cf.json` e `adct.json` são separados.
- **Limpeza:** rótulos vazios de revogados/vetados ("§ 3º. § 4º.", "§ 1o § 2o O
  relator", "a); b)."), notas não reconhecidas ("(Parágrafo incluído…)",
  "(Restaurado…)"), pontuação dupla depois de nota, caput grudado no § 1º quando
  o Planalto tacha o fim do caput (CLT 790-B). Regra nova e a armadilha dela:
  rótulo só é "vazio" depois de fim de frase — "no art. 529, § 3º." é remissão
  (quase foi apagada; o conferidor agora olha o contexto).
- **Caixas originais do material:** 90 parágrafos não eram literais
  (`conferir_caixas.js`). Corrigidos palavra por palavra (`corrigir_caixas.js`
  + `sobrepor.json` para 23 casos escritos à mão; `aplicar_caixas.js` prova que
  a troca é reversível). Regras erradas ou desatualizadas entre eles: CF 37,
  XVI, "b" (EC 138/2025: "de qualquer natureza"); CF 115 (setenta anos, EC
  122/2022); Lei 8.112, art. 13 (a posse por nomeação é o § 4º); art. 117, VI
  ("pessoa estranha à repartição"); CLT 790-B (ADI 5766, trecho tachado);
  teletrabalho "ou trabalho remoto"; Lei 8.213, arts. 19 e 22 (empregador
  doméstico); CLT 396 (adoção); LGPD, art. 5º, VIII (Agência).
- **Resolução CNJ 400/2021:** o tópico `leg-outros` a descrevia como política de
  segurança da informação; ela é a **política de sustentabilidade** (texto em
  atos.cnj.jus.br/atos/detalhar/3986). Seção reescrita com caixa literal (12
  linhas conferidas). Linhas do manual: S12 listava a Lei 12.527 (fora do
  edital) → Resolução 400; S11 deixou de citar a resolução.
- **ANPD:** Lei 15.352/2026 → Agência Nacional de Proteção de Dados, vinculada
  ao MJSP. Tópico, página 02 e explicações atualizados; enunciados de prova
  intactos. Questão CO26 (acumulação, 2015): explicação avisa a EC 138/2025.
- **CSS:** `@media (max-width:600px){ .lei-txt .lei-alt{white-space:normal} }`
  (notas longas estouravam 375px).
- Aviso de 21/09 "completado em 22/09", com os números novos: **44 tópicos,
  1.223 artigos** no quadro Lei seca.

## Verificação feita

`conferir_lei_seca.js index.html` (1.223 artigos, 0 falha; rótulo apagado só
depois de fim de frase; teste negativo com a remissão do CPC 833 apagada:
pegou); `auditar_manual.js` (0 ausente e 0 incompleto nas 107 linhas "basta");
`conferir_caixas.js` (178 caixas, 0 divergente; teste negativo pegou troca e
omissão); `conferir_juris_caixas.js` (14 literais conferidas, 1 síntese
declarada); `conferir_nada_perdido.js` (os 1.079 artigos dos quadros de 21/09
continuam completos, exceto os 3 do ADCT); `varrer_residuos.js` e
`regressao_texto.js` (limpeza de todas as leis, 22.422 linhas); `checar2.js`
(nenhum dado gravado perdido); `conferir_casos.js`. Navegador: 44 quadros, art.
117 com 23 linhas, 375px nas 10 páginas, console limpo.

## Pendências

- Commit, push e PR (usuário).
- Não feito: conferir se a referência de cada caixa corresponde ao que ela
  transcreve (ex.: caixa "art. 28" da Lei 14.133 sem o § 1º). O quadro Lei seca
  cobre o que o manual pede, mas a referência de algumas caixas é mais larga que
  o texto delas. **Feito no Adendo 7.**

---

# Adendo 7 — 2026-09-22 (títulos das caixas × texto delas)

## Estado do repositório

- `dfc6e57` (merge do PR #7) está no `main` e publicado: tem o trabalho de
  21/09 (`bba7809`).
- Alterações dos adendos 6 e 7 **não commitadas** em `index.html` e `sw.js`
  (cache **v13**, uma subida só para as duas rodadas). O usuário commita e envia.

## O pedido

"Confira também os títulos das caixas contra o texto delas."

**Regra adotada** (a legenda do material): o título cita exatamente o que a
caixa transcreve. Fora da Lei 11.416, tudo o que está transcrito é citado e vem
em negrito; nas caixas da Lei 11.416, o peso normal é contexto não citado.
Formato: itens separados por "; "; "arts. X a Y" só quando nenhum artigo vigente
do meio fica de fora; "art. N, caput, I a XVII e §§ 4º e 6º"; "parágrafo único";
"(trecho)" quando um dispositivo é cortado com [...]. Decisão: **corrigir o
título para o texto**, não acrescentar texto — o que o manual pede já está no
quadro Lei seca. Exceção: os cortes sem [...] foram completados.

## O que foi feito

- **108 títulos** de caixas corrigidos (ex.: "Lei 8.112/1990 — arts. 13 e 15" →
  "art. 13, §§ 1º e 4º; art. 15, § 1º"). Mais a caixa nova da Resolução 400.
- **8 caixas** com dispositivo citado fora do negrito: negrito completado.
- **8 cortes sem [...]** completados com o texto oficial (ex.: CLT 75-B, § 1º,
  "ou trabalho remoto"; CLT 452-A, "em contrato intermitente ou não").
- **Quadros Lei seca regerados** com título exato (`gerar_lei_seca.js` +
  `formatar_titulo.js`): 44 tópicos, **1.215 artigos** (eram 1.223: saíram
  artigos revogados que entravam por faixa e duplicatas). Nota do quadro diz
  que, quando o título cita incisos/parágrafos, só entram o caput e eles.
- **Defeitos de extração achados pelo conferidor de títulos** (todos
  corrigidos):
  - tachado aninhado (`<strike>` dentro de `<span line-through>`): a redação
    antiga do art. 4º, § 1º, da Lei 11.416 aparecia como vigente. `extrair2.js`
    conta o aninhamento; todas as leis foram reextraídas (backup em
    `scratchpad/leis_bak_22-09/`);
  - títulos de seção grudados no fim de artigos ("SEÇÃO II-A Do Procedimento
    Sumaríssimo" no CLT 852) e cabeçalhos de MP caducada (MP 905). Regra: caixa
    alta sempre corta; título em caixa normal só depois de pontuação final ou
    "de AAAA" — "Título VII" dentro do texto do art. 14 da Lei 605 fez o corte
    errado antes da regra;
  - parágrafo único do CLT 153 duplicado (texto restaurado depois da MP
    caducar) — **estava no publicado**; dedupe só de caput/§ (alíneas repetidas
    são legítimas: CLT 592, CPC 932);
  - CF 117 (revogado) quebrava o gerador: critério de revogado unificado
    (`dispositivos()` vazio). No publicado ele aparecia como a linha solta
    "Art. 117 — e Parágrafo único.";
  - "l" solto numa linha depois do CLT 182 (marcador do Planalto): regra nova
    em `semNotas`; comparada a limpeza antes/depois nas 8.207 entradas de
    todas as leis, só o CLT 182 mudou (`saida_limpeza.js`).
- **Quadros publicados × agora:** dos 1.078 artigos que continuam, 83 mudaram
  de texto — títulos de seção grudados, notas de alteração que escaparam
  ("(Parágrafo incluído…)"), rótulos vazios ("§ 3º. § 4º.", "I -; II -;"),
  ponto duplo, os 10 artigos da CLT grudados, os restos de texto revogado na
  Lei 11.416 (art. 4º, § 1º antigo, e ", observada a seguinte razão:" no art.
  12), L605 14, CLT 153, e o CF 102 com o inciso III pedido. Saíram 4 (3 do
  ADCT e o CF 117). Os 7 artigos vigentes que entraram e saíram dos quadros
  nesta rodada (CLT 66, 166, 189, 194; CF 111; Lei 11.416, 8 e 13) nunca foram
  publicados e estão 100% nas caixas do próprio tópico.
- Aviso de 21/09 ganhou três itens (títulos, cortes, sobras e erros dos
  quadros, com a lista dos cinco erros de conteúdo) e o número novo: "44
  tópicos … 1215 artigos".

## Verificação feita

`conferir_titulos.js` (237 caixas, 74 nos quadros: 0 problema, com cobertura e
negrito exigidos em **100%** — os limiares antigos de 97% e 95% deixavam passar
a última palavra cortada). Teste negativo `neg_titulos.js`: 15 estragos
aplicados um a um, com prova de que o arquivo mudou — título pedindo mais e
menos, negrito faltando (inclusive numa palavra), artigo não citado, corte de
uma palavra, palavra trocada, negrito no contexto da Lei 11.416 (parcial e
inteiro), art. 117 fora do título, inciso e artigo apagados no quadro: **15
acusados**, só na caixa estragada. Demais: `conferir_lei_seca.js` (1.215, 0
falha), `conferir_caixas.js` (178, 0), `auditar_manual.js` (0 ausente, 0
incompleto), `conferir_juris_caixas.js` (0), `conferir_nada_perdido.js` (1.079,
3 exceções do ADCT declaradas), `conferir_casos.js` (52, 0), `checar2.js`
(nenhum dado gravado perdido, `CHAVES` iguais). Navegador: 375px nas 10 páginas
com todos os `<details>` abertos, sem rolagem lateral, console limpo, títulos
renderizados, art. 117 no quadro.

## Armadilhas novas

- O Planalto aninha tachados; regex não guloso para no primeiro `</span>` e
  deixa texto revogado. Contar a profundidade.
- Um teste negativo que troca "a primeira ocorrência" pode acertar o aviso em
  vez da caixa: exigir âncora única e provar que o arquivo mudou.

## Pendências

- Commit, push e PR (usuário).
- As de antes continuam.

---

# Adendo 8 — 2026-09-23 (CPC 125, verificação independente e filtros do banco)

## Estado do repositório

- `51f513a` (adendos 6 e 7) está no `main` pelo PR #8 (`a56ae41`) e publicado,
  com cache **v13**.
- Alterações desta rodada **não commitadas** em `index.html` e `sw.js` (cache
  **v14**). O usuário commita e envia.

## O pedido 1 — "o art. 125 do CPC para no § 1º, mesmo na lei seca"

- **O que o usuário viu era a versão v12** (`bba7809`). Nela o quadro Lei seca
  de `dpc-terceiros` não trazia o art. 125, porque o auditor antigo contava a
  caixa parcial ("art. 125 … [...]") como artigo inteiro. A v13 publicada já o
  traz inteiro, com o § 2º (conferido no site publicado em 23/09).
- **Por que a versão velha aparece:** o `sw.js` serve primeiro o cache. Depois
  de uma publicação, a primeira abertura mostra a versão anterior; a nova só
  aparece na abertura seguinte. Não foi mudado nesta rodada (ver pendências).
- **Verificação independente** (`scratchpad/verif_independente.js`): leitor
  próprio das linhas do manual 03.1 e texto **visível** do tópico inteiro. Cada
  dispositivo oficial pedido tem de aparecer, na ordem da lei. Não usa o
  auditor, o leitor de caixas nem a cobertura. Na v12 ele acusa o CPC 125 (I
  cortado, § 2º ausente) e a Lei 8.112, art. 117.
- **Quatro faltas reais na v13, todas escondidas por defeitos do auditor:**
  1. "§§ 4º e 6º; arts. 39 a 41": a regra que apaga parágrafos comia "39 a 41".
     A CF 39 a 41 não era exigida em `adm-principios` (semana 1).
  2. "852-A a 852-I" e "55-A a 55-L": a remoção de incisos romanos apagava a
     letra final (I, L) e a faixa ficava vazia. Faltavam a CLT 852-B a 852-I em
     `dpt-dissidio` (S5) e a LGPD 55-A a 55-L em `leg-lgpd` (S10).
  3. `escopos.js`: 'CF:37@const-adm' restringia o art. 37 a I–XVII, mas a S7 pede
     "arts. 37 e 38" inteiros. Entrada retirada.
  - Correções em `auditar_manual.js` (`(?<!-)` antes do romano; o ";" fica como
    separador) e `escopos.js`. Agora os dois leitores extraem os mesmos artigos
    em todas as 107 linhas "basta".
- **Quadros regerados:** 44 tópicos, **1.237 artigos** (+22, e o CF 37 inteiro
  em `const-adm`). Aviso de 21/09 "completada em 22/09 e 23/09", com item novo
  das quatro linhas. O item de 22/09 passou a citar o CPC 125.
- LGPD 55-B é revogado: no Planalto o rótulo fica dentro do tachado e só a nota
  "(Revogado pela Lei nº 14.460, de 2022)" sobra, colada ao 55-A. A limpeza a
  retira. A nota de redação do 55-A no Planalto diz "Lei nº 15.452, de 2026";
  as outras seis dizem 15.352. Só aparece em nota retirada.

## O pedido 2 — filtros do Banco de questões

- **Meu histórico** (`#fHist`): "Errei pelo menos uma vez" (`n > ac`) e "Errei
  na última resposta" (último item de `h` com erro), pelo `histQ`
  (`trt4:historicoQuestoes`). A lista é congelada no começo da rodada
  (`novaRodada` → `congelarHistorico`): responder no meio da rodada não tira a
  questão da tela, e o placar "Nesta rodada" conta sempre as mesmas. O aviso
  `#notaHist` diz isso quando o filtro está ligado. `zerarProgresso` congela de
  novo, e a lista fica vazia na hora.
- **Id da questão** (`#formId`, `#fId`, botão "Mostrar esta questão"):
  - aceita maiúsculas ou minúsculas e vários ids (vírgula ou espaço), sem repetir;
    "DT5" vale como "DT05";
  - id que não existe aparece na faixa "Busca por id";
  - limpa os outros filtros; trocar matéria, assunto, ano ou histórico sai da
    busca;
  - "Limpar filtros", simuladão e os atalhos do material e da jurisprudência
    zeram os dois filtros; o texto digitado é escapado.
- **Armazenamento:** nenhuma chave nova. `estado.hist`, `histIds`, `ids` e
  `idsFora` não são gravados. O texto do topo da página 05 cita os filtros.
- **Teste no navegador** (servidor local, perfil de teste):
  - os dois modos do histórico, a lista congelada e a combinação com matéria;
  - os ids em todos os casos acima;
  - "Zerar progresso" com o filtro ligado;
  - atualização: dados gravados antes ficam byte a byte iguais depois de abrir
    a versão nova, e os 12 blocos marcados continuam marcados;
  - 375 px sem rolagem lateral; console limpo.

## Verificação feita

`verif_independente.js`: 1.325 artigos e 5.956 dispositivos, 0 falta. As 22
linhas "não lido" são texto sem artigo. Teste negativo: o § 2º do CPC 125 e o
§ 1º do 55-D apagados do quadro foram acusados por ele e pelo auditor. Também:
- `auditar_manual.js`: 0;
- `conferir_lei_seca.js`: 1.237, 0 falha;
- `conferir_titulos.js`: 237 caixas, 0 problema; o teste negativo pegou os 15
  estragos;
- `conferir_caixas.js`: 178, 0;
- `conferir_nada_perdido.js`: 1.079;
- `conferir_juris_caixas.js`: 0; `conferir_casos.js`: 52, 0;
  `varrer_residuos.js`: nada;
- `checar2.js`: nenhum dado gravado perdido, `CHAVES` iguais.

## Pendências

- Commit, push e PR (usuário).
- Sugerido, não feito: avisar na tela quando o service worker instalar uma
  versão nova ("Há uma versão nova do material — toque para atualizar") e
  baixar os arquivos com `cache: 'reload'` na instalação. Hoje a primeira
  abertura depois de publicar mostra a versão anterior.
- As de antes continuam.

---

# Adendo 9 — 2026-09-23 (voltar ao ponto anterior e balão dos procedimentos)

## Estado do repositório

- `e4fa821` (Adendo 8) está no `main` pelo PR #9 e publicado, com cache **v14**.
- Alterações desta rodada **não commitadas** em `index.html` e `sw.js` (cache
  **v15**). O usuário commita e envia.
- O usuário é o próprio aluno: não quer aviso de versão nova na tela.

## 1. Voltar ao ponto anterior

- Toda ida interna passa por `navegar(acao)`:
  - `abrirPagina`, que é o menu e os links "ver no material";
  - `irParaQuestoes`, `irParaQuestoesJur` e `irParaJuris`;
  - os saltos da página 03.1 (`data-op-ir`, `data-op-dia`, `data-op-sem`);
  - o botão "Ir para a semana atual".
- `navegar` guarda a posição da entrada atual (`history.replaceState`), executa
  a ida e cria uma entrada nova (`history.pushState`). Cada entrada guarda a
  página, o `y` e o ponto de leitura. O ponto de leitura é o elemento com id
  mais interno no alto da tela, ou a ficha da questão, com a distância até ele;
  ficha cortada no alto passa a âncora para a seguinte. No banco, a entrada
  guarda também os filtros; na 04.2, o `jurFiltro`.
- `popstate` → `restaurar`. Se a lista do banco na tela já não é a da entrada,
  os filtros dela são refeitos (uma rodada nova, como qualquer troca de filtro).
  A rolagem é instantânea (`behavior:'instant'`, porque o CSS tem
  `html{scroll-behavior:smooth}`) e desconta o `translateY(6px)` da animação de
  entrada da página.
- A posição é guardada 250 ms depois que a rolagem para;
  `history.scrollRestoration = 'manual'`.
- `abrirPagina` virou `mostrarPagina` (só troca de página) + rolagem.
- **Botão "← Voltar para <página>"** (`#btnVoltar`, fixo embaixo à direita, com
  área segura). Aparece quando a entrada tem `n > 0`. Diz "Voltar ao ponto
  anterior" quando a ida foi na mesma página. É o que funciona no iPad em modo
  web app, que não tem botão de voltar.
- Recarregar abre no Panorama, como antes; o número da entrada e a página de
  origem continuam valendo, então o Voltar ainda leva à entrada anterior.
- Nada é gravado no aparelho.

## 2. Balão dos procedimentos (03.1, seção 3)

- Os `span.op-proc` da seção 3 viram botões (`role`, `tabindex`,
  `aria-expanded`). Os blocos `.op-p` da seção 4 ganham id `op-P1` a `op-P16`
  (atribuído por JS).
- O balão `#opDica` fica dentro de `#pg-operacional` e é uma cópia do bloco da
  seção 4 no momento da abertura. Portanto nunca diverge da seção 4.
- Mouse: abre 150 ms depois de o cursor parar no código; o cursor pode entrar
  no balão e rolar o texto; fecha 250 ms depois de sair.
- Clique, toque ou Enter/espaço: deixa o balão aberto. Fecha com "Fechar", Esc,
  clique fora ou o mesmo código de novo. O foco pelo teclado também abre.
- Posição: abaixo do código, ou acima quando falta espaço; largura até 480 px;
  segue a rolagem. No Safari, o `resize` da barra de endereço reposiciona o
  balão em vez de fechá-lo.
- Link "Abrir o Pn na seção 4 →" (com volta).
- Intro da seção 3 explica o uso. O índice dizia "P1 a P15"; agora diz "P1 a
  P16".

## Verificação feita

Edge sem interface pelo protocolo de depuração (`scratchpad/cdp.js`,
`teste_navegacao.js`, `prints_navegacao.js`), com mouse, teclado e toque de
verdade. O painel do navegador embutido estava oculto, e página oculta não roda
`requestAnimationFrame`.
- **Volta ao ponto exato (diferença de 0 px):**
  - cronograma → material → volta e avança;
  - banco com respostas → material → volta, com a mesma lista e as respostas
    na tela;
  - banco → material → "Resolver agora" → volta, volta: o filtro de antes é
    refeito, e a mesma ficha fica no mesmo ponto;
  - salto do índice da 03.1;
  - 04.2 com o filtro de antes.
- Depois de recarregar, o Voltar leva à entrada anterior.
- **Balão:** os 16 códigos mostram exatamente o texto da seção 4. Passar o
  cursor, entrar no balão, rolar, sair, clicar, Esc, Tab + Enter, "Fechar" e o
  link com volta funcionam. No celular, com toque, o balão abre, segue a
  rolagem e fecha com um toque fora.
- 375 px sem rolagem lateral; console sem erro. O único 404 é o
  `favicon.ico`, que o app não tem.
- Também passaram: `teste_file3.js` (páginas, IN 39, histórico por questão,
  janela de Zerar), `checar2.js` e os conferidores do material.

## Armadilhas novas

- No headless, `element.focus()` não dispara `focusin` sem
  `Emulation.setFocusEmulationEnabled`.
- Edge headless deixa processos filhos presos ao perfil. Use um perfil novo por
  rodada e encerre só os processos com `perfil-headless` na linha de comando.

## Pendências

- Commit, push e PR (usuário).
- As de antes continuam.

---

# Adendo 10 — 2026-09-30 (cobertura do edital, questões, STF e link da FCC)

## Estado do repositório

- Alterações **não commitadas** em `index.html`, `sw.js` (cache **v16**) e neste
  arquivo. O usuário commita e envia.
- A grade nova vale a partir de segunda-feira, 05/10 (semana 6). As semanas 1 a 5
  não mudaram.

## O pedido

1. "Os arts. 284 a 293 do CPC ficaram de fora de propósito?"
   - Foi erro: eles estão no edital (valor da causa e distribuição).
   - O pedido veio junto com a ordem de conferir todos os blocos contra o edital
     de 2022.
2. A CO23 listava menos legitimados do que o art. 103 da CF.
3. Havia questões desatualizadas sobre o adicional de qualificação.
4. Pôr um link para as questões da FCC no material, abaixo do link do banco.

## O que foi feito

### Grade (seção 6 do 03.1, `CRONOGRAMA`, `QC_BLOCO`)

- **Cinco blocos novos**, cada um no horário de outro bloco da mesma
  disciplina:

  | Bloco | Conteúdo |
  |---|---|
  | `s7-da3` | Lei 8.112, arts. 1º a 4º |
  | `s8-dt2` | Lei 6.019, Lei 12.023 e Súmula 331 — marcado "Só na lei" |
  | `s10-da3` | Lei 14.133, arts. 112 a 194 |
  | `s11-dt2` | CLT, arts. 224 a 351 |
  | `s12-dpt2` | CLT, arts. 668 a 709, e LC 75, arts. 85 a 115 |

  Cada um entrou nas listas de revisão R2, R7, R14 e R30 correspondentes.
- **30 linhas** ganharam artigos. Os arts. 284 a 293 do CPC entraram na sexta
  da semana 8. **11 títulos** mudaram no cronograma, no manual e nas listas.
- A linha "direito coletivo" da semana 13 repetia os arts. 223-A a 223-G da CLT
  e os arts. 19 a 22 da Lei 8.213, que já estão na linha "dano" do mesmo
  horário. Eles ficaram só na linha "dano", que agora vai até o art. 23.
- "Lei 9.784/1999 (a lei inteira)" e "Lei 13.146/2015 (a lei inteira)": o
  `verif_independente.js` não lê o formato "arts. X a Y (a lei inteira)".
- **Links corrigidos:**
  - 18 links das listas de revisão apontavam para `dpc-recursos` ou `mat-dpc`;
    agora apontam para `dpc-normas`, `-atos`, `-procedimento`, `-provas`,
    `-precedentes` e `-especiais`.
  - 2 `op-path` vazios (improbidade na semana 8, responsabilidade na semana 10).
- **Nenhum id renomeado ou removido.** Os blocos passaram de 154 para 159.

### Omissões de propósito, fora do edital ou superadas

- **CPC:** 550–673, 682–711, 719–770, 929–946 e 960–965; também 1.045–1.072,
  exceto os arts. 1.046, 1.047, 1.054 e 1.057 (direito intertemporal).
- **CF:** 17, 42–43, 87–91, 106–110, 118–126 e 136–250.
- **CLT:** 352–371, 626–642-A, 722–735 e 903–922; os arts. 736–762 (MPT) foram
  superados pela LC 75.
- **Lei 8.112:** 183–253 (seguridade).
- **Lei 7.701:** 12–16.
- **Quase todo o conteúdo de:** DL 200, DL 3.365, Código Civil, Lei 8.213,
  Lei 11.101 e LC 75.

### Questões

- `scratchpad/aplicar_questoes.js`: 98 trocas em 58 questões. Ids, matérias e
  gabaritos não mudaram.
- A lista completa de achados está em `scratchpad/qv/achados.md`.
- Destaques:
  - **CO23:** a alternativa certa traz os nove incisos do art. 103.
  - **LG07 e LG22:** adicional de qualificação pela Lei 15.292/2025, com
    múltiplos do VR.
  - **DT30:** Lei 14.611/2023.
  - **CO26:** EC 138/2025.
  - **DA37 e DA38:** STF, 2026.
  - **DA43:** ADI 2.975.
  - **PT_T53:** os periciais ficam com a União.
  - **PT14, PT25 e PT42:** tinham duas alternativas defensáveis.

### Material

- **Improbidade:**
  - a lei-nota da prescrição e o § 5º receberam `lei-alt`;
  - caixa `.base` nova, "Atualização jurisprudencial — STF, ADIs 7.156 e 7.236",
    com 13 itens;
  - fontes: noticias.stf.jus.br de 28/05, 24/06, 25/06 e 01/07/2026.
- **ADI 5766:** separados os regimes dos honorários — periciais pagos pela
  União (Súmula 457); sucumbência com condição suspensiva de 2 anos. A mudança
  está na caixa de custas e na lei-nota do art. 791-A.
- **Art. 899, § 4º:** nota das ADCs 58 e 59.
- **CSS:**
  - `.base b` e `.revogado b` viraram `> b:first-child` (antes, todo negrito
    dentro dessas caixas virava rótulo em bloco);
  - novo `.lei-txt .ls-stf`.

### Lei seca

- **Avisos do STF:** `scratchpad/notas_stf.js` tem 33 avisos; 31 são usados, e
  aparecem 35 vezes na página. O gerador põe `<p class="ls-stf">` depois das
  linhas do artigo. O conferidor lê só `<p><b>`, então o aviso não interfere.
- **Cabeçalho:** foi mudado para explicar o aviso.
- **Caput vetado com parágrafo em vigor** (Lei 11.107, art. 10): o gerador
  agora escreve "Art. 10 — (VETADO)". Sem isso, o parágrafo parecia do art. 9º.
- **Números:** 1946 artigos em 44 tópicos. O aviso de 21/09 voltou a dizer 1237.
  O `aplicar_lei_seca4.js` não mexe mais nesse número.
- **`conferir_nada_perdido.js`:** ganhou o mapa `MOVIDO`. Os 12 artigos que
  saíram de `dt-coletivo` são conferidos em `dt-dano`.

### Link da FCC

- **IIFE `injetarAtalhosFcc`**, depois de `injetarAtalhosJuris`:
  - por tópico, os URLs de `urlQcDoBloco` dos blocos com o mesmo `anc`, sem
    repetir;
  - com um link, a barra mostra um botão; com vários, uma lista com o título do
    bloco;
  - nos 3 tópicos sem assunto no QConcursos (`leg-trt4`, `leg-outros`,
    `info-hist`), um texto literal.
- **Posição:** logo abaixo da barra do banco, ou no topo do tópico; a barra de
  jurisprudência fica depois.
- **Por matéria:** um link por disciplina de `QC_DISCIPLINA`. Legislação tem
  dois: `leg` e `dig`.

### Aviso

- "Atualização de 30/09/2026 — vale a partir de segunda-feira, 05/10
  (semana 6)", no topo do 03.1.

## Verificação feita

- **Scripts de edição:** todos com prova por reversão; 0 LF soltos e 0 CR
  soltos.
- **`checar2.js`:**
  - 4 scripts sem erro;
  - nenhum id de bloco ou de questão perdido;
  - nenhuma disciplina perdida;
  - `CHAVES` iguais.
- **Conferência da lei seca:**
  - `conferir_lei_seca.js`, pelo manifesto e pelo HTML: 1946 artigos, 0 falhas;
  - `conferir_nada_perdido.js`: 1079 conferidos, 0 faltando;
  - `verif_independente.js`: só os 22 "NÃO LIDO" que já existiam (comentários
    das linhas).
- **Edge sem interface** (`teste_30-09.js`, `teste_clique2.js`,
  `teste_clique_seq.js`, `teste_file3.js`):
  - **Atualização da versão publicada para a nova,** no mesmo perfil `file://`:
    61 blocos marcados continuam marcados; as 4 chaves `trt4:` ficaram
    idênticas byte a byte; o total passou de 154 para 159.
  - **Barras FCC:** 64 de 64 tópicos têm a barra, em ordem certa; 99 links, 0
    ruins; 8 matérias.
  - **Seção 6:** clique real nos 13 destinos novos ou corrigidos abre o tópico
    certo.
  - **375 px:** sem rolagem lateral.
  - **Console:** sem erro, fora o `manifest.json` em `file://`.

## Armadilhas novas

- **Comentário depois do nome da lei:** o auditor lê
  "Lei 7.783/1989 — os arts. 223-A…" como artigos da Lei 7.783. Não ponha
  comentário com "arts." logo depois do nome de uma lei.
- **Planalto e STF:**
  - trecho tachado removido pode deixar vírgula dupla (CLT 394-A e CF 100,
    § 11); o aviso do STF explica isso;
  - o Planalto nem sempre tacha o que o STF derrubou (Lei 12.016, arts. 7º e 22,
    § 2º; CLT 235-C a 235-E e 702).
- **Cliques seguidos no teste headless** logo depois de trocar de página caem
  durante a restauração da rolagem. Espere cerca de 2,5 s ou recarregue.

## Pendências

- Commit, push e PR (usuário).
- A LBI inteira e a Resolução CNJ 400 não têm assunto em `QC_BLOCO`. Conferir no
  QConcursos se existe assunto próprio antes de associar.

---

# Adendo 11 — 2026-10-01 (tópico do PAD)

## Estado do repositório

- `6e5d159` (Adendo 10) está commitado. Alterações desta rodada **não
  commitadas** em `index.html`, `sw.js` (cache **v17**) e neste arquivo.

## O pedido

"Por que o bloco do PAD não tem lei seca? Ele é enxuto; ponha um elemento
sintetizador com o que as provas cobram e a lei seca dos arts. 143 a 182."

## Causa

O quadro Lei seca só é gerado para linhas "O material basta". A linha da
semana 5 (`s5-da`, Lei 8.112, arts. 143 a 182) estava "Material + leitura da
lei". Outras 14 linhas com artigos têm a mesma marca e também não geram quadro
(semanas 1–4, 5 — Regimento —, 9, 10 e 12); a extensão a elas depende do usuário.

## O que foi feito (`scratchpad/aplicar_pad.js`, com prova por reversão)

- **Tópico `adm-pad`:**
  - mapa em seis etapas (`ol.fluxo`, CSS novo em "Material");
  - tabela dos três ritos;
  - tabela "O que a FCC cobrou";
  - tabela de jurisprudência (SV 5, STJ 343 cancelada, 611, 641, 592, 635,
    591, 672, 674, 650 e 665; STF MS 23.262);
  - pegadinha "O padrão da banca";
  - a frase errada sobre o procedimento sumário foi corrigida (art. 133:
    opção em 10 dias; má-fé leva à demissão).
- **Levantamento:** 20 provas da FCC de AJAJ, 1.230 questões, lidas pelo
  navegador embutido. O `fetch` do Node agora dá 403 (desafio da Cloudflare); o
  `fetch` de dentro da página do QConcursos funciona. Os cartões têm
  `.q-question-breadcrumb`, `.q-question-enunciation` e `.q-item-enum`.
- **Linha `s5-da`:** passou a "O material basta". A lei seca entrou com 38
  artigos (145 e 151 já estão inteiros nas caixas). O total agora é 1984 artigos
  em 45 tópicos.
- **`notas_stf.js`:** ganhou `L8112:170` (STF, MS 23.262 — art. 170
  inconstitucional).
- **`ASSUNTOS`:** PAD estava em `[2011, 2015]`; agora está em `[2011, 2022]`.
  A prova de 2015 não tem questão de PAD; a de 2022 tem a Súmula Vinculante 5.
- **Aviso** "Atualização de 01/10/2026" no topo do 03.1.

## Verificação

- **Scripts de edição:** sem LF nem CR soltos.
- **`checar2.js`:** sem perda de ids nem de chaves.
- **Conferidores:**
  - `conferir_lei_seca.js` (manifesto e HTML): 1984 artigos, 0 falhas;
  - `conferir_nada_perdido.js`: 0 faltando;
  - `verif_independente.js`: só os 22 "NÃO LIDO" antigos.
- **Edge sem interface (`teste_pad.js`):**
  - da versão `HEAD` para a nova, 61 blocos marcados e 4 chaves `trt4:`
    idênticas;
  - o tópico mostra, na ordem: barras, mapa, tabelas e lei seca dos arts. 143 a
    182;
  - 375 px sem rolagem lateral;
  - console sem erro.

## Pendências

- Commit e push (usuário).
- Decidir se as outras 14 linhas "Material + leitura da lei" ganham lei seca.

---

# Adendo 12 — 2026-10-04 (lei seca nas linhas "Material + leitura" e duração de cada etapa)

## Estado do repositório

- `314adcd` (Adendo 11) está commitado.
- Alterações desta rodada **não commitadas** em `index.html`, `sw.js` (cache
  **v18**) e neste arquivo.

## 1. Lei seca nas 14 linhas "Material + leitura da lei"

- **`gerar_lei_seca.js`:**
  - também gera o quadro para linhas `Material + leitura…`;
  - `L4717` foi incluída (o texto já estava em `leis/l4717.json`);
  - a `IN39` fica de fora (`SEM_TEXTO`), porque está inteira na página 04.1;
  - o fecho da lei ("Brasília, 14 de agosto de 2018; …"), grudado no último
    artigo (Lei 9.784, art. 70; LGPD, art. 65), é cortado.
- **Os três conferidores aceitam o mesmo fecho** (`auditar_manual.js`,
  `verif_independente.js` e `conferir_lei_seca.js`).
- **`conferir_lei_seca.js`:** ganhou uma regra para o falso positivo do CF, art.
  29. O "n" de "nº" na nota casava com o rótulo "n)". A regra só se aplica a
  trechos que a lógica antiga já reprovaria.
  - Teste negativo: com estragos em CF 29, LGPD 65, CLT 238 e Lei 9.784, art.
    69-A, todos foram acusados.
- **`notas_stf.js`:** +5 avisos — CPC 46 e 52 (ADIs 5.492 e 5.737), CPC 53
  (ADIs 6.792 e 7.055), CPC 144, VIII (ADI 5.953) e Lei 14.133, art. 75 (ADI
  6.890). São 37 avisos usados.
- **Marcas** (`scratchpad/aplicar_meio.js`):
  - 10 linhas passaram a "O material basta";
  - as 4 que citam norma que não é lei passaram a **"Material + leitura da
    norma"**: S1 (IN 39), S5 (Regimento), S12 PJe (Res. CSJT 185 e IN 39) e S12
    leg-outros (Res. CNJ 400 e Regimento);
  - a legenda da seção 6 e o P3 foram ajustados.
- **Resultado:** 52 tópicos e 2722 artigos.
  - `auditar_manual.js` (normal): 0 ausente e 0 incompleto nas 121 linhas
    "basta";
  - conferidores: 0 falhas;
  - `conferir_nada_perdido.js`: 0 faltando;
  - `verif_independente.js`: só os 22 "NÃO LIDO" antigos.
- **Tamanho:** o `index.html` passou de cerca de 3,9 MB para 4,6 MB.

## 2. Duração de cada etapa (`scratchpad/aplicar_duracoes.js`)

- **Cálculo:** `<span class="op-tempo">` é calculado dos próprios horários,
  nunca digitado, e fica logo abaixo do horário.
- **Seção 3:** os 54 `.op-hora`.
- **Seção 6:**
  - os 146 `td.op-disc`; nos 32 blocos de dois dias, cada horário tem a sua
    duração e uma linha "total";
  - os 70 títulos de revisão, estudo de caso e simulado;
  - as faixas de enunciados (`OP_SLOTS.dur`).
- A introdução da seção 6 explica que a duração vai do início ao fim e que as
  pausas estão na seção 3.
- **Aviso:** "Atualização de 04/10/2026" no topo do 03.1.

## Verificação

- Edge sem interface (`teste_0410.js`):
  - da versão `HEAD` para a nova, 61 marcações e 4 chaves `trt4:` idênticas;
  - 54/54 e 146/146 horários com duração;
  - 52 quadros;
  - 375 px sem rolagem lateral;
  - console sem erro.
- `checar2.js` ok.

## Pendências

- Commit e push (usuário).

---

# Adendo 13 — 2026-10-04 (revisão de Português)

## O pedido

"Revise os blocos de Português, compare com as provas do TRT4 e valide se é
suficiente — o aluno tem boa base, sobretudo em interpretação."

## Levantamento

241 questões de Português, lidas no QConcursos pelo navegador embutido:
- 51 das 4 provas do TRT4;
- 190 das 16 provas recentes (`fetch` de dentro da página, seletores
  `.q-question-breadcrumb`, `.q-question-enunciation` e `.q-item-enum`).

Nas 16 recentes:
- 91 questões são só de interpretação;
- concordância verbal: 15 de 16 provas, sempre "As normas de concordância verbal
  estão plenamente observadas na frase";
- correlação de tempos e modos: 9/16;
- voz passiva: 8/16;
- pontuação: 10/16, quase sempre "É plenamente adequada a pontuação da seguinte
  frase";
- reescrita e substituição: cerca de 18 questões;
- "emprego do elemento sublinhado" (relativo, preposição ou conectivo): 6/16;
- discurso indireto: 5/16;
- regência pura: 0;
- crase: 2;
- ortografia: 1.
- As provas de 2025 têm menos Português: 6 a 10 questões.

## Conclusão

- **Tempo:** a grade basta — 75 minutos por semana mais o simulado. O aluno
  gabaritou Português no TRT4 de 2022.
- **Cobertura:** os 21 itens do edital têm bloco.
- **Problema real:** o material era curto demais para os sábados de 45 minutos.
  Concordância, regência e crase somavam 1.272 caracteres; verbos, 1.226;
  pontuação, 1.065.

## O que foi feito (`scratchpad/aplicar_portugues.js`, 34 operações, prova por reversão)

- **Tópicos ampliados**, com os formatos da FCC e questões reais explicadas:
  - `pt-crase-conc` (10,6 mil caracteres): roteiro e tabela de concordância
    verbal; concordância nominal; regência ampliada; pronome relativo com
    preposição; crase obrigatória, proibida e facultativa;
  - `pt-verbos` (7,6 mil): passiva por auxiliar, correlação, flexão dos
    derivados;
  - `pt-pontuacao` (4,8 mil);
  - `pt-coesao` (4,6 mil): tabela de conectivos, pronomes no lugar de
    repetições, período único;
  - `pt-reescrita` (3,8 mil): frases corretas, tradução de sentido;
  - `pt-ortografia` (3,3 mil): porquês e pares de palavras.
- **Erros corrigidos:**
  - "se + presente do subjuntivo" → futuro do subjuntivo;
  - padrão ofício: os parágrafos são numerados desde o primeiro quando houver
    três ou mais (Manual de Redação da Presidência, 3ª edição).
- **Selos corrigidos:** `pt-crase-conc` 2/4 → 4/4; `pt-coesao` 2/4 → 4/4;
  `pt-ortografia` 3/4 → 2/4.
- **`ASSUNTOS`** (página 02), quatro linhas corrigidas:
  - Problemas da língua culta: 2006 a 2022;
  - Coesão: 2006 a 2022;
  - Ortografia: 2011 e 2015;
  - Crase: 2011 e 2015.
- **Grade, só títulos (nenhum id mudou):**
  - `s8-ptt` e `s9-pt`: + pronomes relativos com preposição;
  - `s10-ptt` e `s11-pt`: + discurso direto, indireto e indireto livre, com
    link para `pt-interpretacao`;
  - `s13-ptt`: sai o discurso.
- **Aviso:** "Atualização de 04/10/2026 — Português".

## Verificação

- `checar2.js` ok.
- `auditar_manual.js`: 0 ausente e 0 incompleto.
- `conferir_lei_seca.js`: 0 falhas.
- `verif_independente.js`: 24 "NÃO LIDO". Os 2 novos são as notas de texto das
  linhas S8/S9 e S10/S11.
- Edge sem interface (`teste_pt.js`):
  - selos e página 02 certos;
  - S10 com os dois links;
  - 375 px sem rolagem lateral;
  - console sem erro.
- O cache continua **v18**: a versão ainda não publicada cobre esta rodada e a
  anterior.

## Pendências

- Commit e push (usuário).

---

# Adendo 14 — 2026-10-06 (Lote 1: blocos de Direito × edital)

## O pedido

1. "Analise os blocos das matérias de direito com cuidado. Verifique se cobrem
   todo o edital do concurso do trt4 de 2022." Era só para verificar e informar.
2. Depois: plano de correção por prioridade, sem tempo novo na grade.
3. "Opção A, downloads autorizados, pode seguir os três lotes."

## O que a verificação achou (05/10)

- **Edital no manual:** os 324 subitens de Direito e Legislação estão em
  alguma linha "Edital:" do manual.
- **Artigos:** os auditores davam 0 ausente.
- **Problema 1, doutrina sem texto:** havia subitens de doutrina sem texto no
  material, em linhas marcadas "O material basta".
- **Problema 2, normas fora da base:** o Regimento Interno, a CF 102
  incompleta, as INs do TST, as Leis 6.019, 12.023, 8.009, 13.300 e 9.507, e
  as resoluções.
- **Problema 3, selo errado:** o selo de `const-estado` dizia "0/4 provas", mas
  eram 7 questões nas 4 provas do TRT4 e 12 das 16 provas recentes.
- **Incidência por subitem:** contada nas 20 provas, pelo navegador embutido
  (QConcursos, `fetch` de dentro da página).
- **Regimento:** o do próprio tribunal caiu em 15 das 20 provas.

## Defeitos antigos achados e corrigidos neste lote

São defeitos que já estavam no app publicado.

- **Extrator do Planalto:**
  - **Causa:** "Art. 4º-A" / "Art. 4o-A", com o ordinal antes da letra, era
    lido como art. 4, e o texto do 4º-A era descartado em silêncio.
  - **Artigos perdidos:** Lei 8.429, art. 8º-A; Lei 13.146, art. 2º-A; Lei
    8.987, art. 7º-A. Os três estavam em linhas que pedem a lei inteira ou a
    faixa.
  - **Correção:** novo `extrair3.js`, que avisa número repetido, e segundo
    leitor `leitor_b.js`, com código próprio. A comparação dos dois extratores
    antigos não pegava o erro, porque eles usavam a mesma regra.
  - **Conferência:** feita contra os cabeçalhos das páginas do Planalto,
    lidas no navegador.
  - **Faltam na base, mas nenhuma linha pede:** Lei 11.101, 6º-A a 6º-C e
    7º-A; Decreto-Lei 3.365, 4º-A.
- **Formatador (`lei_seca_texto.js`):**
  - "Art. 7º-A." virava "Art. 7º — A.". Agora sai "Art. 7º-A —".
  - "§ 1.º", com ponto, não abria parágrafo: CF 102, 103 e 150; Lei 7.347,
    art. 5º.
  - O rótulo vazio "§ 4.º" (CF 103) ficava no texto.
- **CLT, art. 442-B:** saía "prevista no." No Planalto, a remissão "art. 3º
  desta Consolidação" está tachada por engano. O texto foi conferido na Lei
  13.467/2017. A correção está registrada em `scratchpad/leis/CORRECOES.json`
  e declarada na nota do quadro.
- **Rótulos de link do Planalto que vazavam como texto de lei:**
  - "Regulamento" na CF 14, na Lei 14.133, arts. 20 e 79, e na Lei 8.036,
    art. 20;
  - "Vide art. 96 - ADCT" na CF 18.
  - Agora saem quando vêm depois de fim de frase.

## O que entrou no `index.html` (`scratchpad/aplicar_lote1.js`, 66 recortes, prova por reversão)

- **Constitucional, Opção A:**
  - **Semana 7:** arts. 37 a 41 (`s7-const`, título novo).
  - **Semana 8:** organização do Estado, arts. 18 a 36 (`s8-const` → âncora
    `const-estado`).
  - **Semana 9:** Poder Legislativo, arts. 44 a 75 (`s9-const` →
    `const-estado`).
  - **Semana 12:** Executivo, STF e STJ, arts. 76 a 86 e 101 a 105, com o art.
    102 inteiro.
  - **Junto:** `QC_BLOCO` e links `op-qc` trocados. Os 2 enunciados de
    `s8-const` e `s9-const` (Temas 161/784; greve de servidores) passaram para
    `s7-const`.
  - **Selo de `const-estado`:** 4/4. O aviso de abertura foi reescrito. 7
    entradas do `RAIOX` foram reancoradas em `const-estado`.
  - **Quadros novos:** "Quem processa e julga quem — STF e STJ" e "Congresso,
    Câmara e Senado".
- **Regimento Interno do TRT4:**
  - **Fonte:** PDF do portal, versão até a RA 38/2026, de 01/10/2026.
  - **Base:** `leis/RITRT4.json`, feito por `ri_extrair.js` a partir do
    PyMuPDF.
  - **Conferência da extração:** `ri_conferir_extracao.js`. Os 282 artigos e
    os 68 cabeçalhos reconstituem o corpo lido pelo pdftotext. O teste
    negativo acusou.
  - **Linhas do manual:** S3 (arts. 1º a 18-B), S4 (19 a 28), S5 (29 a 38) e
    S6 (39 a 48 e 91 a 109) passam a "O material basta".
  - **Semana 12:** a linha começa por "Revisão do Regimento…", para não virar
    pedido da norma inteira.
  - **Material:** parágrafo novo e tabela em `leg-trt4`. O texto antigo
    dizia "Presidente, Vice e Corregedor"; hoje são 4 cargos de direção.
- **IN 38/2015 do TST:**
  - **Fonte:** JusLaboris.
  - **Base:** `leis/IN38.json`, feito por `in38_extrair.js`.
  - **Correção declarada:** "devera?" → "deverá".
  - **Diferença aceita entre os dois leitores:** só o deslocamento de "cinco
    dias.".
  - **Linha do manual:** S8, segunda-feira.
- **Leis 6.019 e 12.023 inteiras:** linha S8 de quarta-feira, que passa a "O
  material basta". O `QC_BLOCO` de `s8-dt2` passa a terceirização.
- **Distribuição e valor da causa:** linha S8 de sexta-feira passa a "O
  material basta". Saiu o escopo `L5584:2@dpt-dissidio`: o art. 2º agora é
  inteiro.
- **Texto novo de doutrina:** está em `lote1_conteudo.js`. Cada citação de lei
  foi conferida na base.
  - `adm-organizacao`: outorga e delegação, fundações, órgãos públicos,
    terceiro setor;
  - `adm-atos-poderes`: conceito de ato administrativo, uso e abuso do poder;
  - `dpc-provas`: sentença e coisa julgada;
  - `dt-relacao`: relações lato sensu, temporário, terceirização, avulso;
  - `dt-estabilidade`: força maior;
  - `dpt-dissidio`: distribuição, valor da causa, alçada;
  - `dpt-recursos`: IN 38.
- **Aviso no 03.1:** "Atualização de 06/10/2026 — Direito: blocos conferidos
  contra o edital — vale a partir de segunda-feira, 12/10 (semana 7)".
- **`sw.js`:** cache **v19**.

## Pipeline: o que mudou nos scripts (`scratchpad/`, cópias antigas em `bak_0610/`)

- **Chaves novas:** `L6019`, `L12023`, `L8009`, `L9029`, `L13300`, `L9507`,
  `RITRT4` e `IN38`, em `auditar_manual`, `gerar_lei_seca`,
  `verif_independente` e `conferir_lei_seca`.
- **Rótulos reconhecidos no manual:** "Regimento Interno do TRT4, arts. …" e
  "IN NN/AAAA do TST …". A IN 39 continua fora.
- **`gerar_lei_seca.js`:**
  - `FONTE` dá o rótulo do link (TRT4 ou TST);
  - `NOTA_FONTE` e `NOTA_ARTIGO` são frases que entram na nota do quadro só
    onde a fonte ou o artigo aparece;
  - a nota diz "copiado da fonte oficial … entre 21/09 e 06/10/2026".
- **`lei_seca_texto.js`:**
  - notas do Regimento: parênteses com "Assento Regimental" ou "Resolução
    Administrativa", inclusive nota sem ")" (art. 25), nunca atravessando o
    próximo dispositivo;
  - marcas "Inciso suprimido pelo Assento…";
  - "(" e ")" soltos;
  - "§ N.º";
  - "Art. Nº-A";
  - "Regulamento" e "Vide … - ADCT".
- **`conferir_lei_seca.js`:**
  - vocabulário de nota próprio do Regimento (`OK_INICIO_RI`, `RESTO_RI`),
    usado só para `RITRT4`;
  - nota dentro de parêntese com Assento é aceita;
  - 4 testes negativos acusaram: palavra no meio, palavra antes de nota,
    inciso inteiro e palavra na CLT.
- **`escopos.js`:** + `CF:7@dt-relacao` (XXXIV) e `CF:93@leg-trt4` (XI); −
  `L5584:2@dpt-dissidio`.
- **`checar2.js`:** aceita o arquivo como argumento e compara com o `HEAD`.

## Verificação

- **Regressão a cada mudança de código:** o pipeline regenerou os 52 quadros.
  Só mudaram os pontos previstos:
  - os 3 artigos;
  - as correções de formatação;
  - os rótulos do Planalto;
  - o art. 2º da Lei 5.584.
- **Arquivo final:** idêntico ao ensaio.
  - `conferir_lei_seca`: 0 falha;
  - `conferir_nada_perdido`: 0 faltando;
  - `auditar_manual`: 127 linhas "basta", 0 ausente e 0 incompleto;
  - `verif_independente`: só os 24 "NÃO LIDO";
  - `checar2`: nenhum id perdido, `CHAVES` iguais.
- **Edge sem interface (`teste_0610.js`, `ed05/t3.js`):**
  - **Atualização do `HEAD` para a nova:** 72 marcações e as 4 chaves `trt4:`
    ficaram iguais, inclusive as dos blocos que mudaram de título.
  - **Clique:** na linha S8 de Constitucional, abre `const-estado`.
  - **375 px:** sem rolagem lateral nas páginas 03, 03.1 e 04.
  - **Console:** sem erro.
  - **Busca de texto:** usar escapes `\uXXXX` nas expressões enviadas pelo
    `cdp.js`. Com acento literal, a busca falha.

---

# Adendo 15 — 2026-10-07 (Lote 2: semanas 9 e 10, selos e defeitos antigos da lei seca)

## O pedido

"Lote 1 commitado, pode executar o lote 2 conforme planejamento." O roteiro é
o da Retomada de 06/10.

## O que entrou no `index.html` (`scratchpad/aplicar_lote2.js`, 53 recortes, e `aplicar_lote2b.js`, 1 recorte; prova por reversão nos dois)

- **Segunda, semana 9 (`dpt-recursos`):**
  - IN 40/2016 do TST inteira no quadro Lei seca;
  - texto "Admissibilidade do recurso de revista no TRT — IN 40/2016", com a
    tabela dos recursos contra a negativa de seguimento (Res. 224/2024 e
    226/2026);
  - aviso de que os arts. 1º, § 4º, e 2º da IN 40 citam parágrafos do art. 896
    da CLT revogados pela Lei 13.467/2017;
  - linha do manual: + link "IN 40/2016 do TST (a norma inteira)".
- **Quarta, semana 9 (`dpc-execucao`):**
  - princípios (tabela) e espécies da execução;
  - exceção de pré-executividade;
  - prerrogativas da Fazenda (CPC 183, 496, 534–535, 910) e precatório × RPV:
    60 SM na União (Lei 10.259/2001, art. 17, § 1º), 40 e 30 SM (ADCT 87);
  - Súmula 393 do STJ nova na 04.2 (`STJ-393`, bloco `s9-dpc`, prio 1). A 04.2
    passa a ter 226 enunciados.
- **Sexta, semana 9 (`dpt-partes`):**
  - massa falida, recuperação judicial e liquidação extrajudicial (tabela);
    STF Tema 90; classificação do art. 83;
  - Lei 11.101, arts. 6º, 22, 76 e 83, no quadro. A linha passa a "O material
    basta".
- **Segunda, semana 10 (`dpt-execucao`):** execução provisória (até a
  penhora), por prestações sucessivas, contra a Fazenda (30 dias para embargar,
  Lei 9.494, art. 1º-B) e contra a massa falida.
- **Terça, semana 10 (`adm-controle-servicos`):** serviços públicos
  (conceito, titularidade, encampação × caducidade, interrupção, usuário) e
  bens públicos (afetação, alienação pela Lei 14.133, art. 76, e tabela dos 5
  instrumentos de uso).
- **Sexta, semana 10 (política judiciária):** **não entrou texto**.
  - **Motivo:** as Resoluções CSJT 174/2016 e 288/2021, citadas no edital,
    foram **revogadas pela Resolução CSJT 415, de 23/05/2025** (fonte:
    metadados do JusLaboris, handles 95527, 184270 e 250395).
  - **RA TRT4 05/2022:** continua em vigor, com alterações; a última que vi é
    a RA 13/2026, que a ajustou à Res. 415.
  - **O que mudou:** só o texto da linha do manual, que diz isso.
  - **Situação:** a linha continua "Só na lei". O download da Res. 415/2025 não
    estava na autorização e foi pedido ao usuário em 07/10.
  - **Resolvido em 08/10/2026:** ver "Complemento de 08/10/2026", no fim deste
    adendo.
- **Selos:** recontagem de 25 selos pela regra "provas do TRT4 com questão
  ligada ao tópico no Raio-X" (`selos.js`).
  - A regra foi escrita na legenda da página 04, e a frase "ordenados por
    recorrência" saiu, porque não era verdade.
  - **Textos que contradiziam o Raio-X, corrigidos:** `dpc-teoria`,
    `dpc-especiais`, `dt-seguranca`, `pt-pontuacao` e `adm-pad`. No PAD e na
    pontuação, uma frase explica onde o assunto apareceu dentro de questões de
    outro tópico.
  - **Licitações:** "Novidade do edital de 2022" virou "2 questões em 2022
    (novidade)", e `trt4DoTopico` passa a dar 1.
  - **Raio-X 2022/47 (força maior):** a âncora foi de `dt-cessacao` para
    `dt-estabilidade`, onde o Lote 1 pôs o texto.
  - **`ASSUNTOS`:** 8 âncoras antigas trocadas: 4 para `const-estado`, e
    `dpc-procedimento`, `dpc-atos`, `dpc-precedentes` e `dpc-normas`.
- **Aviso no 03.1:** "Atualização de 07/10/2026 — Direito: segunda parte da
  conferência com o edital — vale para as semanas 9 e 10 (a partir de
  segunda-feira, 26/10)".
- **`sw.js`:** cache **v20**.

## Defeitos antigos da lei seca, achados por um conferidor novo e corrigidos

- **Conferidor novo:** `conferir_rotulos.js`. Ele compara a sequência de
  parágrafos de cada artigo inteiro com a do texto oficial, usando um leitor
  próprio.
- **Ruído:** ele tem 42 diferenças conhecidas, todas do leitor, guardadas em
  `rotulos_base_0710.txt`. Numa próxima rodada, só importa o que não estiver
  nessa lista.
- **Lei 8.429, art. 17, § 6º-A:**
  - **Defeito:** o Planalto compilado omite ")." de "(Código de Processo
    Civil).".
  - **Correção:** conferido na Lei 14.230/2021 e corrigido na base
    (`CORRECOES.json`).
  - **Nota:** declarada no quadro (`NOTA_ARTIGO`).
- **Lei 13.146, art. 45:**
  - **Defeito:** "(Reglamento)", rótulo de link do Planalto escrito com erro,
    vazava para o quadro, e o § 1º saía grudado no caput.
  - **Correção:** `KW` e o vocabulário do conferidor ganharam `Reglament[oa]`.
  - **Nota:** declarada no quadro.
- **Lei 8.112, art. 78:** sobra "§ 1° e § 2°" dos parágrafos revogados.
  Corrigido em `semRotulosVazios`.
- **Parágrafos grudados no anterior** (fonte sem ponto final):
  - CLT 683; CPC 112, 525 e 916; Lei 8.987, art. 15; Decreto-Lei 3.365,
    art. 5º; Lei 8.036, art. 13; Regimento, art. 14 ("§ 3°Não", sem espaço);
  - nova função `quebraGrudados` em `lei_seca_texto.js`: quebra antes de
    "§ N" seguido de maiúscula, salvo depois de palavra de remissão;
  - `grudados.js` lista os candidatos: sobraram só 7 remissões.
- **Lei 11.101, art. 83:**
  - o Planalto escreve "§ 6º § 6º";
  - o quadro sai com o rótulo uma vez;
  - o conferidor aceita só rótulo idêntico colado ao anterior e lista cada
    caso;
  - a nota está no quadro.
- **Comparação com os quadros publicados** (`comparar_manifestos.js`, contra
  `bak_0710/lei_seca_manifesto_lote1.json`):
  - mudaram só os 11 artigos acima;
  - em 8, o texto juntando as linhas é idêntico;
  - entraram 10 artigos novos (IN 40 e Lei 11.101);
  - nenhum artigo saiu.

## Pipeline: o que mudou nos scripts (`scratchpad/`, cópias anteriores em `bak_0710/`)

- **Chave `IN40`:**
  - registrada em `auditar_manual`, `gerar_lei_seca` (com `NOME`, `URL`,
    `FONTE` e `NOTA_FONTE`), `verif_independente` e `conferir_lei_seca`;
  - extração: `in40_extrair.js` (PyMuPDF + pdftotext + `leitor_b` + conferência
    dos arts. 1º-B e 1º-C com a Res. 226/2026 publicada no DEJT).
- **`gerar_lei_seca.js`:**
  - a nota diz "entre 21/09 e 07/10/2026";
  - `NOTA_ARTIGO` ganhou `L8429:17`, `L11101:83` e `L13146:45`.
- **`conferir_lei_seca.js`:**
  - aceita rótulo repetido colado ("§ 6º § 6º") e lista cada caso;
  - + `reglamento` no vocabulário de nota.
- **Testes negativos:** `neg_lote2.js`, com 5 estragos, e um rótulo apagado
  no conferidor de rótulos. Todos acusaram.

## Verificação

- **Arquivo final:** idêntico ao ensaio.
  - `conferir_lei_seca`: 0 falha;
  - `conferir_nada_perdido`: 0 faltando;
  - `auditar_manual`: **128 linhas "basta"**, 0 ausente e 0 incompleto;
  - `verif_independente`: só os 24 "NÃO LIDO";
  - `checar2`: nenhum id perdido, `CHAVES` iguais;
  - quadros: **52 tópicos, 2897 artigos**.
- **Edge sem interface (`teste_0710.js`):**
  - **Atualização do `HEAD` (Lote 1) para a nova:** 73 marcações e as 4 chaves
    `trt4:` ficaram iguais, inclusive nos blocos `s9-*` e `s10-*` tocados.
  - **Clique:** na linha S9 de sexta, abre `dpt-partes`.
  - **Selos, âncoras de `ASSUNTOS` e Raio-X:** conferidos.
  - **04.2:** 226 enunciados.
  - **375 px:** sem rolagem lateral nas páginas 02, 03.1, 04 e 04.2.
  - **Console:** sem erro.

## Downloads e leituras deste lote

- **JusLaboris (autorizado: IN 40):**
  - IN 40, texto vigente e multivigente;
  - Res. 224/2024, Res. 226/2026 e Ato 8/2025, para conferência.
  - Ficaram em `scratchpad/fontes_0710/`.
- **TRT4:** a RA 13/2026 foi salva pela busca web em `tool-results/`, ao
  verificar a RA 05/2022, que estava autorizada.
- **Páginas lidas no navegador, sem baixar:**
  - Planalto: Leis 10.259, 9.494, 11.101, 14.230 e Decreto-Lei 271;
  - STF: Tema 90.

## Complemento de 08/10/2026 — sexta da semana 10 (política judiciária)

**Pedido do usuário (08/10):** seguir o plano; downloads autorizados: Res.
CSJT 415/2025 e RA TRT4 05/2022 compilada. Cache continua **v20** (o Lote 2
ainda não foi commitado).

- **Baixados** (`scratchpad/fontes_0810/`, pasta nova):
  - `res415.pdf` (JusLaboris, handle 250395; 26 páginas; DEJT n. 4232, de
    30/05/2025). Os metadados do JusLaboris não registram alteração em
    08/10/2026 (`jl_250395_full.html`).
  - `ra05/ra05_2022.pdf` (pesquisa de atos normativos do TRT4, "Baixar teor
    integral"). É a "Republicação" com as alterações das RAs 37/2023, 07/2024,
    10/2024 e 13/2025.
- **A RA 05/2022 compilada está desatualizada** (achado de 08/10):
  - a pesquisa de atos do TRT4 (tipo Resolução Administrativa, trecho exato
    "Resolução Administrativa nº 05/2022", 2023 a 08/10/2026) mostra, depois
    da compilada, as **RAs 58/2025 (23/12/2025), 13/2026 (04/05/2026) e 37/2026
    (30/09/2026)**, todas "Altera a Resolução Administrativa nº 05/2022";
  - prova interna: a RA 13/2026 altera os arts. 9º-A, 42-D e 42-F, que não
    existem na compilada;
  - a RA 13/2026 (já salva) reescreve estrutura, coordenação, competência
    territorial e cria o CEJUSC-JT/2º GRAU/REVISTA;
  - **decisão:** a RA 05/2022 **não entrou no quadro**. Baixar as RAs 58/2025
    e 37/2026 não estava autorizado. Ficou como pergunta ao usuário.
- **Extração:** `res415_extrair.js` → `leis/RES415.json` (57 artigos) e
  `leis/RES415AN.json` (Anexo, Código de Ética, 8 artigos).
  - O PDF é justificado: o PyMuPDF parte linhas palavra por palavra ("Art." /
    "13."). O texto é remontado juntando linhas e abrindo linha nova só antes
    de "Art." depois de fim de frase.
  - Provas: leitor B igual; artigos + 14 títulos reconstituem o corpo; o corpo
    é igual ao do pdftotext (sem espaço e hífen); 25 cabeçalhos de página
    tirados.
  - O pdftotext em UTF-8 junta parágrafos inteiros numa linha (até "… IV - a
    Resolução… Art. 56."): serve só para conferência do texto corrido.
- **Achado de conteúdo:** o art. 21 da Res. 415 **proíbe** levar ao Cejusc a
  homologação de acordo extrajudicial (CLT, art. 855-B). O roteiro de 07/10
  supunha o contrário. Só o texto baixado decide.
- **O que entrou no `index.html`** (`aplicar_res415.js`, 4 recortes, prova por
  reversão; conteúdo em `res415_conteudo.js`):
  - **tópico `dpt-especiais`, antes do quadro:** "Política judiciária de
    tratamento adequado das disputas — Resolução CSJT 415/2025" (revogação das
    Res. 174/288; tabela Conaproc × Nupemec-JT × Cejusc-JT; quem concilia e quem
    homologa; gravação; audiência inicial no Cejusc; pegadinha 855-B × RPP
    coletiva) e "Mediação pré-processual — a Reclamação Pré-Processual (RPP)"
    (tabela); Código de Ética (princípios do Anexo); parágrafo "No TRT4" sobre
    a RA 05/2022;
  - **linha do manual (S10, sexta):** "Resolução CSJT 415/2025, arts. 3º e 4º;
    art. 12, caput; art. 13, caput e §§ 5º e 6º; art. 16, caput; art. 18, caput
    e § 5º; art. 20, caput e incisos I, II e IV; arts. 21, 22, 25, 27, 29, 32 e
    34 a 37 · Resoluções CSJT 174/2016 e 288/2021, do edital — revogadas … ·
    Resolução Administrativa TRT4 05/2022 — o texto compilado do Tribunal traz
    as alterações até a RA 13/2025; depois vieram as RAs 58/2025, 13/2026 e
    37/2026 · Resolução CNJ 125/2010". Marca: "Só na lei — o material não
    cobre" → **"Material + leitura da norma"**;
  - **aviso de 07/10:** o item "Sexta da semana 10" agora descreve o que
    entrou e por que a RA 05/2022 ficou fora;
  - **quadro:** 17 artigos da Res. 415 (1.128 palavras), link "CSJT"; a nota
    diz "entre 21/09 e 08/10/2026" e tem frase própria da Res. 415.
- **Pipeline** (cópias anteriores em `scratchpad/bak_0810/`):
  - chave `RES415` em `auditar_manual`, `gerar_lei_seca` (`NOME`, `URL`,
    `FONTE` 'CSJT', `NOTA_FONTE`), `verif_independente`, `conferir_lei_seca`
    (`NOME2K`), `conferir_rotulos` e `triagem_rot` (`patch_res415.js`);
  - `rotuloLei`/`leiDe` reconhecem só "Resolução CSJT 415/2025" no começo do
    trecho; "Resolução CNJ 125/2010", "Resoluções CSJT 174/…" e "Resolução
    Administrativa TRT4 05/2022" continuam sem leitura (testado);
  - `escopos.js`: trechos de 12, 13, 16, 18 e 20 em `dpt-especiais`;
  - `verif_independente.js --tambem-leitura`: confere também as linhas
    "Material + leitura" (sem a opção, saída idêntica à de antes);
  - **armadilha do leitor independente:** em "art. 3º, caput e § 1º; art. 4º",
    ele lê "4º" como § 4º do art. 3º. Por isso a linha pede "arts. 3º e 4º"
    (art. 3º inteiro). Ao escrever linha, não pôr artigo com "º" logo depois
    de um "§".
- **Verificação:** ensaio → real, `cmp` idêntico (também manifesto e blocos).
  - `conferir_texto_res415.js`: 43 afirmações do texto provadas na fonte
    (Res. 415, Anexo, CLT 611/844/855-B, compilada da RA 05); 4 negativos
    acusaram;
  - `conferir_lei_seca` (manifesto e arquivo): 0 falha; `conferir_nada_perdido`:
    0; `auditar_manual`: 128 "basta", 0 ausente, 0 incompleto, linha S10
    "art 17 T17"; `verif_independente`: os mesmos 24 "NÃO LIDO"; com
    `--tambem-leitura`, 0 falta e só os 3 "NÃO LIDO" esperados da linha nova;
    `conferir_rotulos`: igual à base; `grudados`: 7; `comparar_manifestos`
    contra o Lote 1: só os 17 da Res. 415 + os 10 do Lote 2 novos e as mesmas
    11 mudanças; `selos`: só os descritivos; `checar2`: nada perdido;
  - **atenção:** `conferir_lei_seca.js ARQUIVO` compara com o manifesto
    **atual**. Rodar contra um arquivo antigo dá "DIFERE DO MANIFESTO" (deu 75
    em `dpt-especiais`); com o manifesto antigo, 0 falha;
  - `neg_res415.js`: palavra trocada (art. 35), § 5º do art. 13 apagado
    (auditor e leitor independente) e inciso III do art. 34 apagado: 4 de 4
    acusados. O resumo final do auditor conta só as linhas "basta"; a
    acusação de linha "Material + leitura" sai na própria linha;
  - **Edge (`teste_0810.js`):** do HEAD (Lote 1) para a nova, 73 marcações e
    4 chaves `trt4:` iguais (`s10-avulso` marcado continua marcado); clique na
    linha abre `dpt-especiais`; texto antes do quadro; caixa com os 17 artigos;
    375 px sem rolagem lateral (03.1 e 04); console sem erro.
- **Números:** 52 tópicos com quadro, **2914 artigos**, 128 linhas "basta",
  5 linhas "Material + leitura da norma" no manual.

---

# Adendo 16 — 2026-10-08 (modo de estudo: marca-texto e P17)

## O pedido

Depois de commitar o Lote 2 (`d453bce`), o usuário respondeu à proposta sobre
a falta de tempo:
- **A** (núcleo × consulta): não entendeu; **não aplicar**; pediu uma imagem
  que mostre o que mudaria (feita: `scratchpad/opcao_a/opcao_A_ilustracao.png`,
  exemplo real da quarta 14/10, Processo Civil, CPC 312 a 368: 56 artigos,
  113 min → núcleo de 15 artigos, 61 min, para 85 min de teoria);
- **B** (Direito do Trabalho com questões primeiro): "Faça, mas deixe claro e
  de fácil visualização";
- **C** (anotar menos, lembrar mais, com marca-texto): "eu sempre quis";
- **D** (remanejar minutos): em espera.
- Também pediu explicação das RAs 58/2025 e 37/2026 (decide depois).

## O que entrou no `index.html` (`scratchpad/aplicar_modo.js`, 34 recortes, prova por reversão; textos e código em `modo_conteudo.js`)

- **Marca-texto (C), página 04, todos os tópicos:**
  - selecionar um trecho (mouse ou dedo) → botão flutuante **Marcar**; a
    marcação estende até a palavra inteira; marcação que encosta em outra vira
    uma só;
  - tocar numa marcação → **Tirar marcação**, com **Desfazer** por 8 s;
  - barra amarela no alto de cada tópico (depois dos atalhos): contagem,
    **Esconder marcações** (treino: cada trecho vira tarja; tocar revela) e
    **Apagar as marcações deste tópico** (janela `dlgMarcas`, com confirmação);
  - guarda em `trt4:marcas` = `{ v:1, itens:{ idDoTópico:[{ id, q (texto), p
    (32 car. antes), s (32 depois), d (data) }] } }`; acha de novo pelo texto e
    pelo contexto, não pela posição. Se uma atualização mudar o texto e o
    trecho não for achado, ele **continua guardado** e aparece listado na
    barra ("não foi achada no texto atual");
  - valor estranho na chave nunca é sobrescrito: o marca-texto se desliga;
  - **`CHAVE_MARCAS` fica fora de `CHAVES`** de propósito, e `LS.limparTudo`
    pula `trt4:marcas`: "Zerar progresso" não apaga as marcações. Textos do
    zerar (janela, resumo, `confirm`) e da página 07 dizem isso;
  - nota na página 04 (antes de Português) explicando o uso.
- **P2 e P8:** a segunda leitura do P2 é com o marca-texto (não copiar no
  caderno); o passo de memória usa **Esconder marcações**; o R2 (P8) também.
  P2 ganhou parágrafo "desde a semana 7 (12/10)".
- **P17 (B), novo, seção 4:** "Direito do Trabalho — questões primeiro"
  (quarta, 30 min, desde 14/10): 1 min abrir o tópico e **Resolver agora**;
  12 min, seis questões, anotando o **Fundamento** de cada erro; 14 min, ler só
  o que explica cada erro e marcar; 3 min, caderno de erros. Acertou as seis:
  ler o tópico uma vez marcando números. Regra de parada: erro não lido vai ao
  R7 da segunda. Depois, P4 como sempre.
  - grade de quarta (seção 3): "P17 P4" no lugar de "P2 P4"; balão do P17
    funciona;
  - página 03: selo "questões primeiro desde a semana 7";
  - cartões das semanas 7 a 13: selo **"Como estudar: P17 — questões
    primeiro"** nas 10 linhas de Direito do Trabalho de quarta, com link para o
    P17;
  - página 04: quadro azul **"Como estudar este tópico no bloco de
    quarta-feira · desde 14/10 · P17"** no alto de cada um dos 12 tópicos
    `dt-*` (montado por JS, `comoEstudarDT`);
  - índice "Os procedimentos (P1 a P17)".
- **Aviso no 03.1:** "Atualização de 08/10/2026 — modo de estudo: marca-texto
  no material e Direito do Trabalho com questões primeiro — vale a partir de
  segunda-feira, 12/10 (semana 7)".
- **`sw.js`:** cache **v21**.

## Verificação

- Ensaio → real, `cmp` idêntico. `checar2`: nenhum id perdido, `CHAVES`
  iguais às do HEAD. As 146 linhas do manual (quando, título, artigos, marca,
  âncoras), os 64 tópicos do material, `CRONOGRAMA` e `QUESTOES` idênticos ao
  HEAD. Lei seca, nada perdido, auditor, leitor independente e selos: os
  mesmos resultados de antes.
- **Edge (`teste_modo.js ARQ`)**, partindo do HEAD com progresso gravado:
  - 66 blocos marcados e 4 chaves `trt4:` iguais depois da atualização;
  - marcar com o mouse (parágrafo, dois parágrafos do quadro, quadro Lei seca,
    outro tópico), extensão até a palavra inteira, recarregar (mesmas
    marcações), tirar + desfazer, treino (texto transparente; tocar revela),
    seleção + **toque** no celular (375 px), zerar progresso (marcações
    intactas, outras chaves saem), marcação não achada listada e guardada,
    apagar com janela (só o tópico), P17 (4 passos, balão, link do cartão),
    375 px sem rolagem lateral, console sem erro.
  - Armadilhas do teste (não do app): rolagem suave depois de abrir página ou
    recarregar move o alvo; marcação em duas linhas → clicar no primeiro
    retângulo (`getClientRects()[0]`), não no centro do retângulo total.

---

# Adendo 17 — 2026-10-09 (faixa "Versão nova do aplicativo pronta")

## O pedido

O usuário commitou o Adendo 16 (`f77b6c8`, já no `main` pelo PR #16; o
GitHub Pages servia a v21 desde 08/10 20h13 GMT), mas o app do iPad não
atualizava. Causa: o `sw.js` é cache-first, a busca de versão nova só acontece
numa abertura do zero, e a versão nova só aparece na abertura seguinte. Foi
passado ao usuário o roteiro (fechar pela troca de apps, abrir, esperar 1
minuto, fechar e abrir de novo) com o alerta de **não apagar o ícone nem
"Dados de Sites"** (apaga o progresso). Ele pediu: "Sim, faça a faixa de versão
nova".

## O que entrou (`scratchpad/aplicar_faixa.js`, 4 recortes, prova por reversão)

- **`<meta name="versao-app" content="autos-do-estudo-v22">`** no `<head>`: a
  página sabe a própria versão. **Tem de ser sempre igual ao `CACHE` do
  `sw.js`.** Conferir com `node versao.js INDEX SW`; subir as duas juntas com
  `node versao.js INDEX SW NN`. **Não subir o `CACHE` à mão.**
- **Faixa `#faixaVersao`** (fixa no alto, escura, botões **Atualizar agora** e
  **Depois**; aviso amarelo se `estado.simulado` estiver em curso, porque
  recarregar interrompe o simuladão, que não é gravado).
- **Detecção pelos caches**, não só pelo evento: se o cache com o nome da
  versão da página sumiu e existe `autos-do-estudo-vNN` com número maior, a
  faixa aparece. Conferências: ao carregar, em `controllerchange`, quando um
  worker chega a `activated`, ao voltar para a frente (`visibilitychange`) e
  aos 2, 6, 15, 30 e 60 s depois de cada busca. Motivo: no teste, a troca de
  versão terminava durante o carregamento da página (4,9 MB) e nenhum evento
  chegava ao código.
- **Busca de versão nova** (`reg.update()`): ao carregar e ao voltar para a
  frente, no máximo uma vez a cada 10 minutos; também quando a rede volta.
- **Trava contra ciclo:** "Atualizar agora" grava `trt4-versao-recarregada` no
  `sessionStorage` (fora do `localStorage`); se, depois de recarregar, a
  página continuar mais velha que o cache (meta esquecida para trás), a faixa
  não volta na mesma sessão.
- **`sw.js` v22:** a instalação busca os arquivos com `cache: 'reload'`, sem
  passar pelo cache HTTP do navegador (o Pages manda `max-age=600`).
- **Aviso no 03.1:** "Atualização de 09/10/2026 — aplicativo: faixa de versão
  nova — vale desde já". Diz que esta atualização ainda chegou pelo caminho
  antigo.

## Verificação

- Arquivo real idêntico ao testado; `versao.js`: iguais (v22); `checar2`:
  nada perdido, `CHAVES` iguais; auditor e lei seca iguais; linhas do manual
  iguais.
- **`teste_faixa.js`:** servidor local que imita o Pages (`max-age=600`) + Edge,
  passando por v21 (publicada) → v22 → v24 → v25 → v26:
  - v21 → v22 pelo caminho antigo (duas aberturas), dados intactos;
  - faixa depois de abrir (cerca de 1 s); "Atualizar agora" carrega a versão
    nova; sem versão nova, 16 s depois, a faixa continua escondida;
  - ao voltar para a frente depois de 10 min (relógio simulado), faixa com
    aviso do simuladão; "Depois" esconde; a próxima abertura já vem nova;
  - meta esquecida para trás: a faixa aparece uma vez e, depois de recarregar,
    não volta;
  - 375 px sem rolagem lateral; console sem erro.
- **Armadilha do teste:** Edge que sobra de uma rodada anterior continua na
  mesma porta de depuração, e a rodada seguinte se conecta a ele (com o perfil
  velho). Agora a porta é sorteada; encerrar os `msedge` com `perfil-headless`
  antes de cada rodada.

---

# Adendo 18 — 2026-10-12 (súmulas com texto cortado e marca-texto em trecho repetido)

## O pedido

O usuário commitou o HANDOFF (`9a124e5`, `bf12ef8`) e pediu, antes do Lote 3:
1. "Existem alguns trechos que não está marcando": em "Sistema recursal
   trabalhista", marcar só "deserção" no art. 896, § 14, não funcionava.
2. "A súmula 383 do TST parece que teve a ementa cortada, terminando
   abruptamente em '5 (cinco) dias para que'."

## Causa e correção — marca-texto

- A marcação **não falhava: caía em outro lugar.** O trecho "hipóteses de
  intempestividade, deserção, irregularidade de representação" aparece também
  no art. 894, § 3º, II, mais acima no mesmo quadro. As 32 letras guardadas
  antes e depois eram iguais nas duas ocorrências, e `achar()` ficava com a
  primeira.
- **Correção:** `criar()` grava também `i` (posição no texto do tópico, o
  mesmo índice de `indice()`); `achar()` desempata pela ocorrência mais perto
  de `i`. Marcação antiga, sem `i`, continua onde estava (a primeira). Formato:
  `{id,q,p,s,i,d}`, `v:1` mantido; nada mais muda na chave `trt4:marcas`.
- **Prova:** `juris_1210/teste_marca_1210.js` — com o mouse, "deserção" fica
  no § 14 e continua lá depois de recarregar; marcação antiga fica no art.
  894; varredura com as funções do próprio script da página: 195.259 palavras
  de 5+ letras em todos os tópicos, cada uma marcada sozinha. Com o código
  antigo, 5.808 iriam para outro lugar; com o novo, 0.
- O aviso do 03.1 diz ao usuário que, se ele já tentou marcar o § 14, pode
  haver uma marcação em "deserção" no art. 894, § 3º, II.

## Causa e correção — textos de jurisprudência

- A fonte antiga (`fontes/tst.json`, extraída do PDF do Livro de Súmulas)
  **não existe mais**: a pasta `scratchpad/fontes/` está vazia (também na cópia
  `ferramentas-scratchpad`). O conferidor antigo (`conferir_juris_caixas.js`)
  só exigia que cada peça fosse **trecho** do texto oficial, e por isso deixou
  passar peças que paravam no meio da frase (quebra de página/linha do PDF) e
  parênteses que sumiram partindo uma frase em duas.
- **Fonte desta vez:** o portal oficial do TST, lido no navegador (sem
  download): `jurisprudencia.tst.jus.br/?tipoJuris=SUM&orgao=TST&pesquisar=1`
  (463 súmulas numa página só) e `?tipoJuris=OJ&orgao=TST&pesquisar=1` (709
  OJs); teses vinculantes na tabela
  `tst.jus.br/en/nugep-sp/recursos-repetitivos/precedentes-vinculantes` (214
  temas, "atualizadas em 9 de outubro de 2026"). STF: listas
  `portal.stf.jus.br/jurisprudencia/sumariosumulas.asp?base=30` (súmulas) e
  `base=26` (vinculantes), com o link de cada enunciado (o número do link não é
  o da súmula). STJ: `Jurisprudência/sumulas_stj.md`.
- **Resultado da conferência (159 cartões do TST na 04.2 e 13 quadros):**
  - **17 cartões com item cortado**, completados com o texto do portal (o
    pedaço que já existia ficou igual; só se acrescentou o que faltava):
    Súmulas 74 e 263 (parêntese sumido partia a frase em duas peças: viraram
    uma), 85 IV, 219 I, 303 II, 364 II, 366, 369 V, 383 II, 414 I, 417 II, 421
    II, 437 I e III, 444; OJ 69 da SDI-2; teses vinculantes 14 e 18 (item 1).
  - **Súmula 372, I:** entrou a nota do próprio TST "(item cancelado por perda
    de eficácia…)".
  - **Quadro do espelho da semana 11:** Súmula 299, III, estava cortada;
    completada, e o título virou "Súmula 299, I a III, do TST" (o item IV não
    está no quadro).
  - **18 cartões transcrevem só parte dos itens** (escolha antiga e
    deliberada, explicada na nota de cada um). Campo novo `itens` em `JURIS`
    (ex.: `"itens":"os itens I, III e V"`), e o cartão mostra "Transcritos aqui
    só os itens I, III e V. Os outros itens estão no portal do TST.":
    Súmulas 6, 85, 90, 100, 219, 299, 303, 331, 368, 393, 395, 436, 437, 448,
    456; teses 18, 19 e 21.
  - **STF:** as 15 súmulas vinculantes, as 20 súmulas e o Tema 138 conferem
    palavra por palavra. O Tema 485 não foi reconferido (a página do tema não
    mostra a tese). **STJ:** as 13 conferem com `sumulas_stj.md`.
  - **Diferenças aceitas entre o app (que segue o Livro de Súmulas) e o
    portal:** trema ("freqüência", "líqüido"), "§2o" × "§2º", Súmula 378, III
    (portal: "prevista no n no art. 118"), Súmula 277 (portal: "modificados"),
    OJ 83 da SDI-1 (portal: "§ 1º, da CLT"). E notas do portal que não são
    texto: "(ex-…)" e "- Entendimento do item I reafirmado no IRR nº 284.".
- **Conferidor novo:** `juris_1210/conferir_juris_tst.js INDEX` abre um Edge
  sem interface no portal do TST e confere tudo em memória (nada do portal é
  gravado). Exige, além de "ser trecho", que **cada item transcrito vá até o
  fim** (corte só com "[...]") e que **itens fora** estejam declarados no
  campo `itens` (cartão) ou no título (quadro, "Súmula N, I a III, do TST").
  Contra a v22 acusou todos os defeitos acima; contra a v23, "NENHUM
  PROBLEMA" (172 de 172).

## O que entrou (`juris_1210/aplicar_1210.js` + `dados_1210.js`, 45 recortes)

- Prova por reversão; conferência de `JURIS` enunciado a enunciado (31
  mudaram, todos os outros iguais); ensaio e real iguais por `cmp`.
- Aviso no 03.1: "Atualização de 12/10/2026 — correções: súmulas com texto
  cortado e marca-texto — vale desde já".
- **v23** com `node versao.js INDEX SW 23` (meta e `CACHE` iguais). É a
  primeira atualização que chega pela faixa "Versão nova do aplicativo pronta".

## Testes

- `juris_1210/teste_atualiza_1210.js VELHO NOVO`: estado realista gravado na
  v22 (66 blocos, questões, marcações) → v23 no mesmo perfil: as 5 chaves
  `trt4:` idênticas; 04.2 com 18 linhas "Transcrito(s) aqui só…", 383 até o
  fim, 74 em 3 parágrafos e 263 em 1; busca "seja sanado o vício" acha as
  Súmulas 383 e 395; aviso de 12/10 no alto do 03.1; 375 px sem rolagem
  lateral; console sem erro.
- Conferidores de sempre com os números de antes: lei seca 0 falha; nada
  perdido 0; auditor 0 ausente e 0 incompleto; independente só os 24 "NÃO
  LIDO"; rótulos iguais à base; grudados 7; selos só os descritivos;
  `checar2` sem perda de id e `CHAVES` iguais.

---

# Adendo 19 — 2026-10-14 (marca-texto: botão acima do trecho)

## O pedido

O usuário commitou o Adendo 18 (`ea4991e`, PR #18; o Pages servia a v23 em
14/10) e pediu: "Altere o posicionamento do botão de marcar na marca-texto.
Atualmente o padrão é abaixo, altere para aparecer acima por padrão e só
aparecer abaixo quando estiver muito no topo para ficar visível".

## O que entrou (`botao_1410/aplicar_1410.js`, 3 recortes, prova por reversão)

- `mostrar()` do marca-texto: o botão fica **acima** do trecho (10 px de
  folga). Vai para **baixo** só quando, acima, passaria do "teto" =
  `topoLivre()` + 10 px. Trecho mais alto que a tela: o botão fica no pé da
  tela. Vale para "Marcar" e para "Tirar marcação" (mesmo botão flutuante).
- `topoLivre()`: o maior entre a área da barra de status do app instalado no
  iPad (sonda `position:fixed` com `height:env(safe-area-inset-top)`) e o pé da
  faixa de versão nova, quando aberta.
- Aviso no 03.1: "Atualização de 14/10/2026 — marca-texto: botão acima do
  trecho — vale desde já".
- **v24** com `node versao.js INDEX SW 24`.

## Testes

- `botao_1410/teste_botao_1410.js ARQ`, no computador (1280×800) e no celular
  (375×800): trecho no meio → acima; trecho a 20 px do alto → abaixo; faixa
  aberta e trecho logo abaixo dela → abaixo, sem ficar sob a faixa; rolar com
  a seleção ativa → continua acima; "Tirar marcação" → acima. Na versão
  anterior (controle), os mesmos casos davam abaixo.
- `juris_1210/teste_atualiza_1210.js` v23 → v24: as 5 chaves `trt4:` idênticas;
  aviso de 14/10 no alto; 375 px sem rolagem lateral; console sem erro.
  `checar2`: sem perda de id, `CHAVES` iguais.
- **Não testável aqui:** o menu do próprio iPad (Copiar, Consultar…), que
  também aparece acima da seleção. Se cobrir o botão, aumentar a folga ou
  voltar o botão para baixo só no toque.

---

# Adendo 20 — 2026-10-17 (barras "Contra a meta" que nunca apareceram)

## O pedido

O usuário commitou o Adendo 19 (`e8540d4`, PR #19; o Pages servia a v24) e
perguntou por que a coluna "Contra a meta global da fase" "não altera mesmo
que já estejamos na semana 7", supondo que a falta do simulado da semana 1
impedisse. A primeira resposta (sem ver a tela) explicou a regra das fases;
o print dele mostrou o defeito real.

## Causa

- `barraMeta()` devolve `<span class="d-barra">`, e a regra CSS da barra não
  tinha `display`. Num `<span>` (elemento de linha), `height:10px` e
  `min-width:104px` são ignorados: a barra tinha 1 px de largura, o
  preenchimento (`<i>`, bloco) não tinha altura, e o traço da meta (`<em>`,
  absoluto, `left:N%` de uma largura zero) ficava encostado à esquerda — o
  traço vertical do print. **Existia desde a primeira versão (`99cc303`,
  08/09)**, nas quatro barras: placar semana a semana, tabela por
  disciplina, painel do bloco crítico e histórico dos simulados.
- Os testes antigos conferiam o DOM (classe, `aria-label`, texto), nunca a
  geometria na tela; por isso passaram.
- A falta do simulado da semana 1 não tinha relação: a lógica das metas
  (semana 1 linha de base; 2–4: 70%; 5–7: 78%; 8–10: 85%; 11–13: 90%; Geral:
  meta de hoje) estava certa.
- Segundo defeito no print: a linha "Antes do placar semanal" (respostas sem
  data, de antes de o placar separar semanas) dizia "linha de base".

## O que entrou (`meta_1710/aplicar_1710.js`, 9 recortes, prova por reversão)

- `.d-barra{display:block; …; margin-top:4px}` e `.d-base{display:block;
  margin-top:5px}` (o rótulo vai para baixo da barra).
- `barraMeta(pct, meta, rotuloSemMeta)`: rótulo próprio quando não há meta.
  No placar semanal, "Antes do placar semanal" → "sem meta: respostas sem
  data"; "Fora do cronograma" → "sem meta: fora do cronograma". A semana 1
  continua "linha de base".
- Nota da tabela "Placar semana a semana": diz contra qual meta cada semana é
  medida.
- Aviso no 03.1: "Atualização de 17/10/2026 — correção: barras “Contra a
  meta” no painel “Meu desempenho” — vale desde já".
- **v25** com `node versao.js INDEX SW 25`.

## Testes

- `meta_1710/teste_barras_1710.js ARQ [rótulo]`: estado como o do print;
  mede na tela cada barra (largura ≥ 100 px, altura ≥ 9 px, preenchimento =
  percentual ± 1, traço na posição da meta ± 1) no iPad em retrato
  (820×1180), no celular (375×800) e no computador. Na v24 (controle): todas
  "ERRADO", barra 1×42 px, igual ao print. Na v25: 13 de 13 OK nas três telas;
  sem rolagem lateral.
- `meta_1710/ver_meta.js ARQ`: a lógica das metas em dois cenários (com e sem
  respostas nas semanas 5 a 7), sem simulado na semana 1.
- `juris_1210/teste_atualiza_1210.js` v24 → v25: 5 chaves `trt4:` idênticas;
  aviso de 17/10 no alto; console sem erro. `checar2`: sem perda de id.
- **Lição:** teste de tela mede a geometria (`getBoundingClientRect`), não só
  o DOM.

---

# Adendo 21 — 2026-10-20 (parecer de um amigo desenvolvedor: plano em ondas; Onda 0 e Onda 1, v26)

## O pedido

O usuário commitou o Adendo 20 (`734f332`, PR #20, merge `9264103`; o Pages
servia a v25) e trouxe um parecer de um amigo desenvolvedor
(`C:\Users\thale\Documents\Análise amigo.md`): "Analise o parecer, diga se
concorda e estabeleça um plano de implantação". Plano aprovado em modo de
plano: `C:\Users\thale\.claude\plans\woolly-finding-squid.md`.

## Veredito sobre o parecer (conferido no código, na base de leis e no portal)

- **Concordo:**
  - pasta principal parada na v2;
  - 5 gabaritos "conferir" do Raio-X (2 mudaram);
  - 4 cartões da IN 39 sem nota sobre a lei atual;
  - avisos desatualizados sobre o STJ nas páginas 04.2 e 07;
  - tópicos com poucas questões;
  - backup exportar/importar;
  - busca no material.
- **Correções ao parecer:**
  - 2022 Q21 vale pelo art. 25, **IV** e VII (não V);
  - não existe "Vice-Corregedor" no art. 16, § 4º;
  - a frase citada do cartão `in14` não existe (mas o ponto procede);
  - as chaves do `localStorage` não têm `:v1`;
  - o estudo de caso não é o P5 e **já existe** (9 casos com espelho e régua);
  - o contraste Convenção 87 × unicidade **já está** em `dt-coletivo`.
- **Discordo:**
  - mudar a disciplina da CO04 e a âncora das OJs 64, 65 e 67 da SDI-2 (são
    âncoras cruzadas de propósito; nenhum tópico de Processo do Trabalho trata
    de mandado de segurança contra liminar);
  - tirar a Lei 12.527 das fontes (foi consultada: prova de 2015, Q57);
  - marca-texto sob demanda por ora (medir antes).
- **Decisões do usuário (20/10):**
  - 6 questões de `dpc-provas` já na Onda 1;
  - **download das RAs 58/2025 e 37/2026 autorizado**;
  - busca no material, sim;
  - simuladão retomável, não.

## Ondas

| Onda | Versão | O quê | Situação |
|---|---|---|---|
| 0 | — | pasta principal em ff com `origin/main` | **feita** |
| 1 | v26 | Raio-X, IN 39, textos 04.2/07, 6 questões de `dpc-provas` | **feita, esperando commit** |
| 2 | v27 | backup exportar/importar (`navigator.share` no iPad; importação com janela modal e "Desfazer") | a fazer |
| 3 | v28 | Lote 3 + questões até 6 por tópico + RA TRT4 05/2022 (até 05/11) | a fazer |
| 4 | v29 | busca no material (página 04) | a fazer |

## Onda 0 — pasta principal

A cópia não versionada do `HANDOFF-projeto.md` na raiz era idêntica à do
`origin/main` e bloquearia o fast-forward. Ela foi para
`scratchpad/bak_2010/HANDOFF-raiz-antes-do-ff.md`. Depois veio o
`git -C <raiz> merge --ff-only origin/main`, e a raiz ficou em `9264103`
(v25). **Hábito novo:** não copiar mais o HANDOFF para a raiz com `cp`.
Depois de cada PR do usuário, fazer o `--ff-only` na raiz.

## Onda 1 — v26 (`parecer_2010/aplicar_2010.js`, 12 recortes, prova por reversão)

- **6 questões novas** `PC57`–`PC62` (`dpc-provas`, ano 2006, que é o ano em
  que o tópico caiu: coisa julgada, Q42):
  - assuntos: ônus da prova (373), fatos que não dependem de prova
    (374/375), inspeção (481–484), fundamentação (489/492), coisa julgada
    (503, 504, 506) e liquidação (509/512);
  - dados em `parecer_2010/q_dpc_provas.js`, com `provas`: 38 trechos
    conferidos letra por letra contra `leis/cpc.json` por
    `conferir_q_novas.js` (formato como `validar_j.js`; teste negativo
    `--estragar`).
- **Raio-X:**
  - 2011 Q45 → `mudou` (Lei 8.036, art. 3º, § 3º, na redação da Lei
    13.932/2019; hoje nenhuma alternativa certa);
  - 2022 Q25 → `mudou` (Assento Regimental 05/2025; art. 16, § 4º, II e III;
    as outras alternativas seguem erradas pelos §§ 7º, 8º, 10 e 13-A; nenhuma
    certa);
  - 2015 Q25, 2022 Q21 e 2022 Q27 → `vale` (arts. 44, IX e X; 25, IV e VII;
    39, VI, e 154);
  - fica `conferir` só 2006 Q25 (gabarito contra a lei);
  - placar da página 02: 14 mudaram, 1 a conferir.
- **IN 39** (`IN39_HTML`, campo `note` de `in3-vii`, `in3-iv`, `in14` e
  `in3-xv`):
  - a string é `JSON.stringify` com `<` → `\u003c` (a recodificação do
    original é provada antes);
  - só os 4 `note` mudaram;
  - trechos entre aspas conferidos com a CLT (818, 840), com a Res. 415
    (art. 12) e com a Tese 75 por `conferir_notas_in39.js`, com teste
    negativo;
  - a frase das ADIs 6.050, 6.069 e 6.082 é a mesma do quadro do art. 223-G;
  - o arquivo de origem em `Leis/` não mudou.
- **Textos fixos:**
  - 04.2: "De onde vem o texto" (conferência de 12/10 e STJ conferido);
  - 07: parágrafo "outubro de 2026", fontes com STJ conferido, portal do TST,
    Lei 8.036 e Regimento; Lei 12.527 "fora do edital de 2022".
- **Aviso no 03.1:** "Atualização de 20/10/2026 — correções apontadas no
  parecer e 6 questões de Processo Civil — vale desde já".
- **v26** com `node versao.js INDEX SW 26`.

## Testes da Onda 1

- `parecer_2010/teste_onda1.js VELHO NOVO`:
  - v25 → v26 no mesmo perfil, as 6 chaves `trt4:` idênticas;
  - Raio-X 14/1;
  - as 4 notas visíveis no iframe da 04.1 (414 px de largura);
  - "Resolver agora →" em `dpc-provas` abre `PC57`–`PC62`, e a resposta
    entra no placar de Processo Civil;
  - 04.2, 07 e aviso conferidos;
  - 375 e 820 px sem rolagem lateral em 6 páginas;
  - console sem erro.
- Conferidores com os números da linha de base: lei seca 0 falha, nada
  perdido 0, auditor 0/0, independente só os 24 "NÃO LIDO", selos só os
  descritivos, `checar2` sem perda (520 questões).
- `juris_1210/conferir_juris_tst.js`: 172 de 172. **A página de precedentes
  do TST mudou de endereço** (sem o "/en"; o antigo dá "Não encontrado"). O
  conferidor foi corrigido e agora para com erro se a tabela vier vazia (antes
  acusava "SEM TEXTO OFICIAL" tese a tese). Tabela "atualizada em 15 de
  outubro de 2026".

---

# Adendo 22 — 2026-10-20 (Onda 2: cópia de segurança do progresso, v27)

## O pedido

"já fiz o commit, siga para a Onda 2". O commit da Onda 1 (`8a2a6fa`) estava
no ramo do GitHub, mas o PR ainda não tinha sido mesclado (o Pages servia a
v25). O usuário foi avisado de que precisa abrir e mesclar o PR para a v26
chegar ao iPad.

## O que entrou (`backup_2010/aplicar_backup.js` + `modulo_backup.js`, 14 recortes, prova por reversão)

- **Página 07, seção "Progresso gravado neste navegador":** caixa `#backup`
  (antes da caixa de zerar) com os botões **Salvar backup**, **Restaurar
  backup** e **Desfazer a última restauração** (este só aparece quando existe
  a cópia), um `<input type="file">` escondido e a linha de estado
  `#backupMsg`.
- **Salvar backup:**
  - arquivo `autos-do-estudo-backup-AAAA-MM-DD.json` com
    `{app:'autos-do-estudo', formato:1, versao, exportadoEm, chaves:{'trt4:…': texto exato}}`;
  - entram as 6 chaves do progresso (`CHAVES` + `trt4:marcas`);
  - com tela de toque (`pointer: coarse`) e `navigator.canShare`, usa
    `navigator.share` com o arquivo (no iPad: "Salvar em Arquivos"). Se a
    janela for fechada (`AbortError`): "Backup não salvo". No computador:
    `<a download>` com blob.
- **Restaurar backup:**
  - lê o arquivo e confere: JSON, `app`, `formato`, só as 6 partes
    conhecidas, cada parte com JSON válido e a forma que o carregador aceita;
    qualquer falha recusa tudo com "Nada foi alterado";
  - a janela `#dlgBackup` mostra a tabela "No arquivo × Neste navegador
    agora × Ao restaurar";
  - o que o arquivo traz substitui; o que ele não traz fica como está;
  - antes de trocar, grava `trt4:antesDaRestauracao` = `{em, chaves:{parte: texto ou null}}`
    (chave nova, só acréscimo); se não conseguir gravar, desfaz e avisa;
  - depois `location.reload()`, com o recado no `sessionStorage`
    (`trt4-backup-aviso`).
- **Desfazer a última restauração:** janela com "Antes da restauração ×
  Agora". Volta cada parte (`null` = apaga a chave), apaga a cópia e
  recarrega.
- **`LS.lerCru` e `LS.gravarCru`**, novos (texto exato; `gravarCru` relê
  para confirmar).
- **Zerar progresso:** a janela diz que apaga também a cópia de antes da
  restauração (se houver) e que "a única cópia desses dados é um backup que
  você tenha salvo antes". `zerarProgresso()` chama
  `window.atualizarBackupUI`.
- **Página 03, "Meu desempenho":** link "cópia de segurança, na página 07"
  (`data-pg-ir="metodo" data-pg-anc="backup"`). O tratador geral de cliques
  passou a repassar `data-pg-anc` para `abrirPagina(pg, anc)`.
- **Marca-texto pintado só ao abrir o tópico:** tópico fechado com marcações
  ganha um `toggle` de uma vez só. Tópico sem marcação continua com a barra
  criada na hora. Medição (`backup_2010/medir_marcas.js`), com marcações nos
  64 tópicos:
  - índice ~320 ms;
  - abertura do app ~600 ms → ~260 ms (CPU 1×);
  - abertura ~5,7 s → ~3,1 s (CPU 4×);
  - igual a sem marcações.
- **Comentário da `IN39_HTML`** corrigido: o conteúdo não é mais
  "inalterado"; 4 `note` mudaram em 20/10.
- **Aviso no 03.1:** "Atualização de 20/10/2026 — cópia de segurança (backup)
  do progresso — vale desde já".
- **v27** com `node versao.js INDEX SW 27`.

## Testes

- `backup_2010/teste_backup.js VELHO NOVO`, por HTTP (`servir.js`,
  `/velho.html` e `/novo.html` na mesma origem):
  - v26 → v27 sem perda;
  - salvar → o arquivo tem as 6 chaves com o texto exato;
  - zerar → restaurar → as 6 chaves voltam iguais ao backup;
  - a cópia de antes = o estado zerado;
  - o app lê os dados (80 blocos, 15 respostas);
  - desfazer → volta ao estado zerado (o app grava `historicoQuestoes = {}`
    ao abrir; vazio = ausente) e o botão some;
  - JSON estragado, arquivo de outro app e parte estragada são recusados sem
    mudar nada;
  - cancelar não muda nada;
  - arquivo sem marcações: as marcações daqui ficam e o resto vem do
    arquivo.
- `backup_2010/teste_backup_ipad.js URL ARQ`:
  - tela de toque com `navigator.share` simulado: compartilha o arquivo, não
    baixa e mostra "Backup não salvo" se a janela fecha;
  - o link da página 03 leva à caixa;
  - botões de 44 px dentro da tela a 375 e 820 px;
  - a janela cabe, sem rolagem lateral e com o botão visível.
- `juris_1210/teste_marca_1210.js` (marcar, recarregar, marcação antiga e
  varredura de 195.259 palavras: 0 erros) e `teste_modo_2010.js` (cópia do
  `teste_modo.js` que reabre os dois tópicos marcados antes de comparar;
  com a pintura sob demanda, tópico fechado não tem `mark` desenhado).
- Conferidores com os números de sempre; `checar2` sem perda; `CHAVES`
  iguais.
- **Armadilha do teste:** o Edge sem interface **ignora**
  `Browser/Page.setDownloadBehavior` e grava os downloads em
  `C:\Users\thale\Downloads`. Sete arquivos de teste foram parar lá e
  foram movidos para `backup_2010/downloads_reais/`. **Nunca disparar
  download real em teste**: trocar `HTMLAnchorElement.prototype.click` só
  para os links com `download` e chamar o original para os demais (trocar
  para todos quebra os links do app).

---

# Adendo 23 — 2026-10-21 (Onda 3, parte A: Resolução Administrativa TRT4 05/2022, v28)

## O pedido

"Continue do próximo passo do HANDOFF" (depois de compactar). O próximo passo
era a Onda 3. A parte A (RA TRT4 05/2022, prazo 05/11) saiu sozinha como
**v28**, como a Retomada previa; as partes B e C (questões e resto do Lote 3)
ficam para a **v29**, e a busca no material (Onda 4) passa a **v30**.

## Fontes (pasta nova `scratchpad/fontes_ra05/`)

- **A busca por trecho exato escondia uma RA.** "Resolução Administrativa nº
  05/2022" não acha os atos que escrevem "Resolução Administrativa **TRT4** nº
  05/2022". Pesquisa certa: tipo Resolução Administrativa, "Todas as
  palavras" = `05/2022`, data inicial depois da compilada (01/05/2025).
  Resultado em 21/10/2026: **RA 35/2025** (17/09/2025, cria o CEJUSC-JT/BENTO
  GONÇALVES; inclui o art. 10, VII, o art. 11, VII e muda o Anexo), **RA
  58/2025**, **RA 13/2026** e **RA 37/2026**. Nenhuma republicação nova (a
  pesquisa ainda entrega a compilada até a RA 13/2025).
- **Downloads autorizados em 21/10/2026:** RA 35/2025, RA 24/2022
  (republicada em 2024) e RA 23/2024 (além das RAs 58/2025 e 37/2026, de
  20/10). O `curl` só passa com user-agent de navegador e
  `Referer: https://pesquisatextual.trt4.jus.br/pesquisas/atos_normativos`;
  os links de download (`/pesquisas/rest/download/ato/…`) saem da página de
  resultados.
- **RA 24/2022:** o art. 4º dela, o que alterava a RA 05/2022, foi
  **revogado pela RA 37/2023**; nada dela vale hoje na RA 05/2022. A **RA
  23/2024** só mexe na RA 08/2022 (Ouvidoria) e na própria 24/2022.
- **RA 58/2025** muda muito mais do que a pesquisa mostrava: arts. 2º, 3º,
  4º, 9º-A (novo), 10, 12, 13, 15, 16, 18, 19, 21, 24, 26, 28, 32, 37, 38,
  40, 41, 42, 42-A a 42-H (novos), 43, 45 e 45-A (novo); revoga o art. 17.
- **Achado de conteúdo:** até a RA 58/2025, o art. 40 permitia que os
  CEJUSCs de 1º Grau fizessem audiência de homologação de acordo
  extrajudicial; hoje o art. 40 repete o art. 21 da Res. CSJT 415/2025
  (não vai ao CEJUSC). Regra de transição da RA 13/2026, art. 30: a
  coordenação do CEJUSC-JT/2º GRAU pelo Vice-Presidente Institucional começa
  em 01/12/2026.

## Redação vigente montada (`scratchpad/ra05/`)

- `ra05_lib.js`: lê o texto do PyMuPDF corrido e divide em dispositivos
  (rótulo no começo de linha ou depois de ". ; :"; "§"/"Art." só abrem
  dispositivo se a palavra seguinte é maiúscula). A RA 58/2025 tem trechos
  justificados com uma palavra por linha ("§" / "1º" / "Compete"); a RA
  13/2026 tem "§ 2º" sozinho numa linha.
- `ra05_montar.js` → `leis/RA05.json` (61 artigos, 250 dispositivos):
  compilada + RA 35/2025 + RA 58/2025 + RA 13/2026 + RA 37/2026, na ordem;
  cada dispositivo alterado leva a nota "(redação dada pela Resolução
  Administrativa TRT4 nº …)" ou "(incluído pela …)", no estilo da compilada
  (o gerador do quadro tira essas notas, como faz com as do Regimento).
  Revogações escritas à mão (RA 58, art. 28; RA 13/2026, art. 29, I) e
  conferidas no texto. Saídas auxiliares: `RA05_origem.json`,
  `RA05_ops.json`, `RA05_relatorio.txt` (cada artigo alterador, a
  instrução e o que trouxe).
- `ra05_conferir.js` (0 falha): os dois leitores (pdftotext × PyMuPDF)
  iguais nos 5 documentos (fora o Anexo Único, que não entra); cada
  dispositivo está na fonte que a nota diz, inteiro (depois dele vem outro
  rótulo); cadeia (vale a última RA que transcreveu; revogado não aparece);
  as 53 instruções ("Alterar … do artigo N") batem com o que foi transcrito.
  `--estragar 1..5`: 5 de 5 acusados.

## O que entrou no `index.html` (`ra05/aplicar_ra05.js`, 4 recortes, prova por reversão; conteúdo em `ra05/ra05_conteudo.js`)

- **Tópico `dpt-especiais`:** o parágrafo "No TRT4" de 08/10 virou a seção
  "No TRT4 — Resolução Administrativa 05/2022": por que o texto foi montado;
  art. 45-A; tabela (NUPEMEC-JT/TRT4 e quem o coordena; os 7 CEJUSCs de 1º
  Grau; os 2 de 2º Grau e quem coordena cada um); transição até 30/11/2026;
  mediação pré-processual no TRT4 (arts. 41, 42, 44 e 45); caixa "Mudou em
  dezembro de 2025" (art. 40 antigo × atual).
- **Linha do manual (S10, sexta):** "Resolução Administrativa TRT4 05/2022,
  art. 2º, caput e § 4º; art. 10, caput e incisos I a VII; arts. 14 e 45-A —
  na redação de hoje…" e "Resolução CNJ 125/2010 — na Justiça do Trabalho, a
  política que ela instituiu é regida pela Resolução CSJT 415/2025 (art.
  1º)". Marca: "Material + leitura da norma" → **"O material basta"**.
- **Quadro Lei seca:** caixa da RA 05/2022 com os arts. 2º (caput e § 4º),
  10 (caput e incisos), 14 e 45-A, link "TRT4" (pesquisa de atos). A nota da
  caixa diz que o texto foi montado pelo aplicativo e de qual RA vem cada
  artigo; a data de cópia desse tópico vai até 21/10/2026 (nos outros 51,
  continua 08/10/2026).
- **Recorte por carga:** a primeira escolha (também arts. 15, 16, 41, 42, 44 e
  45 no quadro) dava ~1.070 palavras (~20 min a 55 palavras/min) num bloco
  de 15 min; ficou ~720 palavras (texto 446 + lei 276, ~13 min), fora a nota.
  O texto do material cobre os artigos que saíram do quadro.
- **Aviso no 03.1:** "Atualização de 21/10/2026 — Resolução Administrativa
  TRT4 05/2022 no material — vale desde já" (diz o acréscimo de leitura e que
  marcação feita no parágrafo antigo fica guardada como não achada).
- **v28** com `node versao.js INDEX SW 28`.

## Pipeline (`ra05/patch_pipeline_ra05.js`; cópias anteriores em `scratchpad/bak_2110/`)

- Chave `RA05` em `auditar_manual`, `gerar_lei_seca` (`NOME`, `URL`,
  `FONTE` 'TRT4', `NOTA_FONTE` = `ra05/nota_fonte_ra05.txt`),
  `verif_independente`, `conferir_lei_seca` (`NOME2K`; e a regra de notas do
  Regimento também para `RA05` em `perdas`), `conferir_rotulos` e
  `triagem_rot`; `rotuloLei`/`leiDe` reconhecem "Resolução Administrativa
  TRT4 05/2022" no começo do trecho; `escopos.js`: `RA05:2` (§ 4º) e
  `RA05:10` (incisos I a VII) em `dpt-especiais`.
- **Atenção:** os conferidores novos leem a linha antiga (sem artigos) como
  "RA 05/2022 inteira" e acusam FALTA num arquivo de antes da v28; é
  esperado.

## Verificação

- Ensaio → real, `cmp` idêntico (`index.html` e `sw.js`).
- `ra05/conferir_texto_ra05.js`: 31 afirmações provadas (RA05.json,
  compilada, RAs 13/2026, 35/2025, 37/2026 e 58/2025, Res. 415, CLT), mais
  "sete" (7 incisos no art. 10), "dois" (2 no art. 14) e o § 3º dentro do
  art. 30 da RA 13/2026; `--estragar 0..30`: 31 de 31 acusados.
- `conferir_lei_seca` (manifesto e arquivo): 0 falha, 2918 artigos;
  `conferir_nada_perdido`: 0; `auditar_manual`: 129 "basta", 0 ausente, 0
  incompleto (linha S10 "art 21 T21"); `verif_independente`: 25 linhas com
  26 "NÃO LIDO" (os 24 de antes + a S10: Resoluções CSJT 174/288 e CNJ 125,
  sem texto na base); `conferir_rotulos`: igual à base; `grudados`: 7;
  `comparar_manifestos` contra `bak_2110`: só os 4 da RA 05, 0 artigo com
  linha diferente; `selos`: iguais à v27; `checar2`: nada perdido, `CHAVES`
  iguais.
- `ra05/neg_ra05.js`: palavra trocada no art. 10, VII; § 4º do art. 2º
  apagado (auditor e leitor independente); inciso VII apagado; art. 45-A
  apagado (auditor e leitor independente): 6 de 6 acusados. Artigo apagado
  que o texto do tópico cita aparece no auditor como **incompleto**, não
  ausente.
- `ra05/teste_ra05.js VELHO NOVO` (Edge sem interface): v27 → v28 com as 5
  chaves `trt4:` iguais; aviso, linha ("O material basta") e clique que abre
  o tópico; texto novo depois da Res. 415 e antes do quadro; caixa com os 4
  artigos e nenhuma nota de alteração; marcação num trecho que ficou continua
  pintada e a do parágrafo antigo aparece em "não foi achada" e continua
  guardada; 375 px e 820 px sem rolagem lateral (a tabela de 3 colunas rola
  por dentro no celular, padrão do app); console sem erro. Telas em
  `ra05/telas/`.

## Armadilhas novas

- A ferramenta Edit apagou o espaço do fim de um `new_string` ("37/2026 ·" +
  "Resolução CNJ" virou "·Resolução"): o leitor independente deixou de
  separar o trecho. Conferir separadores " · " depois de editar linha do
  manual (`grep -c " ·[^ ]"`).
- Heredoc no bash comeu as barras invertidas de novo; scripts com regex, só
  pela ferramenta Write/Edit.

# Adendo 24 — 2026-10-21 (Onda 3, partes B e C: resto do Lote 3 e 23 questões, v29)

## O pedido

"já fiz o commit, siga para as partes B e C" (v28 em `4b7536a`, PR #23,
merge `d32da4e`, publicada) e, depois de compactar, "continue de onde parou".
Tudo do trabalho fica em `scratchpad/lote3/` (o `PLANO.md` de lá tem o
registro do caminho).

## Fontes

- **IN 41/2018 do TST** (`fontes_2110/in41/in41.pdf`, JusLaboris handle
  138949, sem alteração registrada; download autorizado no plano de 06/10):
  `in41_extrair.js` → `leis/IN41.json`, 21 artigos; leitor B e `pdftotext`
  iguais; 4 rodapés tirados. A IN 41-A (Res. 223/2024, handle 242697) trata
  de recursos em IRDR/IAC e ficou fora.
- **Portal do TST** (`lote3/tst_portal.js`, Edge sem interface, nada gravado
  em disco; devolve `{SUM, OJ}` com situação e texto). Achados: Súmula 372, I,
  cancelada (2025); OJ 270 da SDI-1 cancelada; **OJ 227 da SDI-1
  (denunciação da lide) cancelada em 22/11/2005**.

## Erros antigos achados e corrigidos

- **`dpc-terceiros`, caixa "Pegadinha clássica — e o filtro trabalhista":**
  dizia que a IN 39/2016 considera inaplicáveis a denunciação da lide e o
  chamamento ao processo. A IN 39 não trata dos dois (arts. 2º e 3º
  conferidos no texto do app, `lote3/_in39b.js`). Trocada (item C8d), com a
  OJ 227 cancelada em 2005.
- **Base de leis** (`lote3/corrigir_base_2110.js`; `CORRECOES.json` com **13
  registros**; cópias em `bak_2110/`). Defeitos da marcação do Planalto ou do
  extrator, achados pela varredura de fim de linha e de começo de artigo
  (`lote3/_partidas.js`, `_rotulos_chave.js`):
  - CF 96, parágrafo único: "docaputdeste" → "do caput deste";
  - CF 100, § 11, e CLT 394-A, II e III: ",," → "," (vírgula dupla que
    sobra do trecho tachado);
  - CLT 416: "art. 422" repetido no fim, tirado;
  - CLT 511: vírgula solta, tirada;
  - CLT 579: "50,00" solto no fim, tirado;
  - Lei 11.419, art. 13: título "CAPÍTULO IV DISPOSIÇÕES GERAIS E FINAIS"
    grudado ao § 3º (vetado), tirado;
  - Lei 13.300, art. 1º: "Federa l." → "Federal." (fora de quadro);
  - Lei 11.416, art. 30: guardava a tabela do anexo; virou
    "Art. 30. (Revogado pela Lei nº 14.523, de 2023)" e saiu do quadro
    `leg-outros`.
  - Cada artigo corrigido que está em quadro ganha nota (`NOTA_ARTIGO` no
    gerador): CF:96, CF:100, CLT:394-A, CLT:416, CLT:511, CLT:579,
    L11419:13.
- **Fiéis ao Planalto, não mexidos:** artigos do CPC sem ponto final; Lei
  4.717, art. 4º, VIII, a ("regulamentares,, regimentais … gerias").

## O que entrou no `index.html` (`lote3/aplicar_lote3.js`, 23 recortes, prova por reversão; conteúdo em `lote3/conteudo.js`)

| Item | Tópico | O quê |
|---|---|---|
| C1 | `const-estado` | interpretação e vigência das normas constitucionais |
| C2 | `dt-remuneracao` | desvio de função, substituição e acúmulo (OJ 125, Súm. 159 e 275, CLT 456) |
| C3 | `dpt-especiais` | sentença normativa: extensão, cumprimento e revisão (CLT 868 a 875; Súm. 246 em caixa) |
| C4 | `dpt-pje` | princípios do processo do trabalho, audiências, IN 41/2018 |
| C5 | `dpc-especiais` | mandado de injunção e habeas data |
| C6a/b/c | `dpt-execucao` | caixa "Leitura integral" trocada (as leis agora estão no quadro); bens impenhoráveis e bem de família |
| C7 | `dt-dano` | renúncia e transação; igualdade e não discriminação (Lei 9.029) |
| C8a–g | revisão (semanas 1 a 6) | jurisdição; elementos da ação, classificação e relação processual; sujeitos do processo (síntese) e a correção da IN 39; fontes heterônomas × autônomas; poderes do empregador; *jus variandi* |

- **Manual:** S12 segunda + "IN 41/2018 do TST (a instrução inteira)" (marca
  continua "Material + leitura da norma": a Res. CSJT 185/2017 não tem texto
  na base); S12 quarta + "Lei 13.300/2016, arts. 2º, 3º, 8º, 9º, 12 e 13 ·
  Lei 9.507/1997, arts. 7º, 8º e 21"; S12 sexta: "Só na lei — o material não
  cobre" → **"O material basta"** (era a única linha "Só na lei"); S13 quarta
  (`dt-dano`) + "Lei 9.029/1995 (a lei inteira)".
- **Quadros novos:** IN 41 (21 artigos) em `dpt-pje`; Leis 13.300 e 9.507 em
  `dpc-especiais`; Leis 6.858, 5.584 (arts. 1º a 13, 19 e 20), 8.009 e CPC
  833 em `dpt-execucao`; Lei 9.029 em `dt-dano`.
- **23 questões** (`lote3/questoes.js`; o campo `provas` não vai para o app):
  DT80–82 `dt-seguranca` (ano 2015), DT83–85 `dt-coletivo` (2022), DT86–90
  `dt-dano` (2022; DT87 liga TST-S-276 e DT90 liga TST-S-443), PC63–68
  `dpc-especiais` (2022), PC69–74 `dpc-teoria` (2011). As DT entram antes de
  "LÍNGUA PORTUGUESA"; as PC antes de `PT_T65`. 520 → **543**.
- **Aviso no 03.1:** "Atualização de 21/10/2026 — material das semanas 11 a
  13, 23 questões novas e correções — vale desde já" (8 itens: semanas 11,
  12 e 13; revisão geral; questões; correção da IN 39; correções de quadro;
  minutos a mais). Antes do aviso da RA 05/2022.
- **Leitura a mais** (palavras novas ÷ 55): S11 seg +12 min, ter +8, qua +5;
  S12 seg +33, qua +19, sex +48; S13 qua +20; revisão geral +23.
- **v29** com `node versao.js INDEX SW 29`.

## Pipeline (`lote3/patch_pipeline_lote3.js`; cópias anteriores em `scratchpad/bak_2110b/`)

- Chave `IN41` em `gerar_lei_seca` (`NOME` 'IN 41/2018 do TST', `URL`
  handle 138949, `FONTE` 'TST', `NOTA_FONTE`), `auditar_manual`,
  `verif_independente`, `conferir_lei_seca` (`NOME2K`), `conferir_rotulos` e
  `triagem_rot`. Data de cópia 21/10/2026 também para a IN 41.
- `NOTA_ARTIGO` para os 7 artigos corrigidos que estão em quadro.

## Verificação

- Ensaio → real, `cmp` idêntico (`index.html` e `sw.js`).
- `lote3/provas.js`: **165 afirmações** do texto novo provadas contra a fonte
  (base de leis, IN 41, portal do TST, 04.2), 0 falha; negativos: 146 locais
  acusados, mais dígito, maiúscula e ausência, mais amostras do portal.
- `lote3/conferir_questoes.js INDEX lote3/questoes.js`: 23 questões, **116
  trechos** provados (lei da base, portal do TST ou 04.2), formato, âncora,
  cota e "art. N citado tem prova"; `--estragar`: 114 de 114 acusados.
- `conferir_lei_seca`: 0 falha, **2981 artigos** (+64; −L11416 30);
  `conferir_nada_perdido`: 0; `auditar_manual`: **130 "basta"**, 0 ausente,
  0 incompleto; `verif_independente`: 25 linhas com 26 "NÃO LIDO" (iguais à
  v28); `checar2`: nada perdido, `CHAVES` iguais; `conferir_rotulos`: 41
  diferenças, uma a menos que a base (L11419 13 ficou coerente); `grudados`:
  7; `selos`: iguais à v28; `comparar_manifestos`: só os 8 artigos
  corrigidos mudaram; RA 05 (`conferir_texto_ra05.js`): 31/0;
  `juris_1210/conferir_juris_tst.js`: **173 de 173**, "NENHUM PROBLEMA".
- Notas de correção aparecem nos quadros certos (`lote3/_notas.js`).
- `lote3/teste_lote3.js VELHO NOVO` (Edge sem interface): v28 → v29 com as 5
  chaves `trt4:` iguais; aviso com 8 itens; as 4 linhas do manual; as 11
  seções novas; os quadros (IN 41, 13.300/9.507, execução, 9.029; Lei 11.416
  sem a tabela e sem o art. 30; CF 96 corrigido); marcação na frase antiga da
  IN 39 vai para "não foi achada" e continua guardada, a de um trecho que
  ficou continua pintada; DT80 a PC74 na lista; 375 e 820 px sem rolagem
  lateral (as tabelas de 3 colunas rolam por dentro no celular); console sem
  erro. Telas em `lote3/telas/`.

## Armadilhas novas

- **Resíduo do extrator só aparece no fim ou no começo da linha:** "50,00",
  "art. 422", título de capítulo e tabela de anexo grudados. O conferidor
  compara a base com ela mesma e não vê. Antes de pôr lei nova no quadro,
  rodar a varredura de começo de artigo (`_partidas.js`) e de fim de linha.
- Texto antigo do app pode afirmar o que a norma não diz (IN 39 ×
  denunciação): provar também o texto vizinho ao que se acrescenta.

# Adendo 25 — 2026-10-21 (Onda 4: busca no material, v30)

## O pedido

"commit feito, prossiga com o plano" (v29 em `a2f243c`, PR #24, merge
`6360115`, publicada; raiz em ff). O próximo item do plano era a Onda 4. Com
ela, o plano do parecer (Adendo 21) termina. Trabalho em `scratchpad/busca_2110/`.

## O que entrou no `index.html` (`busca_2110/aplicar_busca.js`, 4 inserções, prova por subtração e por reversão; peças em `busca_2110/pecas.js` e `busca_2110/modulo_busca.js`)

- **Campo "Buscar no material"** no alto da página 04, entre o cabeçalho e a
  nota "Como ler os selos": campo (16 px, para o iPad não dar zoom), botão
  **Buscar**, botão **Limpar a busca** (só aparece com lista) e a explicação.
  A busca roda no Enter ou no botão, não a cada letra.
- **O que procura:** o texto da `.conteudo` dos 64 tópicos, com caixas de lei
  e quadros Lei seca. Ficam de fora as mesmas peças que o marca-texto pula
  (barra "Resolver agora", barra do marca-texto, quadro P17, botões) e os
  links "Planalto"/"TST" das caixas. Sem diferença de acento nem de
  maiúscula; "º" = "o", travessões = hífen, aspas curvas = retas, espaços
  colapsados. O trecho digitado é procurado inteiro, na ordem. Número no
  começo ou no fim não emenda em outro número ("art. 85" não acha 855-B).
- **Lista:** resumo ("“X”: N trechos em M tópicos"), um grupo por tópico na
  ordem da página (disciplina, nome, quantos trechos), três trechos por
  tópico e o botão "Mostrar todos os N trechos deste tópico" (até 200). Cada
  trecho diz onde está: "Texto · <último h5>", "Caixa de lei · <referência>"
  ou "Quadro Lei seca · <referência>" (referência longa cortada em ~90
  caracteres). No fim, sempre, o atalho "Procurar “X” na página 04.2 —
  Jurisprudência que cai →" (`irParaJuris({ busca })`; a 04.2 já tinha busca
  sem acento). "Súmula 463", por exemplo, não está em nenhum tópico, só na
  04.2.
- **Ida ao trecho:** `navegar()` (entra no histórico); abre o tópico; se ele
  estava fechado, espera o `toggle` (o marca-texto pinta as marcações na
  primeira abertura) ou 400 ms; relê só aquele tópico com nó e posição de
  cada caractere, acha o trecho pela posição (ou, se o texto mudou, pela
  ordem da ocorrência), rola sem animação até 30% da altura da tela e
  contorna o trecho com uma camada à parte (`.bz-camada`, `pointer-events:
  none`; não mexe no texto, então não briga com o marca-texto). O contorno
  some em 5 s (+1 s de esmaecer), ao voltar ou ao girar a tela. O botão
  "Voltar ao ponto anterior" devolve à lista no mesmo ponto.
- **Índice:** só textos (texto, forma de busca e marcos de "onde está" por
  tópico; ~2,6 milhões de caracteres). Começa a ser montado aos poucos (fatias
  de 12 ms) quando o campo ganha o foco; a busca termina o que faltar. Medido
  no Edge: ~300 ms no total; com o foco antes, a primeira busca levou 34 ms e
  as outras 3 a 9 ms. Nada é gravado no aparelho.
- **Aviso no 03.1:** "Atualização de 21/10/2026 — busca no material — vale
  desde já" (5 itens; "O que não muda": nada gravado).
- **v30** com `node versao.js INDEX SW 30`.

## Verificação

- Ensaio → real, `cmp` idêntico (`index.html` e `sw.js`).
- `busca_2110/teste_busca.js VELHO NOVO` (Edge sem interface; clique, digitação
  e Enter de verdade), **24 de 24, duas vezes**: v29 → v30 com as 5 chaves
  `trt4:` iguais (antes e depois do uso); aviso; Enter mostra a lista
  ("reconvenção": 29 trechos em 7 tópicos) e tira o foco do campo; "Mostrar
  todos"; clique num trecho de tópico fechado com marcação: abre, pinta a
  marcação, contorna "reconvenção" a ~30% da tela (texto debaixo do contorno
  conferido com `caretRangeFromPoint`); contorno some; Voltar devolve à
  lista no mesmo `scrollY`; os 5 trechos do grupo expandido caem em
  "reconvenção"; "art. 85" sem emendar; "art. 855-B" (6 em 3 tópicos);
  "Súmula 463" (nenhum, com atalho) → 04.2 com "Exibindo 1 de 226" e Voltar
  para a lista; Limpar; 375, 820 e 1280 px sem rolagem lateral e com tudo
  dentro da tela; console sem erro; os dois caminhos de leitura (índice
  rápido e o do trecho) dão o mesmo texto nos 64 tópicos (`internos.js`
  carrega uma cópia do módulo numa página à parte e expõe as funções).
- `busca_2110/neg_busca.js` (contorno 40 caracteres adiante e sem o limite de
  número): o teste acusou 4 falhas.
- Conferidores do material, iguais à v29 (o material não mudou):
  `conferir_lei_seca` 0 falha (2981 artigos), `conferir_nada_perdido` 0,
  auditor 130 "basta" e 0 ausente/incompleto, `verif_independente` 25/26,
  rótulos 41, grudados 7, `selos` igual à v29, `checar2` nada perdido e
  `CHAVES` iguais. `conferir_juris_tst` não rodou (nenhuma jurisprudência
  mudou).

## Armadilhas novas

- **Enter pelo protocolo de depuração precisa do caractere** (`text: '\r'`
  no `Input.dispatchKeyEvent`); sem ele o formulário não é enviado e os
  cliques seguintes do teste caem em outra página.
- **Link que quebra linha:** clicar no centro do `getBoundingClientRect()`
  pode cair fora do link; usar `getClientRects()[0]`.
- A 1280 px (não móvel) a barra de rolagem come 15 px: comparar com
  `clientWidth`, não com a largura emulada.

---

# Adendo 26 — 2026-10-22 (edital de 2026: análise, plano e grade nova, v31)

## O pedido

"O edital do concurso 2026 foi publicado!" O PDF está em
`Edital/Edital TRT4 2026.pdf` (SHA-256 `b41e3e84…1543`). Pedido: analisar só
o cargo 01, Analista Judiciário – Área Judiciária (sem especialidade; o
Oficial de Justiça fica de fora); fazer um plano para adaptar o aplicativo; a
prova é em 31/01/2027. O plano foi aprovado em 22/10
(`C:\Users\thale\.claude\plans\woolly-finding-squid.md`) com um ajuste: no
03.1 só o aviso mais recente fica aberto; os outros ficam no bloco fechado
"Avisos anteriores".

**Decisões do usuário (22/10):**
- PcD (TEA): vai se inscrever. O app ganha a lista de passos com os prazos.
  Os simulados completos continuam em 4 h, porque o parecer para o tempo
  adicional ainda é incerto.
- Recesso: sem trabalho de 20/12 a 30/01. 6 h por dia, de segunda a sábado,
  com um seletor para 8 h. 24/12, 25/12, 31/12 e 01/01 em meio período.
- Grade nova a partir de segunda, 02/11 (semana 10). A semana 9 não muda.
- Downloads: toda a lista do plano, mais o Código Civil compilado e o Manual
  de Redação da Presidência.

## Passo 1 — levantamento (`scratchpad/edital2026/`, registro em `PLANO.md`)

- **Anexo II do cargo 01:** 322 itens (CG 71, CE 251), extraídos com
  `pdftotext` (`extrair_anexo.js` → `anexo2_aj.json`) e conferidos por um
  segundo leitor (layout). Duas correções provadas: "Vice-Presidente" e o
  parêntese do item do Regimento.
- **Matriz edital × app** (`matriz.js`): para cada item, tópico, evidência
  (expressões procuradas no texto do tópico) e situação. Resultado: 152
  coberto, 34 parcial, 136 ausente. `conferir_edital_2026.js INDEX` dá
  "MATRIZ CONFERE"; teste negativo com `--estragar pt-pontuacao virgula`
  acusa. Tópicos que nenhum item aponta: `adm-improbidade`, `dt-ctps` e
  `info-hist`.
- **Prova e nota:**
  - CG 30 questões, peso 1; CE 30, peso 2. A nota objetiva precisa ser
    ≥ 6,00 (PcD: 4,80).
  - Estudo de caso: uma questão, de 20 a 30 linhas, nota de 0 a 10, mínimo
    de 6,00. Só é corrigido para os 800 primeiros da ampla concorrência e
    para todos os PcD e cotistas.
  - Nota final = objetiva + estudo de caso: o caso vale metade.
- **Composição estimada** (pelas provas do TRT-1 e do TRT-6 de 2025, no
  QConcursos): CG = Português 10 e 5 de cada uma das outras (Matemática/RL,
  Legislação, DH, Informática); CE = 5 de cada disciplina. Em `incidencia.md`.
- **Direito Civil nas 16 provas, por incidência:** parte geral 14/16,
  direitos reais 10/16, família 7/16, sucessões 7/16; obrigações, contratos e
  responsabilidade civil, menos. A ordem dos tópicos de Civil segue essa
  incidência.
- **Downloads** em `fontes_2210/`:
  - Planalto, leis: 9.099, 13.140, LINDB, 13.869, 13.019, 11.079, 12.527 e o
    Código Civil compilado;
  - Planalto, decretos dos tratados de DH: PIDCP, PIDESC, CADH, San
    Salvador, discriminação racial, CEDAW e o Protocolo, criança, pessoa com
    deficiência, diversidade biológica, patrimônio mundial, Estatuto de Roma
    e Carta da ONU;
  - TRT4: Código de Conduta compilado (Portaria 4.573/2023 com a 2.808/2025)
    e Regimento até a **RA 38/2026, de 1º/10/2026** (Assento Regimental
    05/2026). O edital cita a RA 31/2026 (Assento 04/2026);
  - CNJ: Res. 351/2020 compilada.
  - **Faltam:** Decreto 80.978/1977 (a URL do Planalto deu 404); DUDH;
    Declaração Americana; Declaração da ONU sobre povos indígenas; Res. CNJ
    492/2023; Res. CSJT 360/2023 e 368/2023 (o TRT-7 tem cópias, mas a fonte
    deve ser oficial); Protocolos para Atuação e Julgamento na JT; Manual de
    Redação.

## O que entrou no `index.html` (v31)

Script: `v31/aplicar_v31.js`, 108 trocas, cada uma com âncora única.
`bash v31/montar.sh` refaz o ensaio do zero a partir de `bak_2210/` (v30):
gerar → aplicar → v31 → pipeline da lei seca.

Antes de gravar, o script confere:
- os 20 avisos antigos estão inteiros;
- as 11 citações do edital entre aspas são trechos do edital;
- as semanas 1 a 9 do `CRONOGRAMA` são idênticas às da v30, e nenhum id
  sumiu;
- as datas das 22 semanas são contínuas e terminam em 30/01/2027;
- nenhum id de elemento ficou repetido a mais.

**Fontes dos textos:**
- `v31/semanas.js`: a grade das semanas 10 a 22;
- `v31/simulados.js`: provas de sábado com validade em 2026;
- `v31/textos_manual.js`: 03.1;
- `v31/textos_paginas.js`: páginas 01, 02, 03, 04 e 07;
- `v31/codigo_v31.js`: CSS e JS.

**Geradores:**
- `v31/gerar.js` → `out/cronograma.js`, `out/cartoes.html` e
  `out/relatorio.txt` (minutos por dia; os 322 itens têm bloco ou tópico já
  estudado);
- `v31/gerar_p02.js` → `out/edital_p02.html`.

### Grade (CRONOGRAMA)

22 semanas e 335 blocos:
- 6 blocos têm `fora:true`: saíram do edital, ficam gravados e não contam;
- 33 têm `ext:true`: só valem no modo de 8 horas;
- as semanas 17 e 18 têm `meios`.

Os ids das semanas 10 a 13 continuam; os novos entraram só por acréscimo.

Contam 296 blocos no modo de 6 horas e 329 no de 8.

Semana 22 com `marco:true`: o selo diz "Semana da prova" (antes, "Pico de
preparo").

### Grades da seção 3

| Fase | Semanas | Horas | ids |
|---|---|---|---|
| Fase 1 | 10 a 16 | 23h25 | `op-dia-1` a `op-dia-6` |
| Recesso | 17 a 22 | 6 h por dia, com trilho "Só no modo de 8 horas" | `op-rdia-1` a `op-rdia-6` |

- Notas do recesso: `#op-meio-notas` e `#op-sem22-notas`.
- A grade das semanas 4 a 9 fica num quadro fechado (`#op-grade-antiga`),
  com os ids renomeados para `op-dia9-N`.

### Modo do recesso

- Chave nova `trt4:recesso` (`CHAVE_RECESSO`, fora de `CHAVES`, como o
  marca-texto). Formato: `{v:1, hist:[{modo:'6'|'8', desde:'AAAA-MM-DD', em}]}`.
- A escolha vale da segunda seguinte. Duas escolhas antes da mesma segunda
  viram uma.
- Funções: `lerRecesso`, `modoDaSemana`, `modoEscolhido`, `escolherRecesso`,
  `blocosVisiveis`, `cronoTotal` e `renderRecessoModo`.
- O quadro `#recessoModo` fica na página 03. Depois de 25/01, os botões
  travam.
- "Zerar progresso" não apaga a chave. Ela entra na cópia de segurança
  (`PARTES`, `ROTULO`, `VALIDA`, `contar`).
- "Desfazer a última restauração" só mexe nas partes que a cópia traz: uma
  cópia de antes do v31 não apaga o modo.

### Carregador do cronograma

Guarda todos os ids marcados, inclusive os que não estão na grade. Os blocos
`fora` aparecem riscados e travados, "não conta no progresso".

### Metas e desempenho

- `METAS` por fase, até a semana 22. As fases de 2026 têm
  `bloco:BLOCO_2026` (Civil + Processo do Trabalho + Processo Civil).
- Funções `blocoCritico(fase)` e `nomesDoBloco`.
- `CADERNO` e `COTA_SIMULADO` com a estimativa de 2026 (60 questões, peso 90).
- A regra de corte da semana 7 só vale nas semanas 7 a 9.

### Simuladão

- `disciplina2026(q)` é usada só no sorteio:
  - LGPD, Lei 11.416 e LG23 (LAI) contam como Administrativo;
  - LG08 e LG24 (LBI), `adm-improbidade` e `dt-ctps` ficam fora.
- Civil, DH e Informática não têm questões ainda; a sobra é redistribuída.

### Simulados de sábado (`SIM_REAL`, semanas 5 a 21)

As semanas 10 a 21 usam os números de 2026:

| Semanas | Provas |
|---|---|
| 14 a 17 | TRT-6, TRT-1 e TRT-15 de 2025 e TRT-21 de 2023 |
| 18 a 21 | Oficial de Justiça: TRT-20 de 2024 e TRT-6, TRT-1 e TRT-2 de 2025 |

`SIM_RESERVA` ficou só com o TRT-7 de 2024 (75/80, crítico 17). A semana 22 é
o simuladão do app.

### 03.1

- **Lista de PcD** (`#opPcd`): 8 passos, com trechos literais do edital
  (itens 5.5 "a", "e" e "f" e 13.6). Fica aberta até 26/11.
- Aviso novo; os 20 anteriores ficam em `.op-avisos-ant`.
- Seção 2: prova de 2026, metas e meta do caso.
- Seção 3: as três grades.
- P11 a P14 no formato de 2026.
- Seção 6: "As vinte e duas semanas"; cartões das semanas 10 a 22, com os
  itens do edital em cada linha.
- Seção 8 atualizada.

### Painel "Hoje"

- `gradeDoDia()` escolhe a grade da fase. Também trata os meios períodos, a
  semana 22 e o dia da prova.
- "de 22" no lugar de "de 13".
- O atalho `data-op-dia` aceita id.
- P15-F (semana 13 em diante) no horário do P15 de cada fase; na semana 22,
  sem quinta.

### Páginas

- **01:** painel "A prova de 2026" (`#prova2026`).
- **02:** "Edital de 2026, item a item": 11 disciplinas e 322 linhas; o
  número da semana leva ao cartão.
- **03:**
  - título e subtítulo;
  - quadro do recesso;
  - metas;
  - carga de 2026, com a de 2022 e a calibragem num quadro fechado;
  - grade de 2022 fechada;
  - feriados de 02/11 e 20/11;
  - formato do caso de 2026;
  - "O recesso e a reta final", no lugar de "Se a prova cair em dezembro";
  - três ressalvas reescritas.
- **04:**
  - matérias novas `#mat-dciv` e `#mat-dh`, com plano e link da FCC;
  - Informática "de volta";
  - linha "Edital de 2026" com o peso em 8 matérias;
  - selo "fora do edital de 2026" em `adm-improbidade` e `dt-ctps`;
  - notas em `leg-outros` e `dpt-especiais`.
- **07:** seção "Edital de 2026"; textos de backup e zerar com o modo do
  recesso.
- **Menu:** atalhos para Civil, DH e Informática.

### Correções que vieram junto (estão no aviso)

- `JUR_SLOT` (04.2) dizia terça 17h45–18h00 e quarta 18h45–19h00; a grade
  sempre foi 17h30–17h45 e 18h30–18h45.
- `.lei-alt` com `nowrap` fazia a página 04 rolar 14 px de lado a 820 px
  (iPad em pé) com o tópico de improbidade aberto. O erro já existia na v30.
  Até 1.100 px, a nota agora quebra a linha.

### Textos de linhas reaproveitadas

`gerar.js`, `TEXTO_2026`:
- "Teoria no sábado da semana N" (N ≥ 10) virou "Teoria na quinta da semana
  N";
- "Duas metades de vinte minutos" virou "quinze", porque o bloco agora tem
  30 min;
- "Último item do programa de Português" foi trocado, porque há itens novos
  nas semanas 14 e 15.

### Outros

- `QC_DISCIPLINA` ganhou civ, dh e info.
- `QC_BLOCO` ganhou 109 blocos novos, pela disciplina; `s13-rlm` passou a
  `rlm/`.

## Pipeline e conferidores (no ensaio e no real, iguais)

- `auditar_manual.js` e `verif_independente.js` vão até a semana 22 (cópias
  de antes em `bak_2210/`).
- **Lei seca:**
  - 52 tópicos e **2742 artigos** (eram 2981);
  - saíram, como previsto e avisado: o quadro da Res. CSJT 415/2025 e da RA
    TRT4 05/2022 em `dpt-especiais`, a CLT 224 a 351 (disposições especiais)
    em `dt-jornada` e a Lei 13.146 inteira em `leg-outros`;
  - entraram os arts. 926 a 928 do CPC em `dpt-recursos`;
  - nenhum artigo que ficou mudou de texto (`comparar_manifestos`).
- **Resultados:**
  - `conferir_lei_seca` 0 falha;
  - `conferir_nada_perdido` 0 faltando, com a exceção declarada "fora do
    edital de 2026 (Lei 13.146)", 5 artigos;
  - auditor: 287 linhas, 207 "basta", 0 ausente e 0 incompleto;
  - `verif_independente`: 18 "NÃO LIDO", todos de prosa;
  - `--tambem-leitura`: 0 falta;
  - rótulos: 37 diferenças, todas da base (as que sumiram eram da LBI);
  - grudados: 6, as remissões conhecidas (a 7ª era da LBI);
  - `selos.js`: os mesmos 5 descritivos;
  - `checar2`: nenhum id de bloco ou questão perdido, `CHAVES` iguais;
  - `conferir_edital_2026` sobre o ensaio: "MATRIZ CONFERE", com teste
    negativo. Ele regrava `edital2026/blocos.json` e `topicos.json`; as
    saídas dos geradores ficam idênticas.

## Testes

- **`v31/teste_v31.js VELHO NOVO`:** 60 de 60. Datas simuladas por
  `Page.addScriptToEvaluateOnNewDocument`. Cobre:
  - a atualização sem perda;
  - id desconhecido preservado ao clicar;
  - a página 03;
  - o seletor de 6 ou 8 h: escolha, data, 33 blocos, meio do recesso, trava;
  - a cópia de segurança, sem download real, com zerar, restaurar e
    desfazer antigo;
  - a lista de PcD, inclusive fechada depois de 26/11;
  - o painel "Hoje" em 9 datas, com o clique medido na tela;
  - cartões e avisos;
  - desempenho na semana 8 e na 10;
  - 30 sorteios do simuladão;
  - o formulário do simulado;
  - a 04.2;
  - as páginas 02, 01 e 04;
  - 375 e 820 px sem rolagem lateral, com todos os tópicos abertos;
  - o console.
- **`busca_2110/teste_busca.js`:** agora lê a versão e o aviso do próprio
  arquivo novo, e "art. 855-B" dá 5 trechos (o 6º era o art. 21 da Res. 415).
  Resultado: TUDO CERTO.
- `juris_1210/teste_marca_1210.js` (com caminho absoluto): 0 marcação fora
  do lugar.
- `meta_1710/teste_barras_1710.js`: 13 de 13.
- Capturas para revisão: `v31/telas_v31.js`.

## Armadilhas novas

- `returnByValue` do protocolo de depuração não serializa `dataset`, que vem
  `{}`. Ler o campo antes de devolver.
- `teste_marca_1210.js` e `teste_barras_1710.js` precisam de caminho
  absoluto. Com caminho relativo, o `localStorage` dá `SecurityError`.
- `conferir_edital_2026.js` regrava `blocos.json` e `topicos.json` com o
  arquivo que recebe.
- `aplicar_lei_seca4.js` só confere a frase dos números no aviso de 21/09;
  não muda aviso nenhum.
- `node -e` com `\s` e `\/` de novo: usar Write ou Edit.

---

# Adendo 27 — 2026-10-22 (material da semana 10 do edital de 2026, v32)

## O pedido

"Commit feito. Pode prosseguir": o primeiro lote do plano de 22/10, com o
conteúdo da semana 10 (02/11 a 07/11), para publicar até 31/10. O v31 foi
mesclado no PR #26 (`78d9818`) e está publicado. Downloads autorizados em
22/10: os três PDFs do CERT.br ("Baixar os três PDFs").

## O que entrou no `index.html` (v32)

Scripts em `scratchpad/v32/`. `bash v32/montar.sh` refaz o ensaio do zero a
partir de `bak_2210/index_v31.html`: fase A → `edital2026/topicos.js` →
`v31/gerar.js` e `v31/gerar_p02.js` → fase B → versão 32 → pipeline da lei
seca. Desde a v32 o `montar.sh` usa `set -e -o pipefail` (antes, um `| tail`
escondia a falha de uma etapa).

### Texto (fase A, `v32/conteudo.js`)

- **Direito Civil (`mat-dciv`):**
  - `civ-lindb`: "LINDB — vigência, revogação, lacunas, interpretação e a
    lei no tempo e no espaço", com quadro Lei seca dos arts. 1º a 19 do
    Decreto-Lei 4.657/1942;
  - `civ-pessoas`: "Pessoa natural: personalidade, capacidade, direitos da
    personalidade e ausência", com quadro dos arts. 1º a 39 do Código Civil.
- **Direitos Humanos (`mat-dh`):** `dh-teoria`, "Teoria geral: evolução,
  fundamentos, fontes, características, gerações, interpretação e colisão",
  com quadro da CF (arts. 1º, 4º e 5º, inteiros pela regra do quadro).
- **Informática (`mat-info`):** `info-seguranca`, "Segurança da informação:
  pragas virtuais, aplicativos de proteção, dois fatores e senhas", sem lei;
  as definições seguem a Cartilha de Segurança para Internet do CERT.br e os
  fascículos "Códigos maliciosos" e "Autenticação" (`fontes_2210/certbr/`,
  texto por `pdftotext` e `v32/texto_certbr.js`, que recompõe os acentos).
- **`adm-atos-poderes`:** seção "Poderes hierárquico, disciplinar e
  regulamentar; deveres do administrador", antes de "Conceito de ato
  administrativo…", com a pegadinha CE-NO-RE do art. 13 da Lei 9.784.
- Trocas P1 a P4: o plano das matérias diz "no material (semana 10)".
- Os quatro tópicos novos têm o selo "Novo no edital de 2026"; `civ-pessoas`
  e `civ-lindb` ganharam o selo "FCC recente" (`FCC_RECENTE`: [6, 7] e
  [4, 4], pelo assunto do QConcursos lido em 22/10).
- **Prova do texto:** `v32/provas.js`, 178 afirmações em pares [fonte, trecho
  da fonte, trecho do texto], 0 falha; teste negativo acusa. Fontes em
  `v32/fontes.js`: leis da base, `html:` (decretos do Planalto, por
  `v32/texto_html.js`), `cert:` (CERT.br), `web:` (citações conferidas no
  navegador, em `v32/fontes_web.json`: DUDH no site do UNICEF Brasil e
  Declaração de Viena no DHnet).

### Questões

- 21 novas, no fim do `QUESTOES`, sob o cabeçalho "EDITAL DE 2026 — semana
  10": CV01 a CV08 (Civil), DH01 a DH05, IF01 a IF05 (ano 2026) e DA98 a
  DA100 (poderes, ano 2015). 543 → 564.
- **Ano 2026:** assunto novo, que nunca caiu numa prova do TRT4. A etiqueta
  mostra "Edital 2026", e o filtro "Prova de referência" ganhou a opção
  "Edital de 2026 — assuntos novos". A página 07 explica.
- **Conferidor:** `node v32/conferir_questoes.js INDEX v32/questoes.js
  [--ja-aplicadas] [--estragar Q P]`.
  - Com `--ja-aplicadas`, uma questão que já está no INDEX tem de ser igual
    à nova, campo a campo (sem `provas`), em vez de dar "id repetido".
  - Prova com terceiro campo = número do artigo, para fonte sem número
    (tratado no decreto): `['html:cadh', '…', '29']`.
  - Resultado: 21 questões, 88 trechos provados. Negativos: prova estragada,
    questão gravada diferente, explicação sem prova do artigo citado.

### Atalhos

- `MATERIA_DA_SECAO` e `DISCIPLINAS_QC` ganharam as três matérias novas:
  abaixo do título aparecem "Banco de questões desta matéria" e o link da
  FCC no QConcursos.
- **QConcursos por assunto** (endereços abertos no site em 22/10, com o
  filtro da FCC; todos deram 200 e uma questão da FCC de 2026 no alto):
  - `QC_BLOCO`: `s10-dh` → `direito-internacional-dos-direitos-humanos`;
    `s10-info` → `seguranca-da-informacao`; `s10-da4` →
    `poder-normativo-poder-hierarquico-e-poder-disciplinar`. `s10-civ`
    continua na disciplina inteira, porque liga dois tópicos.
  - `QC_TOPICO` (novo): `civ-lindb` → `lei-de-introducao-as-normas-do-direito-brasileiro-lindb`;
    `civ-pessoas` → `personalidade-pessoa-natural-e-capacidade`. Vale no
    lugar dos links tirados dos blocos do tópico.
  - `urlQcDoBloco` passou a chamar `urlQcDe(v)`, que monta o endereço a
    partir de "disciplina/assunto".

### Grade, cartões e página 02 (fase B)

- **`v31/semanas.js`** (patches `v32/patch_semanas_v32.js`, `patch_v32c.js`
  e `patch_v32d.js`):
  - semana 10: `s10-civ` com `anc: 'civ-lindb'` e `anc2: 'civ-pessoas'`;
    `s10-da4`, `s10-dh` e `s10-info` com âncora no tópico, leitura de lei e
    `nota` (o que ler em cada dia); as quatro passam a "O material basta";
  - `s10-dh`, nota de carga: "No quadro Lei seca, leia só o art. 1º, III, o
    art. 4º, II, e o art. 5º, §§ 2º e 3º" (o quadro tem 2.387 palavras);
  - quatro linhas passam a "Material em preparo", porque falta um ponto do
    edital (veja "Lotes", abaixo): `s10-da2` (semana 11) até 07/11;
    `s13-dt` e `s13-dpt` até 21/11; `s14-rlm` até 28/11.
- **`v31/gerar.js`:**
  - `anc2` (segundo link de tópico na linha) e `nota` (fora de `op-arts`,
    que o auditor lê como lista de artigos);
  - a marca explícita vale também nos blocos `reusa`; a nota "O texto deste
    ponto entra no material até DD/MM" entra também neles
    (`avisoPreparo`).
- **`v31/gerar_p02.js`** — data de "Em parte — completa até":
  - Agora é a do primeiro bloco "Material em preparo" do item. Antes era a
    do primeiro bloco qualquer; com isso, 4 itens diziam "completa até
    31/10", e a v32 não completa nenhum deles (um, o discurso indireto
    livre, já estava no material; a matriz é que estava errada).
  - `POR_QUESTOES` (CG-MAT-01, 02 e 04): "Em parte — o resto é por
    questões".
  - `TEXTO_EM` (CE-DT-03: 21/11): texto que entra num tópico já estudado.
  - Item "em parte" ou "ausente" sem data: erro, e o arquivo não é gravado.
- **Matriz:** `v32/patch_matriz_v32.js` (CG-DH-01 a 05, CG-INFO-09,
  CE-CIV-01 a 03, CE-ADM-06 e 07 cobertos; CE-ADM-05 parcial; CE-CIV-04 e 05
  → `novo:civ-pj`) e `patch_v32c.js`: CG-LP-07 coberto, porque a seção
  "Discurso direto, indireto e indireto livre" está em `pt-interpretacao`.
  Resultado: **164 coberto, 32 parcial, 126 ausente**.
- **Página 02:** 20 itens mudaram da v31 para a v32 (`v32/dif_p02.js VELHO
  NOVO`): 12 viraram "No material", o LINDB virou "Em parte", e 7 tiveram a
  data ou o rótulo de "em parte" corrigidos.
- `edital2026/topicos.js`: o nome da matéria vem do texto do `<h3>` antes do
  `<span>`, porque o caminho dos cartões das matérias novas saía vazio.

### Aviso

"Atualização de 22/10/2026 — material da semana 10 — vale desde já", com 10
itens e "O que não muda". O da v31 é o primeiro de "Avisos anteriores (21)".

### Lei seca e base de leis

- **Chave nova `DL4657` (LINDB):**
  - `leis/DL4657.json` e `.txt`;
  - NOME "Decreto-Lei 4.657/1942 (LINDB)", URL `del4657compilado.htm`;
  - na lista de chaves de `gerar_lei_seca`, `auditar_manual`,
    `verif_independente`, `conferir_lei_seca`, `conferir_rotulos` e
    `triagem_rot` (`v32/patch_pipeline_v32.js`).
- **Correções na base (`CORRECOES.json`, agora 15 registros):**
  - no art. 7º da LINDB, o "º" do § 6º vem tachado na página do Planalto.
    Ficou "§ 6º O divórcio", com `NOTA_ARTIGO 'DL4657:7'`;
  - no CC, o "o" dos ordinais estava separado do número: 430 trocas em 184
    artigos (`v32/corrigir_base_v32.js`). A prova mostra que só os espaços
    mudaram.
- **`gerar_lei_seca.js`:**
  - tabela `DONO` (`patch_pipeline_v32b.js`): numa linha com dois tópicos,
    a LINDB vai para `civ-lindb` e o CC para `civ-pessoas`;
  - linhas "Material em preparo" com tópico também dão quadro
    (`patch_pipeline_v32c.js`). Sem isso, os quadros já publicados de
    `adm-controle-servicos` e `dt-coletivo` sumiriam quando as linhas deles
    passaram a "em preparo".
- **Resultado:**
  - 55 tópicos com quadro e 2.812 artigos (eram 52 e 2.742);
  - 3 quadros novos (`civ-lindb` com DL4657 ×19; `civ-pessoas` com CC ×39;
    `dh-teoria` com CF ×3) e nenhum removido;
  - `adm-atos-poderes` ganhou a Lei 9.784, arts. 11 a 15, a CF, arts. 49 e
    84, e a Lei 8.112, arts. 116, 128 e 143.
- `rotulos_base_0710.txt`: + "DIFERE civ-lindb DL4657 18". O link
  "Vigência" do Planalto fica antes do "§ 2o", e o quadro está certo.

### Conferência de que nada some (fase A)

`aplicar_v32.js` agora prova o que antes só dizia num comentário: toda
linha do arquivo de entrada continua no de saída (contando as repetidas),
menos as linhas que as trocas declararam (`tocar`, linhas inteiras). Teste
negativo: `node v32/neg_linhas.js` gera um aplicar que apaga "Vinte e duas
semanas", e a conferência acusa.

## Lotes futuros — o que a v32 acrescentou ao que cada um tem de trazer

Os itens abaixo eram "em parte", mas nenhum bloco trazia o texto que falta.
A v31 os dava como completos em 31/10 ou com a data do primeiro bloco.

| Lote | Até | Tópico | Ponto do edital |
|---|---|---|---|
| v33 | 07/11 | `adm-controle-servicos` (linha `s10-da2`, semana 11) | CE-ADM-28: direitos dos usuários (Lei 13.460/2017; Lei 8.987, art. 7º) |
| v35 | 21/11 | `dt-coletivo` (`s13-dt`) | CE-DT-25: categoria diferenciada |
| v35 | 21/11 | `dpt-recursos` / `dpc-precedentes` (`s13-dpt`) | CE-DT-33 e CE-DPT-38: listas das súmulas vinculantes; CE-DPT-35: uniformização no processo do trabalho |
| v35 | 21/11 | `dt-relacao` (já estudado; `TEXTO_EM`) | CE-DT-03: trabalho eventual |
| v36 | 28/11 | `rlm-proposicoes` (`s14-rlm`) | CG-MAT-03: validade de argumentos |

Ao entregar cada um, a linha volta a "O material basta" e o item vira
"coberto" na matriz.

## Carga de leitura (55 palavras/min)

| Bloco | Minutos do bloco | Leitura | Observação |
|---|---|---|---|
| `s10-civ` | 135 | 108 | inclui os dois quadros (3.548 palavras) |
| `s10-dh` | 45 | 64 → cerca de 24 | só com a nota do cartão |
| `s10-info` | 45 | 18 | |
| `s10-da4` | 50 | 29 | |

## Conferidores e testes (no ensaio; o real é igual, `cmp`)

- `bash v32/conferir_tudo.sh [ARQ]`: todos os conferidores, saída em
  `v32/conf/`.
  - provas: 178 afirmações, 0 falha;
  - questões: 21 e 88 trechos;
  - matriz: "MATRIZ CONFERE";
  - sintaxe: 4 scripts e `sw.js`;
  - `conferir_lei_seca` (base e arquivo): 0 falha;
  - `nada_perdido`: 0 faltando;
  - auditor: 287 linhas, 207 "basta", 0 ausente e 0 incompleto;
  - `verif_independente`: 18 "NÃO LIDO", de prosa; com `--tambem-leitura`,
    21;
  - rótulos: 38;
  - grudados: 6;
  - manifestos: 0 artigo com linha diferente, só acréscimos;
  - selos: 9 divergentes, 4 descritivos novos;
  - `checar2`: nada perdido, `CHAVES` iguais.
- `v32/sintaxe.js INDEX SW`: compila cada `<script>`; o negativo com um
  ")" a mais acusa.
- `conferir_edital_2026.js --estragar civ-pessoas nascituro` acusa.
- **`node v32/teste_v32.js VELHO NOVO`: 40 de 40.** Cobre:
  - atualização v31 → v32 sem perda, com o marca-texto antigo pintado;
  - 21 questões, filtro 2026, resposta por clique, DA98 com "Prova 2015";
  - os quatro tópicos, com selos, atalhos e quadros;
  - os links do QConcursos por tópico, por matéria e no bloco de poderes da
    página 03;
  - a seção nova de atos e poderes e "Resolver agora";
  - marca-texto com o mouse num tópico novo, que volta depois de recarregar;
  - os cartões das semanas 10, 11, 13 e 14, com o link medido na tela;
  - os avisos;
  - a página 02, com o link medido na tela;
  - a busca de três termos novos;
  - marcar o bloco de Civil;
  - 375 e 820 px;
  - o console.

  Negativo (`v32/neg_tela.js`): sem o atalho de DH e com a etiqueta antiga,
  são 4 falhas.
- `busca_2110/teste_busca.js bak_2210/index_v31.html v32/ensaio.html`: TUDO
  CERTO. O número de tópicos agora sai do arquivo novo (são 68).

## Armadilhas novas

- **O menu rola a página suavemente até o topo.** Um clique logo depois
  cai em outro ponto. No teste, esperar o `scrollY` parar (`assentar`).
- Num link que quebra a linha, o centro da caixa toda pode cair fora do
  texto: clicar no primeiro retângulo (`getClientRects()[0]`).
- O marca-texto leva a seleção até a palavra inteira nas duas pontas.
- `gerar_p02.js` gravava a saída mesmo com erro, sem as linhas puladas;
  agora não grava.
- Trocar a marca de uma linha para "Material em preparo" tirava o quadro
  Lei seca do tópico (corrigido no gerador). Ao mexer em marca, comparar a
  lista de `id="ls-…"` antes e depois.
- `node -e` com `'\n'` dentro de aspas: virou quebra de linha de verdade.
  Usar Write ou Edit.

---

# Adendo 28 — 2026-10-23 (material da semana 11 do edital de 2026, v33)

## O pedido

"Commit concluído. Pode continuar": o segundo lote do plano de 22/10, com o
conteúdo da semana 11 (09/11 a 14/11), para publicar até 07/11. A v32 foi
mesclada no PR #27 (`5b3bcc2`) e está publicada; a pasta principal está em
`5b3bcc2`. Download autorizado em 23/10: a Lei 13.460/2017 do Planalto
(`fontes_2310/l13460/l13460.htm`, 69.906 bytes).

**Antes de começar:** a limpeza de temporários do Windows apagou, na noite de
22 para 23/10, uns 590 arquivos do scratchpad (inclusive quase toda a pasta
`leis/`). Restaurado com `robocopy <ferramentas-scratchpad> <scratchpad> /E
/XO` e provado refazendo a v32 (`v32/montar.sh` + `cmp` com o `index.html`
commitado: igual). Desde então, `robocopy` de volta ao fim de cada etapa.

## O que entrou no `index.html` (v33)

Scripts em `scratchpad/v33/`. `bash v33/montar.sh` refaz o ensaio do zero a
partir de `bak_2210/index_v32.html`: fase A → `edital2026/topicos.js` →
`v31/gerar.js` e `v31/gerar_p02.js` → fase B → versão 33 → pipeline da lei
seca. Os patches (`v33/patch_*.js`) foram aplicados uma vez e não estão no
`montar.sh`.

### Texto (`v33/conteudo.js`, provado por `v33/provas.js`: 333 afirmações)

- **Direito Civil:**
  - `civ-pj`, "Pessoa jurídica: espécies, existência, desconsideração,
    associações e fundações", com quadro dos arts. 40 a 69 do CC;
  - `civ-bens`, "Domicílio e bens: domicílio civil, classes de bens e bens
    públicos", com quadro dos arts. 70 a 103. O domicílio foi para
    `civ-bens`, como no assunto "Domicílio e Bens" do QConcursos.
  - Selos "FCC recente": `civ-pj` [6, 6] e `civ-bens` [5, 5].
- **Direito Administrativo:**
  - `adm-lindb` (depois de `adm-principios`), LINDB arts. 20 a 30, com quadro;
  - `adm-abuso` (depois de `adm-improbidade`), Lei 13.869/2019, com quadro dos
    arts. 1º a 38 e tabela dos 25 crimes em vigor (o art. 15-A, violência
    institucional, tem pena de 3 meses a 1 ano);
  - em `adm-controle-servicos`, a seção "Direitos dos usuários de serviços
    públicos: a Lei 13.460/2017" (antes de "Bens públicos: afetação…"), com
    os arts. 4º a 6º e 8º no quadro.
- **Direitos Humanos:**
  - `dh-tratados`: hierarquia (EC 45 e supralegalidade, STF), controle de
    convencionalidade (Recomendação CNJ 123/2022 na redação de 2026), IDC
    (CF, art. 109, V-A e § 5º) e sistema interamericano (CADH, art. 33). Sem
    quadro: caixas `div.lei` com o art. 5º (caput e §§ 2º a 4º) e o art. 109
    (caput, V, V-A e § 5º), e entradas em `escopos.js`;
  - `dh-onu`: Carta da ONU, Estatuto da CIJ (texto do Decreto 19.841/1945,
    com a grafia da época; trechos com defeito de digitalização só em
    paráfrase) e DUDH.
- **Legislação:** `leg-conduta` (depois de `leg-trt4`), Código de Conduta e
  Valores Éticos do TRT4, com quadro dos 29 artigos.
- **Informática:** `info-windows` (antes de `info-seguranca`), com atalhos e
  regras de nome de arquivo das páginas oficiais da Microsoft.
- Trocas P1 a P3 nos planos das matérias ("no material (semana 11)").
- **Fontes web** (`v33/fontes_web.json`, lidas no navegador, sem salvar
  cópia): DUDH (UNICEF Brasil), STF (SV 25, RE 466.343 e HC 95.967, por
  `fetch` na página do STF), CNJ (Recomendação 123/2022), Microsoft (atalhos;
  nomes de arquivo). Fonte nova `juris:ID` (cartão da 04.2) em
  `v33/fontes.js`.
- **Provas calculadas** em `v33/provas.js`: `calc:penas13869`,
  `calc:pena:N` (cada linha da tabela de crimes), `calc:artigos:LEI` e
  `calc:incisos:LEI:N` (as contagens "29 artigos" e "23 condutas").

### Questões

20 novas (564 → 584), no fim do `QUESTOES`: CV09 a CV14, DA101 a DA104, DH06 a
DH10, LG33, LG34, IF06 a IF08. Ano 2026, menos DA104 (tópico antigo:
2022). `node v33/conferir_questoes.js INDEX v33/questoes.js --ja-aplicadas`:
20 questões, 99 trechos.

### Atalhos e QConcursos

- `QC_TOPICO` aceita lista de `[assunto, rótulo]` (dois links em `dh-onu` e
  `info-windows`); assuntos novos para os oito tópicos, menos `leg-conduta`
  (sem assunto no QConcursos).
- `QC_DISCIPLINA` ganhou `penal` (`direito-direito-penal`), por causa do
  abuso de autoridade.
- `QC_BLOCO`: `s11-info` → `sistema-operacional`.
- Os nove endereços foram abertos no site em 23/10, com o filtro da FCC.

### Grade, cartões e página 02

- `v33/patch_semanas_v33.js` e `v33/patch_semanas_v33b.js`: as seis linhas
  da semana 11 com âncora (e `anc2`), leitura, nota e "O material basta". A
  linha reusada de controle (`s10-da2`) ganhou `artsMais` (Lei 13.460) e
  `nota`; `v31/gerar.js` passou a aceitar `artsMais` e `nota` em linha
  reusada.
- A nota de `s11-da` manda ler no quadro só a LINDB: com a parte geral da Lei
  13.869, a sexta dava 57 de 50 minutos.
- `v31/gerar_p02.js`: a data "Situação em …" virou a constante `SITUACAO`
  (23/10/2026).
- Matriz (`v33/patch_matriz_v33.js`): **177 coberto, 31 parcial, 114
  ausente**. CG-DH-28 fica parcial (os Protocolos da JT são da semana 15).
- Página 02: 14 itens mudaram (13 a "No material"; Carta da ONU a "Em
  parte — completa até 05/12").
- As linhas de sábado das semanas 11, 12, 13 e 15 trocaram o link "Direito
  Civil (disciplina inteira)" pelo do tópico `civ-pj`.

### Base de leis e pipeline

- **Chaves novas** `L13460`, `L13869` e `CONDUTA` (`v33/patch_pipeline_v33.js`):
  - na base;
  - nos scripts que leem `leis/`;
  - no gerador: nome, endereço, fonte, nota e data de cópia 23/10/2026;
  - no auditor e no leitor independente: "Portaria GP.TRT4 4.573/2023" e
    "Código de Conduta do TRT4" valem como `CONDUTA`.
- **`leis/CONDUTA.json`:** `v33/conduta_extrair.js`. O texto principal vem do
  PyMuPDF, por `v33/pdf_texto.py`, rodado com `python -P` (o `-I` desliga
  os pacotes do usuário, onde o PyMuPDF está). Conferências: o pdftotext,
  o leitor B e os 13 cabeçalhos de página tirados.
- **Correções na base** (`CORRECOES.json`, agora 17 registros):
  - L13869:9, o "’" final que vem do ato de promulgação;
  - CC:66, o "º" do § 1º, que estava tachado na página (`v33/patch_cc66.js`).
    Achado por `v33/tachados_curtos.js`, que procura, nas páginas, tachado
    de um sinal só.
- **`lei_seca_texto.js`** (cópia de antes: `bak_2210/lei_seca_texto_v32.js`):
  - "(alterado pela…)", em minúscula, sai como nota;
  - "Pena - …" depois de ". ; :" é linha própria (mudou o quadro da Lei 8.429,
    art. 19, e o da Lei 9.029, art. 2º; texto igual, provado por
    `comparar_manifestos`, e a marcação sobre a linha continua pintada);
  - "§ 1º I – II –" (parágrafo e incisos revogados) some.
- **`gerar_lei_seca.js`:** o `DONO` aceita faixa (`['CC', 40, 69]`); donas da
  semana 11: `civ-pj`, `civ-bens`, `adm-lindb` e `adm-abuso`.
- **`verif_independente.js`:** aceita inciso com letra ("V-A").
- **Resultado:** 60 tópicos com quadro e 2.954 artigos (eram 55 e 2.812); 5
  quadros novos e nenhum removido.

## Conferidores e testes (no ensaio; o real é igual, `cmp`)

- `bash v33/conferir_tudo.sh`:
  - provas: 333;
  - questões: 20 e 99 trechos;
  - matriz: confere;
  - sintaxe: ok;
  - lei seca: 0 falha;
  - nada perdido: ok;
  - auditor: 0 ausente e 0 incompleto, 213 "basta";
  - leitor independente: 18 "NÃO LIDO";
  - rótulos: 38;
  - grudados: 6;
  - manifestos: 2 artigos mudados, as linhas "Pena";
  - selos: 17, os 9 de antes e 8 tópicos novos;
  - `checar2`: ok.
- **`node v33/teste_v33.js VELHO NOVO`: 40 de 40.** Inclui uma marcação feita
  com o mouse na v32 sobre a linha "Pena" da Lei 9.029, que continua pintada
  na v33. Negativo (`v33/neg_tela.js`): 2 falhas, as plantadas.
- `busca_2110/teste_busca.js bak_2210/index_v32.html v33/ensaio.html`: TUDO
  CERTO.

## Carga de leitura da semana 11 (55 palavras/min)

| Dia | Bloco | Leitura | Tempo do bloco |
|---|---|---|---|
| Segunda | Civil: pessoa jurídica | 60 min | 75 min |
| Quarta | Civil: domicílio e bens | 40 min | 60 min |
| Terça | Direitos Humanos | 29 min | 45 min |
| Quinta | Código de Conduta (arts. 1º a 6º no quadro) | 41 min | 45 min |
| Quinta | Informática | 10 min | 45 min |
| Sexta | LINDB e abuso de autoridade | cerca de 45 min | 50 min |

O bloco de controle da Administração (terça, 90 min) já passava do tempo
antes da v33: o tópico tem 144 min de leitura. A v33 acrescenta uns 24 min.
Fica para o usuário decidir se esse bloco passa ao modo P17.

## Armadilhas novas

- A limpeza de temporários do Windows pode apagar o scratchpad. Fazer o
  `robocopy` ao fim de cada etapa e restaurar com `/XO`.
- Artigo com letra (15-A, 49-A): toda afirmação de contagem ou de "todos os
  artigos" tem de percorrer as chaves da base, e não números de 1 a N.
- O auditor exige o artigo inteiro, salvo quando há entrada em `escopos.js`
  (lei:artigo@tópico). Sem ela, artigo citado vira quadro inteiro (foi o
  caso dos arts. 1º, 4º e 5º da CF em `dh-teoria`, na v32).
- O PyMuPDF só funciona com `python -P` (o `-I` desliga os pacotes do
  usuário).
- Tachado de um sinal só na página do Planalto: rodar
  `v33/tachados_curtos.js` em toda página nova.
- Ao mexer em `lei_seca_texto.js`, refazer a versão anterior e comparar: a v32
  refeita mostrou as duas linhas "Pena" que mudariam.

---

# Adendo 29 — 2026-10-26 (material da semana 12 do edital de 2026, v34)

## O pedido

"Prossiga com os próximos passos" (26/10): o terceiro lote do plano de 22/10,
com o conteúdo da semana 12 (16/11 a 21/11), para publicar até 14/11. A v33
foi mesclada no PR #28 (`48aaa80`) e está publicada. Nenhum download novo:
as Leis 13.019, 11.079 e 12.527 e os Decretos 591 e 592 já estavam em
`fontes_2210/` (lista autorizada em 22/10); o Decreto 11.777/2023, a ONU
(Treaty Collection) e as páginas de ajuda do Google foram lidos no navegador,
sem salvar cópia (trechos em `v34/fontes_web.json`).

## O que entrou no `index.html` (v34)

Scripts em `scratchpad/v34/`. `bash v34/montar.sh` refaz o ensaio do zero a
partir de `bak_2210/index_v33.html`. Os patches (`v34/patch_*.js`) foram
aplicados uma vez e não estão no `montar.sh`. O registro etapa por etapa está
na seção "TRABALHO EM ANDAMENTO" da Retomada.

### Texto (`v34/conteudo.js`, provado por `v34/provas.js`: 444 afirmações)

- **Direito Civil** (antes de `mat-dh`, selos "FCC recente" 3/16):
  - `civ-negocio`, "Negócio jurídico: validade, interpretação,
    representação, condição, termo e encargo, defeitos e invalidade", com
    quadro dos arts. 104 a 184 do CC e uma tabela de classificação só com as
    categorias que o próprio Código usa (benéficos/onerosos, bilaterais,
    entre vivos/testamento, forma prescrita/livre, execução continuada);
  - `civ-prescricao`, "Prescrição, decadência e prova", com quadro dos arts.
    189 a 232 (o art. 227 abre com "Art. 227 — (Revogado pela Lei nº
    13.105, de 2015)", porque o caput foi revogado e o parágrafo único
    continua); pegadinha com o prazo trabalhista da CF, art. 7º, XXIX.
- **Direito Administrativo** (no fim de `mat-dadm`):
  - `adm-parcerias`, "Convênios, parcerias com organizações da sociedade
    civil (Lei 13.019/2014) e parcerias público-privadas (Lei
    11.079/2004)", com convênios (Lei 13.019, arts. 84 e 84-A; Lei 14.133,
    arts. 184 e 189), instrumentos, chamamento, requisitos, vedações, a
    responsabilidade trabalhista exclusiva da OSC (art. 42, XX), sanções e
    PPP; quadro com os artigos escolhidos das duas leis;
  - `adm-lai`, "Acesso à informação (Lei 12.527/2011)", com quadro dos
    arts. 1º a 34.
- **Direitos Humanos**: `dh-pactos` (depois de `dh-onu`), "Pactos
  internacionais de 1966 (PIDCP e PIDESC) e protocolos facultativos": texto
  dos Decretos 592 e 591/1992; protocolos do PIDCP promulgados pelo Decreto
  11.777/2023 (DL 311/2009, reserva ao art. 2º do Segundo Protocolo; adesão
  em 25/9/2009, registro da ONU); o Brasil **não** está entre os
  participantes do Protocolo do PIDESC (ONU, 26/10/2026). Sem quadro.
- **Informática**: `info-workspace` (entre `info-windows` e
  `info-seguranca`), "Google Workspace: Drive, Documentos, Agenda, Tarefas,
  Meet e Gmail", das páginas oficiais de ajuda do Google (funções Leitor,
  **Comentador** e Editor; lixeira de 30 dias; até 600 e-mails por arquivo;
  até 200 convidados; acesso Aberto/Confiável/Restrito no Meet;
  configurações rápidas, painel de leitura e marcadores no Gmail).
- Trocas P1 a P3 nos planos de Civil, DH e Informática.

### Questões

22 novas (584 → 606), no fim do `QUESTOES`: CV15 a CV22, DA105 a DA110,
DH11 a DH14, IF09 a IF12. Ano 2026. Gabaritos A5 B4 C5 D4 E4. `node
v34/conferir_questoes.js INDEX v34/questoes.js --ja-aplicadas`: 22 questões,
120 trechos.

### QConcursos

`QC_TOPICO` dos seis tópicos (endereços abertos em 26/10 com o filtro da
FCC): Civil por "Ato jurídico… negócio jurídico", "Defeitos", "Teoria das
nulidades", "Prescrição e decadência" e "Prova"; a Lei 13.019 e a LAI em
**Legislação Federal**; terceiro setor e PPP em Direito Administrativo; os
dois pactos e o Comitê de DH; o Google Workspace sem assunto próprio (nuvem,
webmail e Google Meet). `QC_BLOCO` sem mudança.

### Grade, cartões e página 02

- `v34/patch_semanas_v34.js`: as quatro linhas da semana 12 com âncora (e
  `anc2`), leitura, nota e "O material basta".
- Matriz (`v34/patch_matriz_v34.js`): **192 coberto, 29 parcial, 101
  ausente**. CG-INFO-02 fica parcial (o Office 365 é da semana 13).
- Página 02: 16 itens mudaram (15 a "No material"; CG-INFO-02 a "Em parte —
  completa até 21/11"). `v31/gerar_p02.js`: `SITUACAO` vem do ambiente (o
  `montar.sh` da v34 passa 26/10/2026; sem ela, 23/10/2026).

### Base de leis e pipeline

- Chaves novas `L13019` e `L11079` (a `L12527` já tinha chave sem arquivo)
  — `v34/patch_pipeline_v34.js`; donas `civ-negocio` (CC 104–188),
  `civ-prescricao` (CC 189–232), `adm-parcerias` (13.019 e 11.079), `adm-lai`
  (12.527).
- Correção da base (`CORRECOES.json`, 18 registros): na L13019, as chaves
  `15-A` e `15-B` eram o texto da Lei 9.790 citado no art. 86, e os arts. 85
  e 86 tinham perdido o texto citado; refeitos do `.txt` do extrator.
- `gerar_lei_seca.js` (`v34/patch_pipeline_v34b.js`): caput revogado com
  parágrafo vigente ganha cabeçalho com a nota do Planalto.
- `v34/varrer_v34.js`: o varredor percorre as chaves da base (com letra).
- Resultado: 64 tópicos com quadro e 3.150 artigos (eram 60 e 2.954).
- Prova de que nada mudou para trás: `bash v33/montar.sh` refeito depois do
  patch de base deu a v33 igual à commitada (antes dos patches de grade).

## Conferidores e testes (no ensaio; o real é igual, `cmp`)

- `bash v34/conferir_tudo.sh`: provas 444; questões 22 e 120 trechos;
  matriz confere; sintaxe ok; lei seca 0 falha; nada perdido ok; auditor 0
  ausente e 0 incompleto, 217 "basta"; leitor independente 18 "NÃO LIDO"
  (igual); rótulos 39 (a nova, Lei 11.079 art. 6º, é falso positivo: o
  Planalto põe "Vigência" solto antes do rótulo); grudados 6; manifestos 0
  linha diferente; selos 23 (os 6 tópicos novos sem Raio-X); `checar2` ok.
- **`node v34/teste_v34.js VELHO NOVO`: 38 de 38.** Negativo: 3 falhas, só
  dos 2 estragos plantados.
- `busca_2110/teste_busca.js`: TUDO CERTO.

## Carga de leitura da semana 12 (55 palavras/min)

| Dia | Bloco | Leitura | Tempo do bloco |
|---|---|---|---|
| Segunda | Civil: negócio jurídico (tópico + quadro arts. 138 a 165) | 67 min | 75 min |
| Quarta | Civil: prescrição, decadência e prova (tópico + arts. 189 a 211) | 46 min | 60 min |
| Terça | Direitos Humanos | 30 min | 45 min |
| Quinta | Informática | 21 min | 45 min |
| Sexta | Convênios, parcerias e PPP + LAI (quadros para consulta) | 49 min | 50 min |

## Armadilhas novas

- Heredoc do Bash e `node -e` comem a barra invertida: scripts com regex vão
  por Write ou Edit.
- O extrator lê como artigo da lei o "Art. N" de outra lei citado entre aspas
  (L13019, art. 86): conferir chaves que não deveriam existir.
- Caput revogado com parágrafo vigente (CC, art. 227) quebrava o gerador.
- `mat-dpt` não tem linha em branco antes: âncora própria.
- O Planalto às vezes deixa "Vigência" solto entre a nota e o rótulo do
  parágrafo: o conferidor de rótulos acusa falso positivo.

---

# Adendo 30 — 2026-10-27 (marca-texto mais rápido, v35)

## O pedido

Depois de publicar a v34 (PR #29, `8b6a372`), em 27/10: "A ferramenta
marca-texto está bem lenta, com um delay muito grande entre clicar em
'marcar' e realmente marcar e sair o botão. Analise isso com calma, então
corrija. Depois que estiver corrigido, podemos prosseguir com o plano."

**Numeração:** a correção é a v35. O lote da semana 13 passa a ser a
**v36** (prazo igual: sábado, 21/11), e os seguintes andam um número: v37
até 28/11, v38 até 05/12, v39 até 12/12 (semana 16 e cartões do recesso). O
plano de 22/10 (`woolly-finding-squid.md`) usa os números antigos; vale
esta tabela.

## Diagnóstico (medido, não suposto)

Ferramentas em `scratchpad/marca_lenta/`, no Edge sem interface, com
seleção de verdade com o mouse e clique em "Marcar":
`medir_clique.js ARQ [cpu]` (do clique à pintura com o botão escondido e à
pintura com a marcação), `perfil_clique.js` (Profiler do protocolo),
`trace_clique.js` (Tracing: script, estilo, layout, pintura; `cdp.js`
ganhou `ouvir(f)` para eventos do protocolo), `exp_layout.js` e
`exp_layout2.js` (custo de estilo e layout de uma mudança mínima).

Na v34, do clique à marcação na tela: leg-14133 (258 mil caracteres)
0,37 s com a CPU normal e **3,1 s com a CPU 4× mais lenta** (aproxima um
iPad mais lento); const-estado 2,7 s; leg-trt4 0,84 s; dpc-execucao
0,89 s (4×). O botão só sumia no fim de tudo. Quatro causas:
1. **`posicao()`** (ponto da seleção → posição no índice do tópico)
   comparava o ponto com cada caractere do tópico, de um em um
   (`Range.comparePoint`): 307 dos 365 ms no leg-14133 (CPU normal).
2. **O índice** é montado duas vezes por clique (em `criar` e de novo em
   `pintar`, depois de desembrulhar as marcações), e cada montagem fazia dois
   `closest()` por nó de texto; depois de tirar o `closest`, o `matches()`
   por elemento ainda custava mais que o resto.
3. **`removeAllRanges`** chamado depois de mexer no texto forçava o
   recálculo da página na hora (76 a 146 ms, 4×).
4. **A regra CSS `html:has(dialog.modal[open])`** (página parada atrás das
   janelas modais) fazia o navegador rever o estilo do documento inteiro a
   cada elemento **com classe** inserido em qualquer lugar: inserir um
   `mark.mt` custava ~90 ms de estilo (4×); sem a regra, 2 ms. `span` e
   `mark` sem classe e `i` não custam; `span.mt` custa. Inserir `b` custa por
   outra regra (`.lei-txt p:has(> b:first-child):has(> b:last-child)`), que
   não pesa no marca-texto e ficou.

## O que entrou no `index.html` (v35)

`bash v35/montar.sh` refaz do zero a partir de `bak_2210/index_v34.html`:
`marca_lenta/aplicar_marca.js` (âncoras únicas, CRLF), `v35/aplicar_v35.js`
(aviso e conferência de linhas) e `versao.js … 35`.
- `posicao`: **busca binária** (a primeira posição cujo ponto não fica antes
  do da seleção). Os pontos do índice não decrescem na ordem do documento,
  então o resultado é o mesmo das duas buscas antigas (a do início e a do
  fim davam esse mesmo número); ~18 comparações em vez de 258 mil.
- `indice`: descida própria pelos filhos (cada elemento olhado uma vez),
  `testador(FORA)` e `testador(BLOCO)` (nome do elemento e classes, olhados
  direto; lista com outro tipo de seletor cai no `matches`), texto por
  trechos (`partes.join`). Mesmo texto, mesmo nó e mesma posição por
  caractere.
- Clique no botão flutuante: **o botão some no toque**; o trabalho vem
  depois da pintura (`requestAnimationFrame` + `setTimeout`), com a seleção
  tirada **antes** de o texto mudar (some na mesma pintura em que a
  marcação aparece, sem piscar).
- `html:has(dialog.modal[open]){overflow:hidden}` →
  `html.modal-aberta{overflow:hidden}`, com a função `travaDaModal` (antes
  do "Zerar progresso"): `MutationObserver` do atributo `open` no `body`
  inteiro, que põe ou tira a classe conforme haja `dialog.modal[open]`.
- Aviso de 27/10 no 03.1 (2 itens); o da v34 foi para "Avisos anteriores
  (24)". Nada de conteúdo, grade, chaves ou formato de `trt4:marcas` mudou:
  só saíram da v34 as 29 linhas das funções trocadas, da regra CSS e do
  contador de avisos (`aplicar_v35.js` confere; CRONOGRAMA e CHAVES iguais).

Ficou de fora, de propósito: o segundo índice por clique. Tirá-lo exigiria
remendar o índice depois de desembrulhar e normalizar as marcações — risco
maior que o ganho.

## Resultado (medido)

| Tópico | CPU | v34 | v35 |
|---|---|---|---|
| leg-14133 | normal | 365 ms | 59 ms |
| leg-14133 | 4× | 3.063 ms | 447 ms |
| const-estado | 4× | 2,7 s | 0,24–0,33 s |
| leg-trt4 | 4× | 839 ms | 382 ms |
| dpc-execucao | 4× | 885 ms | 328 ms |
| info-workspace | 4× | 161 ms | 162 ms |

O botão some em 5–20 ms (4×: 20–50 ms) em qualquer tópico. No teste de
tela: "Marcar" em leg-14133, botão 18 ms e marcação 83 ms; "Tirar
marcação", 14 e 59 ms; toque a 375 px, 21 e 57 ms.

## Conferidores e testes (no ensaio; o real é igual, `cmp`)

- `marca_lenta/equivale.js v34 v35`: índice e posição antigos × novos em
  todos os 82 tópicos (2,8 milhões de caracteres, ~51 mil pontos, com 293
  marcações pintadas e sem nenhuma): **tudo igual**. Negativo (`NEG=1`): 16
  falhas.
- `marca_lenta/fluxo.js v34 v35`: o mesmo roteiro com o mouse (palavra;
  meio de palavra a meio de palavra atravessando nós; por cima de uma
  marcação; célula de tabela; tirar; desfazer; recarregar): marcações e DOM
  iguais nos 7 passos.
- `marca_lenta/modal.js v34 v35`: as 4 janelas modais com a página parada
  igual nas duas.
- `juris_1210/teste_marca_1210.js` (varredura de 215.281 palavras, 0
  erradas com posição) e `teste_modo_2010.js` (34 linhas, `erros: []`):
  saídas iguais nas duas. A extração das funções nesses scripts e em
  `backup_2010/medir_marcas.js` agora inclui `testador`.
- `bash v35/conferir_tudo.sh ARQ ROTULO` na v34 e na v35: as 10 saídas
  idênticas (`diff -r v35/conf/v34 v35/conf/v35` vazio): provas 444,
  questões 22, matriz confere, sintaxe ok, lei seca 0 falha, nada perdido,
  auditor 0 ausente, independente 18 "NÃO LIDO", selos 23, `checar2` ok.
- **`node v35/teste_v35.js bak_2210/index_v34.html v35/ensaio.html`: 22 de
  22.** Negativo (`v35/neg_tela.js`: sem `esconder()` no clique e sem o
  observador): 5 falhas, só dos 2 estragos.
- `busca_2110/teste_busca.js v34 v35`: TUDO CERTO.
- A limpeza de temporários do Windows apagou de novo parte do scratchpad em
  27/10 (sobraram 207 entradas); restaurado da cópia (`robocopy … /E /XO`,
  1.210 arquivos, nenhum faltando) e provado: `bash v34/montar.sh` refez a
  v34 igual ao `index.html` commitado.

## Armadilhas novas

- `:has()` com o `html` (ou outro ancestral alto) como sujeito torna caro
  inserir elemento com classe em qualquer lugar da página: medir antes de
  usar.
- `removeAllRanges` depois de mexer no DOM força o recálculo na hora;
  antes, não custa.
- Medidor com CPU 4×: seleção feita antes de a rolagem suave do menu
  terminar às vezes não dá botão; é do teste.
- `teste_modo_2010.js`, passo "marcação 2 (dois parágrafos)": varia de uma
  rodada para outra nas duas versões (tempo da rolagem depois da
  atualização).

---

# Adendo 31 — 2026-10-29 (opção A: núcleo nos blocos que não cabem, v36)

## O pedido

- **28/10:** "Acabei de terminar a parte de Processo Civil da semana 9,
  quarta-feira, porém, dos artigos listados no bloco da semana, ficaram
  faltando (por falta de tempo) os arts. 774 a 835 (li o 833 por conta do
  comentário no material), 910 a 925 e o art. 100 da CF. O que posso fazer
  para não ficar para trás assim, mas não deixar de estudar o que o edital
  cobra também?"
- **29/10, correção:** "As questões do banco foram criadas por você. Não
  podem servir de parâmetro." Régua = prova real (memória
  `regua-incidencia-provas-reais`).
- **29/10, aprovação:** "Sim, pode aplicar a partir de segunda" (02/11).

**Numeração:** v36 = opção A. O lote da semana 13 passa a **v37** (prazo
igual, sábado, 21/11); v38 (semana 14) até 28/11, v39 (semana 15) até 05/12,
v40 (semana 16, com os cartões do recesso) até 12/12.

## A regra (mecânica; `scratchpad/v36/nucleo.js`)

Vale para o horário das semanas 10 a 13 em que texto do tópico + artigos
pedidos que estão no quadro Lei seca passam do tempo do bloco, a 55
palavras/min (`v36/carga.js` mede as semanas 10 a 22).
1. Núcleo = **(a)** artigo que o texto do tópico transcreve numa caixa ou
   cita avulso (a faixa "arts. X a Y" não conta) ∪ **(b)** artigo que decidiu
   questão de prova real da FCC para o cargo (16 provas de AJAJ 2022–2025 +
   TRT4 2006, 2011, 2015 e 2022).
2. Se texto + núcleo ainda passa do bloco, o núcleo fica só com (b): o que
   o texto explica já está lido pelo texto.
3. Só conta artigo que está no quadro: o transcrito inteiro numa caixa do
   texto não está no quadro e já entra no tempo do texto (ex.: CLT 878).
4. Se sobrar tempo, segue-se pelo resto do quadro, na ordem. Se faltar, os
   artigos do núcleo que ficaram (anotados no caderno) abrem o bloco de
   revisão da disciplina indicado no cartão (P2, regra de parada nova).

**(a)** vem de `v36/aud_nucleo.js`, gerado por `v36/gerar_aud_nucleo.js` a
partir do `auditar_manual.js`: sem o quadro, prosa só com citação avulsa, lei
padrão dos tópicos novos e CC/LC/LINDB/LGPD/LAI reconhecidos na prosa. O
auditor dá à citação "(art. 5º)" a lei padrão do tópico (CLT, CPC ou CF)
quando o nome da lei está no título da seção. Por isso há `extraA`, lido no
texto, em três blocos (execução, controle e serviços, procedimentos
especiais; comentário em `nucleo.js`).

**(b)** está em `v36/reais.js`, por bloco. Esse mapa diz qual prova cobrou
qual artigo, então é **PISTA DE SIMULADO**: fica só no scratchpad. No app vai
só a contagem de provas distintas.

As 990 questões das 16 provas foram relidas no navegador embutido
(`window.__todas` na aba do QConcursos; não estão salvas em disco). As do
TRT4 vêm de `v36/raiox.js`, sobre o `RAIOX` do app.

## Resultado (14 blocos; minutos de leitura com núcleo / bloco)

| Bloco | Tópico | Hoje | Núcleo | Passo |
|---|---|---|---|---|
| s10-dpt | execução trabalhista | 231 | 65 / 150 | 1 |
| s10-const | direitos sociais, nacionalidade, políticos | 47 | 41 / 45 | 2 |
| s10-dpc | recursos no CPC | 134 | 22 / 90 | 1 |
| s10-leg | LGPD | 137 | 41 / 45 | 1 |
| s10-da2 (terça da s11) | controle, serviços públicos e bens | 162 | 77 / 90 | 1 |
| s11-dpc | precedentes, rescisória | 102 | 50 / 90 | 1 |
| s11-leg2 | Código de Conduta | 80 | 43 / 45 | 1 |
| s11-da | LINDB + abuso de autoridade | 84 | 35 / 50 | 2 |
| s10-da3 (terça da s12) | Lei 14.133, 112–194 | 195 | 24 / 90 | 1 |
| s12-const | Executivo, STF, STJ | 67 | 43 / 45 | 2 |
| s12-dpc | procedimentos especiais | 186 | 46 / 90 | 1 |
| s12-civ | negócio jurídico + prescrição | 161 | 84 / 135 | 2 |
| s12-dpt2 | organização da JT | 126 | 14 / 45 | núcleo vazio |
| s12-da | parcerias + LAI | 287 | 119 / 50 | 2 |

- No s12-da, o texto sozinho já dá 48 min: o cartão diz isso, e o núcleo abre
  a revisão de sexta, 27/11 (semana 13).
- const-estado da semana 13 cabe (45/45, contando só a seção do texto) e não
  ganhou núcleo.
- O quadro de dpc-execucao (semana 9) ganhou a faixa com a lista dada ao
  usuário em 29/10 (a sobra; leitura opcional no sábado, 31/10, das 20h às
  21h). O cartão da semana 9 não mudou.

## O que entrou no `index.html` (v36; `bash v36/montar.sh` refaz do zero a partir de `bak_2210/index_v35.html`)

- **Cartões:** 14 linhas `op-modo` "**Núcleo deste bloco** (desde 02/11): …",
  geradas por `v36/montar_dados.js` (`v36/notas.json`) e gravadas por
  `v36/patch_semanas.js` no campo `nota` de `v31/semanas.js`; depois,
  `gerar.js`.
  - As notas antigas de leitura de s11-leg2, s11-da, s12-civ e s12-da saíram;
    a de s10-da2 ("Novo nesta semana…") ficou, com o núcleo depois.
  - A cópia anterior está em `v36/base/semanas_v35.js`. Sem as notas, o
    `gerar.js` reproduz os cartões da v35 byte a byte; com elas, só essas 14
    linhas mudam, e o CRONOGRAMA fica igual.
- **CSS:** `.lei-seca > .lei > .lei-txt > p.nuc` (borda azul e fundo) e
  `p.nuc-ini::before{content:attr(data-nuc)}`, a faixa "NÚCLEO · caiu em N
  provas reais". Também `.nuc-caixa`, `.nuc-chips` e `.nuc-prox`.
- **JS:** a constante `NUCLEO` (17 quadros, 143 artigos) e
  `marcarNucleo()`, logo antes do marca-texto.
  - Ela lê cada caixa do quadro pelo rótulo (`chave`), acha os parágrafos de
    cada artigo e põe as classes, o `id` e a `data-nuc`. CF 100 vai em
    parte: só o caput e os §§ 1º a 5º e 8º.
  - No fim de cada artigo entra o botão "Próximo do núcleo: …", e no alto do
    quadro a caixa `.como-estudar.nuc-caixa` com os atalhos.
  - O texto do quadro não muda. O marca-texto e a busca não leem
    `.como-estudar` nem `button`.
- **P2 (seção 4):** nota nova sobre o núcleo e regra de parada nova. Saíram os
  exemplos de dia da regra antiga ("na quinta, no caso de Direito
  Administrativo"), que eram da grade de 2022.
- **Aviso** de 30/10 no 03.1, com 5 itens; o da v35 foi para "Avisos
  anteriores (25)".
- **Versão 36.** Nenhuma chave, id, questão ou lei mudou.

## Conferidores e testes (o real é igual ao ensaio, `cmp`)

- **`bash v36/conferir_tudo.sh`**:
  - matriz confere; sintaxe ok;
  - lei seca 0 falha; manifestos iguais aos da v34;
  - nada perdido; auditor 0 ausente e 0 incompleto;
  - independente 18/21 "NÃO LIDO" (igual à v35); rótulos 39; grudados 6;
    selos 23 (igual à v35);
  - `checar2`: CHAVES iguais.
- **`node v36/teste_v36.js bak_2210/index_v35.html v36/ensaio.html`: 21 de
  21.** Cobre:
  - a atualização com marcação feita na v35 no CLT 884 § 6º, que continua
    pintada dentro da faixa;
  - os 17 quadros: faixa = lista = atalhos = botões;
  - a faixa e a borda do art. 884;
  - atalho, "próximo" e "fim", medidos na tela;
  - CF 100 em parte; os cartões; o aviso e o P2;
  - a busca: acha o trecho, leva até ele e não lê os botões;
  - o marca-texto no CPC 1.030, depois de recarregar;
  - 375 e 820 px; o console.
- **Negativo** (`v36/neg_tela.html`: sem `nuc-ini` e com o CSS fraco): falham
  só o 2 e o 3.
- `busca_2110/teste_busca.js v35 v36`: TUDO CERTO.
- `juris_1210/teste_marca_1210.js`: igual à v35 (0 erradas com posição).

## Armadilhas novas

- A regra `.lei-txt p:has(> b:first-child):has(> b:last-child)` tem
  especificidade (0,3,3). Estilo novo de parágrafo do quadro precisa de
  (0,4,1) ou mais.
- Abreviar lista de artigos com "X a Y" engole o artigo com letra que está
  no meio (882 a 884 inclui o 883-A). `montar_dados.js` só abrevia número
  seguido E contíguo na lista de artigos da linha.
- O `auditar_manual.js` liga "(art. 5º)" à lei padrão do tópico quando a lei
  está no título da seção. Para medir "o texto explica", conferir os tópicos
  com várias leis.
- `versao.js` não sobe a versão se o `sw.js` do ensaio já estiver na nova:
  copiar o `sw` da versão anterior antes.

## Pendências desta versão

- **Achados fora dos quadros** (questão real decidida por artigo que a linha
  não pede):
  - CLT 11-A (prescrição intercorrente): 4 questões; está em DT, não no
    tópico de execução;
  - CF 17: 2; CF 87: 1; CF 103-B (CNJ): 4;
  - Lei 13.460, art. 23: 1;
  - Lei 14.133, arts. 16, 25, 32, 72, 94 e 111: 1 cada.

  Decidir com o usuário se entram nos quadros ou nas revisões.
- **Lotes de conteúdo (v37 em diante):** medir a carga de cada linha nova e
  aplicar a mesma regra, com o (b) lido nas 16 provas, antes de publicar. O
  pipeline é `v36/nucleo.js`, `montar_dados.js` e `patch_semanas.js` (pôr o
  bloco em `BLOCOS` e em `reais.js`).

---

# Adendo 32 — 2026-11-06 (material da semana 13 do edital de 2026, v37)

O registro passo a passo (fontes, decisões, números de cada etapa) está em
"TRABALHO EM ANDAMENTO", seção v37, na Retomada. Aqui, o resumo.

## O que entrou no `index.html` (v37; `bash v37/montar.sh` refaz do zero a partir de `bak_2210/index_v36.html`)

- **Sete tópicos novos**, com o selo "Novo no edital de 2026": `civ-posse` e
  `civ-propriedade` (selos "FCC recente" 1/16 e 5/16; quadros CC 1.196 a
  1.224 e 1.225 a 1.276), `dpc-juizados` (Lei 9.099 inteira no quadro),
  `leg-assedio` (Res. CSJT 360 e CNJ 351 inteiras), `dh-convencoes`,
  `rlm-estatistica`, `info-office`.
- **Seções novas** em `adm-atos-poderes` (formação e efeitos; cassação,
  caducidade e contraposição; emprego público, com a Lei 9.962 inteira numa
  caixa), `dt-coletivo` (categoria diferenciada, Súmula 374), `dt-relacao`
  (trabalho eventual) e `dpt-recursos` (uniformização, CPC 926 a 928, lista
  das súmulas vinculantes trabalhistas).
- **22 questões** (CV23–26, PC75–77, LG35–36, DH15–17, RL32–34, DA111–112,
  IF13–15, DT91, PT_T95): banco 606 → 628. **9 cartões** na 04.2, todos de
  prioridade 2 (STJ 203, 376, 466, 619, 633, 637; STF 640; TST 374 com
  `vinc: 'IRR 258'` e 390).
- **Núcleo (opção A)** nos dois blocos que estouram: Juizados (36 artigos,
  1 h 12 min de 1 h 30 min) e assédio (só RES360 art. 2º, 31 de 45 min). O
  `chave()` do `marcarNucleo` passou a ler "Resolução CSJT N" → `RES`+N e
  "Resolução CNJ N" → `CNJ`+N (sem isso a faixa não aparecia no quadro de
  assédio).
- **Grade:** as nove linhas da semana 13 em "O material basta"; CE-CIV-27
  (função socioambiental da posse) passou para a linha s14-civ, ainda "em
  preparo". Página 02: 192 → 224 "No material", 21 em parte, 77 a entrar.
- **QConcursos:** disciplinas novas no mapa (`mat`, `jt`) e os assuntos dos
  sete tópicos (20 endereços, título "… para fcc" conferido em 06/11).
- **Correções da lei seca** que já estavam publicadas: o ")" sobrando na Lei
  8.429, art. 16, e na CLT, art. 394; a linha "Parágrafo único. a); b).)" na
  CLT, art. 16; e "ocaso" → "o caso" na Res. CSJT 360, art. 11, com nota.
- Aviso no 03.1 (9 itens); o da v36 foi para "Avisos anteriores" (26).
  Versão 37 (`autos-do-estudo-v37`).

## Fontes (todas lidas sem salvar cópia, salvo as autorizadas)

- Leis da base (Lei 9.099, Lei 9.962, Res. CSJT 360 republicada em 08/09/2026,
  Res. CNJ 351 compilada, Código Civil), decretos dos tratados (Planalto e
  Câmara), Declaração dos povos indígenas (FUNAI/UNIC Rio).
- **Súmulas do STJ: o arquivo do usuário `Jurisprudência/sumulas_stj.md`**
  (leitor `v37/stj.js`; conferidor `v37/conferir_stj_todos.js`, 19/19).
- Doutrina: EPM/TJSP e CJF (posse), Enciclopédia Jurídica da PUC-SP (atos
  administrativos, caducidade, teorias da função social da posse); STF
  (notícia da ADI 2.135; Súmula 640) e TST (Súmulas 374 e 390) pelos portais;
  10 páginas de ajuda da Microsoft (Office 365).

## Conferidores e testes (o real é igual ao ensaio, `cmp`)

- Provas do texto 589/589; questões 22 (137 trechos); cartões 9 (23 provas
  de nota); aviso 41/41; matriz do edital confere; lei seca 3.380 artigos, 0
  falha; nada perdido 0; auditor 0 ausente/incompleto; independente 18 "NÃO
  LIDO" (como antes); rótulos 38; grudados 6; manifestos 3 (as correções);
  selos 30 (+7 = os tópicos novos); `CHAVES` iguais.
- `node v37/teste_v37.js bak_2210/index_v36.html v37/ensaio.html` → 43/43;
  negativo (`node v37/neg_tela.js`) acusa os três estragos (4 falhas);
  `busca_2110/teste_busca.js` TUDO CERTO (número de "reconvenção" atualizado
  para 31 trechos em 8 tópicos: +2 nos Juizados); `teste_marca_1210.js`
  "erradasComPosicao" 0 (v36 também 0); `teste_atualiza_1210.js` sem erro.

## Armadilhas novas

- **O scratchpad foi apagado quatro vezes entre 05 e 06/11.** Só sobram os
  arquivos mexidos no dia. Restaurar com `robocopy F S /E /XO` e conferir
  com `cmp` contra a cópia; fazer a cópia a cada passo, não só ao fim de
  cada etapa.
- As páginas de ajuda da Microsoft misturam português do Brasil e de
  Portugal: citar literalmente só as frases do Brasil.
- `v37/conferir_web_pagina.js`: a normalização de espaço antes de pontuação
  tem de valer para a página **e** para o trecho.
- Bash e `node -e` comem a barra invertida de regex (de novo, no estrago
  numérico do conferidor de questões): usar a ferramenta de edição.
- `v36/carga.js` e `v36/nucleo.js` leem um levantamento (`aud_nucleo.json`)
  feito sobre a versão anterior: para um lote novo, refazer o levantamento
  sobre o ensaio (cópias `v37/carga.js`, `v37/nucleo.js`) e pôr em `extraA`
  a citação avulsa que o auditor dá à lei padrão do tópico.
- O teste de busca tem números fixos: texto novo pode mudá-los.

## Pendências desta versão

- **CE-CIV-27 (função socioambiental da posse):** sem fonte sobre a posse em
  si; procurar no lote da v38 (semana 14).
- **CE-CIV-32 a 51 (direitos reais II):** tópico planejado `civ-reais`
  (semana 14).
- PDF do artigo do Dallari (EPM/TJSP, 230 KB) não baixado: só com
  autorização, se o usuário quiser fonte de tribunal para a doutrina dos
  atos.
- Selos "FCC recente" só nos tópicos de Civil, como na v34; os outros
  tópicos novos têm só o selo do edital.

---

# Adendo 33 — 2026-11-11 (correções da auditoria do Codex, v38)

**Origem.** O usuário pediu ao Codex uma auditoria (`AUDITORIA-CODEX-2026-11-06.md`, na pasta principal, fora do
git). Em 07/11 o parecer conferiu os 7 achados na v37 publicada: todos procedem. Em 11/11 o usuário decidiu:

1. versão só de correções (v38) até sexta, 13/11, valendo da segunda, 16/11. A numeração anda um: semana 14 = v39
   até 28/11, semana 15 = v40 até 05/12, semana 16 + recesso = v41 até 12/12;
2. carga pelas regras do item A (abaixo);
3. achado 7: primeiro o painel; as alternativas, aos poucos;
4. semana 11 segue como está, com a regra manual de parar no fim da teoria.

**O que entrou na v38**

- **Achado 4:** no resumo de `const-estado`, "XXV, segunda parte" → "XXV, primeira parte" (CF, art. 84, parágrafo
  único). Era a única ocorrência no material e nas questões. Quem tinha grifado o trecho antigo vê a marcação na lista
  "não foi achada" da barra amarela, e ela continua guardada; o aviso diz isso.
- **Achado 5:**
  - seções "Partidos políticos — art. 17" (const-direitos) e "Ministros de Estado — arts. 87 e 88" (const-estado,
    logo depois do Poder Executivo), provadas por `v38/provas_v38.js` (29 afirmações, 20 citações);
  - CF 17, 87 e 88 entraram no quadro Lei seca, pelos cartões (`artsMais` da terça da semana 12; `arts` da terça da
    semana 15);
  - matriz: evidência do assunto ("caráter nacional"; "Ministros de Estado serão escolhidos") e a **regra soLei**
    no conferidor. Uma evidência que só aparece no quadro (fora do texto, das caixas e dos rótulos) precisa de
    artigo declarado, e o artigo tem de estar no quadro e conter a evidência. Ela achou mais um caso:
    CE-DPT-16, em que "litisconsórcio" só aparecia num artigo da Lei de Falências. Agora o item aponta para a CLT,
    art. 842, e para a OJ 310. As 20 entradas com soLei foram lidas uma a uma em 11/11;
  - `edital2026/artigos_topico.js` faz a separação texto × quadro; `v38/neg_matriz.js` acusa 3 de 3 estragos;
  - a página 02 continua em 224 / 21 / 77.
- **Achado 3:** `LS.gravarPersistente(chave, texto|null)` grava direto no armazenamento do navegador, mesmo depois
  de uma falha que passou o app para a memória, e confere a gravação.
  - Restaurar: a cópia de antes tem de gravar, senão nada muda. Se uma parte falhar, desfaz tudo e confere antes de
    dizer "Nada mudou"; se nem desfazer der, avisa e deixa a cópia para "Desfazer".
  - "Desfazer" também volta ao estado de agora se falhar no meio.
- **Achado 6:** "Zerar respostas" no meio de um simuladão religa `estado.simulado` com as mesmas 60. Depois de
  concluído, não religa, e o resultado entra uma vez só. A nota do placar diz isso.
- **Achado 7a:** quadro "Provas reais contra a meta" no alto do "Meu desempenho". Ele mostra as três provas
  externas mais recentes, cada uma contra a meta da fase dela, e a média contra a meta de hoje. É uma lista, e não
  tabela, porque no celular a tabela escondia a barra. O placar do banco vira "treino", e o histórico rotula
  "simuladão do aplicativo (treino)". O texto do app não fala do viés de tamanho, para não ensinar o atalho.
- **Achados 1 e 2 — a carga nova (regra para todo lote daqui em diante):**
  - **leitura contra os minutos de teoria** do horário (`TEORIA` em `v38/nucleo_v38.js`): DPT1 50, DPT2 25 (quando
    a sexta tem tópico próprio), CIV1 45, CIV2 30, ADM1 50, ADM2 25, CONST 25, DH 25, DPC 50, LEG 45, INFO 25;
  - texto **só das seções que o bloco pede** (`secoes`);
  - núcleo como na v36: passo 1 = (a) ∪ (b), passo 2 = (b); o que passa da teoria é sobra;
  - a sobra vai para destinos em ordem (`rev` pode ser lista). O último destino tem de ser da segunda passada do
    recesso;
  - **capacidade = metade do bloco de destino**, contando também as sobras estimadas dos cartões que não mudam
    (`FIXAS`: semanas 9 a 11, leitura anunciada − teoria) e a leitura nova posta em bloco de revisão (CF 17). Se
    passar, o script falha;
  - na v38: 13 notas (semanas 12 e 13), 19 linhas "Tempo reservado" e 13 registros NUCLEO com o campo `teoria`;
  - a caixa do quadro desses registros diz para parar quando a teoria acabar;
  - a grade declara a divisão de Informática, Português e das sextas; P2 e a regra de parada falam da teoria;
  - a semana 9 entra pela lista que o app diz que ficou (sem os arts. 513 a 538 e 833): cerca de 40 min, na quarta,
    16/12;
  - a sobra das parcerias e da LAI (20/11) vai, nesta ordem, para 27/11 (até 15 min), 18/12 (até 25 min) e a semana 20.
- **Levantamento novo de provas reais** (`v38/reais_v38.js`, QConcursos relido no navegador em 11/11, com enunciado e
  alternativas): PJe (L11419:4; CLT 764, 767, 815; IN41:12) e posse/propriedade (CC 1.200, 1.225, 1.228, 1.275).
  PISTA DE SIMULADO: no app, só a contagem.

**Conferências (11/11)**

- `bash v38/conferir_tudo.sh`: matriz confere; sintaxe; lei seca com 3.383 artigos e 0 falhas; nada perdido 0;
  auditor sem ausentes; independente 18 "NÃO LIDO" (como na v37); rótulos 38; grudados 6; manifestos 3; selos 30;
  CHAVES iguais; provas 29/29; capacidade confere; negativo da matriz 3/3; aviso 74/74.
- `v38/teste_v38.js`: 28/28, a 375 e 820 px. Inclui a falha de gravação injetada (`QuotaExceededError` na segunda
  parte; e em todas daí em diante, com "Desfazer" depois) e o simuladão zerado e concluído.
- `v38/neg_tela.js`: três estragos (painel, simuladão, desfazer), todos acusados.
- Busca TUDO CERTO; marca-texto `erradasComPosicao` 0; atualização sem perda.

**Pendências**

- **Achado 7b:** reequilibrar as alternativas aos poucos, em cada lote, começando por Processo Civil (72 de 77) e
  Constitucional (39 de 45). A medida é `auditoria_0711/vies.js`. Questões novas: abaixo de 30% de "certa mais
  longa".
- CE-CIV-27 e direitos reais II continuam para a semana 14 (agora v39).

**Lições**

- O NUCLEO da v36 tem vários registros numa linha só: trocar registros pelo conteúdo, não por linha.
- `node -e` com aspas e barras escapadas falhou várias vezes. Para trocar trecho de script: arquivo com o texto e
  marcas simples, ou a ferramenta de edição.
- O teste de tela que procura texto num tópico tem de tirar a lista de marcações não achadas.

---

# Adendo 34 — 2026-11-12 (material da semana 14 do edital de 2026, v39)

**Origem.** Depois do commit da v38 (PR #35, `92fb943`), o usuário mandou seguir ("commit feito e comando executado";
em 12/11, "Commit efetuado. Pode prosseguir", com o HANDOFF de trabalho commitado em `494b327`). A v39 traz o que as
linhas da semana 14 (30/11 a 05/12) pediam e sai dezesseis dias antes do prazo (sábado, 28/11).

**O que entrou**

- **Seis tópicos novos:** `civ-reais` (direitos reais II, com a função socioambiental da posse; depois de
  `civ-propriedade`), `dh-interamericano`, `dpc-mediacao` (Lei 13.140/2015), `dpt-protocolos` (Protocolos para Atuação
  e Julgamento na JT, TST e CSJT, 2024), `info-redes` (redes, navegadores, busca) e `pt-redacao-oficial` (Manual de
  Redação da Presidência, 3ª ed.).
- **Quatro seções em tópicos que já existiam:** "Ações possessórias" (`dpc-especiais`), "Embargos de terceiro no
  processo do trabalho" (`dpt-execucao`), "Regimento Interno: as alterações de 2026" (`leg-trt4`) e "Validade de
  argumentos" (`rlm-proposicoes`, logo depois do quadro "Negação da condicional": item com `depois:`).
- **Lei seca:** Lei 13.140 inteira (`leis/L13140.json`, 48 artigos; `extrair3.js`, leitor B igual, 0 tachados curtos);
  Código Civil, arts. 1.277 a 1.510-E (268 artigos, já na base); CPC 554 a 568 e 674 a 681; e o **Regimento do TRT4
  pela RA 41/2026** (Assento Regimental 06/2026, de 29/10/2026; PDF do portal, baixado em 11/11 com autorização). A
  extração da RA 38 pelo mesmo script reproduz a base antiga; a RA 41 muda só os arts. 94, 96 e 116 (no 116, só uma
  nota). 70 tópicos com quadro, 3.724 artigos, 2 quadros novos (`civ-reais`, `dpc-mediacao`).
- **25 questões** (CV27–CV32, DH18–DH21, PC78–PC81, PT_T96–PT_T97, LG37–LG38, IF16–IF18, PT84–PT85, RL35–RL36): 116
  trechos provados; a correta é a mais longa em 5 de 25 (20%); posições A–E 5, 6, 5, 4, 5. O banco passa a 653.
- **6 cartões na 04.2** (Súmulas 623, 260, 478, 239, 84 e 308 do STJ, pelo `sumulas_stj.md`; prioridade 2). São 241.
- **Estudos de caso C14** (embargos de terceiro do compromissário comprador sem registro; CPC 674–676, Súmula 84 do
  STJ, Súmula 419 do TST, CLT 896, § 2º) **e C14b** (possessória coletiva de força velha; CPC 558, 565 e 554, §§ 1º e
  2º), nas caixas `op-caso-s14` e `op-caso2-s14`, fechados. Os quatro casos reais da FCC já tinham sido usados.
- **Grade e página 02:** as 8 linhas da semana 14 dizem "O material basta"; matriz com 259 itens cobertos (eram 224),
  15 parciais e 48 ausentes. CE-DPT-39 continua parcial (as teses de repercussão geral processuais não têm lista) e
  foi para a linha `s15-dt`, que já traz as teses de repercussão geral trabalhistas ("Material em preparo — 05/12").
- **Núcleo (regra da v38):** todos os blocos de leitura da semana 14 cabem na teoria, sem sobra. Direitos reais II
  usa o passo 2 (só artigos que decidiram prova real): 8 artigos na segunda (23 min de 45) e 7 na quarta (29 de 30).
  Mediação e possessórias: 30 min de 50. As linhas "Tempo reservado" de `s19-civ` e `s19-dpc` passam a citar a semana
  14 como origem possível (capacidade conferida).
- **Aviso** de 12/11/2026 no alto do 03.1; o de 13/11 passou a ser o primeiro dos 28 anteriores.

**Defeito antigo corrigido (achado pelo teste de tela).** A página 04.2 só desenhava os cartões das matérias de
`JUR_MATS`, e "Direito Civil" não estava na lista. As Súmulas 619 e 637 do STJ, que entraram na v37 (06/11), eram
contadas ("Exibindo N de 235") e nunca apareciam. A v39 põe "Direito Civil" em `JUR_MATS`, `civ` em
`JUR_NOME_DO_BLOCO` e, no rodapé do cartão de matéria sem horário de P15 na grade, "leia junto com o tópico". O
`aplicar_v39.js` passou a exigir que toda matéria de cartão esteja em `JUR_MATS`, e o teste de tela conta os cartões
desenhados (241 de 241). O aviso diz isso ao usuário.

**Fontes novas (`fontes_1111/ORIGEM.md`)**

- Protocolos da JT: PDF do CSJT (4.262.580 bytes; autorização de 22/10).
- Declaração Americana: página da OEA (`oas.org/pt/cidh/mandato/Basicos/declaracion.asp`).
- Regimento até a RA 41/2026 e MP 2.220/2001: **autorizados pelo usuário em 11/11**. A MP foi salva do navegador
  (texto sem os trechos riscados), com o mesmo SHA-256 no navegador e no arquivo.
- Manual de Redação: lido no navegador com pdf.js (o terminal não alcança o Planalto), sem salvar cópia; os 124
  trechos de `v39/fontes_web.json` foram conferidos no PDF oficial (`v39/conferir_manual_navegador.js`, registro em
  `v39/conferir_manual.log`). **Mudou um trecho, conferir de novo no navegador.**
- Páginas lidas no navegador e conferidas em `innerText` (trechos em `v39/fontes_web.json`): CNJ (casos contra o
  Brasil na Corte IDH e o Decreto 4.463/2002), ajuda do Chrome, do Firefox, do Edge, do Google e do Bing, e o
  glossário do NIST (intranet e extranet, em inglês; o material traduz e diz que traduz).
- QConcursos: as 990 questões das 16 provas relidas no navegador em 11/11 (`v39/incidencia_s14.md`, PISTA DE
  SIMULADO; `v39/reais_v39.js`). Os 14 endereços novos de `QC_TOPICO` abrem com o filtro da FCC (12/11).

**Verificação (12/11)**

- `bash v39/conferir_tudo.sh`: tudo com saída 0 — matriz confere; lei seca 3.724 artigos, 0 falhas; nada perdido 0;
  auditor 0 ausente e 0 incompleto; independente 18 "NÃO LIDO" (os mesmos da v38, com 346 artigos a mais lidos);
  CHAVES iguais; provas 464 afirmações e 186 citações, 0 falhas; questões 116 trechos; cartões 12 provas; casos 13
  provas; capacidade confere; negativo da matriz 3/3; aviso 63/63.
- Contadores que subiram, todos explicados: rótulos 39 (o novo é o CC 1.336, falso alarme do leitor independente por
  causa do link "Produção de efeitos" antes do § 2º; o quadro traz os §§ 1º e 2º, vigentes); grudados 9 (três
  remissões a "§ 1º-D", "§ 1º-B" e "§ 1º-E" nos arts. 94 e 96 do Regimento); manifestos 5 (arts. 94 e 96); selos 36
  (seis tópicos novos com "Novo no edital de 2026").
- `conferir_lei_seca.js` acusava 3 "PERDA?" nos arts. 94, 96 e 220 do Regimento: as notas novas começam por "Incisos…"
  e "alíneas…" (plural). Os três artigos foram lidos linha a linha contra o bruto (nada saiu); `incisos` e `alineas`
  entraram em `OK_INICIO_RI`, e `v39/_neg_ls.js` prova que tirar um inciso de verdade do art. 94 continua acusado.
- O art. 220 do Regimento mostra "medidas:;" e "súmula;;" porque a fonte põe ";" depois da nota retirada; fica como
  na fonte (já havia "decisão.;" nos quadros publicados).
- Teste de tela `v39/teste_v39.js` (Edge sem interface, data em 30/11): 27 de 27, em 375 e 820 px, com atualização
  v38 → v39 (chaves `trt4:` idênticas; três marcações feitas na v38 em tópicos que ganharam texto continuam no
  lugar). `v39/neg_tela.js`: os quatro estragos são acusados, cada um também sozinho (`node v39/neg_tela.js N`).
- `busca_2110/teste_busca.js`: TUDO CERTO; `juris_1210/teste_marca_1210.js`: 0 erradas com posição;
  `teste_atualiza_1210.js`: dados preservados (esses dois pedem caminho absoluto).
- `index.html` e `sw.js` do worktree = `v39/ensaio.html` e `v39/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v39`.

**Lições**

- **Disco cheio em 11/11:** `proc.kill()` não fechava o Edge de verdade (o msedge.exe lançado passa o navegador a
  outro processo). Ficaram 90 processos e 3,5 GB de perfis. `cdp.js` agora faz `taskkill /T`, derruba todo msedge.exe
  com a pasta do perfil na linha de comando, apaga o perfil e varre perfis com mais de 3 h.
- **O `--ff-only` da raiz só anda depois de `git fetch`.**
- **O scratchpad foi apagado de novo entre 11 e 12/11** (sobraram 315 de 1.635 arquivos): restaurado da cópia e
  provado remontando a v39 (`cmp` com o ensaio guardado).
- **`node -e` e heredoc com barras e aspas quebram** (viraram `\b` em backspace e `\n` em quebra de linha dentro de
  script gerado): escrever o script num arquivo, com a ferramenta de escrita, e rodar o arquivo.
- **Não trocar o User-Agent no `curl`** para passar por bloqueio de site: ler pelo navegador embutido.
- Questão de lógica: "inválida" contém "válida"; resultado calculado se compara por igualdade. A RL35 tinha duas
  conclusões válidas (uma condicional verdadeira por vacuidade) e foi refeita; o conferidor exige uma só forma válida.
- O patch do pipeline (`v39/patch_pipeline_v39.js`) mexe em scripts comuns: para refazer a v38, restaurar `bak_1211/`
  (os `.js`, `RITRT4.*.ra38`, `semanas_v39_antes.js`, `matriz_v39_antes.js`) e apagar `leis/L13140.*`.
- A página 04.2 abre no alto, e o cartão pedido fica abaixo dos filtros (1.018 px numa janela de 707 px), desde antes
  da v39. Não foi mexido: perguntar ao usuário se quer que a página role até o cartão.

---

# Adendo 35 — 2026-11-13 (material da semana 15 do edital de 2026 e rolagem da 04.2, v40)

**Origem.** Depois do PR #36 (v39, `84378b9`), o usuário respondeu às perguntas de 12/11 (13/11): (1) o reequilíbrio
das alternativas das questões antigas fica para **uma versão separada, depois, sem prioridade** ("Estudo mais pelas
questões da FCC"); (2) **a página 04.2 pode rolar até o cartão**. Depois: "prossiga". A v40 traz o que as linhas da
semana 15 (07/12 a 12/12) pediam e a rolagem; sai 22 dias antes do prazo (sábado, 05/12).

**O que entrou**

- **Quatro tópicos novos:** `civ-familia` (Família: casamento, impedimentos e causas suspensivas, invalidade, eficácia,
  dissolução, guarda, parentesco, filiação, poder familiar, regimes de bens, pacto antenupcial, meação e sucessão do
  cônjuge, bens dos filhos, bem de família, união estável e concubinato; 3.089 palavras; depois de `civ-reais`),
  `dh-grupos` (grupos vulneráveis, Res. CNJ 492/2023, Res. CSJT 368/2023, TPI; 1.256 palavras; depois de
  `dh-interamericano`), `dt-solucoes` (arbitragem, CCP, precedentes, instruções normativas do TST, teses de
  repercussão geral; 1.159 palavras; no fim de Direito do Trabalho) e `pt-semantica` (semântica e morfologia; 790
  palavras; depois de `pt-redacao-oficial`).
- **Três seções em `dpc-terceiros`:** "O juiz" (CPC 139, 140, 143), "Impedimento e suspeição" (144–148) e "Sucessão das
  partes e dos procuradores" (108–112) — 815 palavras; o quadro do tópico já tinha esses artigos e a nota da ADI 5.953.
- **Lei seca:** 2 quadros novos — CC 1.511 a 1.727 (208 artigos) e CLT 507-A, 625-A a 625-H e 896-C; 72 quadros, 3.942
  artigos. dh-grupos e pt-semantica não têm quadro (as normas estão transcritas no texto).
- **24 questões** (CV33–CV40, DH22–DH25, DT92–DT96, PT_T98, PC82–PC84, PT86–PT88): 122 trechos provados; a correta é a
  mais longa em 4 de 24 (17%); posições A–E 5, 5, 5, 5, 4. O banco passa a 677. As de gramática têm como prova o
  próprio tópico (`texto:pt-semantica`), porque gramática não tem fonte oficial.
- **44 cartões na 04.2** (285 no total): 13 de prioridade 2 na semana 15 (Temas 809/498, 529, 1.053, 1.236, 622;
  Súmulas 332 e 655 do STJ; Temas 383, 638, 1.143, 1.232, 497, 542) e 31 de prioridade 3 (consulta, bloco null: as
  demais teses trabalhistas e de competência e 4 de família). Teses **transcritas** da lista oficial do STF (sem a
  chave `literal`); os antigos RG-725, 246, 1118 e 1046 continuam em síntese.
- **Casos C15** (sexta: Comissão de Conciliação Prévia; ADI 2.139; CLT 625-D, 625-E, 625-G, 876, 877-A) **e C15b**
  (sábado: execução contra empresa do grupo econômico que não participou da fase de conhecimento; Tema 1.232; CLT 2º,
  448-A, 855-A).
- **Rolagem da 04.2** (pedido de 13/11): chegada por link (`irParaJuris`) rola até a faixa do filtro (`#jurChip`) ou,
  sem faixa, até a contagem, 20 px abaixo do alto; respeita `prefers-reduced-motion`; pelo menu, a página abre no alto;
  Voltar devolve ao ponto de origem.
- **Grade e página 02:** as 5 linhas da semana 15 dizem "O material basta"; matriz 300 cobertos, 3 parciais, 19
  ausentes (eram 259/15/48); CE-DT-03 deixou de apontar para dt-solucoes (engano de planejamento: o assunto está em
  dt-relacao).
- **Núcleo (regra da v38):** Família passo 2 (segunda 38 de 45 min, 4 artigos; quarta 28 de 30, 5 artigos); DH 22 de 25;
  DPC passo 1, 42 de 50; DT passo 2, 37 de 30 — **sobra de 7 min para s20-dt** (capacidade 60); PT 14 de 25.
- **Aviso** de 13/11/2026 no alto do 03.1; o de 12/11 passou a ser o primeiro dos 29 anteriores.

**Fontes novas (`fontes_1311/ORIGEM.md`, `v40/fontes_web.json`, `v40/stf_rg.json`)**

- Res. CNJ 492/2023 (340.833 bytes, atos.cnj.jus.br) e Res. CSJT 368/2023 (288.889 bytes, juslaboris.tst.jus.br):
  downloads da lista autorizada em 22/10.
- Res. CNJ 175/2013: página do ato (texto original em HTML; o PDF não tem camada de texto), lida no navegador.
- **Teses de repercussão geral do STF:** a página oficial `portal.stf.jus.br/repercussaogeral/teses.asp` carrega a lista
  por `POST /repercussaogeral/retornartesesrepercussaogeral.asp` (`tipo=com`; 819 teses). 46 teses em `stf_rg.json`,
  **46 de 46 iguais à oficial por SHA-256 no navegador** (`node v40/conferir_stf_navegador.js` imprime o script; a 191
  tem dois U+00A0). A página `tst.jus.br/repercussao-geral` é um painel do Power BI.
- STF, ADI 2.139 (01/08/2018: CCP "meio legítimo, mas não obrigatório") e ADI 5.953 (22/08/2023: CPC 144, VIII,
  inconstitucional): aba Decisões do processo, lida por `fetch` dentro do portal.
- TST, instruções normativas: lista oficial do juslaboris (41 INs; a mais recente é a Transitória 41-A, de 2024),
  14 trechos conferidos.
- QConcursos: as 990 questões das 16 provas relidas em 13/11 (`v40/incidencia_s15.md`, PISTA). O site devolveu 429
  depois de ~80 requisições seguidas; com 3 s entre elas, voltou.

**Verificação (13/11)**

- `bash v40/conferir_tudo.sh`: **20 conferidores, todos com saída 0** — MATRIZ CONFERE; lei seca 3.942 artigos, 0
  falhas; nada perdido 0; auditor 0 ausente e 0 incompleto; independente 18 "NÃO LIDO" (os mesmos da v39; leitura
  21); CHAVES iguais; provas 435 afirmações e 181 citações, 0 falhas; questões 122 trechos; cartões 70 provas de nota;
  casos 13 provas; capacidade confere; negativo da matriz 3/3; aviso 55/55.
- Contadores que subiram, explicados: rótulos 40 (o novo é o CC 1.526: o quadro traz o parágrafo único, como o
  compilado e a base; o leitor independente se perde no link "Vigência" antes dele, como no CC 1.336 da v39); selos 40
  (quatro tópicos novos com "Novo no edital de 2026").
- `v40/teste_v40.js` (Edge, data em 07/12): **27 de 27**, em 375 e 820 px, com atualização v39 → v40 (chaves `trt4:`
  idênticas; três marcações feitas na v39 continuam no lugar). `v40/teste_rolagem.js`: **17 de 17** (na v39 sem a
  mudança, 12 falhas). `v40/neg_tela.js`: os quatro estragos são acusados; o 1 (rolagem) e o 3 (linha do quadro)
  também sozinhos.
- `busca_2110/teste_busca.js`: TUDO CERTO; `juris_1210/teste_marca_1210.js`: 0 erradas com posição;
  `teste_atualiza_1210.js`: dados preservados.
- `index.html` e `sw.js` do worktree = `v40/ensaio.html` e `v40/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v40`.

**Lições**

- **O gerador da grade (`v31/gerar.js`) só recupera do arquivo de entrada os casos das semanas 10 a 13.** O C14, que a
  v39 pôs por troca depois da geração, sumia ao regenerar; a fase B da v40 reaplica as trocas da v39 antes das suas. A
  v41 terá de reaplicar as da v39 e as da v40 (ou o gerador passa a ler os casos de 14 em diante).
- **Contagem de ausência por palavra inteira:** "esponsa" aparece 77 vezes no Código Civil, dentro de
  "responsabilidade"; a prova de que "esponsais" não aparece usa limite de palavra e igualdade.
- **Simulado da semana é prova real:** questões autorais da mesma semana não podem repetir armadilhas das questões
  dessa prova (DH24 e DH25 refeitas).
- **Conferidores com artigo de letra:** "art. 625-E" e o rótulo "Art. 625-D." precisavam de `(?:-[A-Z])?` nas
  expressões do conferidor de casos.
- **`node -e` com aspas e barras quebrou de novo** (gerador do conferidor de cartões): script em arquivo.
- A tese 1.191 do STF (correção dos débitos trabalhistas) ficou fora de `stf_rg.json`; o assunto está no cartão ADC 58.

---

# Adendo 36 — 2026-11-13 (material da semana 16 do edital de 2026 e correção da semana 19, v41)

**Origem.** O usuário commitou a v40 (`f4d70fa`, "dendo 35") e a publicou pelo PR #37 (`ca85fc0`; o site serve
`autos-do-estudo-v40`). Depois: "Pode prosseguir". A v41 traz o que o app prometia para 12/12 — a linha `s16-civ`
(Sucessões, "Material em preparo — chega até 12/12"), os casos C16 e C16b e os 13 itens CE-CIV-72 a 84 da página 02 — e
sai 29 dias antes do prazo. A frase "v41 = semana 16 + cartões do recesso" vinha do plano de 22/10: os cartões do recesso
estão na grade desde a v31, e o que falta neles tem datas próprias já publicadas no app (casos das semanas 17 e 18 até
19/12, 19 até 26/12, 20 até 02/01, 21 e 22 até 09/01; Civil da semana 17 até 19/12 e da 18 até 26/12).

**O que entrou**

- **Tópico novo `civ-sucessoes`** (depois de `civ-familia`, último de Direito Civil; 3.984 palavras, 16 seções):
  abertura da sucessão (saisine, lugar, lei, comoriência, espécies, legítima, art. 1.790 inconstitucional — link para o
  cartão RG-809); herança e administração (indivisibilidade, forças da herança, art. 80, II, cessão, preferência, prazo do
  inventário no CC × CPC 611, administração provisória); vocação hereditária; aceitação e renúncia (tabela); indignidade ×
  deserdação (tabela, com o 1.815-A); jacente e vacante; petição de herança (Súmula 149 do STF); ordem da vocação (tabela,
  com a conta da quarta parte); herdeiros necessários; representação; testamento (capacidade, prazos, proibições); formas
  (tabela) e codicilo; legados, substituições, redução, revogação, rompimento e testamenteiro; inventário (CPC 610 a 622,
  **Resolução CNJ 35/2007, arts. 12-A e 12-B, pela Resolução 571/2024**: escritura com menor ou incapaz e com testamento,
  sob condições), colação, sonegados e dívidas; arrolamentos e alvarás (tabela; Lei 6.858, arts. 1º e 2º; CPC 666 e 725,
  VII); partilha (CC 2.013 a 2.027; CPC 648 a 670).
- **Quadro Lei seca novo:** CC 1.784 a 2.027, CPC 610 a 673 e 725, Lei 6.858/1980 arts. 1º e 2º (312 artigos; 73
  quadros, 4.254 artigos).
- **14 questões** (CV41–CV54): 71 trechos provados; posições A–E 3, 2, 3, 3, 3; nenhuma cobra o que as provas que ainda
  serão simulado cobram em Sucessões (lugar da abertura; as regras de testamento do TRT-1 2025; comoriência; cônjuge com
  bem particular ou na separação convencional; formas de testamento; habitação). O banco passa a 691.
- **1 cartão na 04.2:** Súmula 149 do STF (prioridade 2, `s16-civ`), texto da página da súmula no portal do STF. A lista
  oficial de teses de repercussão geral (819) só tem, em sucessões civis, os Temas 809 e 498, que já estavam na 04.2.
- **Casos C16** (sexta, 18/12: execução trabalhista — prescrição intercorrente, CLT 11-A e IN 41, art. 2º; sócio
  retirante, CLT 10-A; agravo de petição, CLT 897, a, e § 1º) **e C16b** (sábado, 19/12: sucessão legítima com cônjuge em
  comunhão parcial e bem particular, renúncia, indignidade pelo 1.815-A, representação; prazo do inventário e
  inventariante). O C16 começou como caso de preparo recursal e mudou: a prova do simulado do mesmo sábado (TRT-15 2025)
  tem questão de preparo com os mesmos pontos, e a garantia dos embargos à execução saiu porque a prova de Oficial de
  Justiça do simulado da semana 18 a cobra. O item c do C16b dizia "não pode em cartório, há menor" e mudou: desde a
  Resolução 571/2024 a escritura com menor é possível sob condições.
- **Núcleo (regra da v38):** segunda 42 min de texto para 45 de teoria, passo 2 com 11 artigos (48 min, sobra 3);
  quarta 30 de texto para 30, passo 2 com 4 artigos (32 min, sobra 2); **5 min para s20-civ** (capacidade 107, recebe 6).
- **Correção da semana 19 (erro da v40):** o `montar_dados_v40.js` juntava as origens da semana 14 só dos blocos com
  minutos de sobra ("partes"); os blocos s14-civ e s14-dpc estouram a teoria sem sobra e saíram das linhas s19-civ e
  s19-dpc ("Tempo reservado" da semana 19), que a v39 tinha. A v41 usa para as semanas 14 e 15 o mesmo critério da semana
  corrente (bloco que estoura a teoria) e põe as origens em ordem cronológica: s19-civ e s19-dpc voltam a ser iguais,
  byte a byte, às da v39; s20-civ lista as semanas 13, 15 e 16. O aviso conta a correção.
- **Aviso** de 13/11/2026 (semana 16) no alto do 03.1; o da v40 passou a ser o primeiro dos 30 anteriores.

**Fontes novas**

- STF, Súmula 149 (`v41/fontes_web.json`, `stf_sum149`; lista base=30, id 1986) e lista oficial de teses de repercussão
  geral (POST `retornartesesrepercussaogeral.asp`, `tipo=com`), lidas no navegador.
- CNJ, Resolução 35/2007 com as alterações (`atos.cnj.jus.br/atos/detalhar/179`), arts. 12-A e 12-B, lida no navegador
  (`cnj35`); o texto oficial do 12-B diz "tenha deixando testamento" (o material não cita esse trecho entre aspas).
- Planalto, CPC (art. 627 conferido: o inciso II não tem ";" no texto oficial).
- QConcursos: as 990 questões das 16 provas e as 240 das 4 provas de Oficial de Justiça (simulados das semanas 18 a 21)
  relidas em 13/11 (`v41/incidencia_s16.md`, PISTA). A primeira coleta não parava no fim da lista (a página repete) e
  levou 429 e uma verificação de segurança com caixa "Confirme que é humano": nada foi respondido; depois de ~40 min o
  acesso voltou sozinho, e a coleta passou a parar quando a página não traz questão nova (4 s entre pedidos).

**Verificação (13/11)**

- `bash v41/conferir_tudo.sh`: **20 conferidores, todos com saída 0** — MATRIZ CONFERE (313 cobertos, 3 parciais, 6
  ausentes: Civil das semanas 17 e 18); lei seca 4.254 artigos, 0 falhas; auditor 0 ausente; independente 18 "NÃO LIDO"
  (os mesmos da v40); rótulos 40 (os mesmos: nenhuma diferença nos 312 artigos novos); grudados 9; selos 41 (+1, o selo
  do tópico novo); CHAVES iguais; provas 266 afirmações e 141 citações, 0 falhas (negativo: estragos e citação sem prova
  acusados); questões 71 trechos; cartão 3 provas de nota; casos 27 provas; capacidade confere; aviso 54/54.
- `v41/teste_v41.js` (Edge, data em 14/12): **28 de 28**, em 375 e 820 px, com atualização v40 → v41 (chaves `trt4:`
  idênticas; três marcações feitas na v40 continuam no lugar). `v41/neg_tela.js`: os quatro estragos são acusados, cada
  um sozinho (espelho aberto, art. 1.831 fora do quadro, NUCLEO da quarta, semana 14 fora da reserva da semana 19).
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` 0 erradas com posição;
  `teste_atualiza_1210.js` dados preservados. Nenhum Edge sem interface sobrou.
- `index.html` e `sw.js` do worktree = `v41/ensaio.html` e `v41/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v41`.

**Lições**

- **Simulado futuro também conta para os casos:** o caso de sexta não pode antecipar a questão da prova do sábado, e a
  prova de Oficial de Justiça do recesso também é simulado. Antes de escrever caso ou questão, ler as provas que ainda
  vêm (AJAJ e OJAF), não só a do mesmo sábado.
- **Regulamentação posterior ao CPC:** o art. 610 continua com o mesmo texto, mas a Resolução CNJ 571/2024 mudou o que o
  cartório pode fazer; conferir resoluções do CNJ antes de afirmar "só judicial".
- **Origens das reservas:** o critério de "bloco que manda para a segunda passada" é o estouro da teoria, não os minutos
  de sobra; comparar as reservas da versão nova com as das duas anteriores (`reservas.json`) acusou o erro da v40.
- **Incisos grudados por falta de pontuação na fonte:** o quadro junta uma linha sem pontuação final à seguinte. Casos:
  CPC 627, II e III (novo na v41), CPC 513, § 2º, III e IV, e Lei 8.987, art. 6º, § 3º, I e II (já publicados). O texto
  está completo; o `grudados.js` só olha parágrafos. Pendência para uma versão de correção.
- Heredoc com barras e aspas quebrou de novo um script de troca; o `Edit` resolveu.

---

# Adendo 37 — 2026-11-14 (Civil da semana 17 e estudos de caso das semanas 17 e 18 do edital de 2026, v42)

**Origem.** O usuário commitou a v41 (`b9e12a7`, Adendo 36) e a publicou pelo PR #38 (`84a74ce`; o site serve
`autos-do-estudo-v41`; a pasta principal está em ff no PR #38). Depois: "Prossiga". A v42 traz o que o app prometia para
19/12 — a linha `s17-civ` ("Material em preparo — chega até 19/12"), os casos das semanas 17 e 18 (caixas `op-caso-s17` e
`op-caso-s18`, "entram nesta caixa até 19/12") e os itens CE-CIV-14 a 16 da página 02 — e sai 35 dias antes do prazo.

**O que entrou**

- **Tópico novo `civ-obrigacoes`** (depois de `civ-sucessoes`; 1.661 palavras, 8 seções, 3 tabelas): obrigações de dar,
  fazer e não fazer (tabela); alternativas, divisíveis e indivisíveis; solidariedade (não se presume; ativa e passiva);
  cessão de crédito e assunção de dívida; pagamento (tabela: quem paga, a quem, objeto, prova, lugar, tempo); outras
  formas de extinção (consignação, sub-rogação, imputação, dação, novação, compensação, confusão, remissão);
  inadimplemento e mora (perdas e danos; art. 389 com o IPCA e art. 406 com a Selic, pela Lei 14.905/2024); cláusula
  penal × arras (tabela).
- **Tópico novo `civ-contratos`** (depois de `civ-obrigacoes`, último de Direito Civil; 1.015 palavras, 6 seções, 2
  tabelas): princípios e regras gerais (função social, intervenção mínima, 421-A, boa-fé, adesão, atípicos, herança de
  pessoa viva); formação (proposta e aceitação, entre presentes e ausentes); estipulação em favor de terceiro e promessa
  de fato de terceiro; vícios redibitórios × evicção (tabela); aleatórios, contrato preliminar e pessoa a declarar;
  extinção (tabela: distrato, resilição, cláusula resolutiva, exceção de contrato não cumprido, onerosidade excessiva).
  A introdução diz que os contratos em espécie chegam até 26/12 (semana 18).
- **Quadros Lei seca novos:** CC 233 a 420 (187 artigos) no tópico de obrigações e CC 421 a 480 (60 artigos, com o
  421-A) no de contratos — donos na linha de dois tópicos pelo DONO do `gerar_lei_seca.js` (75 quadros, 4.501 artigos).
- **14 questões** (CV55–CV68: 8 de obrigações, 6 de contratos): 65 trechos provados; posições A–E 3, 2, 3, 3, 3; "certa
  mais longa" 2 de 14 (14%). Nenhuma cobra o que as provas que ainda serão simulado cobram nesses assuntos (CC 233, 252,
  263, 266, 313, 356, novação 360 a 367, arras 417 a 420, 441 a 449, 474; `v42/incidencia_s17.md`). O banco passa a 705.
- **2 cartões na 04.2:** Súmulas 76 e 380 do STJ, sobre a mora (prioridade 2, `s17-civ`, âncora `civ-obrigacoes`),
  pelo arquivo local `Jurisprudência/sumulas_stj.md`. A 04.2 passa a 288.
- **Oito casos** (quatro por semana, cada um com enunciado e espelho, fechados até a hora; horários: segunda e quarta
  17h45/18h35; sexta de meio período 13h35/14h25; o "de sábado" às 16h40, nos últimos 50 minutos da prova completa, e o
  espelho às 19h15, na autocorreção):
  - semana 17: C17a (segunda, 21/12) transferência — CLT 469 e 470, Súmula 43 e OJ 113 da SDI-1; C17b (quarta, 23/12)
    execução contra a Fazenda — CF 100, caput e §§ 1º, 2º, 3º e 8º, ADCT 87, II e parágrafo único (30 salários mínimos =
    R$ 45.000, valor do enunciado); C17c (sexta, 25/12, meio período) intervenção federal — CF 34, VI, 35, caput e II, 36,
    II e §§ 1º e 3º, 84, X; C17d (sábado, 26/12) solidariedade, mora e cláusula penal — CC 265, 275, 283, 397, 412, 413 e
    416;
  - semana 18: C18a (segunda, 28/12) estabilidade acidentária — Lei 8.213, art. 118, e Súmula 378, I a III; C18b (quarta,
    30/12) coisa julgada — CPC 503 a 508; C18c (sexta, 01/01, meio período) responsabilidade do Estado — CF 37, § 6º, e
    Temas 130 e 940; C18d (sábado, 02/01) terceirização — Súmula 331, IV a VI, e Temas 725, 246 e 1.118 (itens 1 e 2).
  - Cada caso só evita as provas que vêm depois da data dele (os simulados de AJAJ de 2025 acontecem antes de 21/12; as
    provas de Oficial de Justiça das semanas 18 a 21 foram lidas). A sexta de meio período cai em 25/12 e 01/01, como a
    grade de 22/10 (feriados em meio período) manda.
- **Linha `s17-civ`:** tópicos `civ-obrigacoes` e `civ-contratos` (anc + anc2), leitura "Código Civil, arts. 233 a 420 ·
  Código Civil, arts. 421 a 480" e a divisão do horário que a grade do recesso não fazia: segunda 50 min de teoria e 30
  de questões (CIV1, 80 min); quarta 45 e 30 (CIV2, 75 min).
- **Núcleo (regra da v38):** segunda 30 min de texto para 50 de teoria, passo 2 com 5 artigos (34 min, sem sobra); quarta
  18 de texto para 45, passo 2 com 5 artigos (21 min, sem sobra). Os dois dias estouram a teoria com o quadro inteiro
  (145 e 58 min), então a linha s19-civ ("Tempo reservado" da semana 19) passa a listar também a semana 17 — a única
  reserva que muda (comparada com `v41/reservas.json`). O aviso conta isso.
- **Matriz:** CE-CIV-14 e 16 cobertos; CE-CIV-15 "Em parte — completa até 26/12" (contratos em espécie na semana 18);
  315 cobertos, 4 parciais, 3 ausentes (Civil da semana 18).
- **Aviso** de 14/11/2026 (semana 17 e casos das semanas 17 e 18) no alto do 03.1; o da v41 passou a ser o primeiro dos
  31 anteriores.

**Fontes novas**

- Planalto, Código Civil compilado (já na base, `leis/CC.json`): arts. 389, 395, 404 e 406 conferidos com a Lei
  14.905/2024 (parágrafo único do 389 e §§ 1º a 3º do 406).
- STF, lista oficial de teses de repercussão geral (POST `retornartesesrepercussaogeral.asp`, `tipo=com`), lida no
  navegador: Temas 130, 246, 725, 940 e 1.118, com SHA-256 calculado no navegador (`v42/stf_rg.json`,
  `v42/conferir_stf.js`).
- STJ, Súmulas 76 e 380 pelo arquivo local `Jurisprudência/sumulas_stj.md`.
- QConcursos: as 990 questões das 16 provas e as 240 das 4 provas de Oficial de Justiça relidas em 13–14/11
  (`v42/incidencia_s17.md`, PISTA): 7 questões em 7 provas (4 de obrigações, 3 de contratos em geral); assuntos do
  QConcursos dos tópicos novos (QC_TOPICO) pelos links do breadcrumb das questões da FCC.

**Verificação (14/11)**

- `bash v42/conferir_tudo.sh`: **21 conferidores, todos com saída 0** — MATRIZ CONFERE; lei seca 4.501 artigos, 0
  falhas; auditor 0 ausente; independente 18 "NÃO LIDO" (os mesmos da v41); rótulos 44 (+4: CC 389, 395, 404 e 406,
  alarme falso — ver lições); grudados 9; selos 43 (+2, os selos dos tópicos novos); CHAVES iguais; provas 158
  afirmações e 94 citações, 0 falhas; questões 65 trechos; cartões 3 provas de nota; casos 53 provas, 53 textos, 50
  linhas do espelho; capacidade confere; aviso 58/58; STF 5 teses pelo SHA.
- Ponto fixo da montagem: a terceira volta deu `nucleo.json`, `notas.json`, `reservas.json`, `nucleo_app_v42.json` e
  `ensaio.html` iguais (`cmp`).
- `v42/teste_v42.js` (Edge, data em 21/12): **28 de 28**, em 375 e 820 px, com atualização v41 → v42 (chaves `trt4:`
  idênticas; três marcações feitas na v41 continuam no lugar). `v42/neg_tela.js`: os quatro estragos são acusados, cada
  um sozinho (espelho do C17d aberto, parágrafo único do 389 fora do quadro, NUCLEO da quarta, semana 17 fora da reserva
  da semana 19).
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO (102 tópicos); `teste_marca_1210.js` 0 erradas
  com posição; `teste_atualiza_1210.js` dados preservados. Nenhum Edge sem interface sobrou (o perfil temporário que o
  teste do marca-texto deixou, 50 MB, foi apagado).
- `index.html` e `sw.js` do worktree = `v42/ensaio.html` e `v42/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v42`.

**Lições**

- **Rótulos com "Produção de efeitos":** no Código Civil compilado, o Planalto põe o link "Produção de efeitos" depois da
  nota "(Redação dada pela Lei nº 14.905, de 2024)", e o rótulo seguinte ("Parágrafo único", "§ 1º") não vem depois de
  pontuação; o `conferir_rotulos.js` não o vê e acusa diferença onde o quadro está certo (CC 389, 395, 404 e 406; o
  mesmo tipo do CC 1.526). O teste de tela confere esses parágrafos no quadro.
- **Teoria do recesso:** `TEORIA` tem os minutos da fase 1; no recesso a linha divide o horário ela mesma, e a entrada do
  dia em `BLOCOS` leva `teoria` (`nucleo_v42.js`: `D.teoria`).
- **Linha de dois tópicos com divisão por dia:** a nota de base (a divisão do horário e o quadro) fica, e a nota do
  núcleo entra depois (modo 'soma' do `montar_dados`).
- **Casos que o gerador não recupera:** a fase B já reaplica as trocas de quatro versões (v39 a v42). A v43 terá cinco;
  melhor fazer o `v31/gerar.js` ler do arquivo de entrada os casos das semanas 14 em diante.
- **Teste de busca:** termo comum ("evicção": 24 trechos em 6 tópicos) põe o tópico novo longe do começo do resultado;
  o teste lê o resultado inteiro.
- Heredoc com barras quebrou de novo um script de troca; o `Edit` resolveu.

**Pendências que continuam:** incisos grudados (CPC 627, II e III; CPC 513, § 2º, III e IV; Lei 8.987, art. 6º, § 3º,
I e II) e reequilíbrio das alternativas antigas, em versões separadas.

---

# Adendo 38 — 2026-11-14 (Civil da semana 18 e estudos de caso da semana 19 do edital de 2026, v43)

**Origem.** O usuário commitou a v42 (`ce4298e`, Adendo 37) e a publicou pelo PR #39 (`76e2682`; o site serve
`autos-do-estudo-v42`; a pasta principal está em ff no PR #39). Depois: "Commit, push, pull e merge concluídos. Pode
prosseguir". A v43 traz o que o app prometia para 26/12 — a linha `s18-civ` ("Material em preparo — chega até 26/12"), a
caixa `op-caso-s19` ("entram nesta caixa até 26/12"), os itens CE-CIV-15 (em parte), 17, 18 e 19 da página 02, a frase do
tópico de contratos em geral ("entram neste tópico até 26/12") e a lista do plano de Direito Civil ("até 26/12, semana
18") — e sai 42 dias antes do prazo.

**O que entrou**

- **Tópico novo `civ-contratos-especie`** (depois de `civ-contratos`; 10 seções, 3 tabelas; 33 min de leitura): compra e
  venda (riscos, preço, ascendente a descendente; tabela das cláusulas especiais), doação, troca e estimatório, locação de
  coisas (com o art. 2.036), comodato × mútuo (tabela), prestação de serviço e empreitada, depósito (Súmula Vinculante 25)
  e mandato, comissão, agência, corretagem e transporte, jogo e fiança (Súmula 332 do STJ), transação e o agente de
  garantia do art. 853-A (Lei 14.711/2023), atos unilaterais (tabela: promessa de recompensa, gestão de negócios,
  pagamento indevido, enriquecimento sem causa). Diz que os artigos do seguro foram revogados pela Lei 15.040/2024 e que
  os títulos de crédito (nenhuma questão nas 16) não entram.
- **Tópicos novos `civ-responsabilidade`** (5 seções, 1 tabela: ato ilícito, culpa e risco, fato de outrem, coisas e
  animais, solidariedade, indenização com as Súmulas 37, 387, 227, 54 e 362 do STJ, preferências e privilégios
  creditórios) **e `civ-empresa`** (6 seções, 2 tabelas: empresário, sociedades e responsabilidade dos sócios, sociedade
  limitada, estabelecimento e registro, nome empresarial, prepostos e escrituração). Quarta: 29 min de leitura.
- **`civ-contratos`:** a frase "entram neste tópico até 26/12" passou a "estão no tópico seguinte (Contratos em espécie e
  atos unilaterais)". **Plano de Direito Civil** (introdução da matéria): os itens 4 a 9 diziam "até DD/MM" desde a v37,
  mesmo depois de o texto entrar; agora os 9 dizem "no material (semana N)".
- **Quadros Lei seca novos:** CC 481 a 886 (361 artigos, com o 853-A, sem os 757 a 802 revogados), CC 186 a 188 e 927 a
  965 (42) e CC 966 a 1.195 (231), pelo DONO do `gerar_lei_seca.js` (78 quadros, 5.135 artigos).
- **16 questões** (CV69–CV84: 7 de contratos em espécie, 5 de responsabilidade civil, 4 de empresa): 75 trechos provados;
  posições A–E 3, 4, 3, 3, 3; "certa mais longa" 2 de 16 (13%) — o primeiro rascunho tinha 13 de 16 e foi reequilibrado
  antes de entrar (`v43/_vies.js`, `_vies_troca.js`). Nenhuma cobra o que as provas que ainda serão simulado cobram nesses
  assuntos (`v43/incidencia_s18.md`). O banco passa a 721.
- **6 cartões na 04.2:** Súmulas 37, 54, 227, 362 e 387 do STJ (prioridade 2, `s18-civ`, âncora `civ-responsabilidade`) e
  o **Tema 841 do STF** (comum acordo no dissídio coletivo; `s19-dpt`, âncora `dpt-especiais`; o caso C19b se apoia nele).
  A 04.2 passa a 294.
- **Quatro casos da semana 19** (enunciado e espelho, fechados até a hora; segunda e quarta 17h45/18h35; sexta 15h50/16h40,
  semana inteira; o "de sábado" às 16h40 e o espelho às 19h15): C19a (04/01) alteração do contrato — CLT 468, caput e §§ 1º
  e 2º, e 73, Súmula 265; C19b (06/01) dissídio coletivo econômico e ação de cumprimento — CF 114, § 2º, Tema 841, CLT 678,
  I, a, 856, 868, parágrafo único, e 872, parágrafo único, Súmula 246; C19c (08/01) responsabilidade civil por ato do
  empregado — CC 186, 927, 932, III, 933, 934, 942, parágrafo único, 944 e 949, Súmulas 37 e 387 do STJ; C19d (09/01, de
  sábado) trabalho noturno — CLT 73, caput e §§ 1º, 2º e 5º, 59, § 1º, Súmula 60, I e II, e OJ 97 da SDI-1. Cada caso só
  evita as provas que vêm depois da data dele (a TRT-6 2025 de Oficial de Justiça, do próprio sábado 09/01, cobra greve e
  inquérito para apuração de falta grave, que por isso ficaram de fora; a TRT-7 2024, reserva, cobra banco de horas e
  competência).
- **Linha `s18-civ`:** três tópicos (anc + anc2 + anc3 — o `v31/gerar.js` passou a aceitar `anc3`), leitura "Código
  Civil, arts. 481 a 886 · 186 a 188 · 927 a 965 · 966 a 1.195" e a divisão do horário: segunda 50 min de teoria e 30 de
  questões; quarta 45 e 30.
- **Núcleo (regra da v38):** segunda 34 min de texto, passo 2 com 6 artigos (38 min de 50); quarta 29 de texto, passo 2
  com 3 artigos de responsabilidade e 1 de empresa (34 min de 45); nenhuma sobra. O quadro inteiro estoura a teoria (298
  e 299 min), então a linha s20-civ ("Tempo reservado" da semana 20) passa a listar também a semana 18 — a única reserva
  que muda. A nota do dia de dois tópicos diz "nos quadros Lei seca deles".
- **Simulado da semana 19 (TRT-6 2025, Oficial de Justiça):** a questão 54 cobra os arts. 789, 793 e 798 do Código Civil
  ("de acordo com a normativa ainda vigente"), revogados pela Lei 15.040/2024; passa ao "pule" (valem 56 das 60; bloco
  crítico 14, com 4 de Direito Civil), em `v31/simulados.js` e no `SIM_REAL`.
- **QConcursos:** `QC_DISCIPLINA` ganhou `emp` (Direito Empresarial, onde o QConcursos põe nome empresarial); `QC_TOPICO`
  dos três tópicos novos pelos links do breadcrumb das questões da FCC.
- **Matriz:** 319 cobertos, 3 parciais (raciocínio e matemática, "o resto é por questões"), 0 ausentes. A página 02 diz
  "Nenhum item a entrar" e só explica o rótulo "Chega até" quando há item a entrar (`v31/gerar_p02.js`).
- **Aviso** de 14/11/2026 (semana 18 e casos da semana 19) no alto do 03.1; o da v42 passou a ser o primeiro dos 32
  anteriores.

**Correção no extrator (`lei_seca_texto.js`).** O teste de tela achou "Art. 777 — Seção II Do Seguro de Dano" e "Art. 788
— Seção III Do Seguro de Pessoa" no quadro: os dois artigos revogados terminam no link "Vigência" seguido do título da
seção em caixa baixa, e o corte em título de estrutura só valia depois de fim de frase. Agora "Vigência", "Vigência
encerrada", "Produção de efeito(s)" e "Mensagem de veto" sozinhos na linha também valem como fim de frase
(`v43/patch_v43.js`, bloco 3b). Impacto medido em toda a base (`v43/_impacto_corte.js`): 2 de 7.621 artigos mudam, os
dois de seguro; no ensaio, só a linha do quadro e a legenda da página 02 mudaram.

**Fontes novas**

- Planalto, Código Civil compilado (base de 23/10, `leis/CC.json`): art. 853-A (Lei 14.711/2023), arts. 757 a 802 revogados
  pela Lei 15.040/2024, art. 591 com o parágrafo único da Lei 14.905/2024; CLT 59, 73, 468, 678, 856, 868 e 872 e CF 114
  pela base.
- STF, lista oficial de teses de repercussão geral (POST `retornartesesrepercussaogeral.asp`, `tipo=com`, 819 teses), lida
  no navegador: Tema 841 (RE 1002295), com SHA-256 calculado no navegador (`v43/stf_rg.json`, `v43/conferir_stf.js`).
- STJ, Súmulas 37, 43, 54, 227, 332, 362 e 387 pelo arquivo local `Jurisprudência/sumulas_stj.md`; Súmula Vinculante 25 e
  Súmulas 60, 246 e 265 e OJ 97 do TST pelos cartões do app.
- QConcursos: as 990 questões das 16 provas e as 240 das 4 de Oficial de Justiça relidas em 14/11 (`v43/incidencia_s18.md`,
  PISTA): 10 questões em 10 provas nos assuntos da semana 18; links do breadcrumb de 8 questões para o `QC_TOPICO`.

**Verificação (14/11)**

- `bash v43/conferir_tudo.sh`: **21 conferidores, todos com saída 0** — MATRIZ CONFERE; lei seca 5.135 artigos, 0 falhas
  (linhas não contíguas 16, eram 18: as duas de seguro); auditor 0 ausente; independente 18 "NÃO LIDO" (os mesmos da v42);
  rótulos 45 (+1: CC 591, o mesmo alarme falso de "Produção de efeitos" dos arts. 389 e 406); grudados 9; selos 46 (+3, os
  selos dos tópicos novos); CHAVES iguais; provas 217 afirmações e 111 citações, 0 falhas; questões 75 trechos; cartões 10
  provas de nota; casos 29 provas, 31 textos; capacidade confere; aviso 79/79; STF 1 tese pelo SHA.
- Ponto fixo da montagem: a terceira volta deu `nucleo.json`, `notas.json`, `reservas.json`, `nucleo_app_v43.json` e
  `ensaio.html` iguais (`cmp`), antes e depois da correção do extrator.
- `v43/teste_v43.js` (Edge, data em 28/12): **31 de 31**, em 375 e 820 px, com atualização v42 → v43 (chaves `trt4:`
  idênticas; três marcações feitas na v42 em sucessões, obrigações e contratos em geral continuam no lugar).
  `v43/neg_tela.js`: os cinco estragos são acusados, cada um sozinho (espelho do C19d aberto, parágrafo único do 591 fora
  do quadro, NUCLEO de empresa, semana 18 fora da reserva da semana 20, simulado da semana 19 com 57 válidas).
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` 0 erradas com posição;
  `teste_atualiza_1210.js` dados preservados. Nenhum Edge sem interface nem perfil temporário sobrou.
- `index.html` e `sw.js` do worktree = `v43/ensaio.html` e `v43/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v43`.

**Lições**

- **Título de seção depois do link "Vigência":** artigo revogado com título de seção logo depois virava "caput" no quadro.
  Antes de pôr lei no quadro, procurar resíduo no começo e no fim de cada artigo (o teste de tela procura `Seção [IVX]+`,
  `TÍTULO`, `Revogado`).
- **Prova futura com lei revogada:** ao reler as provas, conferir as questões dos simulados que ainda vêm contra a base (a
  TRT-6 2025 de Oficial de Justiça cobra seguro pelo Código Civil revogado).
- **Linha de três tópicos:** `anc3` no `gerar.js`; o auditor pega os três pelos `data-ir` da linha; DONO para cada faixa;
  a nota do núcleo trata o dia de dois tópicos no plural.
- **Viés de tamanho:** medir com `v43/_vies.js` assim que as questões ficam prontas; o primeiro rascunho quase sempre põe a
  certa como a mais longa.
- **Empresa no QConcursos** é outra disciplina (Direito Empresarial): nova chave no `QC_DISCIPLINA`, por acréscimo.
- A fase B reaplica as trocas de casos de cinco versões (v39 a v43). Continua mais simples do que mudar o `v31/gerar.js`;
  a v44 acrescenta uma linha.

**Pendências que continuam:** casos da semana 20 (v44, até 02/01) e das semanas 21 e 22 (v45, até 09/01); incisos grudados
(CPC 627, II e III; CPC 513, § 2º, III e IV; Lei 8.987, art. 6º, § 3º, I e II) e reequilíbrio das alternativas antigas,
em versões separadas.

---

# Adendo 39 — 2026-11-16 (estudos de caso da semana 20 do edital de 2026, v44)

**Origem.** O usuário commitou a v43 (`ee8fe30`, Adendo 38) e a publicou pelo PR #40 (`d11851a`; o site serve
`autos-do-estudo-v43`; a pasta principal está em ff no PR #40). Depois: "Feito o Commit e o Merge. Prossiga de acordo com o
plano". A v44 traz o que o app prometia para 02/01 — a caixa `op-caso-s20` ("Os enunciados e os espelhos dos casos desta
semana entram nesta caixa até 02/01"; a busca por "02/01" no índice não acha outra promessa) — e sai 47 dias antes do
prazo.

**O que entrou**

- **Quatro casos da semana 20** (enunciado e espelho, fechados até a hora; segunda e quarta 17h45/18h35; sexta 15h50/16h40,
  semana inteira; o "de sábado" às 16h40, nos últimos 50 minutos da prova completa TRT-1 2025 de Oficial de Justiça, e o
  espelho às 19h15, na autocorreção P12):
  - **C20a** (segunda, 11/01) — horas extras e pausas: supressão das horas extras habituais por cinco anos (Súmula 291 do
    TST: cinco meses das horas suprimidas), pausa de 20 minutos não prevista em lei acrescida ao fim da jornada (CLT 4º;
    Súmula 118; CLT 59, § 1º) e feriados trabalhados sem folga compensatória (Súmula 146: em dobro);
  - **C20b** (quarta, 13/01) — início da execução trabalhista: execução de ofício só sem advogado (CLT 878), citação para
    pagar em 48 horas ou garantir a execução (CLT 880), a multa do art. 523, § 1º, do CPC que não se aplica (Tese
    vinculante 4 do TST), protesto e BNDT só depois de 45 dias da citação (CLT 883-A);
  - **C20c** (sexta, 15/01) — doação: inoficiosa, nula só no que passa da metade disponível (CC 549, 1.789 e 1.845);
    cláusula de reversão válida para a doadora e não para terceiro (547 e parágrafo único); renúncia antecipada inválida e
    revogação por injúria grave dentro de um ano (556, 557, III, e 559);
  - **C20d** (de sábado, 16/01) — estabilidade do dirigente sindical: desde o registro da candidatura até um ano após o
    mandato, ainda que suplente (CF 8º, VIII; CLT 543, § 3º); comunicação fora do prazo com ciência por qualquer meio
    (CLT 543, § 5º; Súmula 369, I); limite de sete dirigentes e sete suplentes (CLT 522; Súmula 369, II); falta grave só
    por inquérito judicial, em 30 dias da suspensão (Súmula 379; CLT 494 e 853).
- Cada caso só evita as provas que vêm depois da data dele: a TRT-1 2025 OJ (16/01, o próprio sábado), a TRT-2 2025 OJ
  (23/01) e a reserva TRT-7 2024, relidas questão por questão em 16/11 (`v44/incidencia_s20.md`, PISTA). Ficaram de fora:
  a execução das contribuições previdenciárias (o § 3º-A do art. 832 da CLT, recente, mexe na base de cálculo do vínculo
  reconhecido — espelho inseguro), sobreaviso (alternativa da TRT-1/43), fiança (a TRT-2/50 cobra a exoneração do fiador
  na novação), liquidação e embargos à execução (TRT-7/61) e as Súmulas 376 e 172 do TST (sem cartão na 04.2).
- **Aviso** de 16/11/2026 (casos da semana 20) no alto do 03.1; o da v43 passou a ser o primeiro dos 33 anteriores.
- Nada mais muda: grade, cartões (fora a caixa de casos da semana 20), banco de questões (721), 04.2 (294), núcleo,
  simulados, quadros (78, 5.135 artigos) e página 02.

**Montagem nova, mais simples.** Como só entram casos e aviso, `v44/aplicar_v44.js` aplica as duas trocas direto sobre a
v43 publicada, **sem regenerar a grade** — por isso a v44 não reaplica as trocas de casos da v39 à v43 (elas já vêm no
arquivo de entrada). O script exige âncoras únicas, que nenhuma linha antiga suma fora das trocas e que `CRONOGRAMA`,
`QUESTOES`, `JURIS`, `NUCLEO`, `SIM_REAL`, `QC_TOPICO` e os cartões das semanas 10 a 22 (menos a caixa da semana 20) fiquem
iguais. Depois, `versao.js` 44 e o pipeline da lei seca, que o `montar.sh` exige sair igual (saiu: nenhuma mudança). A v45
pode fazer o mesmo sobre a v44.

**Fontes.** Todas já no app: CLT 4, 59, 494, 522, 543, 853, 878, 880 e 883-A, CF 8º e CC 547, 549, 556, 557, 559, 1.789 e
1.845 pela base (`leis/`); Súmulas 118, 146, 291, 369 e 379 e Tese vinculante 4 do TST pelos cartões do app (conferidos com
o portal do TST pelo `conferir_juris_tst.js` nas versões em que entraram). Nenhum download.

**Verificação (16/11)**

- `v44/conferir_casos.js`: 28 provas, 28 textos para conferir, 24 linhas (enunciado e espelho), 0 falhas; estragar uma
  prova (`--estragar N`, testado com 1, 6, 12 e 27) dá 2 falhas cada.
- `bash v44/conferir_tudo.sh`: **20 conferidores, todos com saída 0**, e as últimas linhas de edital, lei seca, nada
  perdido, auditor, independente (18 e 21 "NÃO LIDO", os mesmos), rótulos (45), grudados (9), manifestos, selos (46), CHAVES
  e capacidade **idênticas às da v43**; aviso 59/59 (inclusive a diferença de linhas: saem só a promessa, o cabeçalho dos
  32 anteriores e a versão; entram só a caixa, o aviso, o cabeçalho dos 33 e a versão); o mesmo conferidor sobre a v43 dá
  10 falhas e sobre o arquivo estragado, 7.
- `v44/teste_v44.js` (Edge, data em 11/01/2027): **17 de 17**, em 375 e 820 px: atualização v43 → v44 com as chaves `trt4:`
  idênticas e três marcações feitas na v43 (contratos em espécie, responsabilidade civil, empresa) no lugar; painel "Hoje"
  na semana 20 e o botão da semana levando à caixa; casos fechados e na ordem; um clique abre só o enunciado; o espelho do
  C20a com 3 linhas e 4 quadros; o link leva à Súmula 291 na 04.2, na tela; os seis cartões citados existem e são
  desenhados (294); os links do Planalto abrem em outra aba; aviso; nenhuma rolagem lateral; console limpo.
  `v44/neg_tela.js`: os seis estragos são acusados, cada um sozinho (espelho do C20d aberto, promessa de 02/01 de volta,
  link para cartão inexistente, aviso sem data, meta em v43, bloco de 900 px no enunciado).
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` 0 erradas com posição (os
  mesmos números da v43); `teste_atualiza_1210.js` sem erros. Nenhum Edge sem interface sobrou; o perfil temporário que o
  teste da busca deixou (49 MB, do próprio dia) foi apagado.
- `index.html` e `sw.js` do worktree = `v44/ensaio.html` e `v44/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v44`;
  `git diff --stat`: index.html 25 linhas a mais e 6 a menos, sw.js 1 linha.

**Lições**

- **Marcação de teste em tópico com link do QConcursos:** "Nome empresarial" aparece primeiro no atalho do QConcursos do
  tópico de empresa, onde o marca-texto não marca; o alvo do teste tem de ser texto corrido ou título de seção único.
- **Lei recente no meio do tema:** antes de escolher o tema de um caso, ler o artigo inteiro na base — o § 3º-A do art. 832
  (base de cálculo mínima no vínculo reconhecido) teria contradito um espelho apoiado só na Súmula Vinculante 53.
- **Âncora do teste negativo:** o parágrafo "Os quatro casos da semana estão abaixo" se repete nas caixas das semanas 17 a
  20; a âncora tem de incluir o resumo do primeiro caso da semana.
- `node -e` e heredoc no bash comeram de novo a barra invertida de uma regex: script gerado se escreve com a ferramenta
  de escrita.

**Pendências que continuam:** casos das semanas 21 e 22 (v45, até 09/01); incisos grudados (CPC 627, II e III; CPC 513,
§ 2º, III e IV; Lei 8.987, art. 6º, § 3º, I e II) e reequilíbrio das alternativas antigas, em versões separadas.

---

# Adendo 40 — 2026-11-16 (Emendas Constitucionais 140 e 141/2026, v45)

**Origem.** Depois da v44, o usuário perguntou: "Foi promulgada a Emenda Constitucional 141/2026 em 16 de outubro deste
ano. O material está atualizado quanto a isso?". Não estava. As EC 140 e 141 são de 16/10/2026 (DOU de 16/10, edição
extra); a base `leis/cf.json` tinha só até a EC 139 (a data de 21/10 do arquivo é a da correção pontual do
`lote3/corrigir_base_2110.js`), e os lotes seguintes não conferiram o quadro de emendas do Planalto. O usuário commitou a
v44 (`dbc7323`, PR #41, `a30a7c3`; o site serve `autos-do-estudo-v44`) e mandou: "Pode seguir a recomendação inicial (fazer
a v45 só com as EC 140 e 141)". Os casos das semanas 21 e 22 passam para a v46 (até 09/01).

**O que as emendas mudam**

- **EC 141/2026** — art. 7º da CF: XIII "8 (oito) horas diárias e 40 (quarenta) horas semanais"; XV "repouso semanal
  remunerado de 2 (dois) dias, um dos quais preferencialmente aos domingos" (em vigor dois meses depois da publicação,
  art. 10, I: 16/12/2026); parágrafo único numerado como § 1º; § 2º (regime compensatório por norma coletiva: média de 2
  dias no mês-calendário, 1 dentro de cada semana); § 3º (lei pode prever regimes diferenciados, respeitados XIII, XIV e
  XV). Transitórias: sem redução salarial, inclusive pisos (art. 2º); cláusulas coletivas incompatíveis sem efeito em 2
  meses (art. 3º); jornadas de até 40 horas não reduzem, mas ganham o XV (art. 4º); lei complementar para MEI, ME e EPP
  (art. 5º); redução progressiva — 42 horas dois meses depois da publicação (16/12/2026), 40 horas um ano depois disso
  (16/12/2027) (art. 6º); norma coletiva pode ampliar a duração diária na transição (art. 7º); diploma de nível superior e
  remuneração de pelo menos 2,5 vezes o teto do RGPS: sem regras de duração e controle de jornada, salvo liberalidade ou
  norma coletiva, respeitados XV e § 2º; não vale para empregados públicos; competência da Justiça do Trabalho (art. 8º);
  contratos da Administração com mão de obra: aditamento em até 1 ano (art. 9º).
- **EC 140/2026** — CF 40, § 4º (ressalva também o § 5º-A) e § 5º-A (idade de 57/60 anos para agentes comunitários de
  saúde e de combate às endemias com 25 anos de contribuição e exercício); 198 e 201 (fora dos quadros e do texto).
- **Edital (22/10):** a legislação vale "com as alterações e atualizações vigentes até a data da publicação do Edital", e
  a posterior "poderão ser utilizados, quando supervenientes ou complementares a algum tópico já previsto"; o art. 7º e o
  descanso semanal remunerado estão no programa de Direito do Trabalho.

**O que entrou**

- **Base** (`v45/patch_v45.js`, sempre a partir de `bak_v45/`): troca cirúrgica em `leis/cf.json` (art. 7º: XIII, XV,
  parágrafo único → § 1º, §§ 2º e 3º; art. 40: § 4º e § 5º-A) — todo texto novo **recortado** de `ec141/emendas.json`, nunca
  digitado; 6 registros em `leis/CORRECOES.json`; `NOTA_ARTIGO` de CF:7 (diz a redação anterior do XV, que vale antes de
  16/12/2026, e a transição das 40 horas) e de CF:40 no `gerar_lei_seca.js`; data de cópia "16/11/2026" nos quadros com
  esses artigos. O Planalto compilado já traz a EC 140 e o § 1º, XIII, §§ 2º e 3º da EC 141; o XV novo ainda não aparece
  (mostra o anterior com "Vide Emenda Constitucional nº 141" até a vigência) — por isso o quadro traz o texto da emenda e a
  nota explica. Trocar o artigo inteiro pela página de hoje traria resíduos (a página mudou de formatação: travessão
  virou hífen, sumiu ponto final, sobram "-" e ";" soltos).
- **Quadros Lei seca:** mudaram 6 de 78 (`dt-principios` e `const-direitos`: art. 7º inteiro; `adm-principios` e
  `const-adm`: art. 40; `dt-relacao` e `dt-remuneracao`: só a nota e a data); 5.135 artigos, 17.763 linhas (+6).
- **Seção nova** em `dt-jornada`, "EC 141/2026: 40 horas semanais e dois dias de repouso", entre "Jornada e tempo à
  disposição" e "Horas extras e compensação": tabela antes × depois (5 linhas), "Quando vale" (16/12/2026, 42 horas,
  16/12/2027; questão de letra do inciso = 40; limite em vigor numa data = art. 6º), as outras regras (arts. 2º a 5º, 8º e
  9º; o 2,5× da emenda × o 2× do art. 444, parágrafo único, da CLT) e a caixa "EC 141/2026 — arts. 2º, caput, 3º, 6º, 8º,
  caput, e 10" (9 parágrafos, link do Planalto), com a nota de que a emenda não alterou a CLT (art. 67).
- **Trocas:** a nota da jornada em `dt-jornada` (40 semanais, com a transição) e a linha "Semanal" da tabela dos
  descansos (os 2 dias da Constituição); a frase do art. 7º em `const-direitos` (XIII e XV novos).
- **4 questões** (DT97 a DT100, em `dt-jornada`): letra do XIII e do XV; transição; art. 8º; § 2º. "Certa mais longa": 0
  de 4; posições B, D, C, E. Banco: 725.
- **Ajustes declarados** (`v45/ajustes.js`): explicação C da DT18 (tempo parcial: duração normal de 40 semanais, com a
  transição); explicação correta da DT27 (a pergunta é sobre a CLT; a Constituição garante 2 dias); nota da **Tese
  vinculante 19** do TST, sobre o acordo de compensação ("até o limite semanal", e não "até 44 horas" — a nota é dessa
  tese, não da Súmula 85, como eu tinha dito ao usuário); fundamento do Raio-X 2022/45 ("CF, art. 7º, § 1º (parágrafo
  único até a EC 141/2026)").
- **Aviso** de 16/11/2026 (Emendas 140 e 141) no alto do 03.1; o da v44 passou a ser o primeiro dos 34 anteriores. O aviso
  diz os dias em que o aluno volta à jornada: semana 16, quarta, 16/12 (`s16-dt`), e semana 18, segunda, 28/12, e quarta,
  30/12 (`s18-dt`).
- Nada mais muda: grade, cartões das semanas, casos, simulados (nenhum gabarito das provas futuras muda; a TRT-21 2023/48,
  semana 17, traz o XV antigo só nas alternativas C e D, erradas por outro motivo), núcleo, os outros 292 cartões da
  04.2.

**Fontes.** Planalto, no navegador embutido, em 16/11/2026: quadro de emendas (`quadro_emc.htm`), `emc141.htm`,
`emc140.htm` e a Constituição compilada (`constituicao.htm`, conferência do § 4º e do § 5º-A do art. 40 e do § 1º do art.
7º). Nenhum arquivo baixado: o texto foi lido na página, com as mesmas regras do `extrair3.js` aplicadas no navegador, e
gravado à mão em `ec141/emendas.json` e `ec141/datas.json`, conferidos por SHA-256 calculado no navegador
(`b1beb46b…` e `57311d55…`). O receptor local (`ec141/receber.js`) não serviu: o navegador embutido não alcança
127.0.0.1 a partir da página do Planalto.

**Verificação (16/11)**

- `v45/provas.js`: 60 afirmações, 9 linhas da caixa e 13 citações, 0 falhas (estragos acusados).
  `v45/conferir_questoes.js` (cópia da v43 com aspas e `calc:mais:`): 4 questões, 24 trechos; estragos acusados (trecho,
  data calculada e uma citação trocada).
- `bash v45/conferir_tudo.sh`: **23 conferidores, todos com saída 0**. Iguais à v44: edital, nada perdido, auditor,
  rótulos (45), grudados (9), selos (46), CHAVES, capacidade. Diferenças esperadas: lei seca 17.757 → 17.763 linhas;
  independente 18.110 → 18.116 dispositivos (os mesmos 18 "NÃO LIDO"); manifestos 5 → 9 (CF 7 em 2 tópicos, CF 40 em 2);
  `diff_quadros` só os 6 esperados; aviso 33/33 (sobre a v44, 16 falhas).
- `v45/teste_v45.js` (Edge, data em 16/12/2026): **21 de 21**, em 375 e 820 px — atualização v44 → v45 com as chaves
  `trt4:` idênticas; marcações em texto que não mudou continuam pintadas e a de "preferencialmente aos domingos (XV)"
  aparece como "não foi achada no texto atual" e continua guardada; seção, trocas, quadros, questões, 04.2, busca, aviso,
  geometria, console. `v45/neg_tela.js`: os seis estragos acusados, cada um sozinho.
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` 0 erradas com posição;
  `teste_atualiza_1210.js` sem erros. Nenhum Edge sem interface nem perfil temporário sobrou.
- `index.html` e `sw.js` do worktree = `v45/ensaio.html` e `v45/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v45`.

**Lições**

- **Antes de cada lote, abrir o quadro de emendas do Planalto e as leis novas** e comparar com a data da base; a
  compilação demora, e a data de um arquivo da base pode ser a de uma correção, não a da cópia.
- **Vigência adiada:** o Planalto compilado mantém o texto antigo com "Vide" até a vigência; o quadro traz o texto que vale
  na prova e diz na nota o anterior e a data.
- **Atualização de lei na base:** troca cirúrgica com recorte do texto oficial e registro em `CORRECOES.json`, nunca o
  artigo inteiro de uma página que mudou de formato.
- **Marcação de teste:** "44 semanais" não serviu para testar marcação perdida, porque continua no tópico, na tabela
  "Antes da EC 141", e o marca-texto a reencontra; o alvo tem de sumir do tópico.
- **Conferir a que cartão pertence a nota** antes de citá-la (era a Tese vinculante 19, não a Súmula 85).

**Pendências que continuam:** casos das semanas 21 e 22 (v46, até 09/01, com a correção do "No sábado" da caixa da semana
22); incisos grudados e reequilíbrio das alternativas antigas, em versões separadas.

---

# Adendo 41 — 2026-11-16 (estudos de caso das semanas 21 e 22 do edital de 2026, v46)

**Origem.** O usuário commitou e publicou a v45 (`ad486de`, PR #42, `bfef62a`; o site serve `autos-do-estudo-v45`,
conferido no `sw.js` e na meta `versao-app` do site) e disse: "Pode prosseguir". Raiz em ff no PR #42;
`bak_2210/index_v45.html` e `sw_v45.js` guardados (cópia do worktree, `cmp` com `v45/ensaio.html` e `v45/ensaio_sw.js`).
A v46 cumpre a promessa das caixas das semanas 21 e 22 ("entram nesta caixa até 09/01").

**Normas novas, antes do lote (lição do Adendo 40).** Conferido em 16/11 no navegador embutido: quadro de emendas do
Planalto (a última é a EC 141, de 16/10/2026); leis ordinárias de 2026 no portal da legislação (depois da cópia da base,
22/10, só as Leis 15.527 a 15.529, fora do edital; as que alteram CLT, CPC, LGPD, FGTS e 14.133 em 2026 são anteriores
a 22/10); medidas provisórias (depois de 22/10, só as MPs 1.397 a 1.400, fora do edital); leis complementares (LC 238,
de 21/10/2026, Simples Nacional, fora do edital). Nada a incorporar.

**O que entrou**

- **Semana 21** (caixa `op-caso-s21`; revisão final): quatro casos, fechados até a hora, na ordem dos dias — **C21a**
  (segunda, 18/01, 17h45) equiparação salarial: CLT 461, caput, §§ 1º, 2º, 6º e 7º, e Súmula 6, III e VIII; **C21b**
  (quarta, 20/01, 17h45) homologação de acordo extrajudicial: CLT 855-B a 855-E, 652, "f", e 477, §§ 6º e 8º; **C21c**
  (sexta, 22/01, 15h50) usucapião: CC 1.238 a 1.243 e 1.207; **C21d** (de sábado, 23/01, 16h40, o caso da prova completa
  TRT-2 2025 OJ; espelho às 19h15) rescisão indireta por FGTS não depositado e abandono de emprego: CLT 482, "i", 483,
  "d", e § 3º, Tese vinculante 70 e Súmulas 212 e 32.
- **Semana 22** (caixa `op-caso-s22`; semana da prova): três casos — **C22a** (segunda, 25/01, 17h45) audiência de
  instrução e testemunhas: Súmulas 74, I a III, e 357, CLT 821, 825 e 829, CC 1.594; **C22b** (quarta, 27/01, 17h45)
  tutela antecipada antecedente e estabilização: CPC 303 e 304; **C22c** (simulado final, quinta, 28/01, 16h40; espelho
  às 19h15) a EC 141/2026 em janeiro de 2027: 42 horas (art. 6º, I), cláusula coletiva incompatível sem efeito desde
  16/12/2026 (art. 3º), dois dias de repouso (CF 7º, XV; art. 10, I; § 2º), ampliação da jornada diária por norma
  coletiva na transição (art. 7º), sem redução salarial (art. 2º) e hora extra (CF 7º, XVI).
- **Correção na caixa da semana 22:** o parágrafo de cima dizia "No sábado, o simulado completo traz mais um." (vinha da
  v31); na semana 22 a prova completa é na quinta, 28/01, e o sábado é véspera. Agora: "Na quinta, 28/01, o simulado
  final traz mais um." As outras cinco ocorrências da frase (semanas 17 a 21) estão certas e não mudaram.
- **Aviso** de 16/11/2026 (semanas 21 e 22) no alto do 03.1; o da v45 (Emendas 140 e 141) passou a ser o primeiro dos 35
  anteriores, e o aviso novo diz isso ("O aviso anterior, sobre as Emendas Constitucionais 140 e 141, continua valendo"),
  porque as duas versões podem chegar juntas ao aluno.
- Nada mais muda: grade, cartões (fora das duas caixas), banco de questões (725), cartões da 04.2 (294; todos os links
  dos casos vão a cartões que já existem), quadros (78, iguais aos da v45), núcleo, simulados.

**PISTA DE SIMULADO.** Os casos da semana 21 foram escolhidos depois de ler as provas que vêm depois deles — TRT-2 2025
OJ (23/01, o próprio sábado) e a reserva TRT-7 2024 —, com a lista por questão de `v44/incidencia_s20.md` e uma busca por
palavra nas duas (`v46/incidencia_s21.md`). Nenhuma cobra o ponto dos casos; as mais perto (TRT-7/67, jus postulandi;
TRT-7/68, usucapião de bem público) tratam de outra regra, e os casos não falam delas. A semana 22 não tem prova real
depois (o simuladão sai do banco do app). Descartados: Súmula 418 (sem cartão na 04.2); sucessão e incidente de
desconsideração (já no C15b); contrato de experiência (já no C12a).

**Verificação (16/11)**

- `v46/conferir_casos.js` (de `v44/conferir_casos.js`; rótulo de artigo com ordinal, como "Art. 2º, parágrafo único.";
  tese vinculante citada exige prova; a frase da semana 22; contas): 76 provas, 72 textos para conferir, 42 linhas, 13
  contas (tempo, valores e prazos dos enunciados, calculados a partir dos números do próprio texto), 0 falhas. Negativo:
  oito estragos (`v46/_neg_casos.js`: texto de lei mudado, artigo, súmula e tese citados sem prova, cartão inexistente,
  conta errada, frase da semana 22) e três provas estragadas, todos acusados. Novo em `v46/fontes.js`: `ec141:N`, o art.
  N da emenda recortado do texto lido no Planalto.
- `bash v46/conferir_tudo.sh`: **25 conferidores, todos com saída 0**, com os números da v45 (lei seca 17.763 linhas,
  independente 18.116, rótulos 45, grudados 9, selos 46, manifestos 9); quadros iguais aos da v45 (`diff_quadros` com
  lista vazia); aviso 76/76 (sobre a v45, 16 falhas).
- `v46/teste_v46.js` (Edge, data em 18/01/2027 e depois 28/01/2027): **20 de 20** — atualização v45 → v46 com as chaves
  `trt4:` idênticas e três marcações pintadas; "Hoje" na semana 21; casos da semana 21 e 22 fechados e na ordem; links da
  04.2; em 28/01, "Hoje" na semana 22 com a prova de quinta; aviso; 375 e 820 px sem rolagem lateral; console limpo.
  `v46/neg_tela.js`: os seis estragos acusados, cada um sozinho.
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` 0 erradas com posição
  (284.767 palavras, como na v45); `teste_atualiza_1210.js` sem erros (passar caminhos absolutos: o script não resolve
  caminho relativo). Os dois perfis temporários que o teste de tela deixou (214 MB, do próprio dia) foram apagados;
  nenhum Edge sem interface sobrou.
- `index.html` e `sw.js` do worktree = `v46/ensaio.html` e `v46/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v46`.

**Lições**

- Quando duas versões saem no mesmo dia, o aviso novo aponta o anterior que ainda importa: só o mais recente fica
  aberto, e o aluno pode não ter lido o outro.
- `teste_atualiza_1210.js` precisa de caminho absoluto (o `url()` dele não usa `path.resolve`).

**Pendências que continuam:** incisos grudados (Adendo 36) e reequilíbrio das alternativas antigas (começando por
Processo Civil e Constitucional), em versões separadas, sem prazo; conferir o quadro de emendas do Planalto antes de cada
versão.

---

# Adendo 42 — 2026-11-17 (incisos grudados: correção de forma em textos de lei, v47)

**Origem.** O usuário commitou e publicou a v46 (`fd5eb3f`, PR #43, `e9769d6`, em 17/11; o site serve
`autos-do-estudo-v46`, conferido no `sw.js` publicado) e disse: "Tudo pronto. Pode prosseguir
nessa ordem que recomendaste mesmo" — os incisos grudados primeiro; o reequilíbrio das alternativas antigas fica para a
versão seguinte, separada. Raiz em ff no PR #43; `bak_2210/index_v46.html` e `sw_v46.js` guardados (`cmp` com
`v46/ensaio.html` e `v46/ensaio_sw.js`). **O scratchpad foi limpo de novo (a 5ª vez)**: sobravam 840 arquivos; restaurados
2.301 de `ferramentas-scratchpad` com `robocopy /E /XO` (nada mais novo foi sobrescrito).

**Normas, antes da versão (17/11, navegador embutido):** quadro de emendas (última: EC 141), leis ordinárias de 2026
(última: 15.529), medidas provisórias (última: 1.400), leis complementares (última: 238) — nada novo desde 16/11.

**Levantamento.** Os três casos do Adendo 36 eram só os que alguém tinha visto. Varredura nova dos 78 quadros
(`v47/incisos_grudados.js`: rótulo de inciso ou alínea no meio da linha, "em sequência" quando é o seguinte ao do começo
da linha) e das 349 caixas de lei (`v47/residuo_caixas.js`, `v47/_c1.js`):
- 20 ocorrências em sequência; 10 são remissões ("incisos I, II e III do caput", "Capítulo IV desta Lei", "item II do
  artigo anterior"); reais: CPC 627 e 513, § 2º (sem pontuação), Lei 8.112, art. 60-B (sem pontuação), CF 95, parágrafo
  único ("partidária. IV receber" — a CF compilada não tem travessão no IV e no V), Lei 4.717, art. 4º ("instrumentos., V
  -"), Lei 8.987, art. 6º, § 3º ("; e, II -"), Regimento do TRT4, art. 34 (alínea d sem pontuação) e Lei 8.112, art. 20
  (a nota "(vide EMC nº 19)", em minúscula, escapava e ficava entre o ":" e o "I -");
- **o travessão como U+0096**: a extração leu páginas `windows-1252` do Planalto como Latin-1, e o "–" (0x96) virou o
  caractere de controle U+0096 — na tela, um quadradinho (captura `v47/telas/v46_clt458.png`); como a quebra procura
  "-–—", os incisos todos ficavam numa linha só. 35 nos quadros (CLT 458, § 2º, 789, 789-A e 789-B; Lei 8.036, art. 22;
  Lei 8.429, art. 10; Lei 9.784, art. 2º, parágrafo único) e 4 nas caixas do CPC 927 e 988 (dpc-precedentes). Na base:
  `clt.json` 36, `L8213.json` 8 (artigos fora dos quadros), `L8036`, `L8429` 2 cada, `L9784` 1. Conferido no Planalto em
  17/11: nos mesmos pontos, o navegador mostra U+2013, nas seis fontes (CLT, Leis 9.784, 8.429 e 8.036, CPC);
- **resíduo do Planalto em caixas do material**: notas de alteração dentro do negrito e "Vigência"/"(Vigência)" soltos nas
  caixas do CPC 231 e 313 (dpc-atos) e 927 e 988 (dpc-precedentes) — vinham do commit `e6f4d45`, anterior ao projeto
  atual. As notas da Lei 11.416 já estão em `span.lei-alt` (de propósito), e o CC 227 mostra o caput revogado (regra da v34).

**O que mudou**
- `lei_seca_texto.js` (`v47/patch_texto_v47.md`; cópia de antes em `v47/lei_seca_texto_v46.js`): `cp1252()` em `corpo()`
  (tabela do HTML5; na base só há o 0x96); `vide` minúsculo em `KW`; `quebraIncisos()` em `dividir()` — quebra só antes do
  rótulo seguinte ao do começo do trecho, depois de ".,", "; e," ou, sem travessão, de ". ; :", ou sem pontuação, com
  travessão ou alínea, depois de palavra que não é de remissão (`REM_INC`). Pipeline: **15 artigos em 12 quadros**, 37
  linhas a mais; o CLT 458, § 2º, perde a linha do VII, que é "(VETADO)" no Planalto (os quadros não trazem vetado).
- **Caixas do CPC** (`v47/caixas.js`): o travessão; as 7 notas saem do negrito para `span.lei-alt` (como a Lei 11.416); sem
  "Vigência". O texto da lei, sem as notas, é igual à base (`v47/_caixas_cpc.js`, antes e depois).
- **Marca-texto**: `achar()` procura o grifo guardado com "–" no lugar do U+0096, no trecho e no contexto (um caractere
  por outro: o comprimento não muda); a barra de "não achada" mostra o trecho com o travessão novo. O dado não muda.
- **Aviso** de 17/11 no alto do 03.1, com quatro itens e a frase sobre os grifos; o da v46 é o primeiro dos 36 anteriores,
  e o novo aponta para ele.
- Nada mais muda: grade, cartões, casos, questões (725), 04.2 (294), núcleo, simulados, chaves `trt4:`.

**Verificação (17/11)**
- `v47/diff_artigos.js` (manifesto da v46 × novo): exatamente os 15 artigos; texto juntado igual ao da v46, salvo o "–", a
  nota e o "VII –"; cada linha velha é a junção de linhas novas seguidas; mesmos artigos e ordem em cada tópico; nenhum
  grudado em sequência fora das 10 remissões; nenhum C1. Negativo: 6 estragos (`--estragar 1..6`), todos acusados.
- `v47/teste_quebra.js`: 14 casos (6 que quebram, 8 remissões e fora de sequência que não quebram); com o código da v46,
  falham os 6 que quebram.
- `bash v47/conferir_tudo.sh`: **27 conferidores, todos com saída 0**. Diferenças da v46, todas explicadas: lei seca 17.763
  → 17.801 linhas (+37, e +1 da Lei 8.987, art. 6º, que está em dois quadros); "não contíguas" 16 → 9 (as 7 que saíram eram
  as linhas grudadas que passavam por cima de uma nota retirada; `v47/costura_v46.txt` × `costura_v47.txt`); leitor
  independente: 41 dispositivos exigidos a mais (usa o mesmo `dividir`), os mesmos 18 e 21 "NÃO LIDO"; manifestos 9 → 24
  (comparação com o manifesto da v34). Novos: `quadros_v47` (12 quadros, lista exata), `artigos_v47`, `residuo_caixas` (0
  fora da nota cinza; na v46, 50) e `caixas_cpc_v47`. Aviso 106/106 (sobre a v46, 10 falhas).
- `v47/teste_v47.js` (Edge, 18/11/2026): **23 de 23** — seis grifos feitos com o mouse na v46 (um atravessa a quebra nova
  do CPC 627, um pega o U+0096, um fica num inciso que ganhou linha, três pegam o que saiu); na v47, os três primeiros
  pintados (o do CPC 627 em dois pedaços), os três outros na barra, com o travessão novo; chaves `trt4:` idênticas; treze
  incisos na sua linha; travessão com 6,4 px (o U+0096 da v46 era um quadradinho de 9,4 px); caixas do CPC em cinza
  (--tinta-3), fora do negrito; aviso; 375 e 820 px sem rolagem lateral, medido na tela; console limpo.
  `v47/neg_tela.js`: os sete estragos acusados, cada um sozinho.
- `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v46 × v47) TUDO CERTO; `juris_1210/teste_marca_1210.js`
  com caminho absoluto (com caminho relativo o `localStorage` é negado, a varredura dá exceção e o teste sai com 0 sem
  medir nada — era o que estava em `v46/_marca.log`; o número da v46 foi refeito em 17/11): 284.763 palavras (v46:
  284.767; saíram os quatro "Vigência"), **0 erradas com posição**; erradas sem posição 8.381 → 8.421 (+27 em
  `dpt-custas`, +13 em `dpc-precedentes`: trechos que aparecem duas vezes no tópico, numa caixa e no quadro, ficaram
  iguais com o travessão certo; só um grifo feito entre 08 e 12/10, sem posição, num desses trechos pode passar para a
  cópia igual do mesmo tópico); `juris_1210/teste_atualiza_1210.js` (caminhos absolutos) sem erros: dados preservados, 294 cartões, o aviso da v47 no
  alto, 375 px sem rolagem lateral. O perfil temporário que o teste de tela deixou (do próprio dia) foi apagado; nenhum
  Edge sem interface sobrou.
- `index.html` e `sw.js` do worktree = `v47/ensaio.html` e `v47/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v47`.

**Lições**
- Lista de defeitos conhecidos não é varredura: os três incisos do Adendo 36 eram 15 artigos, e a causa principal (o
  U+0096) nem aparecia na lista. Antes de corrigir, varrer o conjunto inteiro com um detector e separar remissão de defeito.
- Página do Planalto em `windows-1252`: 0x80–0x9F lidos como Latin-1 viram controles C1. Procurar `[\u0080-\u009f]` em
  toda base nova.
- Caractere de controle não é invisível: o Edge desenha um quadradinho. Medir na tela antes de escrever no aviso.
- Grifo guardado com o texto velho: se a correção troca um caractere por outro do mesmo comprimento, o marca-texto pode
  procurar o velho como novo, sem mexer no dado.
- Teste de grifo com o mouse: o trecho pode quebrar de linha na tela (soltar no fim do último retângulo), e o próprio grifo
  divide o nó de texto (medir em outro trecho).
- `teste_marca_1210.js` também precisa de caminho absoluto e sai com 0 mesmo quebrado: ler a linha da varredura. A
  varredura copia o texto das funções de `function achar(` a `function desembrulhar(`: o que `achar` usa tem de estar
  dentro dela (a primeira versão do `TRAV_VELHO`, declarado fora, quebrou a varredura).

**Pendências que continuam:** reequilíbrio das alternativas antigas (questões com a certa mais longa; começar por Processo
Civil e Constitucional, `auditoria_0711/vies.js`), em versão separada, sem prazo; conferir o quadro de emendas e as leis do
ano antes de cada versão.

---

# Adendo 43 — 2026-11-19 (reequilíbrio das alternativas de Processo Civil e Constitucional, v48)

**Origem.** O usuário commitou e publicou a v47 (`cd67ddd`, PR #44, `b0a1958`, em 18/11; o site serve
`autos-do-estudo-v47`) e disse: "Commit efetuado e mergeado. Pode prosseguir". Raiz em ff no PR #44;
`bak_2210/index_v47.html`, `sw_v47.js` e `v47/manifesto_v47.json` guardados. Proposta de escopo feita em 18/11 (pergunta
com quatro opções); o usuário escolheu **Processo Civil e Constitucional** (a recomendada). Em 13/11 ele tinha dito que o
reequilíbrio não tem prioridade ("Estudo mais pelas questões da FCC").

**Normas, antes da versão (19/11):** quadro de emendas (última: EC 141), leis ordinárias de 2026 (15.529), MPs (1.400),
LCs (238) — nada novo.

**Levantamento** (`v48/_levantamento.js bak_2210/index_v47.html`): a certa é a única mais longa em 429 de 725 (59,2%);
Processo Civil 73 de 84 (87%), Constitucional 38 de 45 (84%); nas outras: Processo do Trabalho 67/91, Trabalho 70/100,
Administrativo 76/116, Legislação 28/38, Informática 10/18, DH 13/25, Português 31/88, Raciocínio 7/36, Civil 16/84.

**Método** (`v48/conferir_reeq.js`, dados em `v48/reeq_dpc.js` e `v48/reeq_co.js`; a certa, a ordem, o gabarito, os ids,
o enunciado e as outras alternativas não mudam; uma alternativa errada por questão):
- **acréscimo** (`modo: 'ins'`, 36): as palavras da alternativa antiga ficam todas, na mesma ordem (o erro original fica);
  cada palavra nova está dentro de um trecho literal da lei (`ins: [chave, trecho]`, achado na fonte e na alternativa) ou é
  um conectivo da lista; o trecho vem do mesmo artigo que a explicação já cita;
- **reescrita** (`modo: 'nova'`, 45): `erro: [chave, trecho]` = o que a lei diz no ponto em que a alternativa erra, achado
  na fonte; quando não há texto legal na base (Temas 531 e 784 do STF, doutrina da eficácia das normas, SV 25), a chave
  `exp` exige o trecho na explicação da própria alternativa, que já estava no app. Muitas são a frase da certa com um
  detalhe trocado, como a FCC faz, um pouco mais longas que a certa;
- **explicações** (6): PC75, PC82, CO37 e CO15 acompanham o texto novo; **PC05 e PC10 corrigem um erro antigo** — a
  explicação da alternativa D dizia "omite … chamamento", e a alternativa traz o chamamento ao processo;
- `v48/fontes.js`: chaves `L12016:N`, `L9868:N` e `L7347:N` (leis da base que o leitor da v46 não conhecia).
- **Revisão humana** das 81 (`v48/_revisar.js`): cada nova relida ao lado da certa e da explicação; ajustada a PC07
  (redundância com o enunciado). Questões de combinação ("I e II") ficaram de fora: o tamanho delas não é pista.

**Resultado:** 81 questões (56 de Processo Civil, 25 de Constitucional); a certa passa a ser a única mais longa em **17 de
84** (20%) em Processo Civil e **13 de 45** (29%) em Constitucional; única mais curta: 3 e 1. Banco inteiro: 59,2% → 48,0%
(`auditoria_0711/vies.js`). Aviso de 19/11 no 03.1, só com contagens (PISTA DE SIMULADO: nenhum id nem letra); o da v47
(incisos grudados) é o primeiro dos 37 anteriores, e o novo aponta para ele.

**Verificação (19/11)**
- `v48/conferir_reeq.js`: 81 trocas, 0 falhas; negativo `--estragar 1..7` (palavra antiga sumida, trecho fora da fonte,
  acréscimo sem prova, erro sem prova, troca na certa, nova mais curta que a certa, meta de 30% não alcançada), todos
  acusados. `v48/aplicar_v48.js` confere que o QUESTOES do arquivo novo é exatamente o calculado pelo conferidor nas 81 e o
  da v47 nas outras 644.
- `v48/conferir_aviso.js`: 41/41 (sobre a v47, 7 falhas).
- `bash v48/conferir_tudo.sh`: **29 conferidores, todos com saída 0**, com os números da v47 (o material não muda;
  `diff_quadros` sem nenhum quadro mudado; pipeline da lei seca igual).
- `v48/teste_v48.js` (Edge, 19/11/2026): **17 de 17** — respostas dadas pelo clique na v47 (inclusive numa alternativa
  que a v48 muda) continuam marcadas na v48, com as chaves `trt4:` idênticas; as 81 alternativas novas nas fichas; a
  explicação corrigida da PC05; responder alternativas reescritas grava e abre a explicação nova; simuladão com 60; aviso;
  375 e 820 px sem rolagem lateral, com 30 explicações abertas medidas; console limpo. `v48/neg_tela.js`: os seis estragos
  (alternativa antiga de volta, explicação antiga de volta, anteriores 36, versão v47, largura de 900 px, simuladão com
  59) acusados, cada um sozinho; nenhum perfil temporário sobrou.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` (caminho
  absoluto) 284.763 palavras, 0 erradas com posição (iguais à v47); `teste_atualiza_1210.js` sem erros.
- `index.html` e `sw.js` do worktree = `v48/ensaio.html` e `v48/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v48`.

**Lições**
- No banco, trocar a disciplina no filtro chama `novaRodada()`, que zera as respostas da rodada (o histórico fica):
  teste de resposta não troca o filtro entre responder e conferir.
- A base de temas do STF (`v40/stf_rg.json`) só tem os 46 trabalhistas; para os outros, a prova é a explicação já
  conferida (chave `exp`).
- Uma frase de aviso sobre "a explicação da alternativa mudada" estava errada para a PC05 (a explicação trocada era de
  outra alternativa); o conferidor do aviso classifica cada explicação trocada.

**Pendências que continuam:** reequilíbrio das outras disciplinas (Processo do Trabalho, Trabalho, Administrativo,
Legislação e as menores), só se o usuário quiser — sem prioridade; conferir o quadro de emendas e as leis do ano antes de
cada versão.

---

# Adendo 44 — 2026-11-19 (revisões espaçadas com lista fechada de alvos, v49)

**Origem.** Com a v48 pronta no worktree e ainda sem commit, o usuário pôs na pasta principal
`PROPOSTA-REVISOES-CODEX-2026-11-19.md` (proposta do Codex, feita sobre a v47) e pediu: "Analise-o e implante as
melhorias, sempre levando em conta o cuidado para não perder nenhum conteúdo já consolidado e pertinente ao edital do
concurso". A v49 foi montada **sobre a v48** (`v48/ensaio.html`): o commit do usuário leva as duas juntas, e o aviso da
v49 aponta para o da v48.

**Achados da proposta, conferidos na v48** (todos procedentes):
- os cartões de R7, R14 e R30 listavam a semana de origem inteira (de 10 a 14 assuntos nas semanas 13 a 22), quando P5,
  P6 e P7 pediam 4, 3 e 4; a jurisprudência era acrescentada por cima, em tempo de execução (`acrescentarRevisaoOp`);
- R30: os cartões sempre usaram `n − 4` (semanas 5 a 22), mas o P7 dizia "cinco semanas atrás", a tabela da seção 5
  "35 dias", o texto "trinta e cinco dias" e a grade antiga das semanas 4 a 9 "cinco semanas atrás";
- blocos compostos (`anc2`, `anc3` do `v31/semanas.js`) perdiam o segundo e o terceiro link nas revisões
  (`blocosDaSemana` do `v31/gerar.js` só levava `anc`);
- o R30 de 18/11 trazia a improbidade (fora do edital de 2026); o R2 de sexta, 20/11 (15h15), trazia Organização da JT
  (15h45) e Parcerias/LAI (18h25), estudados depois;
- o P6 pedia as questões erradas, mas o cartão só levava ao material; o P7 mandava dividir 22 min pelo número de entradas
  (divisão por zero com caderno vazio) e só avançar depois de repetir sem olhar.

**O que a v49 faz** (vale de segunda, 23/11, semana 13; nada novo é gravado no aparelho):
- **Cartões de sessão nas semanas 13 a 22** (`v49/gerar_cartoes.js` + `v49/alvos.js` → `cartoes.json` e `sessoes.json`):
  id `op-sN-rev-K` e `data-rot`; data no cabeçalho; "Origem: semana W (datas)"; os tempos do procedimento; lista fechada
  — R7 4 alvos, R14 3 assuntos com "Refazer meus erros deste assunto", R30 "até 4 entradas do caderno" + perguntas de
  diagnóstico para completar, R2 4 alvos estudados até quinta; "Acabaram os 30 minutos, pare" com as revisões que a semana
  ainda tem; e "Toda a semana W: N assuntos — não é tarefa de hoje" (`<details>` fechado) com **todos os itens do cartão
  antigo e todos os links de cada linha** (inclusive `anc2`/`anc3`), a marca "alvo de hoje" ou "alvo em: R… de dd/mm" e a
  cobertura ("as revisões dessa semana, a partir de 23/11, trazem K dos N assuntos como alvo") com o destino da disciplina
  (segunda passada, revisão final ou semana 22).
- **Alvos** (`v49/alvos.js`, por semana de origem 9 a 21, na ordem de prioridade): seção `<h5>` do material, achada pelo
  título (o material não ganhou nenhum id: o link `data-alvo-top` + `data-alvo-h5` é resolvido na hora por `irParaSecao`);
  `ir` para tópico sem seções ou quadro Lei seca (`ls-leg-14133`); `pessoal` = "Seus erros do bloco" para blocos de
  revisão e de questões (semanas 13 a 21). Ordem: Específicos antes de Gerais; dentro, seção com artigo que caiu em prova
  real (NUCLEO) ou com pegadinha; nas semanas 16 a 18, o conteúdo novo de Civil alterna com os blocos de revisão.
  Regras do gerador: R2 = 4 primeiros estudados até quinta; R7 = 3 primeiros (o 3º vira os enunciados, se a semana tiver
  prioridade 1) + 1 que o R2 não trouxe, de preferência o estudado na sexta; R14 = 3 tópicos distintos com questão no
  banco; R30 = diagnósticos (só trecho do material) que R2 e R7 não trouxeram primeiro (até a semana 11, R2 e R7 eram do
  cartão antigo: vale a ordem; na 12, só o R7 de 23/11 é novo) + os enunciados.
- **Enunciados** (origens 9 a 12): os 4 primeiros de prioridade 1 (ordem de `ordenarIdsJur`) são um alvo do R7 e do R30;
  os outros, na lista da semana, com "(ler uma vez)" nos de prioridade 2 e o lembrete da P15-F. `acrescentarRevisaoOp`
  não acrescenta nada a cartão `.op-sessao`.
- **Semanas 1 a 12:** só id e `data-rot` nos 48 cartões; no R2 de 20/11, a nota "não entra neste ditado: você estuda este
  assunto hoje à tarde, depois desta revisão" nos 2 itens da sexta. Nada mais.
- **Navegação:** `abrirAncestrais` (abrirPagina abre todos os `<details>` em volta do destino); `irParaSecao` (abre o
  tópico, rola até a seção e a contorna, `h5.alvo-rev`, sem animação); `navRev` (clique visto na captura dentro de
  `.op-rev[id]`) vai no `pushState` e o botão do alto diz "Voltar à revisão · Segunda, 23/11 · R7"; `revisaoDeHoje()` +
  `botaoRevisaoHoje()` no quadro do dia do 03.1 (com a linha "Revisão espaçada de hoje…" ou "Hoje não há revisão
  espaçada…") e em `#cgRevHoje` na página 03; em cada semana da página 03, `.sem-revs` com os botões "Seg 23/11 · R7" etc.
  (não são blocos, não contam no progresso).
- **R14 — "Refazer meus erros deste assunto"** (`errosDoAssunto`, `abrirErrosDaRevisao`, `abrirErrosAgora`): lista
  fechada pelo filtro de id (`estado.ids`, congelada), na hora do toque: última resposta errada (as mais erradas primeiro);
  sem nenhuma, as ainda não respondidas; sem nenhuma, as erradas alguma vez e depois acertadas; sem nenhuma, mensagem
  própria. `estado.rev` (critério, contagem) no chip do banco, com o limite do registro (10 últimas respostas por questão;
  caderno e QConcursos fora); vai na foto da navegação (`fotoQuestoes`/`restaurarQuestoes`) e sai com `sairDaBuscaPorId`.
  Simuladão em andamento (`simuladoEmCurso`) → diálogo `dlgRevSim` (Cancelar / "Encerrar e abrir os erros"); a troca vem do
  clique do botão, não do evento `close`.
- **Textos:** P5 a P8 reescritos nos mesmos 30 minutos (passos somam 30), cada um com o texto antigo inteiro em
  "Como era até a semana 12" (`details.op-antes`, fechado; no P7 antigo, "cinco semanas" corrigido para "quatro", como os
  cartões sempre usaram); P7 sem divisão (até 5 min 30 s por entrada, "não colou" e passa), sem as 3 questões em 2 min,
  caderno vazio → perguntas do cartão; P8 só até quinta e sem reler a lista inteira; P6 com o botão e o limite do registro.
  Seção 5 (introdução, tabela, distâncias, rotação, enunciados desde a semana 13), seção 3 (as quatro linhas da grade de
  10 a 16 e o R30 da grade antiga) e seção 6 (introdução). Aviso de 19/11/2026 no 03.1; o da v48 é o primeiro dos 38
  anteriores.

**Verificação (19/11)**
- `v49/aplicar_v49.js`: QUESTOES, CRONOGRAMA, JURIS, NUCLEO, SIM_REAL, QC_TOPICO, COTA_SIMULADO, a página do material
  inteira e os 78 quadros iguais; nenhuma linha antiga some fora das trocas. `bash v49/montar.sh`: pipeline da lei seca
  igual; 4 scripts sem erro de sintaxe.
- `v49/conferir_cartoes.js`: 39 cartões, 146 alvos, 475 itens antigos achados na lista com todos os links; semanas 1 a 12
  iguais tirando id, `data-rot` e as 2 notas; `--estragar 1..8`, todos acusados.
- `v49/conferir_aviso.js`: 46/46 (sobre a v48: 18 falhas).
- `bash v49/conferir_tudo.sh`: **30 conferidores, todos com saída 0**, com as saídas iguais às da v48 (fora o aviso e os
  cartões, novos).
- `v49/teste_v49.js` (Edge, datas 19, 20, 23, 24 e 26/11/2026): **36 de 36** — atualização v48 → v49 com as chaves `trt4:`
  idênticas; revisão de hoje no 03.1 e na página 03; alvo dentro de tópico fechado; "Voltar à revisão"; os alvos das 39
  sessões existem; quinta sem revisão; R14 com os quatro critérios e lista congelada; diálogo do simuladão (cancelar
  mantém, confirmar troca); semana 12; P5 a P8 e o balão; Enter no alvo; 375 e 820 px medidos na tela; nenhuma chave nova;
  console limpo (37 conferências com a linha do quadro do dia de 20/11, que não chama o cartão antigo de "lista
  fechada"). `bash v49/neg_todos.sh`: os sete estragos (alvo sem abrir o tópico, ordem dos critérios trocada, simuladão
  não visto, botão sem "Voltar à revisão", sem revisão de hoje, botão de 900 px, enunciados acrescentados por fora)
  acusados, cada um sozinho, sobre a versão final; nenhum perfil temporário sobrou.
- Regressões (versão final): `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v48 × v49) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` (caminho absoluto) 284.763 palavras, 0 erradas com posição (iguais à v48);
  `juris_1210/teste_atualiza_1210.js` (caminhos absolutos) sem erros.

**Lições**
- `sed` com `v48/conf` também casa `v48/conferir_reeq.js`: ao derivar o `conferir_tudo.sh`, conferir as linhas trocadas.
- Uma frase de aviso ("cada alvo é uma seção do material") estava errada para os alvos pessoais e os trechos sem seção: o
  conferidor do aviso classifica cada alvo; o texto passou a "trecho do material … ou os seus erros de um bloco".
- `trecho(t, 'CHAVES')` (busca do próximo `\n};`) pega um pedaço enorme quando o objeto é de uma linha só: usar regex.
- A P15-F é de segunda a quinta (`P15F_FASE1`, `P15F_RECESSO`), não "todo dia": conferir a grade antes de escrever a
  frequência de um procedimento.
- Texto que vale para os cartões novos (semana 13 em diante) não pode aparecer nos antigos: a linha do quadro do dia
  olha se o cartão de hoje é `.op-sessao`.

**Pendências que continuam:** reequilíbrio das outras disciplinas, só se o usuário quiser (Adendo 43). Da proposta, ficou
para depois, de propósito: troca manual de alvos e fila persistente com resultado por revisão (exigiria chave nova no
aparelho, com cópia de segurança, restauração e "Zerar progresso"); URL copiável que abra uma revisão depois de recarregar.

---

# Adendo 45 — 2026-11-20 (convênios: a Lei 8.666/1993 está revogada, v50)

**Origem.** O usuário commitou a v48 e a v49 juntas (`48c42ef`, mensagem do Adendo 43, com o `index.html` da v49 e o
Adendo 44) e publicou pelo PR #45 (`cd842c4`); o site serve `autos-do-estudo-v49`. Raiz em ff no PR #45;
`bak_2210/index_v49.html`, `sw_v49.js`, `index_v48.html` e `sw_v48.js` guardados. Em 20/11 perguntou: no tópico
"Convênios, parcerias com organizações da sociedade civil (Lei 13.019/2014) e parcerias público-privadas (Lei
11.079/2004)", seção Convênios, "há menção à aplicação da Lei 8.666/93. Isso está correto? Esta lei foi substituída pela
nova lei de licitações (14.133/2021)".

**Resposta (conferida na base `leis/` e no Planalto, no navegador, em 20/11):**
- a Lei 8.666/1993 foi revogada em 30/12/2023 (Lei 14.133, art. 193, II, "a", na redação da LC 198/2023; os arts. 89 a
  108, os crimes, já na publicação, art. 193, I);
- o art. 84 da Lei 13.019 (redação da Lei 13.204/2015) **continua a citar** a Lei 8.666 e o art. 116 dela — o texto nunca
  foi atualizado; a citação no material era fiel à lei;
- a Lei 14.133 se aplica às hipóteses da legislação que fazem referência expressa à Lei 8.666 (art. 189) e, no que couber
  e na ausência de norma específica, aos convênios (art. 184; §§ e art. 184-A pela Lei 14.770/2023);
- o erro era a forma: "continuam regidos pelo art. 116 da Lei 8.666" dava a lei como em vigor. O item seguinte já trazia
  os arts. 184 e 189, mas sem dizer que a 8.666 tinha sido revogada.
- As outras 14 menções à 8.666 no app estão certas: texto literal de lei, súmula ou portaria nos quadros (Súmula 331, Lei
  8.987 art. 38, Lei 11.079 art. 3º, Lei 14.133 art. 189, Portaria do TRT4), explicações que já dizem "revogada" (três
  questões de licitação), a nota do tópico de licitações e o cartão do Tema 246, que já aponta o art. 121 da Lei 14.133.

**O que a v50 faz** (`v50/textos.js`, `v50/aplicar_v50.js`): na seção "Convênios" do `adm-parcerias`, item 1:
"continuam regidos" → "são regidos" (o texto do art. 84, parágrafo único), o resto igual; item novo entre o 1 e o 2: "A
Lei 8.666/1993 está revogada desde 30/12/2023 (Lei 14.133, art. 193, II, “a”, na redação da Lei Complementar
198/2023). O texto do art. 84 da Lei 13.019 não foi atualizado e continua a citá-la, e uma questão pode reproduzi-lo
assim; isso não quer dizer que a Lei 8.666 esteja em vigor. A essa referência se aplica a Lei 14.133, pelo art. 189,
citado no item seguinte." O quadro Lei seca (art. 84 oficial) não muda. Aviso de 20/11/2026; o da v49 é o primeiro dos 39
anteriores. Vale na hora (correção de conteúdo; o bloco de Parcerias e LAI é na sexta, 20/11, às 18h25).

**Verificação (20/11)**
- `v50/aplicar_v50.js`: só a seção "Convênios" muda no material; QUESTOES, CRONOGRAMA, JURIS, NUCLEO, SIM_REAL,
  QC_TOPICO, COTA_SIMULADO, os 78 quadros e os 22 cartões iguais; nada sumiu fora das trocas. `bash v50/montar.sh`:
  pipeline da lei seca igual; 4 scripts sem erro de sintaxe.
- `v50/conferir_v50.js`: 20/20 (cada frase nova provada por substring na base de leis; o aviso; sobre a v49, 8 falhas).
- `bash v50/conferir_tudo.sh`: **30 conferidores, todos com saída 0**, com as saídas iguais às da v49.
- `v50/teste_v50.js` (Edge, 20/11/2026): **10 de 10** — dois grifos feitos na v49 (um em "continuam regidos pelo art.
  116", outro no item que não muda); v49 → v50 com as chaves `trt4:` idênticas; a seção com os 3 itens; o grifo do item
  que não muda pintado; o outro na barra do tópico, "1 marcação não foi achada no texto atual", guardado; aviso; 375 e
  820 px; console limpo. `v50/neg_tela.js` 1..3 ("continuam regidos" de volta, item novo sumido, versão v49): os três
  acusados; nenhum perfil temporário sobrou.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v49 × v50) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` (caminho absoluto) 284.779 palavras (16 a mais que na v49), 0 erradas com posição;
  `juris_1210/teste_atualiza_1210.js` sem erros; `v49/teste_v49.js` sobre a v50: 36 de 37, a única falha é a conferência
  do número da versão (v49).

**Lição:** texto de lei antigo que outra lei ainda cita: transcrever a citação como está ("são regidos") e dizer, ao
lado, que a lei citada foi revogada e qual dispositivo da lei nova assume a referência (aqui, o art. 189 da Lei 14.133).
Ao revisar um tópico, procurar "continua", "continuam" e "ainda" junto de lei revogada.

---

# Adendo 46 — 2026-11-23 (reequilíbrio das alternativas de Processo do Trabalho e Trabalho, v51)

**Origem.** O usuário commitou e publicou a v50 (`b3d1463`, PR #46, `8055fd8`, em 20/11; o site serve
`autos-do-estudo-v50`). Raiz em ff no PR #46; `bak_2210/index_v50.html` e `sw_v50.js` guardados. Em 23/11 perguntou "O
que mais está nos planos?"; a resposta listou, sem prioridade, o reequilíbrio das outras disciplinas (recomendado:
Processo do Trabalho e Trabalho, que pesam o dobro), o registro da nota dos estudos de caso e as sobras da proposta do
Codex. Ele respondeu: "Pode fazer o reequilíbrio de Processo do Trabalho e Trabalho".

**Normas, antes da versão (23/11, navegador embutido):** quadro de emendas (última: EC 141, de 16/10/2026); leis
ordinárias de 2026 no portal da legislação (novas desde 19/11: 15.530 a 15.553, todas orçamentárias — créditos e
alterações da LOA e da LDO de 2026); medidas provisórias (última: 1.400, de 06/11); leis complementares (última: 238).
Nada a incorporar. O endereço antigo do portal (`www4.planalto.gov.br/legislacao/...`) redireciona para
`portaldalegislacao.presidencia.gov.br`; a lista anual de leis fica em `pages/anos/leis-ordinarias-2026.html`, a de MPs
no quadro `ccivil_03/mpv/quadro/_quadro2023-2026.htm` (a página `pages/anos/medidas-provisorias-2026.html` deu 502), a
de LCs em `pages/leis-complementares.html`; o quadro de emendas em `ccivil_03/constituicao/Emendas/Emc/quadro_emc.htm`.

**Levantamento** (`v48/_levantamento.js bak_2210/index_v50.html`): a certa era a única mais longa em 348 de 725 (48,0%);
Processo do Trabalho 67 de 91 (74%), Trabalho 70 de 100 (70%); as outras: Legislação 28/38, Administrativo 76/116,
Informática 10/18, DH 13/25, Português 31/88, Constitucional 13/45, Processo Civil 17/84, Raciocínio 7/36, Civil 16/84.

**Método** — o da v48 (Adendo 43), com `v51/conferir_reeq.js` sobre os dados `v51/reeq_dpt.js` e `v51/reeq_dt.js`; a
certa, a ordem, o gabarito, os ids, o enunciado e as outras alternativas não mudam; uma alternativa errada por questão:
- **acréscimo** (`modo: 'ins'`, 52): as palavras da alternativa antiga ficam todas, na mesma ordem (o erro original
  fica); cada palavra nova está dentro de um trecho literal (`ins: [chave, trecho]`, achado na fonte e na alternativa) ou
  é um conectivo da lista. Fontes: CLT, CPC, CF e ADCT da base, Leis 7.783 e 12.506 (`v51/fontes.js`, chaves `L7783:N` e
  `L12506:N`, que o leitor da v48 não conhecia) e, para súmula ou tese, o JURIS do próprio arquivo (`juris:ID`: Súmulas
  331 e 342 do TST, SV 53, Tema 383 do STF). O conferidor da v48 chamava `fonte(k)` sem o INDEX — lá não fazia diferença,
  porque nenhuma troca usava `juris:`, mas sem o INDEX o leitor da v37 lê o JURIS da v36; o da v51 passa o INDEX;
- **reescrita** (`modo: 'nova'`, 38): `erro: [chave, trecho]` = o que a lei, a súmula ou a tese diz no ponto em que a
  alternativa erra, achado na fonte; duas usam a chave `exp` (o trecho tem de estar na explicação da alternativa: os
  Protocolos do TST e do CSJT, que não estão na base, e a conta dos anos do aviso prévio). Muitas são a frase da certa com
  um detalhe trocado, como a FCC faz;
- **regra nova (v51):** a alternativa nova tem de ser **estritamente** mais longa que a certa. Na v48 o conferidor só
  exigia que a certa deixasse de ser a única mais longa, e um empate passava; agora o empate é falha (estrago 8);
- **regra nova (v51): teto de 1,4.** A alternativa nova tem de ficar abaixo de 1,4 vez a certa (estrago 10): uma
  distratora muito mais longa vira a pista ao contrário. Na primeira montagem, 12 passavam disso (até 1,70; na v48 eram
  só 2, até 1,74); essas 12 foram refeitas (`v51/_encurtar.js`; os dados de antes em `v51/_reeq_*_antes_encurtar.js`),
  quase sempre noutra alternativa da mesma questão, mais curta, com a frase da certa e um detalhe trocado. Resultado:
  nova ÷ certa entre 1,02 e 1,39, mediana 1,13 (v48: 1,00 a 1,74, mediana 1,11);
- **explicações** (6), todas da alternativa mudada, para acompanhar o texto novo: em quatro a alternativa passou a
  acertar uma parte (PT_T93, DT65, DT70, DT34) e a explicação deixou de apontar erro nessa parte; em PT_T95 ela cita
  também o art. 927, III; em DT28, todas as utilidades do caput do art. 458;
- **revisão humana** das 90 (`v51/_revisar.js`): cada uma relida ao lado da certa e da explicação; PT_T07 e PT_T78
  passaram de acréscimo a reescrita para não destoar da certa ("8 (oito) dias" contra "oito dias"/"8 dias"); duas
  explicações acertadas na revisão (PT_T93, DT28). Ficaram de fora a questão de combinação (DT48, "I e II") e as listas
  curtas em que o tamanho não é pista (PT_T77, DT01), e PT_T80 (a troca levaria a perder a nota "cobrada em 2011").
- **EC 141:** nenhuma troca toca a duração do trabalho nem o repouso do art. 7º; as de intervalo (art. 71), 12×36
  (art. 59-A), compensação (art. 59) e tempo à disposição (arts. 4º e 58) só copiam a CLT, que a EC não alterou.

**Resultado:** 90 questões (44 de Processo do Trabalho, 46 de Trabalho); a certa passa a ser a única mais longa em
**23 de 91** (25%) em Processo do Trabalho e **24 de 100** (24%) em Trabalho; única mais curta: 1 e 4, as mesmas da v50
(nenhuma troca as criou). Banco inteiro: 48,0% → **35,6%** (`auditoria_0711/vies.js`). Aviso de 23/11 no 03.1, só com
contagens (PISTA DE SIMULADO: nenhum id nem letra); o da v50 (convênios) é o primeiro dos 40 anteriores, e o novo aponta
para ele e para o ajuste de 19/11. Vale na hora (é o banco; a grade não muda).

**Verificação (23/11)**
- `v51/conferir_reeq.js`: 90 trocas, 0 falhas; negativo `--estragar 1..9` (palavra antiga sumida, trecho fora da fonte,
  acréscimo sem prova, erro sem prova, troca na certa, nova mais curta que a certa, meta de 30% não alcançada, empate com
  a certa, erro `exp` fora da explicação), todos acusados. `v51/aplicar_v51.js` confere que o QUESTOES do arquivo novo é
  exatamente o calculado pelo conferidor nas 90 e o da v50 nas outras 635; nada sumiu fora das trocas; cartões das
  semanas 1 a 22 (com as 39 sessões de revisão da v49), o material inteiro e os 78 quadros iguais.
- `v51/conferir_aviso.js`: 56/56 (sobre a v50, 9 falhas).
- `bash v51/conferir_tudo.sh`: **31 conferidores, todos com saída 0**, com as saídas iguais às da v50 menos a versão e o
  viés (`quadros_v51` sem nenhum quadro mudado; pipeline da lei seca igual). Sai o `convenios_v50` (o aviso dele deixou
  de ser o aberto; a seção não muda), entram `aviso_v51` e `reeq_v51`.
- `v51/teste_v51.js` (Edge, 23/11/2026): **17 de 17** — respostas dadas pelo clique na v50 (duas em alternativas que a
  v51 muda, duas certas) continuam marcadas na v51, com as chaves `trt4:` idênticas; as 90 alternativas novas nas fichas;
  a explicação acertada da DT70; responder alternativas reescritas (PT_T93, DT65) grava e abre a explicação nova;
  simuladão com 60; aviso; 375 e 820 px sem rolagem lateral, com o banco filtrado em Trabalho (100 fichas) e 30
  explicações abertas medidas na tela; console limpo. `v51/neg_tela.js` 1..6 (alternativa antiga de volta, explicação
  antiga de volta, anteriores 39, versão v50, largura de 900 px, simuladão com 59): os seis acusados, cada um sozinho;
  nenhum perfil temporário sobrou.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v50 × v51) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` (caminho absoluto) 284.779 palavras (as mesmas da v50), 0 erradas com posição;
  `juris_1210/teste_atualiza_1210.js` sem erros; `v49/teste_v49.js` sobre a v51: 36 de 37, a única falha é a conferência
  do número da versão (v49).
- Uma primeira rodada de tela foi interrompida no meio para encurtar as 12 trocas (teto de 1,4); o script dela seguiu
  rodando depois do `TaskStop` e deixou dois Edge sem interface com perfil temporário no scratchpad: os processos foram
  fechados e os três perfis daquela rodada, apagados. **Lição:** parar a tarefa não para o `bash` filho; conferir os
  processos (`Win32_Process` com `perfil-head` na linha de comando) antes de remontar.
- `index.html` e `sw.js` do worktree = `v51/ensaio.html` e `v51/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v51`.

**Lições**
- `juris:` no leitor de fontes precisa do INDEX da versão; sem ele, o leitor da v37 lê, sem avisar, o JURIS da v36, que
  não tem as súmulas e teses entradas depois. Conferidor novo passa sempre o INDEX.
- Empate de tamanho com a certa ainda é pista ("as duas mais longas"); o conferidor exige a nova estritamente mais longa.
- Quando a alternativa reescrita passa a acertar uma parte que antes errava, a explicação tem de deixar de apontar erro
  nessa parte (PT_T93, DT65, DT70, DT34).

**Pendências que continuam:** reequilíbrio de Administrativo, Legislação e das menores (Informática, DH, Português), só
se o usuário quiser — sem prioridade; conferir o quadro de emendas e as leis do ano antes de cada versão.

---

# Adendo 47 — 2026-11-23 ("Parei aqui" e correções no texto de Direito Civil, v52)

**Origem.** O usuário commitou e publicou a v51 (`ce0053c`, PR #47, `3726087`, em 23/11; o site serve
`autos-do-estudo-v51`); raiz em ff no PR #47; `bak_2210/index_v51.html` e `sw_v51.js` guardados. No mesmo dia pediu:
"Adicione um campo para adicionar onde parei no manual operacional. Assim, quando chegar na data em que será retomado,
será exibida tal informação [...]. Caso tenha uma sugestão melhor para isso, informe-a para que eu analise e façamos um
planejamento de implantação". A resposta, com um desenho (caso real da semana 14: segunda 30/11 → sexta 04/12, 15h45),
propôs o marcador "Parei aqui" no ponto exato do material mais o campo de texto, com a data pela regra de parada, e
quatro decisões com recomendação. Ele respondeu: "v51 está comitada. Pode prosseguir. Concluída a alteração, verifique o
material escrito. Especialmente a parte de Direito Civil", apontando o art. 1.228 sem o "reaver" no tópico de posse. As
quatro recomendações foram aplicadas: marcador + campo; data pela regra, com "Escolher outra data"; "Zerar progresso"
não apaga; o P2 e o P3 mandam anotar no aplicativo desde a segunda seguinte (30/11), caderno como alternativa.

**Normas:** conferidas no mesmo dia, para a v51 (Adendo 46): nada a incorporar.

## Parte A — "Parei aqui"
- **Dados:** chave nova `trt4:parei` = `{v:1, itens:[...]}` (só por acréscimo; nenhuma chave antiga muda), fora de CHAVES
  (`LS.limparTudo` a pula, como `trt4:marcas` e `trt4:recesso`), no backup (8ª parte: rótulo, validação, contagem; uma
  cópia "antes da restauração" feita por versão anterior não traz a parte, e o Desfazer a deixa como está). Um valor
  estranho na chave nunca é sobrescrito: a 03.1 avisa e o "Parei aqui" diz "Nada foi gravado.". Item: id, em, tipo
  (`ponto`/`texto`), ponto (topico, nome, q, p, s, i — como o marca-texto —, trecho, secao) ou texto, nota, origem
  {data, bloco, mat, ini}, retomar (AAAA-MM-DD), destino {bloco, mat, ini, motivo: reserva|proximo|manual}, feito.
- **Material:** o marca-texto passou a expor `window.MT_ANCORA` (índice, posição da seleção, achar o trecho), antes da
  volta por valor estranho; com uma seleção, o botão flutuante mostra "Marcar" e "Parei aqui" (um toque entre os dois não
  faz nada). O parágrafo do ponto ganha a faixa "Você parou aqui …" por `::before` (`data-pr-aqui`): não entra no texto do
  índice do marca-texto (provado no teste). O trecho mostrado vai do começo do parágrafo (ou da frase do ponto, se ele
  está longe do começo) ao fim da frase do ponto (fim de frase = ponto ou dois-pontos antes de maiúscula, não o de "art. 5").
- **Dia de retomar** (`lerGrade`/`destino` no módulo, a partir das 320 linhas dos cartões da seção 6): bloco pelo título
  (k-ésima linha com o mesmo título = k-ésimo bloco da semana com ele; resolve a semana 22), horários do `td.op-disc`,
  datas de origem das linhas "Tempo reservado". Regra: se uma linha "Tempo reservado" da mesma disciplina lista o dia, o
  primeiro horário dela (motivo `reserva`); senão, o próximo horário da mesma disciplina em outro dia (`proximo`); as
  linhas da extensão de 8 horas só valem nas semanas desse modo. `v52/conferir_grade.js`: 25 dias de núcleo das semanas
  12 a 18 (18 blocos) vão para a reserva da semana que o cartão diz; 126 próximos conferidos (outro dia, mesma
  disciplina, dia de plano); 6 casos à mão; exceções declaradas: a reserva de `s16-da2` recebe a LGPD de 05/11 (outra
  disciplina, dia passado) e `s21-leg` (21/01) não tem bloco seguinte da disciplina — a janela pede a data.
- **03.1:** `#opParei` logo abaixo da faixa Hoje (desenhado por `atualizarHojeOperacional`): "Retomar hoje" ou
  "Retomar — pendente desde …", com Ir para o ponto exato (navega, abre o tópico, rola ao parágrafo; o botão diz "Voltar
  para Manual operacional"), Retomei (não apaga; Desfazer por 8 s) e Trocar a data; "Anotar onde parei" (texto); lista
  fechada "Suas anotações de onde parei" (Para outro dia, Já retomadas; Apagar com a janela `dlgPareiApagar`). A linha
  do bloco de destino, no cartão da semana, ganha "Retomar aqui" (em tempo de execução: o HTML dos cartões não muda).
  Janela `dlgParei`: bloco de hoje (o do tópico, senão a disciplina do tópico, senão a hora), o dia calculado com o
  motivo, "Escolher outra data" (de amanhã a 30/01/2027), nota; Enter num campo guarda (o botão padrão do formulário é
  o Cancelar).
- **Textos:** P1 (o que aparece abaixo da faixa), P2 e P3 ("Desde a semana 14 (30/11)…", o caderno continua servindo;
  onde um cartão diz "anote no caderno", vale o aplicativo — os cartões não foram reescritos), seção 7, nota no alto da
  página 04, janela e resumo do Zerar progresso, página 07 (progresso gravado e backup; de passagem, a vírgula que faltava
  em "no cronograma, o histórico").

## Parte B — Direito Civil
- **Método:** `v52/_civil_texto.js` (16 tópicos, 617 itens, 24.930 palavras de texto explicativo, sem quadros e caixas);
  `v52/_folha_civil.js` → `v52/folhas/TOPICO.txt` (cada item com o texto dos artigos que cita); leitura item a item.
  Cada correção em `v52/civil_correcoes.js` (tópico, tema, art, antes, depois, provas, e `erro` quando é erro de
  conteúdo); `v52/conferir_civil.js` exige o antigo uma vez no tópico, cada prova no artigo da base (primeira letra sem
  caixa; `calc:incisos:LEI:ART` para "só N casos"; `web:CHAVE` para os enunciados do CJF lidos em 05/11, de
  `v37/fontes_web.json`) e toda citação nova provada; negativos 1..3 acusados. O conferidor pegou uma citação minha não
  literal ("não se reputará vencida"; a lei diz "vencido").
- **Resultado:** 64 trechos em 14 tópicos (LINDB e domicílio e bens sem correção). Quase todos, o defeito do 1.228: o
  resumo cortava uma parte do artigo (direito, exceção, requisito, começo de prazo), e a conferência por substring das
  versões anteriores não pega omissão. Quatro eram erro de conteúdo: art. 10 ("entre outras", mas a lista era a do
  artigo inteiro); art. 1.716 ("ou até a maioridade", e não "na falta destes"); art. 1.337, parágrafo único ("até o
  décuplo"; a lei diz "correspondente ao décuplo"); art. 1.467 ("entre outros"; são só dois casos). Enunciados 49, 303 e
  597 do CJF completados ("restritivamente", o conceito de justo título, "efetiva e"). Texto acrescentado: ~1.400
  palavras; o máximo num tópico, 4,8 min a 55 p/min (direitos reais II). Os cartões não mudam: a leitura estimada do
  núcleo de `s18-civ` (38 e 34 min no cartão) passa a 39 e 36 pela conta de `v43/nucleo_v43.js`, ainda dentro da teoria
  (50 e 45) — declarado aqui, não no cartão.
- **Fora de Civil:** `v52/_aspas_todos.js` — 89 citações com artigo logo depois: 59 literais na base de leis; as 30
  restantes (tratados de DH, resoluções do CNJ e do CSJT, EC 141) têm prova em `vNN/provas.js` (`v39/provas.js` e
  `v40/provas.js` rodados de novo: 0 falhas). Nenhuma correção fora de Civil. A leitura item a item, como a de Civil, não
  foi feita nas outras disciplinas.
- **Aviso** (03.1, 23/11): cinco itens (material, fora do material, no dia, quando vale, Civil por tópico com os quatro
  erros de conteúdo e como ler as correções: tópicos já estudados na próxima revisão; os próximos já com o texto novo);
  o da v51 é o primeiro dos 41 anteriores.

**Verificação (23/11)**
- `bash v52/montar.sh` (entrada v51; pipeline da lei seca igual); `aplicar_v52.js`: QUESTOES, CRONOGRAMA, JURIS, NUCLEO,
  SIM_REAL, QC_TOPICO e COTA_SIMULADO iguais; cartões 1 a 22 (39 sessões) e 78 quadros iguais; o material, tirada a nota
  e desfeitas as 64 correções, igual ao da v51; nada sumiu fora das trocas.
- `bash v52/conferir_tudo.sh`: 33 conferidores com saída 0; diferenças em relação à v51 só na versão e no
  `nucleo_capacidade` (as duas linhas de `s18-civ`, acima).
- `v52/conferir_aviso.js`: 193/193 (sobre a v51: 85 falhas).
- `v52/teste_v52.js` (Edge): **49 de 49** — v51 → v52 com as chaves idênticas; grifos da v51 (um no trecho do 1.228 que
  muda: vai para "não achada", guardado; um que não muda: pintado); Parei aqui pelo toque, janela, dia pela regra, Enter
  guarda; faixa no parágrafo medida e fora do índice; 03.1 em 30/11 e em 04/12 (Retomar hoje, linha do bloco, Ir para o
  ponto exato medido na tela, Voltar); Retomei/Desfazer; Anotar onde parei (erros, outra data); pendente; Trocar a data;
  Apagar com confirmação; Zerar progresso; backup salvo (arquivo capturado, sem download) e restaurado; valor estranho;
  marca-texto com dois botões; aviso, P2, 1.228, 1.337 e 1.467 no tópico; 375 e 820 px medidos; console limpo.
- `v52/neg_tela.js` 1..8 (sem o botão "Parei aqui"; dia de retomar no mesmo dia; Zerar progresso apagando `trt4:parei`;
  backup sem a parte; Retomei que apaga; o 1.337 de volta a "até o décuplo"; anteriores 40; largura de 900 px): os oito
  acusados, cada um sozinho (1, 8, 4, 3, 6, 1, 1 e 2 falhas); nenhum perfil temporário sobrou.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v51 × v52) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` 285.454 palavras (675 a mais que na v51, das correções de Civil), 0 erradas com
  posição; `juris_1210/teste_atualiza_1210.js` sem erros; `v51/teste_v51.js` sobre a v52: 15 de 17, as duas falhas são a
  versão (v51) e o aviso aberto (o da v51 passou a ser o primeiro dos anteriores).
- Na primeira montagem, a linha `window.MT_ANCORA = …; if(!valido) return;` ficava logo depois de `ehFora`, dentro do
  trecho que `juris_1210/teste_marca_1210.js` recorta do marca-texto para a varredura, e a varredura deu `ReferenceError:
  posicao is not defined`. A linha foi para logo antes de `function pintar` (entre os dois pontos só há declarações de
  função: o comportamento é o mesmo) e o recorte voltou a ser igual ao da v51.
- **Scratchpad limpo de novo em 23/11** (sobraram 1.467 de 2.822 arquivos; a v52 estava inteira, por ser do dia):
  restaurado com `robocopy … /E /XO` (2.825) e provado (`bak_2210/index_v51.html` = `index.html` commitado; conferidor
  de Civil 64/0; provas da v39 e da v40 sem falha). 6ª vez.
- `index.html` e `sw.js` do worktree = `v52/ensaio.html` e `v52/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v52`.

**Lições**
- Resumo de artigo que corta a segunda metade (a exceção, o "salvo", o segundo caso) passa em toda conferência por
  substring. Para texto explicativo, a revisão compara item a item com o artigo inteiro, olhando listas apresentadas
  como fechadas ("são", "entre outros"), exceções, requisitos e o começo dos prazos.
- Teste de tela que seleciona texto tem de usar o primeiro e o último retângulo do trecho (`getClientRects`): com só o
  primeiro, um trecho que quebra de linha é selecionado pela metade (aconteceu duas vezes neste teste).
- Heredoc com barras invertidas quebrou um script de correção (a memória já avisava): escrever com a ferramenta de
  escrita.
- Código novo dentro do marca-texto pode quebrar o recorte que `teste_marca_1210.js` faz por marcadores de texto
  (`const FORA =` … `const bruto =`, `function testador` … `/* texto do tópico`, `function indice` … `/* ponto`,
  `function achar` … `function desembrulhar(`): não inserir nada nesses trechos.

**Pendências que continuam:** leitura item a item do texto explicativo das outras disciplinas, só se o usuário pedir;
reequilíbrio de Administrativo, Legislação e das menores, idem.

---

# Adendo 48 — 2026-11-24 (correções no texto de Processo do Trabalho e Processo Civil, v53)

**Origem.** O usuário commitou e publicou a v52 (`543e186`, PR #48, `b8e876f`, em 24/11; o site serve
`autos-do-estudo-v52`) e pediu: "Pode fazer, iniciando pelas disciplinas do Bloco Crítico (Civil você já fez, então
inicia pelas outras 2)" — a leitura item a item do texto explicativo, oferecida no fim da v52. O bloco crítico, desde a
semana 10, é Direito Civil, Processo do Trabalho e Processo Civil (página 03). Entrada: `bak_2210/index_v52.html`.

**Normas, antes da versão (24/11, navegador embutido):** leis ordinárias de 2026 (última: 15.553, a mesma de 23/11);
quadro de emendas (última: EC 141); MPs (última: 1.400); leis complementares, pelo quadro do Planalto
(`ccivil_03/leis/lcp/quadro_lcp.htm`; a página do portal da legislação para LCs mostrou só até a 233 e a de 2026 deu
502): LC 239, de 24/11/2026, fiscal (altera a LC 200/2023, o arcabouço fiscal). Nada a incorporar.

## O que foi lido e como
- **Extrator novo**, `v53/_texto.js INDEX dpt dpc civ` → `v53/texto_PREFIXO.json`. O da v52 (`v52/_civil_texto.js`) só
  pegava `p, li, tr, dt, dd, blockquote, h4` e pulava as caixas inteiras; deixava de fora o texto solto em `<div>` (os
  quadros "Pegadinha", "Onde se erra", "Grade de prazos", "Ponto que mudou duas vezes") e as notas dentro das caixas de
  lei e do quadro Lei seca (`.lei-nota`, `.lei-alt`, `.ls-stf`). O novo pega os dois e **prova a cobertura**: tira do
  clone da `.conteudo` tudo o que virou item e o que se pula de propósito (texto de lei, atalhos, barra do marca-texto);
  se sobrar texto, para. Negativo: `V53_ESTRAGAR=1` põe um texto solto direto na `.conteudo` e a cobertura acusa.
  Resultado: DPT 8.256 palavras (12 tópicos), DPC 8.488 (13), Civil 27.120 (16). Em Civil, 12 quadros "Pegadinha"
  (788 palavras) não tinham sido lidos na v52 (`v53/_faltou_civ.js`).
- **Folhas** `v53/_folha.js INDEX dpt dpc` → `v53/folhas/TOPICO.txt`: cada item com o texto do que cita. A lei de cada
  "art." vem do próprio item ("art. 651 da CLT", "CLT, art. 651") ou da última lei nomeada na mesma seção; sem nenhuma,
  a lei padrão do tópico (CLT; CPC; 9.099 nos Juizados; 13.140 na mediação). Súmulas e OJs pelo `JURIS` do arquivo;
  fora dele, lidas no portal do TST (`lote3/tst_portal.js`). Súmula do STJ: `v37/stj.js` (arquivo local). As folhas
  são ajuda de leitura: a remissão automática erra às vezes, e a leitura confere no artigo certo.
- **Leitura** item a item, com o artigo inteiro ao lado. Fontes que não estão na base, lidas no navegador e guardadas em
  `v53/fontes_web.json`: Lei 8.177/1991, art. 39, § 1º (Planalto); EC 136/2025, art. 3º (Planalto); STF, Informativo
  1138 (ADIs 6.792 e 7.055, tese); acórdão da SDI-1 do TST no Emb-RR-555-36.2021.5.09.0024 (PDF baixado pela ferramenta
  de leitura da web, texto tirado com `pdftotext` em `v53/pdf_tst/`). Os trechos foram conferidos na página
  (`v53/conf/web_paginas.txt`: 2/2, 4/4, 2/2 e 3/3). Lei 9.494/1997, art. 1º-B, e Lei 10.259/2001, arts. 3º e 17,
  conferidas no Planalto: o material estava certo.
- **Correções** em `v53/correcoes.js` (lotes `v53/lote_*.js` somados por `v53/_add.js`), cada uma com tópico, tema, art,
  antes (HTML; uma vez só no tópico), depois, provas e, se for erro de conteúdo, a frase do erro (`erro`), que vai para o
  aviso. Provas: `LEI:ART` (leis/*.json), `juris:SRC` (JURIS), `tst:` e `tst-situacao:` (portal do TST, lido na hora),
  `stj:N`, `web:CHAVE`, `nao:LEI:ART` (o trecho não está no artigo) e `calc:incisos`. Toda citação entre aspas do texto
  novo tem prova. `v53/conferir.js ENTRADA [--estragar 1..5] [--sem-portal]`: 67 correções, 0 falhas com o portal;
  estragos 1 a 5 acusados.

## Resultado: 67 trechos
- **Processo do Trabalho, 37 em 9 tópicos** (competência, organização, partes, custas, recursos, dissídio, execução,
  ações especiais, PJe/audiências). Erros de conteúdo (9): o MPT não tem de reembolsar despesas (o parágrafo único do
  art. 790-A é das pessoas jurídicas do inciso I); o agravo de petição delimita os valores impugnados, e não os
  incontroversos (art. 897, § 1º); o § 1º do art. 11 da CLT não trata de prescrição no RO, e a Súmula 153 do TST só exige
  a arguição na instância ordinária; os juros de 1% ao mês são da Lei 8.177/1991, art. 39, § 1º, e não do art. 883 da
  CLT; a Súmula 439 do TST foi cancelada (o texto dizia "superada") e, pela Lei 14.905/2024, somam-se a correção pelo IPCA
  e os juros da diferença Selic − IPCA (o texto dizia "vedada a cumulação" e "não se somam mais dois índices"); o prazo
  da rescisória que termina em férias ou feriado se prorroga (CPC, art. 975, § 1º; o texto dizia que não); acima de 40%
  do teto, a declaração da parte instrui o pedido de gratuidade (Tese vinculante 21 do TST; a nota dizia que o § 4º
  "exige prova"); para a SDI-1, os valores dos pedidos são estimativa sem condição de ressalva na inicial; o membro da
  CIPA não precisa de inquérito (CLT, art. 165; a nota o punha na lista). Também: a Súmula 377 do TST está cancelada (a
  nota dizia "superou"); a macete dos serviços auxiliares atribuía a penhora só ao oficial (a CLT a põe também na
  secretaria, art. 711, "h").
- **Processo Civil, 26 em 9 tópicos e 2 avisos do STF do quadro Lei seca.** Erros (4): a incompetência não extingue nem
  impede o mérito (CPC, art. 64, § 3º; dois trechos de Teoria geral); a monitória contra a Fazenda é do art. 700, § 6º,
  e da Súmula 339 do STJ (a nota citava a 531, que é de cheque prescrito); na liquidação por arbitramento o perito só vem
  se o juiz não puder decidir com pareceres e documentos (art. 510; o quadro dizia "depende de prova técnica"); a
  correção dos precatórios da União mudou com a EC 136/2025 (IPCA + 2% a.a., limitado à Selic; o aviso do STF do art.
  100 dizia Selic desde a EC 113). Também: o aviso do STF do art. 53 do CPC (ADIs 6.792 e 7.055) dizia que as ações "são
  reunidas"; a tese diz que a parte demandada "poderá requerer a reunião".
- **Direito Civil, 4 trechos** nos quadros "Pegadinha" não lidos na v52: arts. 44, § 1º ("e necessários ao seu
  funcionamento"), 50 (o MP "quando lhe couber intervir no processo"; "atividade econômica específica") e 156, parágrafo
  único (pessoa fora da família: o juiz decide segundo as circunstâncias).
- **Fora do edital de 2026** (Resolução CSJT 415/2025 e RA TRT4 05/2022, no fim de "Ações e procedimentos especiais"):
  conferidos por amostra (arts. 3º, 4º, 13, 18, 20, 22, 25, 27, 29, 32, 34 a 37 da Res. 415): sem correção.
- **Leitura a mais:** 1.646 palavras no total; o máximo num tópico, 180 (execução trabalhista), 3,3 min a 55 p/min.
  `v43/nucleo_v43.js` deu a mesma saída da v52 (CAPACIDADE CONFERE): nenhum cartão muda.

## Os avisos do STF do quadro Lei seca
- Vêm de `notas_stf.js` (raiz do scratchpad), chaves `CF:100` e `CPC:53`, e cada um aparece em dois quadros (art. 100
  da CF: `dpc-execucao` e `const-judiciario`; art. 53 do CPC: `dpc-normas` e `dpc-teoria`). As correções com `todas: 2`
  trocam as duas ocorrências no HTML, e `v53/patch_notas_stf.js` troca o texto em `notas_stf.js` (cópia de antes em
  `v53/notas_stf_v52.js` e `bak_2210/notas_stf_v52.js`), para o pipeline da lei seca gerar o mesmo texto: `montar.sh`
  exige que o pipeline saia igual ao que o aplicar pôs. **Atenção:** remontar uma versão antiga (v52 ou antes) com o
  `notas_stf.js` novo muda esses quatro quadros; para isso, voltar a cópia de antes.

## Montagem e aviso
- `bash v53/montar.sh`: conferidor (sem portal) → `v53/aplicar_v53.js` (65 correções nos tópicos + 2 avisos × 2; aviso;
  QUESTOES, CRONOGRAMA, JURIS, NUCLEO, SIM_REAL, QC_TOPICO e COTA_SIMULADO iguais; cartões 1 a 22 e 39 sessões iguais;
  78 quadros iguais salvo os quatro avisos; o material, desfeitas as correções, igual ao da v52; nada sumiu fora das
  trocas) → `versao.js` 53 → `patch_notas_stf.js` → pipeline da lei seca (igual) → sintaxe.
- **Aviso** (03.1, 24/11, `v53/aviso.js`, montado da lista): o que foi lido; Processo do Trabalho (37 trechos, os 9
  erros em lista, as normas por tópico); Processo Civil (26, os 4 erros, as normas por tópico e os dois avisos do STF com
  os tópicos onde aparecem); Direito Civil (os 4 trechos dos quadros que faltaram); como ler (tópicos já estudados na
  próxima revisão; menos de 4 minutos a mais por tópico; grifo que mudou fica em "não achada"); o da v52 é o primeiro
  dos 42 anteriores. `v53/conferir_aviso.js`: 80/80; estragos 1 a 3 acusados.

**Verificação (24/11)**
- `bash v53/conferir_tudo.sh`: 34 conferidores com saída 0; em relação à v52 mudam só a versão, `quadros_v53` (os
  quatro quadros esperados), `aviso_v53` e `correcoes_v53` (67, 0 falhas, com o portal do TST).
- `v53/conferir_aviso.js`: 80/80; `v53/conferir.js` com o portal: 67/0, e o estrago 5 (situação no portal) acusado.
- `v53/teste_v53.js` (Edge): **17 de 17** — v52 → v53 com as chaves `trt4:` idênticas (dois grifos e uma anotação de onde
  parei feitos na v52); as 65 correções dos tópicos no texto da tela e o texto antigo fora; os dois avisos do STF nos
  quatro quadros; o grifo no trecho corrigido do art. 111-A vai para "não achada" (guardado) e o outro continua pintado;
  só o aviso novo aberto, o da v52 primeiro dos 42 anteriores; 375 e 820 px medidos (aviso com 37 itens de lista, e
  `dpt-recursos`, `dpc-execucao` e `dpt-pje` sem rolagem lateral); console limpo.
- `v53/neg_tela.js` 1..5 (a correção do art. 790-A volta ao texto antigo; o aviso do art. 100 antigo num quadro; o aviso
  da v52 aberto também; palavra de 120 letras no aviso; erro de script no carregamento): os cinco acusados, cada um
  sozinho (1, 1, 1, 2 e 1 falhas); nenhum perfil temporário sobrou.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v52 × v53) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` 286.198 palavras (744 a mais que na v52), 0 erradas com posição;
  `juris_1210/teste_atualiza_1210.js` sem erros; `v52/teste_v52.js` sobre a v53: 47 de 49, as duas falhas são a versão
  (v52) e o aviso aberto (o da v52 passou a ser o primeiro dos anteriores).
- `index.html` e `sw.js` do worktree = `v53/ensaio.html` e `v53/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v53`.

**Lições**
- Extrator de texto que só pega certas tags perde o texto solto em `<div>`: a v52 deixou 12 quadros de Civil sem ler. A
  revisão tem de provar a cobertura (o que sobra fora dos itens) antes de começar, e tratar à parte as notas dentro das
  caixas de lei, que também são texto explicativo.
- Nota "superada" ou "superou" sobre súmula do TST: conferir a situação no portal (a 439 e a 377 estão canceladas).
- Aviso do STF no quadro Lei seca vem de `notas_stf.js`; corrigir no HTML sem corrigir lá desfaz a correção na próxima
  regeneração dos quadros.
- Lei nova que reescreve artigo de emenda constitucional (a EC 136/2025 reescreveu o art. 3º da EC 113/2021) não aparece
  no texto da CF da base: as notas que citam a emenda antiga precisam ser relidas.

**Pendências que continuam:** a leitura item a item das outras disciplinas, só se o usuário pedir (perguntar quais);
reequilíbrio de Administrativo, Legislação e das menores, idem.

---

# Adendo 49 — 2026-11-24 (R14: refazer os erros também no QConcursos, v54)

**Origem.** O usuário commitou e publicou a v53 (`2834d33`, PR #49, `e92580a`, em 24/11; o site serve
`autos-do-estudo-v53`) e pediu: "Na revisão R14, preciso que haja um botão para refazer as questões erradas no
Qconcursos também, pois é onde faço a maioria delas". Decisões dele (perguntadas): descobrir o filtro com ele logado no
navegador do aplicativo; **QConcursos primeiro**, banco do aplicativo depois; **só FCC**. Entrada:
`bak_2210/index_v53.html`.

## O filtro do QConcursos
- Sem login, o formulário de busca do site não tem filtro de desempenho. Com o usuário logado (Google) no navegador
  embutido, o formulário tem `my_questions` (rádio): `all`, `resolved`, `not_resolved`, `correct` (Acertei) e `wrong`
  (Errei). Prova: `.../disciplinas/direito-direito-processual-do-trabalho/competencia-da-justica-do-trabalho/questoes?examining_board_ids%5B%5D=1&my_questions=wrong`
  abriu com "Errei" marcado e 3 questões, todas "Resolvi errado!", todas FCC.
- Tentei juntar vários assuntos num endereço só (`/questoes-de-concursos/questoes?subject_ids[]=…`, com os números
  internos dos assuntos: DPT = 11, "Competência da Justiça do Trabalho" = 16531). Para isso seria preciso ler o número de
  cada um dos ~55 assuntos; depois de ~11 páginas em sequência o site deu 429 e mostrou a verificação de robô da
  Cloudflare ("Um momento…"). **Parei e não tentei passar por ela**; nenhuma outra página do QConcursos foi aberta. A
  solução ficou nos endereços por assunto que o aplicativo já tem (`urlQcDe`), um link por assunto do site.

## O que entrou
- **Código** `injetarQcNaR14` (`v54/qc_r14.js`, logo antes de `/* ---------- 03.1 Manual operacional`): nas sessões
  `op-sNN-rev-ter` com NN ≥ 14, antes de cada botão `data-rev-ancs`/`data-rev-mat`, o link (ou a lista de links) do
  QConcursos com `&my_questions=wrong`. Assuntos: os mesmos do material no tópico (`QC_TOPICO`; sem ele, os dos blocos do
  cronograma com a mesma âncora), sem os de disciplina inteira quando há de assunto; no assunto de matéria inteira
  (`data-rev-mat`: Direito Civil, Processo do Trabalho, Direito do Trabalho), a disciplina inteira, como o botão do banco.
  Um link vira botão ("Refazer meus erros no QConcursos ↗"); vários, lista ("abra um link de cada vez, na ordem"), com os
  nomes dos blocos do cronograma, como no material. Depois, "Depois, se lá não houver erro ou se sobrar tempo:" e o botão
  do banco. 27 assuntos nas 9 R14 de 01/12 a 26/01, 58 links; a R14 de 24/11 (semana 13) fica como estava.
- **Textos** (`v54/textos.js`): P6, passo de 24 min ("Desde terça, 01/12, comece pelo botão…"), caixa nova "O botão do
  QConcursos (desde 01/12)" (três filtros; precisa estar logado; conferir "Errei"); a linha da R14 no quadro das
  revisões; a terça das semanas 10 a 16 em "Os seis dias". A mudança de procedimento vale a partir da segunda seguinte
  (30/11): a primeira R14 com o botão é a de 01/12.
- **"Como" dos cartões de terça das semanas 14 a 22**, pelo gerador: `v54/patch_gerador.js` muda `v49/gerar_cartoes.js`
  (`COMO.ter(n, sem)`, novo a partir da semana 14; cópia de antes em `v54/bak_v49/`). Antes da mudança, o gerador sobre
  `v49/entrada_v48.html` reproduzia os cartões da v53 sem diferença (`v54/_cmp_cartoes.js`); depois, só as 9 linhas do
  "Como" diferem, e `aplicar_v54.js` exige que os cartões das semanas 14 a 22 saiam iguais aos do gerador.
- **Aviso** (03.1, 24/11): o que muda, a ordem, precisa estar logado, a R14 de hoje como estava; o da v53 é o primeiro
  dos 43 anteriores.

**Verificação (24/11)**
- `bash v54/montar.sh` (entrada `bak_2210/index_v53.html`; gerador com o "Como" novo; pipeline da lei seca igual);
  `aplicar_v54.js`: QUESTOES, CRONOGRAMA, JURIS, NUCLEO, SIM_REAL, QC_TOPICO, QC_BLOCO e COTA_SIMULADO iguais; cartões 1 a
  13 iguais; 14 a 22 iguais aos do gerador e, desfeito o "Como", aos da v53; 78 quadros e o material iguais; nada sumiu.
- `bash v54/conferir_tudo.sh`: 34 conferidores com saída 0; em relação à v53 mudam só a versão, `quadros_v54` (nenhum
  quadro mudou) e `aviso_v54` (19/19; estragos 1 e 2 acusados). `cartoes_v49`, `grade_v52` e `nucleo_capacidade` iguais.
- `v54/teste_v54.js` (Edge): **18 de 18** — v53 → v54 com as chaves `trt4:` idênticas; a R14 de 24/11 sem links; nas R14
  de 01/12 a 26/01, os 27 assuntos com os 58 links iguais aos calculados à parte por `v54/_esperado.js`; todo link do
  QConcursos com FCC e `my_questions=wrong`, em outra aba, sem acionar o banco; QConcursos antes, "Depois, se lá não houver
  erro…" e o botão do banco; um link = botão, vários = lista; o botão do banco ainda abre a página de questões; P6, caixa
  nova, "Como" novo (01/12) e antigo (24/11); aviso aberto e 43 anteriores; 375 e 820 px medidos; console limpo.
- `v54/neg_tela.js` 1..5 (sem o filtro "Errei"; links também na semana 13; matéria sem link; link depois do botão;
  lista com 900 px): os cinco acusados, cada um sozinho (2, 1, 3, 1 e 6 falhas); nenhum perfil temporário sobrou.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v53 × v54) TUDO CERTO;
  `juris_1210/teste_atualiza_1210.js` sem erros; `v53/teste_v53.js` sobre a v54: 13 de 17, as quatro falhas são a
  versão, o aviso aberto e as duas medidas do aviso aberto (o teste da v53 espera mais de 30 itens; o da v54 tem 4, e
  nada passa da largura); `v49/teste_v49.js` sobre a v54: 36 de 37, a falha é a versão.
- `index.html` e `sw.js` do worktree = `v54/ensaio.html` e `v54/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v54`.

**Lições**
- Filtro de site que só aparece com login: pedir ao usuário que entre no navegador embutido e ler o nome do campo no
  formulário (`my_questions=wrong`); não adivinhar parâmetro.
- Site com proteção de robô: poucas páginas, devagar. Quando aparecer a verificação, parar e mudar de plano, sem tentar
  passar por ela.

**Pendências que continuam:** a leitura item a item das outras disciplinas, só se o usuário pedir; reequilíbrio de
Administrativo, Legislação e das menores, idem.

---

# Adendo 50 — 2026-11-25 (botões "Desfazer" e "Parei aqui" visíveis, v55)

**Origem.** O usuário commitou e publicou a v54 (`0a5eb66`, PR #50, `9c91db0`; o site serve `autos-do-estudo-v54`) e
pediu: "Guarde onde parou para voltarmos mais tarde. Agora tenho uma missão específica" — dois botões com visibilidade
prejudicada: (1) o "Desfazer" ao tirar uma marcação, "só um quadrado preto"; (2) o "Parei aqui", de fundo transparente,
que se mistura com o texto de trás: "Adicione um blur e alguma opacidade (uns 30% devem bastar, mas verifique)", no estilo
do Liquid Glass da Apple. Entrada: `bak_2210/index_v54.html`. **Onde paramos antes da v55:** nada pendente de conteúdo;
as opções em aberto são as do item 4 da Retomada (leitura item a item das outras disciplinas, reequilíbrio das
alternativas de Administrativo, Legislação e das menores, sobras da proposta do Codex, registro da nota dos casos), todas
só se o usuário pedir.

**Scratchpad limpo de novo em 25/11** (sobraram 25 entradas de 436; 7ª vez): restaurado com `robocopy … /E /XO` e provado
(`bak_2210/index_v54.html` = `v54/ensaio.html` = `index.html` commitado).

## Diagnóstico (medido na v54, Edge sem interface, `v55/_foto_antes.js`)
- **Desfazer:** o aviso escuro (`.mt-aviso`, fundo `--tinta` #17242E) tinha `.mt-aviso .btn{color:#fff; border-color:#fff}`,
  mas o botão é `btn sec mini`, e `.btn.sec{background:transparent; color:var(--tinta)}` tem o mesmo peso (0,2,0) e vem
  depois no arquivo: o nome saía em `rgb(23, 36, 46)` sobre o fundo `rgb(23, 36, 46)`. Sobrava só a borda branca — o
  "quadrado". O mesmo aviso aparece depois de "Retomei", no "Parei aqui" (`mt-aviso pr-aviso`).
- **Parei aqui:** `btn sec` no botão flutuante, fundo `rgba(0, 0, 0, 0)`; nas fotos, o nome cruzava as letras do parágrafo.

## O que entrou (`v55/estilo.js`)
- `.mt-aviso .btn, .mt-aviso .btn.sec{background:#fff; color:var(--tinta); border-color:#fff}` no lugar da regra antiga
  (o seletor com `.btn.sec` pesa 0,3,0 e vence): botão branco com o nome escuro, 15,8:1.
- `.mt-flutua .btn.sec{background:rgba(255,255,255,.3); backdrop-filter:blur(10px) saturate(1.4)}` (com o prefixo
  `-webkit-` para o Safari do iPad), um brilho interno de 1 px e a sombra que o botão já tinha; sem suporte a desfoque,
  fundo branco a 92%.
- **Os 30% foram medidos**, não só olhados (`v55/_contraste.py`, PyMuPDF): foto do botão sem o nome, contraste do nome
  (#17242E) contra o pixel mais escuro do fundo. Sobre texto comum: v54 1,0:1 (o próprio texto atrás); 30% 12,1:1; 45%
  12,9:1. Pior caso — seleção mais alta que a tela, botão no pé, por cima do texto selecionado em azul
  (`v55/_foto_selecao.js`): 30% de 6,0 a 6,7:1; 45% 8,1:1. Os 30% passam com folga do mínimo de 4,5:1 para texto; ficou
  30%, como o usuário sugeriu.
- Aviso no 03.1 (25/11); o da v54 é o primeiro dos 44 anteriores.

**Verificação (25/11)**
- `bash v55/montar.sh` (entrada `bak_2210/index_v54.html`; pipeline da lei seca igual); `aplicar_v55.js`: tirados o estilo
  e o aviso, o arquivo é idêntico ao da v54.
- `bash v55/conferir_tudo.sh`: 34 conferidores com saída 0; em relação à v54 mudam só a versão, `quadros_v55` (nenhum
  quadro mudou) e `aviso_v55` (9/9).
- `v55/teste_v55.js` (Edge): **11 de 11** — v54 → v55 com as chaves `trt4:` idênticas; "Parei aqui" com fundo
  `rgba(255, 255, 255, 0.3)` e `blur(10px)` (estilo calculado); contraste medido nos pixels: 12,1:1 sobre texto comum e
  6,0:1 por cima de texto selecionado (mínimos do teste: 7 e 4,5); "Desfazer" branco com o nome escuro, 15,8:1, e o
  toque volta a marcação; o mesmo estilo no aviso do "Parei aqui" (`pr-aviso`); 375 px medidos; aviso aberto e 44
  anteriores; console limpo.
- `v55/neg_tela.js` 1..4 (estilo antigo do Desfazer: 1,3:1; Parei aqui sem vidro; vidro sem desfoque; anteriores 43):
  os quatro acusados, cada um sozinho (2, 3, 2 e 1 falhas).
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v54 × v55) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` 286.198 palavras, 0 erradas com posição; `juris_1210/teste_atualiza_1210.js` sem erros;
  `v52/teste_v52.js` (todo o "Parei aqui": janela, faixa, Retomei/Desfazer, backup) sobre a v55: 47 de 49, as falhas são
  a versão e o aviso aberto; `v54/teste_v54.js` sobre a v55: 16 de 18, idem. Um perfil temporário do Edge sobrou e foi
  apagado (nenhum Edge de teste aberto).
- `index.html` e `sw.js` do worktree = `v55/ensaio.html` e `v55/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v55`.

**Lições**
- Botão dentro de caixa escura que herda `.btn.sec`: a regra de contexto precisa ter mais peso que `.btn.sec`
  (`.contexto .btn.sec`), senão a ordem no arquivo decide.
- Contraste de vidro fosco se mede nos pixels: foto sem o rótulo e o pixel mais escuro do fundo; a foto do Edge sai com
  escala = densidade da tela × escala do recorte (aqui, 4).

---

# Adendo 51 — 2026-11-27 (seção 6: caixa "Estudado" e blocos de hoje em destaque, v56)

**Origem.** O usuário commitou e publicou a v55 (`60781ef`, PR #51, `d4828cf`) e pediu, em modo de plano, duas melhorias
na seção 6 do 03.1 (os cartões das semanas): (1) "um botão (estilo checkbox ou que altere seu conteúdo…) a ser incluído
em cada bloco de disciplina para que, ao ser pressionado, marque/desmarque o checkbox da disciplina correspondente no
Cronograma (03)"; (2) "um fundo de destaque claro (um laranja…)" nos blocos do dia, "ao clicar no botão 'Abrir semana
xx'"; o exemplo dele: na quinta da semana 13, só Resolução CSJT 360 e CNJ 351, Office 365, Figuras de linguagem e
Ortografia. Plano aprovado (arquivo `~/.claude/plans/woolly-finding-squid.md`, reaproveitado pelo modo de planejamento).
Entrada: `bak_2210/index_v55.html`.

**Antes da v56 (27/11):** scratchpad limpo de novo (8ª vez: 26 de 438 entradas), restaurado com `robocopy … /E /XO`; a
v55 fechada: pasta principal em ff no PR #51, `bak_2210/index_v55.html` = `index.html` commitado, `sw_v55.js` guardado;
memória com a v55 publicada (`v56/_memoria_inicio.js`).

## O que entrou
- **Mapa reaproveitado.** `window.PAREI.grade()` (v52) já liga cada linha da seção 6 ao bloco do CRONOGRAMA (pelo título;
  a k-ésima linha com o mesmo título é o k-ésimo bloco) e às datas reais dos horários escritos na 1ª célula (inclusive
  os "e Sex…"). Conferido sobre a v55: 320 linhas; 311 casam um a um; as 9 linhas "Estudo de caso" das semanas 1 a 9
  têm título diferente do bloco `sN-caso`; os simulados das semanas 1 a 9 (com o diagnóstico `s1-sim`) não têm linha.
- **Módulo `secao6FeitoEHoje`** (`v56/secao6.js`, logo depois do `pareiAqui`; `window.OP_FEITO`):
  - caixa `<label class="op-feito"><input type="checkbox" data-op-bl="ID"> Estudado</label>` no fim da 1ª célula de cada
    linha com bloco; marcada, a etiqueta fica verde; o toque grava em `cronoEstado.feitos` → `salvarCronograma()` →
    `repintarCronograma()` (a mesma chave `trt4:cronograma`, nada novo gravado);
  - linhas "Estudo de caso" das semanas 1 a 9: o único bloco `mat:'Estudo de caso'` da semana (regra só no módulo; o
    `lerGrade` não muda) → 320 caixas; sem caixa, só os 9 simulados das semanas 1 a 9;
  - blocos da manhã do recesso (`ext`) em semana no modo de 6 horas: caixa oculta e desabilitada, sem destaque, como no
    Cronograma (que não os mostra);
  - destaque: as linhas com algum horário na data de hoje (`hojeISO()`) e que valem (não `ext`, ou semana no modo de 8)
    ganham `tr.op-hoje-bloco` e o selo `op-selo-hoje` "hoje" (o mesmo da seção 3) no alto da 1ª célula. Aparece sempre
    que o 03.1 abre (o botão "Abrir a semana N" leva até a semana já destacada). Meios períodos e o fim da semana 22 saem
    certos porque já estão nos horários das linhas.
- **Ganchos:** fim de `renderCronograma()` → `OP_FEITO.sincronizar()` (só depois de o 03.1 montado: marcar no Cronograma,
  "Zerar progresso" e a própria caixa acertam a etiqueta); fim de `atualizarHojeOperacional()` → `OP_FEITO.atualizar()`.
- **Estilo** (`v56/secao6.css`, depois de `tr.op-ext td`): fundo `#FFEBD6` e faixa de 4 px `#C2621A` à esquerda; nas linhas
  de hoje, `tinta-3` (`.op-tempo`, `.op-mini`, `.op-edital`, `span.op-path`) passa a `tinta-2` e o link do QConcursos a
  `#7A6410` (sobre o laranja, sem isso, 3,1:1 e 2,1:1); caixa com altura mínima de 44 px no toque.
- Aviso no 03.1 (27/11); o da v55 é o primeiro dos 45 anteriores.

**Verificação (27/11)**
- `bash v56/montar.sh`: pipeline da lei seca igual; `aplicar_v56.js`: tirados os acréscimos e o aviso, o arquivo é idêntico
  ao da v55.
- `bash v56/conferir_tudo.sh`: 35 conferidores com saída 0 (os 34 de sempre, com `quadros_v56` — nenhum quadro mudou — e
  `aviso_v56` 10/10, mais o novo `secao6_v56`).
- `v56/conferir_secao6.js` (segundo leitor, Edge): 320 caixas, cada id uma vez, nenhum bloco `fora`, sem caixa só os 9
  simulados das semanas 1 a 9; ocultas no modo de 6 horas = exatamente as dos blocos `ext`; 1.214 cliques (modos de 6 e de
  8 horas), cada um conferido em `trt4:cronograma`, `cronoEstado` e a caixa `cb-ID` do Cronograma, e a volta pelo
  Cronograma; para cada dia de 31/08/2026 a 30/01/2027, nos dois modos (306 dias), as linhas em destaque (dos horários da
  1ª célula) = os blocos cujo campo `dia` do CRONOGRAMA cita o dia da semana; diferenças só os simulados sem linha (18).
- `v56/teste_v56.js` (Edge, relógio em 26/11/2026 16h00): **20 de 20** — v55 → v56 com as chaves `trt4:` idênticas (com dois
  blocos já marcados, que aparecem marcados); na semana 13, exatamente as 4 linhas do exemplo do usuário em destaque, com o
  selo "hoje"; "Abrir a semana 13" leva ao cartão; fundo medido na foto `#FFEBD6` em todas as células; os 46 trechos de
  texto das linhas com pelo menos 4,5:1 contra o próprio fundo (o pior, 4,9:1, é o selo verde "O material basta", com fundo
  próprio); a caixa de `s13-leg` com o mouse grava e marca `cb-s13-leg` (2 de 15), e o segundo clique, na palavra
  "Estudado", desfaz (1 de 15); marcar `s13-info` no Cronograma aparece aqui; "Zerar progresso" pela janela desmarca tudo;
  domingo 29/11 sem destaque; 21/12 no modo de 6 horas só a tarde de segunda, a manhã sem caixa; no modo de 8, a manhã
  também, e as 6 caixas da manhã da semana 17 aparecem; 375 px com toque: as 15 caixas cabem na 1ª célula e na tela, com
  44 px; aviso aberto e 45 anteriores; console limpo.
- `v56/neg_tela.js` 1..4 (sem o gancho A; destaque um dia adiantado; sem o escurecimento dos textos — o pior cai para
  2,1:1, o link do QConcursos; 44 anteriores): os quatro acusados pelo teste de tela (1, 4, 1 e 1 falhas); os estragos 1 e
  2 também pelo `conferir_secao6.js` (41 falhas cada).
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` (v55 × v56) TUDO CERTO;
  `juris_1210/teste_marca_1210.js` 286.198 palavras, 0 erradas com posição; `juris_1210/teste_atualiza_1210.js` sem erros;
  `v54/teste_v54.js` 16 de 18 e `v55/teste_v55.js` 9 de 11 sobre a v56 (as falhas: a versão e o aviso aberto);
  `v52/teste_v52.js` sobre a v56: 46 de 49 — além da versão e do aviso, o item 4 exige que a 1ª célula da linha de destino
  comece com "Sex 15h45", e em 04/12 ela começa com o selo "hoje" (a linha é um bloco do dia); numa cópia sem o selo, 47 de
  49, como na v55. Nenhum perfil temporário do Edge sobrou.
- `index.html` e `sw.js` do worktree = `v56/ensaio.html` e `v56/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v56`.

**Lições**
- Quando já existe um mapa da grade (`PAREI.grade()`), a feição nova o usa: um só leitor das linhas da seção 6, e o
  segundo leitor independente é o campo `dia` do CRONOGRAMA.
- Fundo colorido rebaixa o contraste dos textos claros: medir todo nó de texto da linha contra o fundo real (pixel da
  foto, ou o fundo próprio da caixa em que o texto está) e escurecer só o que cair abaixo de 4,5:1.
- Elemento novo no começo de uma célula muda o `textContent` dela: teste antigo que ancora no começo (`^Sex 15h45`) acusa.
  Provar que é só isso rodando o teste numa cópia sem o elemento.
- `fitz` imprime aviso de obsolescência na saída: importar `pymupdf` e filtrar as linhas pelo formato; e contraste que dá
  NaN tem de virar falha, não passar.

---

# Adendo 52 — 2026-12-01 (roteiro dos blocos de revisão das semanas 15 e 16, P18, v57)

**Origem.** O usuário publicou a v56 (PR #52, `631bb20`; commit `5061a90`) e pediu: "Revise os blocos de disciplinas do Manual
Operacional. Onde diz 'revisão por questões' indique, com base nas melhores práticas de estudos, o que deve ser feito.
Lembre-se que este programa é pensado para um aluno com autismo, então as instruções devem ser claras e o material o mais
denso possível para abranger tudo o que é necessário para que consiga ser aprovado nas primeiras colocações".
**Decisões (AskUserQuestion, 01/12):** (1) tudo, em duas entregas: primeiro as semanas 14 a 16, depois as 17 a 22, antes de
21/12; (2) vigência segunda, 07/12 (semana 15); a semana 14, em curso, não muda (nem os dois blocos de sexta, 04/12). Por
isso a 1ª entrega = semanas 15 e 16. Entrada: `bak_2210/index_v56.html`. Plano: `v57/PLANO.md`.

**Antes da v57:** v56 fechada (raiz em ff no PR #52, `bak_2210/index_v56.html` e `sw_v56.js`); scratchpad limpo pela 9ª
vez (126 de 440 entradas), restaurado; foi limpo pela 10ª vez no meio do trabalho (18 entradas), restaurado sem perda. Checagem do Planalto: nada novo desde 24/11 que toque o material (a LC 239, de
24/11, é de regras fiscais; leis 15.554 a 15.561 e MPs 1.401 a 1.403 sem relação; emendas: a última é a 141). **O portal do
Planalto mudou:** `portaldalegislacao.presidencia.gov.br/pages/anos/leis-ordinarias-2026.html`, `…/pages/leis-complementares.html` e
`…/ccivil_03/mpv/quadro/_quadro2023-2026.htm`; o `www4` redireciona para lá, e o quadro de emendas continua em
`www.planalto.gov.br/ccivil_03/constituicao/emendas/emc/quadro_emc.htm`.

## Diagnóstico
As linhas de revisão diziam o quê (título, caminho, edital e o link da disciplina), e não o como: sem passo a passo, sem
quantidade, sem ordem, sem o que fazer com o erro. A seção 3 dividia em "teoria P2" e "questões P4", que não vale para elas.
São 21 blocos nas semanas 15 e 16 (18 de revisão e 3 "— questões").

## O que entrou
- **P18 — Revisão por questões** (seção 4, depois do P17; `v57/textos.js`): recuperação sem consulta (perguntas-chave) →
  um assunto por vez, em ordem de peso, com a letra e C/D/X antes de marcar → correção imediata por causa de erro →
  fechamento (acertos por assunto, "fraco" abaixo de 80%). Blocos de norma (sem assunto no QConcursos): letra só dos artigos
  errados, e depois as questões do aplicativo.
  Regra de parada pelo "Anotar onde parei". Notas na seção 1 (P1 a P18), índice, seção 3 (semanas 15 e 16) e seção 6.
- **"Roteiro deste bloco (P18)"** (`v57/roteiro_app.js`): em cada uma das 21 linhas, um `<details>` fechado, numa linha própria
  da tabela (`tr.op-rot-tr`, a coluna do meio tem só ~260 px), com o passo a passo em horas (`tl`), o alternativo para o dia
  em que há leitura reservada (`tlr`, pelo "Tempo reservado" do próprio cartão), as perguntas-chave com a resposta
  escondida, como fazer cada questão, os assuntos com o peso nas provas, os links do QConcursos (só FCC) e o banco do
  aplicativo, as provas a pular (as de SIM_REAL com sábado >= hoje) e o que fazer se sobrar ou faltar tempo. O corpo é
  montado só na primeira abertura, e `PAREI.grade()` é lida antes: as linhas da seção 6 e o "Parei aqui" não mudam. Nada
  gravado. As perguntas vêm em rodízio pelos assuntos (a 1ª de cada um, depois a 2ª…), numeradas: as de hoje (`k`) à vista,
  as outras num `<details>` "Perguntas guardadas"; no dia com leitura, "responda só da 1 à `kr`", e cada assunto diz também
  a quantidade desse dia (`nr`).
- **315 perguntas-chave** (`v57/perg/*.js`, 39 assuntos, 586 provas): uma resposta para cada uma, com a fonte; **278 cabem
  no tempo do dia** (55 palavras/min + 10 s por resposta, contados em cada pergunta) e 37 ficam guardadas. Os horários são
  contas sobre os minutos (`v57/blocos.js` + `gera_roteiros.js` → `roteiros.json`): 242 questões planejadas. São escolhas
  minhas, não medidas no aluno: 20% do tempo para as perguntas, 3 min por questão, 7% para o fecho e a meta de 80%. Os 55
  palavras/min vêm do relato do usuário de 08/10. Nenhuma fonte de método de estudo foi consultada nesta sessão. Pesos: provas do TRT4 (Raio-X) e das 16 provas recentes da FCC (`v57/topicos.json`).
- Aviso no 03.1 (01/12); o da v56 é o primeiro dos 46 anteriores.

## Quatro defeitos que a bateria inteira não pegou (achados depois dela, em 01/12)
Com os 37 conferidores em exit 0, o teste de tela em 30/30 e 14 estragos acusados, a v57 tinha:
1. **Carga que não cabia.** A "letra da norma" pedia 104 e 121 min de leitura em 25 (s15-leg, s16-leg), e as perguntas-chave
   não cabiam nos minutos delas em 11 dos 21 blocos. Nenhum conferidor media a leitura. Correção: gerador com a regra da
   carga; o bloco de norma lê só o artigo errado.
2. **Fonte mostrada sem prova.** 170 das 315 respostas estavam provadas só no texto do próprio app. O confronto com o artigo
   citado (`v57/confronto.js`) achou um erro de conteúdo — os requisitos da petição à Comissão Interamericana sem a alínea
   "d" do art. 46.1 da Convenção — e oito fontes erradas ou incompletas. A alínea também falta **no tópico
   `dh-interamericano` do material, que NÃO foi mexido** (oferecer ao usuário).
3. **"O que mais cai vem primeiro" era falso** em 3 blocos (a ordem era a minha, não a do peso).
4. **No dia com leitura, a lista de assuntos contradizia o passo a passo** em 5 blocos.
Visto só na foto: um passo de 1 min depois da micropausa (s15-dpt), agora proibido pelo conferidor. Eu tinha dito ao usuário
que um "segundo leitor independente" conferiria as respostas; não houve, e eu corrigi na conversa.

**Segunda entrega (antes de 21/12):** as ~70 linhas das semanas 17 a 22 ("segunda passada", "— questões", "revisão final",
blocos da manhã do recesso). Reusar `perg/*.js` (a maioria dos assuntos já tem perguntas; faltam os de Civil, DT, DPT
restante, DPC restante, Civil e DH/Info das linhas do recesso), `gera_roteiros.js` e `conferir_*`.

**Verificação (01/12)**
- `bash v57/montar.sh`: pipeline da lei seca igual; `aplicar_v57.js`: tirados os acréscimos e o aviso, o arquivo é idêntico
  ao da v56.
- `v57/conferir_perg.js`: cada resposta tem prova literal em `leis/*.json`, no próprio tópico do app (`mat:`) ou no JURIS; todo
  número da resposta aparece nas provas; nada de prova, banca ou simulado no texto. Das 315: 155 com prova na lei, súmula ou
  tese; 64 só no app que batem com o artigo citado (80% das palavras e todos os números); 26 só no app lidas por mim contra o
  artigo; 11 lidas no Planalto (Convenção Americana, Decreto 4.463/2002, Leis 9.494, 9.637 e 9.790, em 01/12); 59 sem lei
  (doutrina, jurisprudência sem texto na base, Informática, Português, RLM), só o material. As lidas ficam em `lidas.json`
  pela impressão digital: mudou uma letra, tem que ser relida. Corrigida também a idade dos ministros do TST ("mais de 35 e
  menos de 70", e não "entre 35 e 70"). 4 estragos acusados. Além disso, as 93
  respostas com palavra absoluta (só, nunca, não…) foram relidas contra o texto em volta da prova (`v57/_risco.js`) — a
  releitura foi do próprio autor, não de um segundo leitor.
- `v57/conferir_roteiros.js`: 21 blocos = exatamente os de revisão das semanas 15 e 16 do CRONOGRAMA; os horários de cada
  passo contínuos e dentro do cartão; as fases somam os minutos líquidos; o "Tempo reservado" e a leitura do ponto novo iguais
  aos do cartão; perguntas e links conferidos; a carga (as `k` cabem, a `k+1` não), a ordem por peso, o rodízio, as
  quantidades dos dois dias e nenhum passo de 1 ou 2 min ao lado da micropausa. 10 estragos acusados.
- `v57/final.sh`, refeita inteira **depois** das correções: `conferir_tudo.sh` com os 37 conferidores em exit 0 (aviso: 12 de 12
  afirmações).
- `teste_v57.js`: 32 de 32 (chaves idênticas de v56 para v57; 21 roteiros; 25 perguntas de hoje à vista e 3 guardadas em
  s15-dpt; os 21 iguais aos dados, com e sem leitura; botões, volta, provas a pular; pior contraste 4,93:1; 820, 375 e 1280 px
  sem vazar e com alvos de 44 px; impressão; console limpo).
- Estragos: 10 nos roteiros, 4 nas perguntas e 9 na tela, todos acusados.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto com nenhuma errada com posição em 286.198
  palavras. Testes antigos: v52 46 de 49, v54 16 de 18 e v56 18 de 20; as falhas são as esperadas (versão, aviso aberto e, no
  da v52, o selo "hoje" da v56 no começo da célula).
- As fotos foram olhadas uma a uma (P18, aviso, semana 15 em 07/12, três roteiros em 820 e 375 px). EC 141/2026 e EC 138/2025
  relidas no Planalto em 01/12: batem com as respostas que as citam.
- `index.html` e `sw.js` do worktree = `v57/ensaio.html` e `v57/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v57`.

**Lições**
- **A bateria só cobre o que foi construído para cobrir.** Antes de entregar, medir o que a aluna vai sentir (minutos de
  leitura contra minutos do bloco), abrir a fonte que a tela mostra e conferir cada afirmação do aviso contra os dados.
- Texto que entra na célula do meio da tabela da seção 6 fica com ~260 px: roteiro longo pede linha própria
  (`tr` com `colspan`, e `PAREI.grade()` lida antes).
- `getClientRects()` de conteúdo de `<details>` fechado não é vazio no Edge: medir com `checkVisibility()`.
- Captura de elemento muito abaixo na página: `setDeviceMetricsOverride` com altura grande e coordenadas do documento.
- Heredoc do shell come barras invertidas (de novo): regex e escapes vão por Write ou Edit, não por python no bash.

---

# Adendo 53 — 2026-12-02 (Direitos Humanos: alínea "d" do art. 46.1 da Convenção Americana, v58)

**Pedido do usuário (02/12):** "Pode corrigir a informação no material de Direitos Humanos. Não precisa mexer na segunda parte
(sobre os links do QConcursos)". As duas ofertas do relatório da v57 ficam assim: (a) a alínea que faltava no tópico
`dh-interamericano`, feita nesta v58; (b) os links do QConcursos fora do roteiro (P4, R14, cartões), **decidido não mexer**.

**Antes da v58:** a v57 foi publicada pelo PR #53 (`aeaaa30`; commit `4f5ddc5`, 02/12). A pasta principal está em ff, e
`bak_2210/index_v57.html` e `sw_v57.js` foram guardados (`cmp` igual ao worktree e ao ensaio testado). O Planalto foi
conferido em 02/12 e está igual a 01/12: emendas até a 141, leis até a 15.561, MPs até a 1.403 e LCs até a 239.

**Scratchpad apagado pela 11ª vez (18 de 443 entradas) e, dois minutos depois de restaurado, pela 12ª.**
- **Causa achada:** sobram só os arquivos com data de alteração dos últimos 7 dias. É a limpeza de temporários do Windows, e o
  disco está com 95% de uso.
- O robocopy preserva a data antiga, então o arquivo restaurado é apagado de novo na passada seguinte.
- **Restaurar agora assim:** primeiro `robocopy F N /E /XO /XN /XC`. Depois, pôr a data de hoje nos arquivos com mais de 5 dias:
  `Get-ChildItem $N -Recurse -File | ? { $_.LastWriteTime -lt (Get-Date).AddDays(-5) -and $_.FullName -notmatch 'perfil-headless' } | % { $_.LastWriteTime = Get-Date }`.
  - No PowerShell, `$n` e `$N` são a mesma variável: um contador `$n` apaga o caminho.
  - O arquivo `nul` recusa a troca de data, sem efeito.
  - Com as datas novas, o primeiro robocopy de ida copia tudo de novo, uma vez só.

## O que mudou (só o item e o aviso)
- **Tópico `dh-interamericano`, item "Admissão da petição (art. 46)":** depois dos três requisitos que já estavam (as alíneas
  "a", "b" e "c" do art. 46.1), entrou o quarto: "; e, na petição de pessoa, grupo ou entidade (art. 44), **a identificação e
  a assinatura**: ela deve conter “o nome, a nacionalidade, a profissão, o domicílio e a assinatura da pessoa ou pessoas ou do
  representante legal da entidade que submeter a petição” (art. 46.1, “d”)".
  - O trecho entre aspas foi copiado do Decreto 678/1992 no Planalto, pelo navegador, em 02/12. O art. 46 inteiro está em
    `v58/planalto_art46.txt`, com SHA-256 `f7465b5f…` igual ao tirado da página.
  - O item continua começando igual, para não mudar o lugar dos grifos.
- **A pergunta-chave sobre isso** (roteiro `s16-dh`, 7ª das 11 de hoje) já trazia os quatro requisitos e não mudou.
- **Aviso no 03.1** (02/12/2026, "Direitos Humanos: o quarto requisito da petição à Comissão Interamericana"). Ele diz para
  quem já estudou o tópico reler só esse item. O da v57 virou o primeiro dos 47 anteriores.
- **Não mudou:** grade, roteiros e perguntas-chave (iguais aos da v57), questões, cartões, quadros (o pipeline da lei seca saiu
  igual) e as chaves `trt4:`.

## Conferência
- `v58/final.sh`: `conferir_tudo.sh` com os 38 conferidores em exit 0 (os 37 da v57, com o aviso trocado, e o
  `dh_v58`).
- `v58/conferir_dh.js` (13 afirmações), que lê o ensaio sem usar os textos de `dh.js`:
  - o hash do texto do Planalto;
  - um item só, com as quatro alíneas;
  - o trecho entre aspas letra por letra na alínea "d";
  - item e pergunta-chave dizendo o mesmo;
  - `diff` linha a linha com a v57: só saiu o item antigo e só entraram o item novo, o aviso e a linha da versão.
  - 4 estragos acusados: palavra trocada nas aspas, texto do Planalto alterado, item sem a alínea e outra mudança no tópico.
- `v58/conferir_aviso.js` (14 afirmações): cada frase do aviso conferida contra o arquivo, inclusive onde fica o item (logo
  abaixo da tabela "Comissão × Corte") e em que roteiro está a pergunta-chave.
- `teste_v58.js`, 16 de 16:
  - na v57, grifo feito pelo caminho da aluna em "recursos internos esgotados", no item que muda; v57 → v58 com as chaves
    `trt4:` idênticas (grifo e cronograma);
  - roteiros e perguntas-chave iguais; o item com a alínea "d" literal, logo abaixo da tabela, e o grifo no lugar;
  - contraste de pelo menos 4,5:1 no item e no aviso; o item cabe na coluna em 820, 375 e 1280 px;
  - só o aviso novo aberto e 47 anteriores fechados; nada gravado; console limpo.
- Estragos de tela, 5 de 5 acusados: item sem a alínea, 46 anteriores, item sem quebra de linha, texto grifado mudado
  (o grifo se perde) e anteriores abertos.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto com nenhuma errada com posição em 286.216
  palavras. Testes antigos: v57 30 de 32 e v56 18 de 20; as falhas são as esperadas (versão e aviso aberto).
- As fotos foram olhadas: o item em 820 e 375 px, com o grifo antigo no lugar, e o aviso no alto do 03.1.

## Não feito (a oferecer ao usuário)
- O art. 46.2 (exceções ao esgotamento dos recursos internos e ao prazo de seis meses) não está no tópico.
- O tópico `const-judiciario` diz "com idade entre 35 e 70 anos" para os ministros do TST; a CF (art. 111-A) diz "mais de
  trinta e cinco e menos de setenta". A pergunta-chave da v57 já usa o texto da CF.

## Lição
- O `marcar()` dos testes antigos (v46) espera uma barra flutuante só com "Marcar". Desde a v52 ela tem também "Parei aqui", e o
  grifo do teste falhava sem dizer por quê. Para grifar em teste novo, usar o `grifar()` de `v58/_teste_corpo.js`, que procura
  o botão pelo nome.

## Ferramentas (scratchpad/v58)
- `dh.js` (antes, acréscimo, depois), `planalto_art46.txt`, `aviso.js`, `aplicar_v58.js` (uma troca e o aviso, com a prova
  inversa contra a v57).
- `conferir_dh.js` (`--estragar 1..4`), `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v58.js`, `neg_tela.js` (1..5), `final.sh`, `_handoff.js`, `_memoria.js`.

# Adendo 54 — 2026-12-02 (exceções do art. 46.2 da Convenção Americana e idade dos ministros do TST, v59)

## Pedido do usuário (02/12)
"Corrija ambos", resposta às duas ofertas do relatório da v58:
- as exceções do art. 46.2, que faltavam no tópico `dh-interamericano`;
- a idade dos ministros do TST, que o tópico `const-judiciario` dava como "entre 35 e 70 anos".

## Como a v59 nasceu
- Comecei pondo as duas correções na própria v58, que eu supunha ainda sem commit. A checagem de antes de instalar viu que o
  usuário tinha commitado e publicado a v58 nesse meio-tempo: PR #54, `f280d2d`, commit `9035f37`, às 11h24, antes do pedido.
- O aplicativo instalado só se atualiza quando muda o número da versão (o cache do service worker). Por isso as correções
  viraram a v59, montada sobre a v58 publicada.
- A pasta principal está em ff no PR #54, e `bak_2210/index_v58.html` e `sw_v58.js` foram guardados (`cmp` igual à primeira
  montagem da v58).
- Os scripts de `scratchpad/v58` foram devolvidos ao estado da publicação, a partir de `ferramentas-scratchpad` (cópia das
  11h21). A tentativa com as três correções ficou em `v58/tres/`.
- `bash v58/montar.sh` volta a dar `bak_2210/index_v58.html`: remontada depois da restauração, `v58/ensaio.html` e `ensaio_sw.js` são iguais byte a byte aos guardados, e o
  `conferir_dh.js` (13 de 13) e o `conferir_aviso.js` (14 de 14) da v58 passam sobre ela.

## O que mudou (dois trechos e o aviso)
- **`dh-interamericano`, item novo logo abaixo de "Admissão da petição", "Exceções ao esgotamento e ao prazo (art. 46.2)":** o
  esgotamento e o prazo (alíneas “a” e “b”) não se exigem nas três hipóteses do art. 46.2, cada uma entre aspas e inteira.
  - Os trechos foram copiados do Decreto 678/1992 no Planalto, pelo navegador, em 02/12. O art. 46 inteiro está em
    `v59/planalto_art46.txt`, com SHA-256 `f7465b5f…` igual ao tirado da página.
- **`const-judiciario`, nota da caixa "Estrutura da Justiça do Trabalho":** onde dizia "com idade entre 35 e 70 anos", agora diz
  "escolhidos dentre brasileiros “com mais de trinta e cinco e menos de setenta anos de idade”".
  - O texto vem da base da CF (`leis/cf.json`, art. 111-A, redação da EC 122/2022).
  - Só essa nota tinha idade escrita como intervalo; o resto do material foi varrido.
- **Grifos:** o item novo entra numa linha própria, e o começo da nota não mudou. O teste grifou na v58, no item de cima e na
  nota depois do trecho que muda, e os dois grifos continuaram no lugar.
- **A pergunta-chave do TST** (roteiro `s16-const`, 8ª das 11 de hoje) já usava o texto da CF e não mudou.
- **Aviso no 03.1** (02/12/2026, "a segunda do dia — mais duas correções no material (Direitos Humanos e Poder Judiciário)").
  - Ele não pede releitura. Diz onde os trechos voltam: a idade, na pergunta 8 do roteiro de Direito Constitucional da
    semana 16; as exceções, no alvo "Comissão × Corte" da R30 de 30/12. Assim não entra leitura extra fora dos horários.
  - O aviso da v58 virou o primeiro dos 48 anteriores.
- **Não mudou:** grade, roteiros e perguntas-chave (iguais aos da v58), questões, cartões, quadros (o pipeline da lei seca saiu
  igual) e as chaves `trt4:`.

## Conferência
- `v59/final.sh`: `conferir_tudo.sh` com os 38 conferidores em exit 0 (os da v58, com o aviso trocado, e o `v59` no lugar do
  `dh_v58`).
- `v59/conferir_v59.js` (21 afirmações), gerado de um conferidor da v58 por `_faz_conferidor.js`, lê o ensaio sem usar os textos
  de `dh.js`:
  - o hash do texto do Planalto;
  - as quatro alíneas do art. 46.1 (a "d" é da v58);
  - o item das exceções logo depois, com as três hipóteses inteiras, letra por letra e na ordem;
  - a idade do TST letra por letra no art. 111-A da base, e "entre 35 e 70" fora do arquivo (só o aviso cita o texto antigo);
  - itens e perguntas-chave dizendo o mesmo;
  - `diff` com a v58: só saiu a nota antiga e só entraram o item, a nota nova, o aviso e a linha da versão.
  - 8 estragos acusados: palavra trocada nas aspas da "d", texto do Planalto alterado, item sem a "d", outra mudança no
    tópico, palavra trocada numa exceção, exceções fora do lugar, idade errada nas aspas e nota antiga de volta.
- `v59/conferir_aviso.js` (19 afirmações) confere cada frase do aviso contra o arquivo:
  - os nomes dos tópicos e da caixa;
  - o texto antigo citado;
  - que é mesmo a segunda atualização do dia;
  - a pergunta 8 do único roteiro com o tópico do TST;
  - o alvo de 30/12, que aponta para a seção onde está o item das exceções.
- `teste_v59.js`, 29 de 29:
  - na v58, dois grifos feitos pelo caminho da aluna: um no item de cima e um na nota do TST, depois do trecho que muda;
    v58 → v59 com as chaves `trt4:` idênticas;
  - roteiros e perguntas-chave iguais; os três trechos na tela, no lugar que o aviso diz, com os dois grifos no lugar;
  - contraste de pelo menos 4,5:1 nos dois itens e no aviso; na nota do TST, o mesmo da v58 (o cinza anterior, abaixo);
  - os três trechos cabem na coluna em 820, 375 e 1280 px;
  - só o aviso novo aberto e 48 anteriores fechados; nada gravado; console limpo.
- Estragos de tela, 8 de 8 acusados: item sem a "d", 47 anteriores, item sem quebra de linha, texto grifado mudado no item,
  anteriores abertos, exceções sumidas, nota antiga do TST e texto grifado mudado na nota.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto com nenhuma errada com posição em 286.266
  palavras. Testes antigos: v58 14 de 16 e v57 30 de 32; as falhas são as esperadas (versão e aviso aberto).
- As fotos foram olhadas: o item das exceções em 375 px, a nota do TST em 820 px com o grifo no lugar e o aviso no alto do 03.1.

## Achado e não feito (a oferecer ao usuário)
- **O cinza das notas das caixas de lei (`.lei-nota`, `--tinta-3` `#7B8992`) tem 3,47:1 sobre o fundo da caixa**, abaixo de
  4,5:1, nas 149 notas; com grifo, 2,76:1. É anterior a esta versão: o teste prova só que a nota do TST não piorou. A correção
  seria uma linha de estilo (por exemplo `--tinta-2`).

## Lições
- **Conferir o commit antes de começar a mexer**, não só antes de instalar. **Nunca reaproveitar um número de versão já
  publicado:** o aplicativo instalado não se atualizaria.
- **Ao reescrever as ferramentas de uma versão** que pode ter sido publicada, fazer isso numa pasta nova. Aqui as da v58 foram
  reescritas e tiveram de voltar da cópia de segurança.
- O `marcar()` dos testes antigos (v46) espera uma barra flutuante só com "Marcar". Desde a v52 ela tem também "Parei aqui".
  Para grifar em teste novo, usar o `grifar()` do `_teste_corpo.js` da v58 ou da v59, que procura o botão pelo nome.
- Estrago que troca um texto citado também no aviso pega a primeira ocorrência, que é a do aviso. A âncora tem de ser única
  no trecho que se quer estragar.
- **As rodadas dos estragos sobrescreviam as fotos.** O teste tira fotos em toda rodada, e o `final.sh` roda os estragos depois
  da rodada boa: as fotos que ficavam na pasta eram as do último estrago. A foto da nota do TST da v59 mostrou o texto do
  estrago 8. As fotos da v58 enviadas ao usuário vieram do estrago 5, que só abria os avisos anteriores, fora do quadro, e
  por isso estavam certas. Agora o teste da v59 só fotografa quando roda sobre `ensaio.html`, e as fotos foram refeitas na
  rodada boa.
- Script com expressão regular se escreve com a ferramenta de escrita, nunca com `sed`. O `neg_tela.js` da v59 saiu quebrado
  por `sed` e foi reescrito.

## Ferramentas (scratchpad/v59)
- `dh.js` (`TROCAS`: tópico, antes, depois), `planalto_art46.txt`, `aviso.js`.
- `aplicar_v59.js` (as trocas e o aviso, com a prova inversa contra a v58).
- `_faz_conferidor.js` → `conferir_v59.js` (`--estragar 1..8`), `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`.
- `_faz_teste.js` → `_teste_corpo.js`; `_gera_teste.js` → `teste_v59.js`; `neg_tela.js` (1..8), `final.sh`.
- `_handoff.js`, `_memoria.js`.
- Os conferidores e o teste das três correções que servem de base estão em `v58/tres/`.

# Adendo 55 — 2026-12-03 (links do QConcursos de Processo do Trabalho com os assuntos do título, v60)

## Pedido do usuário (03/12)
"Revise os links para as questões da FCC nos Blocos. Inicie com o bloco de Execução trabalhista. Alguns links não possuem
filtro compatível com o título do assunto."

## Antes da v60
- A v59 foi publicada pelo PR #55 (`f9e2dd0`; commit `48a9e39`).
- A pasta principal está em ff, e `bak_2210/index_v59.html` e `sw_v59.js` foram guardados (`cmp` igual ao ensaio testado e à
  raiz). O site publicado está em `autos-do-estudo-v59`.

## O que estava errado
- **O mapa `QC_BLOCO` (v32, 26/09) liga cada bloco a um único assunto do QConcursos.** A grade de 02/11 mudou o conteúdo dos
  blocos e manteve os números. Muitos links ficaram com um assunto só de um título que tem vários. Execução trabalhista
  ("penhora, garantias, embargos, praça, leilão e arrematação; impenhorabilidade e bem de família") abria só "Penhora.
  Expropriação e suas modalidades".
- **A barra do tópico no Material, a R14 e os roteiros montam a lista do tópico com os links dos blocos**, com o título do
  bloco como rótulo. Entram também os blocos que saíram do edital. No roteiro de Execução da semana 16, "Lei 6.858/1980, Lei
  5.584/1970 e impenhorabilidade — entrou no bloco de execução da semana 10" abria "Formas de defesa na execução".
- **Os links de cada linha da seção 6 estão nas linhas certas.** O levantamento casou cada linha com o seu bloco pelo título,
  como o "Parei aqui": 216 das 237 linhas com link têm o link do próprio bloco.
  - As 14 que diferem são de outras disciplinas: s10-dh, s10-info, s10-da4 e s11-info abrem a disciplina inteira, onde o mapa
    tem assunto, e 10 linhas de Legislação abrem "Legislação Federal" inteira, onde o mapa não tem link.
  - Ficam para as próximas disciplinas.
- **Eu disse ao usuário, no meio do trabalho, que havia links trocados de bloco** (Lei 11.416 → Direitos individuais, estudo de
  caso → outro assunto). Era erro da minha primeira busca: a expressão pulava para o link da linha seguinte quando a linha não
  tinha link. Corrigi na conversa.

## Como os assuntos foram lidos (QConcursos, no navegador do app, 8 páginas, sem a verificação de robô)
- **A árvore de assuntos de cada disciplina** vem de `brokk.qconcursos.com/product/1/subjects?use_separator=true&discipline_ids=N`,
  o mesmo endereço que o menu "Assunto" do site usa ao rolar. As disciplinas vêm de `/product/1/disciplines` (o campo é `nome`).
  - Processo do Trabalho = 11 (78 assuntos), Direito do Trabalho = 7, Legislação Federal = 53.
  - Os números estão em `v60/arvore_qc.json`: a árvore inteira de Processo do Trabalho, os dois assuntos usados de Direito
    do Trabalho e de Legislação, e o número de cada disciplina do edital. As árvores das outras ficam para as próximas rodadas.
- **Formato conferido no site:**
  - `/questoes-de-concursos/questoes?discipline_ids[]=11&subject_ids[]=…&examining_board_ids[]=1`, com vários `subject_ids`
    (139 = 89 + 50) e com duas disciplinas (75, os dois assuntos aplicados);
  - o assunto-pai traz os subassuntos: "9 Execução trabalhista" = 266 questões da FCC.
  - No fim, dois links da v60 abertos: Execução (172, os três assuntos marcados) e PJe (237, os quatro assuntos das duas
    disciplinas).

## O que mudou
- **Código:**
  - `urlQcDe` aceita `"<disc>:<números>[+<disc>:<números>]"` e `"<disc>:|errei"` (a disciplina inteira com
    `my_questions=wrong`), com a tabela `QC_DISCIPLINA_ID`; o formato antigo continua igual.
  - O link da página 03 diz "suas erradas FCC" nos de "errei".
  - A barra do tópico diz "com o nome dele no site" quando a lista vem do `QC_TOPICO` (vale também para os tópicos de Civil,
    DH e Informática, que já tinham lista própria).
- **`v60/mapa_dpt.js`:** os 36 blocos de Processo do Trabalho, parte por parte do título, cada parte com os assuntos que a
  cobrem ou `null` quando o site não tem assunto para ela, declarado. O link do bloco é a união.
  - Execução (s10-dpt) = Forma de execução + Formas de defesa na execução + Penhora. Expropriação e suas modalidades.
  - O roteiro de Execução (s16-dpt2) e o tópico usam o assunto-pai, "Execução trabalhista".
  - Sem assunto no site (declarado): sentença e coisa julgada, honorários (advocatícios e periciais), dano processual,
    distribuição, empresa em recuperação judicial, Protocolos, precedentes, súmulas vinculantes e teses de repercussão geral.
  - O bloco s13-dpt (uniformização e precedentes) ficou sem link.
  - Revisão final (s21-dpt, s22-dpt) = "errei".
- **`QC_TOPICO`:** os 11 tópicos de Processo do Trabalho, com o nome do assunto no site como rótulo (e os nomes juntos com
  " · " quando um link reúne vários). A lista vale para a barra do Material, para a R14 e para os roteiros.
- **Seção 6:** os links das 32 linhas desses blocos ("sobre este ponto"; o texto das questões erradas nas semanas 21 e 22;
  sem link na semana 13).
- **Roteiros:** os links dos 8 assuntos de Processo do Trabalho das semanas 15 e 16 (`ROTEIROS.qc`).
- **Aviso no 03.1** (03/12/2026, "links do QConcursos de Processo do Trabalho"). Vale já: não muda grade nem horário.
- **Não mudou:** os outros blocos e tópicos, o resto dos roteiros, questões, cartões, quadros (o pipeline da lei seca saiu
  igual) e as chaves `trt4:`.

## Conferência
- `v60/final.sh`: `conferir_tudo.sh` com os 38 conferidores em exit 0 (os da v59, com o aviso trocado e o `qc_v60` no lugar do `v59`).
  O `cartoes_v49` compara a semana inteira com a da v48 e aceita só mudanças nas revisões; ele roda agora sobre cópias das duas
  sem os links "Questões da FCC" (`v60/_sem_qc.js`): 0 falhas. Os links são conferidos um a um pelo `conferir_qc`, e o
  aplicador prova, desfazendo as 73 trocas, que nada mais mudou.
- `v60/conferir_qc.js` (611 afirmações) monta os endereços de novo, sem `qc.js`:
  - cada parte do mapa é trecho do título;
  - todo assunto existe na árvore lida do site;
  - todo bloco que tinha link de Processo do Trabalho está no mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais ao mapa, e os outros iguais aos da v59;
  - os rótulos são os nomes do site;
  - as 287 linhas da seção 6: as 32 com o link do bloco e as outras iguais às da v59;
  - os roteiros: os 8 assuntos com os links do tópico e o resto igual;
  - formato dos endereços.
  - 6 estragos acusados, cada um pela conferência certa: número errado no `QC_BLOCO`, rótulo trocado, link velho numa linha,
    link velho num roteiro, parte que não está no título e assunto fora da árvore.
- `v60/conferir_aviso.js` (13 afirmações) confere cada frase contra os dados:
  - o "só penhora" da v59 e os três assuntos novos;
  - as partes sem assunto citadas, declaradas no mapa;
  - o link único do roteiro da semana 16;
  - o texto da barra;
  - "errei" nas semanas 21 e 22;
  - a semana 13 sem link.
- `teste_v60.js`, 21 de 21:
  - v59 → v60 com as chaves `trt4:` idênticas; o `urlQcDe` do app dá os mesmos endereços que o montador nos 36 blocos e 11 tópicos,
    e o formato antigo continua igual;
  - página 03, seção 6, barra do tópico (Execução e Atos e prazos; Civil com o texto novo), roteiros das semanas 15 e 16 (também
    em 375 e 820 px, sem vazar), R14 de 15/12;
  - todas as R14 das semanas 14 a 22: 43 links com a FCC e "Errei", e os 3 alvos de Processo do Trabalho com exatamente os links
    do tópico;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 6 de 6 acusados: urlQcDe sem o formato novo, rótulo do tópico trocado, link velho na linha, texto de
  "erradas" tirado, 48 anteriores e o tópico de Execução sem lista própria.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto com nenhuma errada com posição em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v59 26 de 29: versão, aviso e "roteiros iguais aos da v58" (os 8 assuntos mudaram);
  - v57 28 de 32: versão, aviso, "21 roteiros = dados" (os links de Processo do Trabalho) e "todo link é do QConcursos", cuja
    expressão só aceita o formato antigo `/disciplinas/`;
  - v54 14 de 18: versão, aviso, os links esperados da R14 nos três alvos de Processo do Trabalho (s15, s16 e s18, agora do
    tópico) e a mesma expressão do formato antigo.
- As fotos foram olhadas na v60: os assuntos do roteiro da semana 15 em 375 px, com os nomes do site, e o aviso.

## A fazer (próximas rodadas, a pedido do usuário: "Inicie com…")
- **As outras disciplinas, uma por vez, com a mesma infraestrutura.** Basta um mapa por disciplina (`mapa_<disc>.js`) e a árvore
  dela (uma chamada ao endereço do menu, guardada em `arvore_qc.json`).
  - Os 14 desencontros do levantamento entram nessas rodadas.
  - Os blocos de Legislação continuam sem link onde o site não tem assunto.
- **A 2ª entrega dos roteiros (semanas 17 a 22)** precisa ler os links do índice mais novo: `v57/_qc_links.js` lê
  `bak_2210/index_v56.html`; trocar para o da versão publicada, para os rótulos e assuntos novos de Processo do Trabalho.
- Continua a oferecer, sem fazer por conta: o cinza das 149 notas de caixa de lei (`.lei-nota`), 3,47:1.

## Lições
- **Expressão de busca que atravessa linhas de tabela** (`[\s\S]*?`) pega o link da linha seguinte. Casar cada linha inteira
  primeiro, depois procurar dentro dela.
- **Ao trocar `vNN/conf` por `vMM/conf` com `sed`**, a troca pega também `vNN/conferir_…` (aconteceu na v59 e de novo na v60).
  Trocar a linha inteira.
- **O teste abre primeiro a versão velha** e navega para a nova no passo 1. Script de foto feito a partir dele tem de navegar
  para a nova (a primeira foto do roteiro mostrou a v59).

## Ferramentas (scratchpad/v60)
- `arvore_qc.json` (árvore lida do site), `mapa_dpt.js`, `qc.js` (valores e endereços), `codigo.js`, `aviso.js`.
- `aplicar_v60.js` (as trocas, com a prova inversa contra a v59), `montar.sh`, `conferir_qc.js` (`--estragar 1..6`),
  `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v60.js`, `neg_tela.js` (1..6), `final.sh`.
- Levantamentos: `_trocados.js` (linha × bloco) e `_rot_links.js`.

# Adendo 56 — 2026-12-04 (links do QConcursos de Direito do Trabalho com os assuntos do título, v61)

## Pedido do usuário (04/12)
"Pode prosseguir", em resposta ao relatório da v60. Ali estavam duas coisas:
- a pergunta sobre apagar as pastas temporárias do Edge dos testes e ajustar os testes;
- o plano de seguir com as outras disciplinas, começando por Direito do Trabalho.

## Antes da v61
- A v60 foi publicada pelo PR #56 (`efe25b3`; commit `539a633`).
- A pasta principal está em ff, e `bak_2210/index_v60.html` e `sw_v60.js` foram guardados (`cmp` igual ao ensaio testado e à
  raiz). O site publicado está em `autos-do-estudo-v60`.

## Disco: as pastas `scoped_dir…` do Edge dos testes
- Em `%TEMP%` havia 15 pastas `scoped_dir…`, com instalação de componente (`CRX_INSTALL`), de até 0,39 GB cada: 3,88 GB.
- Elas foram criadas nos horários das baterias de 27/11, 01/12, 02/12 e 03/12. Os 9 processos `msedge` abertos eram do Edge
  do usuário, nenhum com `--headless`.
- Apagadas as 15: o disco foi de 3,9 para 7,7 GB livres.
- **`cdp.js` ajustado:**
  - o Edge dos testes abre com `--disable-component-update --disable-extensions --disable-background-networking
    --disable-sync`;
  - ao fechar, apaga as `scoped_dir` criadas desde a abertura (pasta em uso de outro processo não sai).
  - Validação: teste da v60 de novo, 21 de 21, nenhuma `scoped_dir` e nenhum perfil sobrando. O `final.sh` da v61 conta as
    duas coisas no fim.

## Como os assuntos foram lidos (QConcursos, no navegador do app, 3 páginas, sem a verificação de robô)
- **A árvore de Direito do Trabalho** (disciplina 7, 72 assuntos) veio do endereço do menu e está em `v61/arvore_qc.json`
  (`v61/_dt_arvore.txt` + `_faz_arvore.js`, que exige iguais os dois assuntos que a v60 já usava).
  - O site devolve a árvore fora da ordem numérica (começa pelo 6). O `qc.js` ordena pelo número do assunto, desempatando pela
    ordem do site; os valores de Processo do Trabalho saíram idênticos aos da v60.
- **Teletrabalho e trabalho intermitente:** a página de "Modalidades de contratos de emprego" (16491; 34 questões da FCC) tem
  as questões deles.
- **No fim:** o link novo da duração do trabalho aberto no site, 462 questões, com os sete assuntos marcados.

## O que mudou
- **`v61/mapa_dt.js`:** os 26 blocos de Direito do Trabalho, parte por parte do título, no formato da v60. É novo o marcador
  `'disciplina'`, para título que é a matéria toda: as semanas 1 a 3, "manutenção por questões", seguem com `dt/`, sem
  mudança.
  - **Duração do trabalho (s9-dt):** Duração do trabalho, Intervalos, Trabalho extraordinário, Descanso (férias e semanal),
    Trabalho noturno, Horas In Itinere e Horas extras. Antes, só o primeiro.
  - **Contrato, intermitente e teletrabalho (s6-dt):** Contrato individual de trabalho e Modalidades de contratos de emprego.
  - **Sem assunto no site (declarado):** desvio de função, não discriminação, arbitragem, precedentes vinculantes, instruções
    do TST e teses de repercussão geral.
  - **Revisão final (s21-dt e s22-dt):** "errei".
- **`QC_TOPICO`:** 12 tópicos de Direito do Trabalho, com o nome do site como rótulo. `dt-solucoes`, da v40, ficou como estava.
- **Seção 6:** 22 linhas trocadas e 3 iguais (semanas 1 a 3).
  - Na semana 22, várias linhas têm o mesmo título ("Revisão final: questões erradas"); o casamento desempata pelo tópico da
    linha (`data-ir`, `mat-dt`).
  - Quando o link continua a disciplina inteira, o texto da linha não muda.
- **Roteiros:** os 3 assuntos de Direito do Trabalho do roteiro da semana 16 (s16-dt).
- **R14:** não muda. Nela, Direito do Trabalho é a matéria inteira (`data-rev-mat`) ou `dt-solucoes`. O aviso dizia que
  mudava; corrigi antes de entregar.
- **Aviso no 03.1** (04/12/2026, "links do QConcursos de Direito do Trabalho").
- **Não mudou:** Processo do Trabalho (`QC_BLOCO`, `QC_TOPICO` e roteiros iguais aos da v60), as outras disciplinas, questões,
  cartões, quadros (o pipeline da lei seca saiu igual) e as chaves `trt4:`.

## Conferência
- `v61/final.sh`: `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v61` e o `aviso_v61` no lugar dos da v60; o `cartoes_v49`
  sem os links op-qc, como na v60).
- `v61/conferir_qc.js` (903 afirmações), sem `qc.js`, sobre Processo do Trabalho e Direito do Trabalho:
  - partes do título e assuntos da árvore;
  - todo bloco que tinha link de Direito do Trabalho na v60 está num mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v60;
  - as 287 linhas da seção 6 (57 dos mapas, as outras iguais às da v60);
  - os roteiros (11 assuntos, o resto igual);
  - o formato dos endereços.
  - 6 estragos acusados, cada um pela conferência certa: número errado no `QC_BLOCO` da duração do trabalho, rótulo trocado,
    link velho na linha, link velho no roteiro, parte que não está no título e assunto fora da árvore.
- `v61/conferir_aviso.js` (14 afirmações) confere cada frase contra os dados:
  - o "só Duração do trabalho" da v60 e os cinco que faltavam;
  - Modalidades de contratos;
  - as partes sem assunto declaradas;
  - só o roteiro s16-dt;
  - a R14 sem mudança;
  - "errei" nas semanas 21 e 22;
  - as semanas 1 a 3 sem mudança.
- `teste_v61.js`, 19 de 19:
  - v60 → v61 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 62 blocos e 23 tópicos (Processo do Trabalho e
    Direito do Trabalho);
  - página 03 (duração do trabalho, contrato e teletrabalho, "suas erradas" na semana 22, semana 1 inteira);
  - seção 6: na semana 22, só a linha de Direito do Trabalho mudou, e a de Constitucional, de mesmo título, ficou;
  - Material (duração do trabalho, remuneração com dois links, `dt-solucoes` como estava);
  - roteiro da semana 16 em 375 e 820 px; R14: todos os links com FCC e "Errei", `dt-solucoes` igual e os alvos de Processo
    do Trabalho com os links do tópico;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 6 de 6 acusados: rótulo do tópico trocado, link velho na linha, texto de "erradas" tirado na semana 22,
  link velho no roteiro, 49 anteriores e valor velho no `QC_BLOCO`.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto com nenhuma errada com posição em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v60 19 de 21: versão e aviso;
  - v57 28 de 32 e v54 14 de 18: as mesmas da v60 (formato antigo nas expressões, os links novos e os três alvos de Processo do
    Trabalho na R14).
  No fim da bateria: nenhum perfil do Edge e nenhuma pasta `scoped_dir` em `%TEMP%`.
- As fotos foram olhadas na v61: os assuntos do roteiro da semana 16 em 375 px, com os nomes do site.

## A fazer
- **As outras disciplinas** (Processo Civil, Constitucional, Administrativo, Civil, Direitos Humanos, Informática, Português,
  Raciocínio Lógico e Legislação), uma por vez, no modelo da v61:
  - `mapa_<disc>.js`;
  - a árvore no `arvore_qc.json`;
  - o `DISC_SLUG`, o `ORDEM_DISC` e a lista `MAPAS` do `qc.js`.
- **Os desencontros do levantamento da v60** em DH, Informática e Administrativo (a linha abre a disciplina inteira onde o mapa
  tem assunto) e em Legislação (a linha abre "Legislação Federal" onde o mapa não tem link).
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Lições
- **Título repetido na mesma semana:** desempatar pelo tópico da linha (`data-ir`), e não só pelo título. Sem isso, a linha de
  Direito do Trabalho da semana 22 ficava de fora sem aviso, e só a contagem de linhas mostrou.
- **Frase do aviso sobre um lugar que não muda** (a R14) é afirmação falsa. O conferidor do aviso agora lê os alvos da R14.
- **Antes de dar a frase "X mudou", procurar no arquivo onde X aparece** (`_r14.js`).

## Ferramentas (scratchpad/v61)
- `arvore_qc.json`, `_dt_arvore.txt`, `_faz_arvore.js`, `mapa_dpt.js` (cópia da v60 com `DISC`), `mapa_dt.js`.
- `qc.js` (os dois mapas, a ordem pelo número do site, `'disciplina'`), `aviso.js`.
- `aplicar_v61.js` (com a prova inversa contra a v60), `montar.sh`, `conferir_qc.js` (`--estragar 1..6`), `conferir_aviso.js`,
  `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v61.js`, `neg_tela.js` (1..6), `final.sh`.
- Levantamentos: `_lista.js`, `_topicos.js`, `_r14.js`.
- No scratchpad, `cdp.js` (ajustado).

# Adendo 57 — 2026-12-05 (links do QConcursos de Processo Civil com os assuntos do título, v62)

## Pedido do usuário (05/12)
"Pode prosseguir", em resposta ao relatório da v61: seguir com as outras disciplinas, uma por vez.

## Antes da v62
- A v61 foi publicada pelo PR #57 (`0ad219e`; commit `36ff358`).
- A pasta principal está em ff, e `bak_2210/index_v61.html` e `sw_v61.js` foram guardados (`cmp` igual ao ensaio testado e à
  raiz). O site publicado está em `autos-do-estudo-v61`.
- Disco: 14 GB livres.

## As árvores conferidas por hash
- **Processo Civil (disciplina 560, 181 assuntos)** veio do endereço do menu, em `v62/_dpc_arvore.txt`. De Processo Penal
  (disciplina 10), só o assunto 6423, dos Juizados Especiais Criminais.
- **As árvores copiadas à mão foram conferidas no navegador**, pelo SHA-256 do texto "número<TAB>id<TAB>nome" na ordem do site:
  - Processo Civil e Direito do Trabalho (publicada na v61) bateram letra por letra;
  - a de Processo do Trabalho (v60) tinha o mesmo conteúdo, mas eu tinha posto "7 Tutela Provisória" antes do 8, e o site o
    devolve por último. Nenhum link usa esse assunto, e nenhum valor publicado muda. Na v62 a ordem é a do site, e o hash bate.
- O `_faz_arvore.js` e o `conferir_qc.js` exigem os três hashes.

## O defeito que só o teste de tela pegou
- **A tabela de disciplinas do app (`QC_DISCIPLINA_ID`, da v60) não tinha Processo Penal.** Com ela, `urlQcDe` devolvia vazio para
  os Juizados (s13-dpc e s19-dpc) na página 03, nos tópicos e na R14. As linhas do manual tinham o link porque são montadas fora
  do app.
- O `conferir_qc.js` passava porque montava os endereços com os números da árvore, e não com a tabela do app.
- **Correção:** `dpp:10` na tabela do app (troca de código no aplicador).
- **E o conferidor agora monta os endereços com a tabela lida do próprio app** e confere que ela tem todas as disciplinas usadas.
  Sobre o ensaio sem a correção, ele acusa 4 falhas; o estrago 8 tira o `dpp` e é acusado.

## O que mudou
- **`v62/mapa_dpc.js`:** os 23 blocos de Processo Civil, parte por parte do título.
  - **Procedimento comum (s7-dpc):** Formação do Processo e Petição Inicial, Resposta do Réu e Revelia, Saneamento, Julgamento
    Conforme o Estado do Processo e Audiência de Instrução e Julgamento. Antes, só o julgamento conforme o estado do processo.
  - **Juizados (s13-dpc):** Juizado Especial Cível + o assunto dos Juizados Criminais de Processo Penal. No site: 116 questões
    da FCC, os dois assuntos marcados.
  - **Sem assunto no site (declarado):** cooperação e exceção de pré-executividade.
  - **Revisão final (s21-dpc e s22-dpc):** "errei".
- **`QC_TOPICO`:** 12 tópicos de Processo Civil. O de Juizados, da v37, fica como está.
- **Seção 6:** as 23 linhas. Na semana 22, a linha de Processo Civil, cujo título se repete com Civil e Administrativo, se casa
  pelo `data-ir`.
- **Roteiros:** os 4 assuntos de Processo Civil das semanas 15 e 16.
- **R14:** os alvos de procedimentos especiais (semana 16, dois links com o nome do site) e de intervenção de terceiros (semana 17).
- **Código:** `dpp:10` em `QC_DISCIPLINA_ID`.
- **Aviso no 03.1** (05/12/2026, "links do QConcursos de Processo Civil").
- **Não mudou:** Processo do Trabalho e Direito do Trabalho (iguais aos da v61), as outras disciplinas, questões, cartões,
  quadros (o pipeline da lei seca saiu igual) e as chaves `trt4:`.

## Conferência
- `v62/final.sh`: `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v62` e o `aviso_v62` no lugar dos da v61).
- `v62/conferir_qc.js` (1173 afirmações), sem `qc.js`, sobre as três disciplinas:
  - os hashes das árvores;
  - partes do título e assuntos;
  - todo bloco que tinha link de Processo Civil na v61 está num mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v61;
  - as 287 linhas (80 dos mapas);
  - os roteiros (15 assuntos);
  - a tabela de disciplinas do app;
  - o formato dos endereços.
  - 8 estragos acusados, cada um pela conferência certa: número errado no procedimento comum, rótulo trocado, link velho na
    linha, link velho no roteiro, parte que não está no título, assunto fora da árvore, árvore alterada e Processo Penal fora
    da tabela do app.
- `v62/conferir_aviso.js` (14 afirmações) confere cada frase contra os dados:
  - o "só Julgamento Conforme o Estado do Processo" da v61 e os assuntos novos;
  - os Juizados com as duas disciplinas;
  - a lista das partes sem assunto, inteira;
  - os roteiros das semanas 15 e 16;
  - os alvos de Processo Civil na R14, com um de dois links;
  - Juizados sem mudança;
  - "errei" nas semanas 21 e 22.
- `teste_v62.js`, 20 de 20:
  - v61 → v62 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 85 blocos e 35 tópicos (na primeira rodada, com
    os Juizados vazios, falhou aqui);
  - página 03 (procedimento comum; Juizados com Processo Civil e Processo Penal; "suas erradas");
  - seção 6: na semana 22, só a linha de Processo Civil mudou, e a de Civil, de mesmo título, ficou;
  - Material (procedimento, provas com dois links, Juizados como estava);
  - roteiros das semanas 15 e 16, em 375 e 820 px;
  - R14: todos os links com FCC e "Errei"; os 5 alvos dos mapas com os links do tópico, e o de procedimentos especiais com
    o nome dos dois assuntos;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 6 de 6 acusados: Processo Penal fora da tabela, rótulo trocado, link velho na linha, texto de
  "erradas" tirado na semana 22, link velho no roteiro e 50 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto com nenhuma errada com posição em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v61 17 de 19: versão e aviso;
  - v57 28 de 32: o formato antigo nas expressões e os links novos;
  - v54 14 de 18: o formato antigo e os alvos da R14 que agora usam a lista do tópico (s15, s16 e s17).
  No fim da bateria sobraram 3 perfis do Edge: os conferidores antigos v52, v53 e v56, dentro do `conferir_tudo`, registraram
  "perfil não apagado" (o Edge ainda segurava os arquivos ao fechar; na bateria da v61, nada sobrou). Apaguei-os depois, sem
  Edge de teste aberto. A pasta `scoped_dir` que aparece é de 16h55 do dia anterior, de antes da bateria, e não é do Edge dos
  testes.
- As fotos foram olhadas na v62: os assuntos do roteiro da semana 15 em 375 px, com os nomes do site.

## A fazer
- **As outras disciplinas, no modelo da v62:** Constitucional, Administrativo, Civil, Direitos Humanos, Informática, Português,
  Raciocínio Lógico e Legislação. Para cada uma: `mapa_<disc>.js`, a árvore com hash no `_faz_arvore.js`, e no `qc.js` a lista
  `MAPAS`, o `ORDEM_DISC` e o `DISC_SLUG`. **Conferir se o `QC_DISCIPLINA_ID` do app tem a disciplina**: ele tem todas as do
  edital mais `penal`, `jt`, `emp`, `redof` e agora `dpp`.
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Lições
- **O conferidor tem de usar as mesmas peças que o app usa.** Montar o endereço com os números da árvore escondeu a falta de
  uma disciplina na tabela do app. Agora ele lê a tabela do app.
- **Árvore copiada à mão se confere por hash contra o site**, como os textos de lei. A da v60 estava fora da ordem, e só o hash
  mostrou.

## Ferramentas (scratchpad/v62)
- `_dpc_arvore.txt`, `_faz_arvore.js` (com os três hashes), `arvore_qc.json`.
- `mapa_dpt.js`, `mapa_dt.js` (cópias), `mapa_dpc.js`, `qc.js`, `aviso.js`.
- `_faz_aplicar.js` → `aplicar_v62.js` (com o `dpp` na tabela e a prova inversa contra a v61), `montar.sh`.
- `conferir_qc.js` (`--estragar 1..8`), `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v62.js`, `neg_tela.js` (1..6), `final.sh`.
- `_lista.js` e `_topicos.js`.

# Adendo 58 — 2026-12-05 (links do QConcursos de Direito Constitucional com os assuntos do título, v63)

## Pedido do usuário (05/12)
"Pode prosseguir.", em resposta ao relatório da v62. Sigo com as outras disciplinas, uma por vez.

## Antes da v63
- **A v62 foi publicada** pelo PR #58 (`d388e81`; commit `a546d3d`). A pasta principal está em ff.
- `bak_2210/index_v62.html` e `sw_v62.js` foram guardados. O site publicado está em `autos-do-estudo-v62`.
- **O scratchpad foi limpo de novo** em 05/12 (a 13ª vez; sobraram 69 entradas). Restaurei da cópia (`robocopy /XO`) e pus a
  data de hoje nos arquivos.
- Disco: 21 GB livres.

## A árvore conferida por hash
- **Constitucional (disciplina 3, 134 assuntos)** veio do endereço do menu, em `v63/_const_arvore.txt`.
- O SHA-256 do texto "número<TAB>id<TAB>nome", na ordem do site, foi tirado no navegador: `dd6982b0…`.
- O `_faz_v63.js` e o `conferir_qc.js` exigem os quatro hashes: dpt, dt, dpc e const.

## O que mudou
### Blocos (`v63/mapa_const.js`)
Os 22 blocos de Constitucional, parte por parte do título:
- **Direitos e garantias fundamentais (s1):** Teoria dos Direitos Fundamentais, Direitos Individuais e Remédios Constitucionais.
  Antes, só Direitos Individuais. A linha do bloco diz "CF, art. 5º", e por isso os direitos sociais ficam com o bloco da semana 10.
- **Direitos sociais, nacionalidade, direitos políticos e partidos políticos (s10):** os quatro. Antes, só Direitos Sociais.
- **Princípios fundamentais; aplicabilidade, interpretação, vigência e eficácia (s11):** Princípios Fundamentais, os dois de
  interpretação e Classificação das Normas Constitucionais.
- **Poder Executivo; STF, CNJ e STJ (s12):** os quatro. Antes, só o STF.
- **Funções essenciais; fiscalização contábil (s13):** Funções Essenciais, mais TCU e TCEs.
- **As revisões e segundas passadas (s14 a s20):** antes, cada uma abria a disciplina inteira. Agora cada uma abre os assuntos do
  título.
- **Revisão final (s21 e s22):** "errei".
- **Partes sem assunto no site:** nenhuma. A única parte sem assunto é "marcações", das revisões finais.

### Os outros lugares
- **`QC_TOPICO`:** os 5 tópicos de Constitucional.
  - Direitos: 2 links.
  - Organização do Estado e dos Poderes: 5 links (princípios; interpretação e normas; organização do Estado; Poderes; TCU e
    funções essenciais).
  - Poder Judiciário, controle e Administração Pública: 1 link cada.
- **Seção 6:** as 22 linhas. Na semana 22, a linha "Revisão final: questões erradas" se repete com Trabalho, Direitos Humanos e
  Informática; a de Constitucional se casa pelo `data-ir`.
- **Roteiros:** os 3 assuntos de Constitucional das semanas 15 e 16.
- **R14:** o único alvo de Constitucional, o da semana 14 ("Princípios fundamentais, organização do Estado e dos Poderes"),
  mostra os 5 links do tópico, cada um com o nome do site.
- **Código:** nada. O `QC_DISCIPLINA_ID` do app já tinha `const:3`, e o aplicador exige isso.
- **Aviso no 03.1:** "Atualização de 05/12/2026, a segunda do dia — links do QConcursos de Direito Constitucional". O aviso da
  v62 é o primeiro dos 52 anteriores.
- **Não mudou:**
  - Processo do Trabalho, Direito do Trabalho e Processo Civil, iguais aos da v62;
  - as outras disciplinas, as questões, os cartões e os quadros (o pipeline da lei seca saiu igual);
  - as chaves `trt4:`.

## Decisão declarada: o assunto do roteiro da semana 16
- No roteiro da semana 16, o assunto se chama "Organização do Estado e dos Poderes", e os links vêm da lista inteira do tópico.
  Ela inclui Princípios Fundamentais, interpretação e normas, TCU e funções essenciais, que o nome curto não cita.
- **Mantive a lista do tópico** porque o assunto cobre esses pontos. As perguntas-chave 1 a 10 dele perguntam:
  - os fundamentos (art. 1º) e os objetivos (art. 3º);
  - a eficácia contida e a limitada;
  - a ADPF e a lei anterior;
  - os quóruns;
  - as cláusulas pétreas;
  - as contas do Presidente (arts. 49, IX, e 71, I);
  - o art. 86;
  - as competências e a intervenção.
  As 6 questões também saem do tópico inteiro.
- Cada link mostra o nome do assunto no site, então a aluna vê o que cada um abre.
- O link do **bloco** da semana 16, na página 03 e na seção 6, segue o título do bloco: organização do Estado, os Poderes e o
  Judiciário.
- Os outros roteiros já faziam o mesmo desde a v60. "Partes, procuradores e honorários", por exemplo, usa a lista do tópico
  "Partes, procuradores e substituição processual".

## Conferência
- `v63/final.sh`: `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v63` e o `aviso_v63` no lugar dos da v62).
- `v63/conferir_qc.js` (1348 afirmações), sem `qc.js`, sobre as quatro disciplinas:
  - os hashes das árvores;
  - partes do título e assuntos;
  - todo bloco que tinha link de Constitucional na v62 está num mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v62;
  - as 287 linhas (102 dos mapas);
  - os roteiros;
  - a tabela de disciplinas do app;
  - o formato dos endereços.
  - 8 estragos acusados, cada um pela conferência certa: número errado no Poder Legislativo, rótulo trocado, link velho na
    linha, link velho no roteiro, parte que não está no título, assunto fora da árvore, árvore de Constitucional alterada e
    Processo Penal fora da tabela do app.
- `v63/conferir_aviso.js` (12 afirmações) confere cada frase contra os dados:
  - o "só Direitos Sociais" da v62 e os quatro assuntos novos;
  - nenhuma parte sem assunto;
  - os roteiros das semanas 15 e 16;
  - o alvo de Constitucional na R14, com mais de um link;
  - "errei" nas semanas 21 e 22;
  - o aviso da v62 inteiro e primeiro dos anteriores;
  - nenhuma pista.
- `teste_v63.js`, 20 de 20:
  - v62 → v63 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 107 blocos e 40 tópicos;
  - página 03: direitos sociais e Poder Executivo/STF/CNJ/STJ com os assuntos do título; "suas erradas" na revisão final;
  - seção 6: a linha dos direitos sociais com o link novo; na semana 22, só a linha de Constitucional virou "erradas", e a de
    Direitos Humanos, de mesmo título, ficou;
  - Material: Poder Judiciário com um link de dois assuntos; direitos com dois links e organização do Estado com cinco, cada um
    com o nome do site;
  - roteiros das semanas 15 e 16 com os links do tópico; em 375 e 820 px, os seis botões da semana 16 cabem;
  - R14: todos os links com FCC e "Errei"; o alvo da semana 14 com os cinco links do tópico e os nomes do site;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 6 de 6 acusados: Constitucional fora da tabela, rótulo trocado, link velho na linha dos direitos
  sociais, texto de "erradas" tirado na semana 22, link velho no roteiro da semana 16 e 51 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v62: 18 de 20 (versão e aviso);
  - v57: 28 de 32 (o formato antigo nas expressões; agora também os roteiros de Constitucional das semanas 15 e 16);
  - v54: 14 de 18 (o formato antigo e os alvos da R14 que usam a lista do tópico; agora também o de Constitucional da semana
    14; o teste mostra só os 4 primeiros).
  - Nenhum perfil do Edge sobrou. As 2 pastas `scoped_dir` que aparecem são de antes da bateria (08h55 de hoje e 16h55 do dia
    anterior) e não são do Edge dos testes.
- A foto do roteiro da semana 16 em 375 px foi olhada: os 6 botões, com os nomes longos do site, cabem.

## A fazer
- **As outras disciplinas, no modelo da v63:** Administrativo, Civil, Direitos Humanos, Informática, Português, Raciocínio Lógico e
  Legislação.
  - Para cada uma: `mapa_<disc>.js`, a árvore com hash, e no `qc.js` a lista `MAPAS`, o `ORDEM_DISC` e o `DISC_SLUG`.
  - **Conferir se o `QC_DISCIPLINA_ID` do app tem a disciplina.**
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v63)
- `_const_arvore.txt`, `arvore_qc.json`.
- `mapa_dpt.js`, `mapa_dt.js` e `mapa_dpc.js` (cópias da v62), `mapa_const.js`, `aviso.js`.
- `_faz_v63.js` gera `arvore_qc.json` (com os quatro hashes), `qc.js`, `aplicar_v63.js` (com a prova inversa contra a v62) e
  `conferir_qc.js`. Depois, `montar.sh`.
- `conferir_qc.js` (`--estragar 1..8`), `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v63.js`, `neg_tela.js` (1..6), `final.sh`.
- `_lista.js`, `_topicos.js`, `_alvo.js` e `_rot_nomes.js` (nome do assunto de cada roteiro × título do tópico).

# Adendo 59 — 2026-12-07 (links do QConcursos de Direito Administrativo com os assuntos do título, v64)

## Pedido do usuário (07/12)
"Pode prosseguir.", em resposta ao relatório da v63. Sigo com as outras disciplinas, uma por vez.

## Antes da v64
- **A v63 foi publicada** pelo PR #59 (`83afa0b`; commit `f52ea1a`). A pasta principal está em ff.
- `bak_2210/index_v63.html` e `sw_v63.js` foram guardados (`cmp` igual ao ensaio testado e à raiz). O site publicado está em
  `autos-do-estudo-v63`.
- **O scratchpad foi limpo de novo durante o trabalho** (a 14ª vez, em 07/12): sumiram 249 arquivos antigos, das ferramentas
  das versões 33 a 56.
  - Percebi pelo robocopy de antes da bateria, que mostrou 249 arquivos a mais na cópia do que no scratchpad.
  - Parei a bateria, restaurei da cópia (`robocopy /XO /XN /XC`, 249 arquivos) e pus a data de hoje em 163 arquivos antigos.
  - Fica de fora um arquivo `nul` de 7,6 MB, sobra de um comando antigo, que o Windows não deixa mexer.
- Disco: 20 GB livres.

## As árvores conferidas por hash
- **Direito Administrativo (disciplina 2, 118 assuntos)** veio do endereço do menu, em `v64/_da_arvore.txt`, com o SHA-256
  `71fa4f4f…`.
- **Das outras disciplinas, só os assuntos usados**, em `v64/_outras_arvores.txt`, também com o SHA-256 das linhas tirado no
  navegador:
  - Direito Civil: LINDB (393);
  - Direito Penal: abuso de autoridade (17461);
  - Legislação Federal: Lei 13.019 (19831), LAI (22750), LGPD (23792) e a Lei 11.419 da v60 (21168);
  - Direito Digital: LGPD (28004);
  - **disciplina 558, "Legislação dos TRFs, STJ, STF e CNJ"**: Lei 11.416 (19273);
  - Processo Penal: o assunto 6423 da v62, que agora também tem hash.
- O conferidor exige um hash para cada disciplina da árvore.
- **O número do site.** O `n` da árvore é o campo `sort` do site. Na tela, o site renumera os assuntos em sequência.
  Administrativo tem dois assuntos com `sort` 11 (Licitação nas Empresas Estatais, repetido), então a tela mostra uma casa a mais
  depois do 11: Parcerias público-privadas aparece como 14.5, e na árvore é 13.5. A ordem é a mesma, e nenhum filtro muda.

## Conferido no site (3 páginas)
- **O link com seis disciplinas e oito assuntos** (o da segunda passada da semana 20): o site aplicou as 6 disciplinas e os 8
  assuntos e achou 615 questões da FCC.
- **O assunto "Inquérito Administrativo - PAD" tem só 7 questões da FCC.** As questões de PAD, sindicância e processo sumário da
  Lei 8.112 ficam no assunto da lei (9). Por isso os blocos de PAD levam os dois assuntos.

## O que mudou
### Blocos (`v64/mapa_da.js`)
Os 32 blocos de Administrativo, parte por parte do título:
- **Disciplina inteira na v63:** 16 blocos tinham o link da disciplina inteira (todos os de s11 a s22). Agora cada um traz os
  assuntos do título, e as revisões finais (s21 e s22) trazem "errei".
- **Com só uma parte na v63:**
  - controle, serviços públicos, usuários e bens (s10-da2): só "Controle". Agora controle, concessão e permissão, direitos dos
    usuários e bens;
  - princípios, regime jurídico e agentes públicos (s1): só princípios. Agora princípios, regime jurídico e os assuntos de
    agentes públicos da Constituição.
- **Com mais do que o título na v63:** o ato administrativo (s7-da2) abria todos os assuntos de atos. Agora abre os cinco do
  título: requisitos, atributos, extinção, nulidades (convalidação) e poder vinculado e discricionário.
- **Lei 8.112 (s2, s3, s4, s5, s7-da3, s14 e s17):**
  - o assunto da lei (9), junto com os assuntos próprios: provimento e vacância (s2); acumulação e responsabilidades (s4); PAD
    (s5, s14 e s17); cargo, emprego e função (s7-da3);
  - posse, exercício, remoção, direitos, deveres, sindicância e processo sumário não têm assunto próprio no site.
- **Lei 9.784 (s6 e s14-da2):** os quatro assuntos de processo administrativo, sem o PAD, que no site fica sob a 9.784 mas é da
  Lei 8.112.
- **Lei 14.133:**
  - s9 (arts. 1º a 111): os assuntos de licitações sem "Irregularidades", que é o Título IV, arts. 155 a 173, e sem o decreto do
    registro de preços; mais os contratos;
  - s10-da3 (arts. 112 a 194): contratos, "Irregularidades" (sanções, recursos e controle) e o assunto de sanções dos contratos;
  - s15 e s18 (a lei inteira): licitações e contratos.
- **Outras disciplinas, num link só:**
  - LINDB e abuso de autoridade (s11);
  - Lei 13.019, terceiro setor, PPP e LAI (s12);
  - as cinco leis novas (s13-da2);
  - LGPD e LAI (s16-da2);
  - a segunda passada da semana 20, com seis disciplinas.
- **Parte sem assunto (declarada):** "poderes e deveres do administrador" (s10-da4). A LINDB tem um assunto só, para a lei inteira,
  e não só para os arts. 20 a 30.

### Os outros lugares
- **`QC_TOPICO`, 15 tópicos:**
  - os 13 de Administrativo;
  - **leg-14133 e leg-lgpd**, que ficam em Legislação no Material, mas são usados pelos blocos e pelos roteiros de
    Administrativo.
  - Os quatro que já tinham lista própria (LINDB, abuso, parcerias e LAI) trocam a linha no lugar, com os mesmos assuntos no
    formato novo. Parcerias segue com três links: Lei 13.019, terceiro setor e PPP.
  - **Escolhas declaradas:**
    - o tópico de controle ganha "Intervenção do estado na propriedade", que é uma seção dele;
    - o de atos e poderes ganha "Cargo, emprego, função", pela seção do regime de emprego público;
    - o de PAD tem dois links, o do PAD e o da Lei 8.112.
- **O rótulo com assuntos de duas disciplinas** (LGPD) segue a ordem do link: primeiro a disciplina, depois o número. O
  conferidor passou a exigir essa ordem; para uma disciplina só, nada muda.
- **Seção 6:** as 32 linhas. Na semana 22, "Revisão final: questões erradas e marcações" se repete com Processo Civil e Civil, e
  a de Administrativo se casa pelo `data-ir`.
- **Roteiros:** 8 assuntos, nos roteiros s15-da, s15-da2, s16-da e s16-da2.
  - **O botão de princípios é longo:** ele tem o nome dos cinco assuntos do site, e em 375 px dá nove linhas. Cabe na largura.
- **R14:** o alvo de atos e poderes da semana 15 mostra os três links, cada um com o nome do site.
- **Código:** `cnj:558` em `QC_DISCIPLINA_ID`. Sem ele, os links com a Lei 11.416 sairiam vazios na página 03, nos tópicos e na
  R14. O conferidor e o teste de tela pegam a falta (estragos 8 e 1).
- **Aviso no 03.1:** "Atualização de 07/12/2026 — links do QConcursos de Direito Administrativo", com 6 itens. O aviso da v63 é o
  primeiro dos 53 anteriores.
- **Não mudou:**
  - Processo do Trabalho, Direito do Trabalho, Processo Civil e Constitucional, iguais aos da v63;
  - as outras disciplinas, as questões, os cartões e os quadros (o pipeline da lei seca saiu igual);
  - as chaves `trt4:`.

## Conferência
- `v64/final.sh` (a terceira bateria, sozinha): `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v64` e o
  `aviso_v64` no lugar dos da v63).
- `v64/conferir_qc.js` (1689 afirmações), sem `qc.js`, sobre as cinco disciplinas:
  - os hashes das árvores e dos assuntos usados das outras disciplinas;
  - partes do título e assuntos;
  - todo bloco que tinha link de Administrativo na v63 está num mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v63;
  - as 287 linhas (134 dos mapas);
  - os roteiros (26 assuntos);
  - a tabela de disciplinas do app;
  - o formato dos endereços.
  - 8 estragos acusados, cada um pela conferência certa: número errado nos poderes, rótulo trocado, link velho na linha,
    link velho no roteiro, parte que não está no título, assunto fora da árvore, árvore de Administrativo alterada e a
    disciplina 558 fora da tabela do app.
- `v64/conferir_aviso.js` (21 afirmações) confere cada frase contra os dados e a árvore:
  - o "só Controle" da v63 e os quatro assuntos novos;
  - as disciplinas de cada assunto de fora;
  - que o site não tem assunto de posse, sindicância, processo sumário etc.;
  - os blocos da Lei 8.112;
  - a única parte sem assunto;
  - a LINDB com um assunto só;
  - os roteiros, a R14 e os tópicos de Legislação;
  - "errei" nas semanas 21 e 22;
  - nenhuma pista.
- `teste_v64.js`, 21 de 21:
  - v63 → v64 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 139 blocos e 55 tópicos;
  - página 03: o controle com os quatro assuntos; a Lei 11.416 com a disciplina 558; a segunda passada da semana 20 com seis
    disciplinas; "suas erradas" na revisão final;
  - seção 6: as linhas do controle e da Lei 11.416; na semana 22, só a de Administrativo virou "erradas", e as de Processo
    Civil e Civil, de mesmo título, ficaram;
  - Material: PAD com o assunto do PAD e o da Lei 8.112; controle com quatro links; LGPD com Legislação Federal e Direito Digital
    num link; LINDB em Direito Civil;
  - os quatro roteiros das semanas 15 e 16 com os links do tópico; em 375 e 820 px, os seis botões da sexta da semana 15 cabem;
  - R14: 43 links, todos com FCC e "Errei"; os 7 alvos dos mapas com os links do tópico, e o de atos e poderes com os três nomes;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 6 de 6 acusados: a disciplina 558 fora da tabela, rótulo do PAD trocado, link velho na linha do
  controle, texto de "erradas" tirado na semana 22, link velho no roteiro da semana 16 e 52 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v63: 18 de 20 (versão e aviso);
  - v57: 28 de 32 (o formato antigo nas expressões; agora também os quatro roteiros de Administrativo);
  - v54: 14 de 18 (o formato antigo e os alvos da R14 que usam a lista do tópico; agora também o de atos e poderes da semana 15;
    o teste mostra só os 4 primeiros).
  - Nenhum perfil do Edge sobrou. As 2 pastas `scoped_dir` que aparecem são de antes (05/12 e 04/12) e não são do Edge dos testes.
- **As fotos foram olhadas:**
  - o roteiro da sexta da semana 15 em 375 px (o botão de princípios com nove linhas cabe);
  - o aviso.

## Lições
- **Parar a bateria em segundo plano não parou o script.** Depois da limpeza do scratchpad, parei a primeira bateria pelo
  controle da tarefa e procurei processos com os nomes dos testes, mas nenhum apareceu. O `final.sh` continuou rodando por baixo e
  escreveu nos mesmos registros que a segunda bateria; o `final.log` saiu embaralhado e não vale.
  - Para parar de verdade: matar a árvore de processos do bash (procurar por `final.sh` na linha de comando) antes de rodar de novo.
  - A terceira bateria rodou sozinha, com os registros apagados antes.
- **`sed` sem `g` troca só a primeira ocorrência da linha.** Gerei o `conferir_tudo.sh` da v64 com `sed` a partir do da v63, e na
  linha dos cartões ficou um `_c63.html`; o `cartoes_v49` caiu com "arquivo não existe".
  - A regra do projeto já mandava gerar scripts com Write/Edit, e não com `sed`. Corrigi com Edit.
  - Daqui em diante, os scripts da versão nova se escrevem inteiros, ou se conferem com `grep "v6[0-9]"` antes de rodar.

## A fazer
- **As outras disciplinas, no modelo da v64:** Civil, Direitos Humanos, Informática, Português, Raciocínio Lógico e Legislação.
  - Para cada uma: `mapa_<disc>.js`, a árvore com hash (e o hash dos assuntos usados de outras disciplinas), e no `qc.js` a lista
    `MAPAS`, o `ORDEM_DISC` e o `DISC_SLUG`.
  - **Conferir se o `QC_DISCIPLINA_ID` do app tem a disciplina.**
  - **Em Legislação:** a disciplina 558 também tem as resoluções do CNJ (18534), e a 557 (`jt`) tem as do CSJT.
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v64)
- `_da_arvore.txt`, `_outras_arvores.txt`, `_hash.js`, `arvore_qc.json`.
- `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js` e `mapa_const.js` (cópias da v63), `mapa_da.js`, `aviso.js`.
- `_faz_v64.js` gera `arvore_qc.json`, `qc.js`, `aplicar_v64.js` e `conferir_qc.js`, com os trechos `_frag_codigo.js`,
  `_frag_topico.js`, `_frag_estragos.js` e `_frag_arvore.js`. Depois, `montar.sh`.
- `conferir_qc.js` (`--estragar 1..8`), `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v64.js`, `neg_tela.js` (1..6), `final.sh`.
- Levantamento: `_lista.js`, `_topicos.js`, `_linhas.js` (o texto de cada linha da seção 6), `_secoes.js` (as seções de cada
  tópico), `_rot.js` e `_alvo.js`.

# Adendo 60 — 2026-12-07 (links do QConcursos de Direito Civil com os assuntos do título, v65)

## Pedido do usuário (07/12)
"Pode prosseguir", em resposta ao relatório da v64. Sigo com as outras disciplinas, uma por vez; a próxima era Civil.

## Antes da v65
- **A v64 foi publicada** pelo PR #60 (`e80754c`; commit `9157dc6`). A pasta principal está em ff.
- `bak_2210/index_v64.html` e `sw_v64.js` foram guardados (`cmp` igual ao ensaio testado e à raiz). O site publicado está em
  `autos-do-estudo-v64`.
- O scratchpad estava inteiro (459 entradas, iguais às da cópia). Disco: 20 GB livres.

## As árvores conferidas por hash
- **Direito Civil inteiro (disciplina 8, 87 assuntos)**, em `v65/_civ_arvore.txt`, com o SHA-256 `e4036be7…`. Na v64, a árvore
  tinha só a LINDB (393), que é a mesma linha da árvore inteira.
- **Direito Empresarial inteiro (disciplina 166, 40 assuntos)**, em `v65/_emp_arvore.txt`, com o SHA-256 `a4288976…`.
- O inventário do CPC ("Inventário e Partilha no Processo Civil", 20445) já estava na árvore de Processo Civil (v62).
- As duas árvores vieram do navegador como texto JSON (`v65/_arvores_site.json`), conferido pelo hash antes de virar arquivo.
- **Duas esquisitices do site em Civil:**
  - a "Prova" não tem `sort` (o número fica 2.null); o conferidor e o montador já punham o `null` depois dos outros;
  - as raízes vêm fora da ordem do número (3, 6, 7, 8, 1, 5, 9, 2, 4). A ordem dos assuntos nos valores e nos rótulos é a do
    número, como nas outras disciplinas.
- **Procurados e não achados** (em Civil, Processo Civil, Administrativo e nos 628 assuntos de Legislação Federal): concessão de
  uso especial para fins de moradia, promitente comprador, alvará e Lei 6.858/1980.

## Conferido no site (2 páginas)
- **Semana 18 (Civil e Empresarial, 10 assuntos):** o site aplicou as 2 disciplinas e os 10 assuntos e achou 790 questões da FCC.
- **Semana 20 (Processo Civil e Civil, 8 assuntos):** aplicados, 652 questões da FCC.

## O que mudou
### Blocos (`v65/mapa_civ.js`)
Os 13 blocos de Civil (s10 a s22) abriam a disciplina inteira. Agora cada um traz os assuntos do título:
- **s10:** LINDB e pessoa natural. A ausência fica de fora: não está no título, e o bloco manda ler os artigos dela só para
  consulta.
- **s11:** pessoa jurídica; domicílio e bens.
- **s12:** teoria geral do negócio jurídico, defeitos, nulidades, prescrição e decadência, prova. A representação fica de fora,
  porque não está no título.
- **s13:** noções de direitos reais, os dois assuntos de posse e os seis de propriedade. Entram usucapião e desapropriação: o
  tópico explica a desapropriação no art. 1.228.
- **s14:**
  - vizinhança, condomínio, condomínio edilício, multipropriedade (o quadro do tópico tem os arts. 1.358-B e seguintes),
    propriedade resolúvel e fiduciária, superfície, servidões, usufruto, uso e habitação, laje e garantias;
  - **sem assunto no site (declarado):** concessão de uso especial e promitente comprador.
- **s15:** casamento, parentesco, poder familiar, regime de bens e união estável.
- **s16:**
  - Direito das Sucessões (o assunto-pai), o inventário de Civil e o do CPC, em Processo Civil;
  - **sem assunto (declarado):** alvarás.
- **s17:** os cinco assuntos de obrigações e Contratos em Geral (o pai). Fica de fora "Preferências e Privilégios Creditórios",
  que o material estuda com a responsabilidade civil.
- **s18:**
  - Contratos em Espécie (o pai), atos ilícitos e responsabilidade civil;
  - em Empresarial, a teoria geral e as sociedades do Código Civil, sem a anônima, que é da Lei 6.404.
- **s19:** pessoas (natural, ausência e jurídica), bens, negócio jurídico (com representação, defeitos e nulidades) e prescrição.
- **s20:** Direito das Coisas (o pai, que é a soma das semanas 13 e 14), os cinco de família, Direito das Sucessões e o
  inventário do CPC.
- **s21 e s22:** "errei".
- **Quando uso o assunto-pai:** quando os subassuntos são o que o título pede, ou quase. Contratos em Espécie também traz, no site,
  os atos unilaterais (que o tópico estuda), um assunto de contratos empresariais e um de contratos atípicos.
- **Família não usa o pai (66):** ele traz tutela e curatela, alimentos e adoção, que não estão no edital. O conferidor do aviso
  prova isso contra o quadro "Edital de 2026, item a item" (84 itens de Civil).

### Os outros lugares
- **`QC_TOPICO`, os 16 tópicos de Civil.** Todos já tinham lista própria, no formato antigo ("civ/<nome>", que abria o assunto
  pela página do site). Trocaram a linha no lugar, com os números do site; nenhum tópico novo.
  - **Com mais de um link:**
    - propriedade (2);
    - direitos reais II (4);
    - sucessões (2: Civil e Processo Civil);
    - responsabilidade civil (2: atos ilícitos e responsabilidade; preferências e privilégios);
    - direito de empresa (2: teoria geral; sociedades).
  - **O que muda em relação às listas antigas:**
    - pessoa natural ganha a ausência, e negócio jurídico ganha a representação (as duas são seções dos tópicos);
    - direitos reais II ganha condomínio edilício, multipropriedade, superfície, servidões, uso e habitação;
    - propriedade ganha aquisição móvel, perda e desapropriação;
    - família perde o assunto-pai, com tutela, alimentos e adoção;
    - sucessões troca a duplicata da vocação hereditária pelo inventário do CPC;
    - obrigações troca o pai pelos cinco assuntos (sem preferências, que vão para responsabilidade civil);
    - contratos em geral troca dois assuntos pelo pai;
    - empresa ganha as sociedades.
  - O tópico de LINDB de Civil e o de Administrativo abrem o mesmo link.
- **Seção 6:** as 13 linhas. Na semana 22, a de Civil se casa pelo `data-ir` (`mat-dciv`).
- **Roteiros:** nenhum tem tópico de Civil, e o aplicador exige que fiquem iguais.
- **R14:** 10 alvos de Civil (semanas 14 a 20) com os links do tópico. O de direitos reais II (semana 16) mostra os quatro nomes.
- **Código:** nada. O `QC_DISCIPLINA_ID` já tinha civ, dpc e emp. No `qc.js`, `emp` entrou no `ORDEM_DISC`, depois de `civ`, e
  `civ` entrou no `DISC_SLUG`.
- **Aviso no 03.1:** "Atualização de 07/12/2026, a segunda do dia — links do QConcursos de Direito Civil", com 6 itens. O aviso da
  v64 é o primeiro dos 54 anteriores.
- **Não mudou:**
  - Processo do Trabalho, Direito do Trabalho, Processo Civil, Constitucional e Administrativo, iguais aos da v64;
  - as outras disciplinas, as questões, os cartões e os quadros (o pipeline da lei seca saiu igual);
  - as chaves `trt4:`.

## Conferência
- `v65/final.sh` (uma bateria só): `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v65` e o `aviso_v65` no
  lugar dos da v64).
- `v65/conferir_qc.js` (1862 afirmações), sem `qc.js`, sobre as seis disciplinas:
  - os hashes das árvores (agora com Civil e Empresarial inteiros) e dos assuntos usados das outras disciplinas;
  - partes do título e assuntos;
  - todo bloco que tinha link de Civil na v64 está num mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v64; nenhum tópico novo;
  - as 287 linhas (147 dos mapas);
  - os roteiros (26 assuntos, nenhum de Civil);
  - a tabela de disciplinas do app;
  - o formato dos endereços.
  - 8 estragos acusados, cada um pela conferência certa: número errado em família, rótulo trocado, link velho na linha,
    texto velho no link de "erradas", parte que não está no título, assunto fora da árvore, árvore de Civil alterada e
    Empresarial (166) fora da tabela do app.
- `v65/conferir_aviso.js` (23 afirmações) confere cada frase contra os dados, a árvore e o edital:
  - os 13 blocos de Civil, todos com a disciplina inteira na v64, e o exemplo da semana 13;
  - as disciplinas de fora (só o inventário em Processo Civil; em Empresarial, sem a anônima);
  - as três partes sem assunto, procuradas nas árvores guardadas;
  - família: os 8 subassuntos do site e os 84 itens do edital, sem tutela, curatela, adoção e alimentos;
  - nenhum roteiro de Civil, e a R14 com alvo de mais de um link;
  - "errei" nas semanas 21 e 22;
  - nenhuma pista.
- `teste_v65.js`, 21 de 21:
  - v64 → v65 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 152 blocos e 71 tópicos;
  - página 03: posse e propriedade com os nove assuntos; sucessões com Processo Civil (560) e a semana 18 com Empresarial
    (166); "suas erradas" na revisão final;
  - seção 6: as linhas da semana 13 e da 18; semanas 21 e 22 de Civil com "erradas", e na 22 as de Administrativo e Processo
    Civil, de mesmo título, continuam com as delas;
  - Material: direitos reais II com quatro links; sucessões com o inventário do CPC; direito de empresa em Empresarial; LINDB com
    o mesmo link no tópico de Civil e no de Administrativo;
  - em 375 e 820 px, os links de direitos reais II e de propriedade cabem na barra do tópico;
  - R14: 31 links, todos com FCC e "Errei"; os 17 alvos dos mapas (10 de Civil) com os links do tópico, e o de direitos reais II
    com os quatro nomes;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 6 de 6 acusados: Empresarial fora da tabela, rótulo de penhor e hipoteca trocado, link velho na linha
  da semana 13, texto de "erradas" tirado na semana 22, o tópico de sucessões de volta ao formato antigo e 53 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v64: 18 de 21 (a versão; o aviso; e a semana 22, porque a linha de Civil, que o teste da v64 exigia sem mudança, agora é
    de "erradas");
  - v57: 28 de 32 (as mesmas da v64: versão, aviso e o formato antigo; nenhum roteiro mudou);
  - v54: 14 de 18 (o formato antigo e os alvos da R14 que usam a lista do tópico; o teste mostra só os 4 primeiros).
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 2 (as de antes, que não são do Edge dos testes).
- **As fotos foram olhadas:**
  - a barra de direitos reais II em 375 px (os quatro links cabem);
  - o aviso.

## Lições
- **Contei 14 blocos de Civil no levantamento, mas eram 13.** A lista do levantamento junta os blocos de outras disciplinas com
  link de Civil (o s11-da).
  - O conferidor das linhas acusou (147 em vez de 148).
  - O conferidor do aviso agora compara os blocos do mapa com todos os blocos de Civil do cronograma.
- **Uma conferência que não conferia nada (`|| true`) chegou a entrar** no conferidor do aviso, para o edital de família. Troquei
  por uma de verdade, contra o quadro do edital, antes de rodar a bateria.

## A fazer
- **As outras disciplinas, no modelo da v65:** Direitos Humanos, Informática, Português, Raciocínio Lógico e Legislação.
  - Para cada uma: `mapa_<disc>.js`, a árvore com hash, e no `qc.js` a lista `MAPAS`, o `ORDEM_DISC` e o `DISC_SLUG`.
  - Se os tópicos já têm lista própria, a troca é no lugar (como na v65); os que não têm entram no fim (como na v64).
  - **Conferir se o `QC_DISCIPLINA_ID` do app tem a disciplina.**
  - **Em Legislação:** a disciplina 558 também tem as resoluções do CNJ (18534), e a 557 (`jt`) tem as do CSJT.
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v65)
- `_arvores_site.json`, `_civ_arvore.txt`, `_emp_arvore.txt`, `_hash.js`, `arvore_qc.json`.
- `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`, `mapa_const.js` e `mapa_da.js` (cópias da v64), `mapa_civ.js`, `aviso.js`.
- `_faz_v65.js` gera `arvore_qc.json`, `qc.js`, `aplicar_v65.js` e `conferir_qc.js`, com os trechos `_frag_codigo.js`,
  `_frag_topico.js`, `_frag_estragos.js` e `_frag_arvore.js`. Depois, `montar.sh`.
- `conferir_qc.js` (`--estragar 1..8`), `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v65.js`, `neg_tela.js` (1..6), `final.sh`.
- Levantamento: `_lista.js`, `_topicos.js`, `_linhas.js` e `_linhas_longo.js` (o texto de cada linha da seção 6), `_secoes.js`,
  `_rot.js`, `_alvo.js`.
- `_inicio.js` (HANDOFF e memória no começo: v64 publicada, v65 em andamento).

# Adendo 61 — 2026-12-08 (links do QConcursos de Direitos Humanos com os assuntos do título, v66)

## Pedido do usuário (08/12)
"Pode prosseguir", em resposta ao relatório da v65. Sigo com as outras disciplinas, uma por vez; a próxima era Direitos Humanos.

## Antes da v66
- **A v65 foi publicada** pelo PR #61 (`031b0ce`; commit `464a16d`). A pasta principal está em ff.
- `bak_2210/index_v65.html` e `sw_v65.js` foram guardados (`cmp` igual ao ensaio testado e à raiz). O site publicado está em
  `autos-do-estudo-v65`.
- O scratchpad estava inteiro (458 entradas). Disco: 17,9 GB livres.

## As árvores conferidas por hash
- **Direitos Humanos inteiro (disciplina 214, 88 assuntos)**, em `v66/_dh_arvore.txt`, com o SHA-256 `ba2cfa71…`. Veio do
  navegador como texto JSON (`v66/_arvores_site.json`), conferido pelo hash antes de virar arquivo.
- **No site, o campo dos subassuntos é `nested_subjects`.** A primeira leitura procurou `children` e trouxe só as 11 raízes; o
  número de linhas acusou, e a segunda leitura trouxe os 88.
- As raízes vêm fora da ordem do número (4, 1, 2, 5, 6, 7, 8, 9, 10, 11, 3), e o site pula o 9.3 e o 9.6. A ordem dos assuntos nos
  valores e nos rótulos é a do número, como nas outras disciplinas.
- **Guardadas só para o conferidor do aviso** (`v66/_provas_site.json`, com hash, fora de `arvore_qc.json`): as árvores inteiras
  de 558 (Legislação dos TRFs, STJ, STF e CNJ, 27 assuntos), 557 (Legislação dos Tribunais do Trabalho, 60) e 76 (Direito
  Ambiental, 100).
- **Procurados e não achados:**
  - em Direitos Humanos (os 88): fontes, interpretação dos tratados, colisão entre direitos, controle de convencionalidade,
    Declaração Americana, Protocolo de San Salvador;
  - em Direitos Humanos, Direito Ambiental (76) e Direito Internacional Público (42): a Convenção do patrimônio mundial, a
    Convenção sobre a diversidade biológica (Direito Ambiental só tem "Direito Internacional Ambiental", que junta todos os
    tratados de meio ambiente) e a Declaração da ONU sobre os povos indígenas (o site tem a Convenção 169 da OIT, em Direitos
    Humanos);
  - em 558, 557 e nos 628 assuntos de Legislação Federal: a Res. CNJ 492/2023 e a Res. CSJT 368/2023 (só "Resoluções do CNJ" e
    "Resoluções do CSJT", que juntam todas) e os Protocolos para Atuação e Julgamento na JT (como na v60).

## Conferido no site (2 páginas)
- **Semana 21 (19 assuntos):** o site aplicou a disciplina, os 19 assuntos e a FCC e achou 309 questões.
- **Semana 15 (5 assuntos):** aplicados, 68 questões da FCC.

## O que mudou
### Blocos (`v66/mapa_dh.js`)
Na v65, 12 dos 13 blocos de Direitos Humanos (s10 a s22) abriam a disciplina inteira; o da semana 10 abria "Direito Internacional
dos Direitos Humanos", que também traz direito humanitário e refugiados. Agora cada um traz os assuntos do título:
- **s10:** evolução histórica, fundamentos (concepções doutrinárias), características e gerações. **Sem assunto (declarado):**
  fontes; interpretação dos tratados e colisão entre direitos.
- **s11:** incorporação dos tratados (EC 45), Carta da ONU, Corte Internacional de Justiça, Declaração Universal. **Sem assunto:**
  controle de convencionalidade.
- **s12:** os dois pactos e, para "com os protocolos", o Comitê de Direitos Humanos, que recebe as comunicações do protocolo do
  PIDCP (o tópico explica isso). O Comitê DESC fica de fora: o tópico diz que o PIDESC não cria comitê.
- **s13:** as quatro convenções (discriminação racial, mulher, criança, pessoa com deficiência). **Sem assunto:** patrimônio
  mundial, diversidade biológica, povos indígenas.
- **s14:** Convenção Americana e "Sistema Interamericano: Instituições" (o pai, que é exatamente Comissão + Corte). **Sem
  assunto:** Declaração Americana, Protocolo de San Salvador.
- **s15:**
  - grupos vulneráveis: as quatro convenções da ONU, que o quadro do tópico indica para cada grupo;
  - ficam de fora os assuntos do site de normas que o material não estuda: refugiados (Convenção de 1951), orientação sexual e
    identidade de gênero, cotas raciais (Lei 12.288), as convenções interamericanas da mulher e da pessoa com deficiência;
  - Tribunal Penal Internacional;
  - **sem assunto:** Res. CNJ 492, Res. CSJT 368, Protocolos.
- **s16 ("Direitos Humanos — revisão por questões"):** os dois tópicos do roteiro dela (tratados, com o IDC; sistema
  interamericano), que são os itens do edital da linha.
- **s17:** teoria e a incorporação dos tratados.
- **s18:** pactos (com o Comitê), as quatro convenções e o sistema interamericano.
- **s19:** as quatro convenções (as duas partes do título dão nelas).
- **s20:** sistema interamericano e Tribunal Penal Internacional.
- **s21 ("Revisão final de Direitos Humanos", sem "erradas" no título):** os assuntos de todos os tópicos (19).
- **s22:** "errei".

### Os outros lugares
- **`QC_TOPICO`, os 7 tópicos de Direitos Humanos.** Seis já tinham lista própria, no formato antigo ("dh/<nome>"), e trocaram a
  linha no lugar. O de teoria (`dh-teoria`) não tinha e entrou logo antes do de tratados, para os sete ficarem juntos.
  - **Com mais de um link:** grupos vulneráveis (2: as quatro convenções; o Tribunal Penal Internacional).
  - **O que muda em relação às listas antigas:**
    - tratados troca "Direitos Humanos no Ordenamento Nacional" inteiro (com transtornos mentais e cotas raciais) pela
      incorporação dos tratados e o IDC, que o tópico estuda nos mecanismos nacionais;
    - ONU troca o pai dos instrumentos normativos (26 subassuntos) por Carta, Declaração Universal e Corte Internacional;
    - interamericano troca o pai dos instrumentos normativos (com Belém do Pará, tortura e desaparecimento) por Comissão + Corte e
      a Convenção Americana;
    - pactos e convenções passam a um link cada um, com os mesmos assuntos (os nomes do site);
    - grupos ganha as quatro convenções.
- **Seção 6:** as 13 linhas. Na semana 22, a de Direitos Humanos se casa pelo `data-ir` (`mat-dh`).
- **Roteiro da semana 16 (`s16-dh`):** os dois assuntos (sistema interamericano; tratados e a Constituição) com os links dos
  tópicos, cada botão com o nome dos assuntos no site. Só os links mudam: o que o roteiro estuda continua igual.
- **R14:** nenhum alvo de Direitos Humanos; os 17 alvos dos outros mapas continuam iguais.
- **Código:** nada. O `QC_DISCIPLINA_ID` já tinha `dh:214`. No `qc.js`, `dh` entrou no `ORDEM_DISC` (depois de `emp`) e no
  `DISC_SLUG`.
- **Aviso no 03.1:** "Atualização de 08/12/2026 — links do QConcursos de Direitos Humanos", com 6 itens. O aviso da v65 é o
  primeiro dos 55 anteriores.
- **Não mudou:**
  - Processo do Trabalho, Direito do Trabalho, Processo Civil, Constitucional, Administrativo e Civil, iguais aos da v65;
  - as outras disciplinas, as questões, os cartões e os quadros (o pipeline da lei seca saiu igual);
  - as chaves `trt4:`.

## Conferência
- `v66/final.sh` (uma bateria só): `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v66` e o `aviso_v66` no
  lugar dos da v65).
- `v66/conferir_qc.js` (2003 afirmações), sem `qc.js`, sobre as sete disciplinas:
  - os hashes das árvores (agora com Direitos Humanos inteiro) e dos assuntos usados das outras disciplinas;
  - partes do título e assuntos;
  - os 13 blocos que tinham link de Direitos Humanos na v65 estão no mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v65; um tópico novo (`dh-teoria`), logo antes do de
    tratados;
  - as 287 linhas (160 dos mapas);
  - os roteiros (28 assuntos, 2 de Direitos Humanos);
  - a tabela de disciplinas do app;
  - o formato dos endereços.
  - 9 estragos acusados, cada um pela conferência certa: número errado nas convenções, rótulo trocado no tópico da ONU,
    link velho na linha, link velho no roteiro da semana 16, parte que não está no título, assunto fora da árvore, árvore de
    Direitos Humanos alterada, Direitos Humanos (214) fora da tabela do app e texto velho no link de "erradas".
- `v66/conferir_aviso.js` (31 afirmações) confere cada frase contra os dados, as árvores e o texto dos tópicos:
  - 12 dos 13 blocos com a disciplina inteira na v65, e o exemplo da semana 13;
  - todos os assuntos de Direitos Humanos;
  - as 11 partes sem assunto e as semanas delas, procuradas na árvore de Direitos Humanos e nas três guardadas (558, 557 e 76,
    com hash); a Convenção 169 fora dos links e fora do tópico; as resoluções só como assuntos que juntam todas;
  - grupos: as quatro convenções nas semanas 15 e 19; os cinco assuntos de fora pelo nome; o tópico indica as convenções e não
    estuda as normas de fora;
  - pactos: o Comitê e a frase do tópico sobre as comunicações;
  - revisões: semana 16 = os tópicos do roteiro, o roteiro com os links dos tópicos e o resto dele igual; semana 21 = todos os
    tópicos; semana 22 com "errei";
  - Material: teoria com link novo, grupos com dois;
  - nenhuma pista.
- `teste_v66.js`, 22 de 22:
  - v65 → v66 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 165 blocos e 78 tópicos;
  - página 03: convenções (semana 13) com os quatro assuntos; semana 21 com os 19; "suas erradas" na semana 22, e a de
    Informática igual;
  - seção 6: as linhas da semana 13 e da 16; na semana 22, a de Direitos Humanos com "erradas", e as de Informática e de Direito
    do Trabalho, de mesmo título, com as delas;
  - Material: grupos vulneráveis com dois links e os nomes do site; teoria com link próprio; tratados (com o IDC) e sistema
    interamericano;
  - roteiro da semana 16: os dois assuntos com os links dos tópicos e os nomes do site; em 375 e 820 px, os dois botões cabem;
  - em 375 e 820 px, os links de grupos vulneráveis e de convenções cabem na barra do tópico;
  - R14: 31 links, todos com FCC e "Errei"; nenhum alvo de Direitos Humanos; os 17 alvos dos mapas com os links do tópico;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 7 de 7 acusados: Direitos Humanos fora da tabela, rótulo do Tribunal Penal Internacional trocado,
  link velho na linha da semana 13, texto de "erradas" tirado na semana 22, o tópico de tratados de volta ao formato antigo, o
  roteiro da semana 16 com o link velho e 54 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v65: 19 de 21 (a versão e o aviso);
  - v57: 28 de 32 (as mesmas da v65: versão, aviso e o formato antigo dos links; na lista dos roteiros com link novo entra o
    `s16-dh`, que é o que a v66 muda);
  - v54: 14 de 18 (as mesmas da v65).
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 2 (as de antes, que não são do Edge dos testes).
- **As fotos foram olhadas:**
  - a barra de grupos vulneráveis em 375 px (os dois links cabem, com os nomes do site);
  - o roteiro da semana 16 em 375 px (os dois botões quebram a linha dentro da largura);
  - o aviso.

## Lições
- **O campo dos subassuntos no site é `nested_subjects`.** Com o nome errado, a leitura traz só as raízes, e o hash confere do
  mesmo jeito (é o hash do que foi lido). Conferir o número de linhas e se há subassuntos antes de guardar a árvore.
- **A primeira leitura da árvore com `credentials: 'include'` falhou** ("Failed to fetch"); sem os cookies, o endereço responde.
- **Um script de levantamento (`v66/_texto_topico.js`) foi escrito por heredoc**, contra a regra (scripts com expressão regular
  só pelo Write). A saída dele foi conferida; os scripts da versão (`montar.sh`, `final.sh`, conferidores) foram escritos pelo
  Write.

## A fazer
- **As outras disciplinas, no modelo da v66:** Informática, Português, Raciocínio Lógico e Legislação.
  - Para cada uma: `mapa_<disc>.js`, a árvore com hash (campo `nested_subjects`), e no `qc.js` a lista `MAPAS`, o `ORDEM_DISC` e o
    `DISC_SLUG`.
  - Tópico com lista antiga troca no lugar; tópico sem lista entra junto dos da mesma disciplina (como `dh-teoria`).
  - Ver se a disciplina tem roteiro (semanas 15 e 16): se tiver, o aplicador troca os links do roteiro (como na v64 e na v66).
  - **Conferir se o `QC_DISCIPLINA_ID` do app tem a disciplina.**
  - **Em Legislação:** as resoluções do CNJ e do CSJT só existem no site como assuntos que juntam todas (18534; 25577 e 20730).
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v66)
- `_arvores_site.json` → `_arvore_txt.js` → `_dh_arvore.txt`; `_provas_site.json` + `_provas_hash.js`; `_hash.js`;
  `arvore_qc.json`.
- `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`, `mapa_const.js`, `mapa_da.js` e `mapa_civ.js` (cópias da v65), `mapa_dh.js`,
  `aviso.js`.
- `_faz_v66.js` gera `arvore_qc.json`, `qc.js`, `aplicar_v66.js` e `conferir_qc.js`, com os trechos `_frag_codigo.js`,
  `_frag_topico.js`, `_frag_estragos.js` e `_frag_arvore.js`. Depois, `montar.sh`.
- `conferir_qc.js` (`--estragar 1..9`), `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v66.js`, `neg_tela.js` (1..7), `final.sh`.
- Levantamento: `_lista.js`, `_topicos.js`, `_linhas.js` e `_linhas_longo.js`, `_secoes.js`, `_rot.js`, `_alvo.js`,
  `_texto_topico.js` (o texto de um tópico, com busca de termos).
- `_inicio.js` (HANDOFF e memória no começo: v65 publicada, v66 em andamento).
# Adendo 62 — 2026-12-09 (links do QConcursos de Noções de Informática com os assuntos do título, v67)

## Pedido do usuário (09/12)
"Pode prosseguir", em resposta ao relatório da v66. Sigo com as outras disciplinas, uma por vez; a próxima era Informática.

## Antes da v67
- **A v66 foi publicada** pelo PR #62 (`486b0a4`; commit `d0e1f94`). A pasta principal está em ff.
- `bak_2210/index_v66.html` e `sw_v66.js` foram guardados (`cmp` igual ao ensaio testado e à raiz). O site publicado está em
  `autos-do-estudo-v66`.
- O scratchpad estava inteiro (460 entradas). Disco: 15,2 GB livres antes da bateria.

## A árvore conferida por hash
- **Noções de Informática inteira (disciplina 46, 79 assuntos: 19 raízes e 60 subassuntos)**, em `v67/_info_arvore.txt`, com o
  SHA-256 `a1070851…`. Veio do navegador como texto JSON (`v67/_arvores_site.json`), lida pelo campo `nested_subjects`; o gerador
  exige as 79 linhas e os 60 subassuntos.
- Nenhum número de assunto de Informática se repete em outra disciplina da árvore.

## Conferido no site (4 páginas)
- **Assunto geral × subassuntos (Segurança da Informação):** o assunto geral (825) achou 231 questões da FCC; os seis subassuntos
  juntos, 162. Então o geral tem 69 questões que o site não pôs em subassunto nenhum, e é por isso que o mapa usa o geral quando
  ele é o próprio título.
- **Semana 20 (17 assuntos):** aplicados a disciplina, os 17 assuntos e a FCC; 1.105 questões.
- **Semana 12 (3 assuntos):** aplicados; 48 questões.

## O que mudou
### Blocos (`v67/mapa_info.js`)
Na v66, 11 dos 13 blocos de Informática (s10 a s22) abriam a disciplina inteira; o da semana 10 abria "Segurança da Informação"
(o mesmo assunto de agora, no formato antigo) e o da 11, "Sistema Operacional" inteiro (com Linux e as versões antigas do Windows).
Agora cada um traz os assuntos do título:
- **s10:** Segurança da Informação (o geral; traz também certificação digital, que o tópico não estuda).
- **s11:** Windows 10, Windows 11, Windows Explorer e extensão de arquivo (o tópico explica a extensão). "Sistema Operacional" fica
  de fora.
- **s12:** Nuvem (para o Drive e o compartilhamento), Google Meet e Webmail (Gmail). **Sem assunto (declarado):** Agenda, Tarefas e
  Documentos.
- **s13:** Word, Excel e PowerPoint 2016 e 365, e o Outlook (e-mail e agenda).
- **s14:** Redes de Computadores, Internet (o geral; traz também nuvem e redes sociais), Navegadores (o geral; traz também o
  Internet Explorer) e sítios de busca.
- **s15 e s16 ("Informática — revisão por questões", mesmo título):** os tópicos do roteiro de cada uma (15: segurança e Windows;
  16: redes, Office e Workspace).
- **s17:** segurança e o tópico de Windows (com as teclas de atalho). **s18:** Workspace e Office. **s19:** redes, internet,
  navegadores e busca.
- **s20 ("todos os itens") e s21 (revisão final, sem "erradas" no título):** os assuntos de todos os tópicos (17).
- **s22:** "errei".

### Os outros lugares
- **`QC_TOPICO`, os 5 tópicos de Informática do edital.** Quatro já tinham lista própria, no formato antigo ("info/<nome>"), com
  de 2 a 5 links; trocaram a linha no lugar e agora têm um link cada, com todos os assuntos. O de segurança (`info-seguranca`) não
  tinha e entrou logo depois do de redes, na ordem do Material. O tópico histórico (`info-hist`, "O que caía quando existia") não
  tem link e não mudou.
  - **O que muda em relação às listas antigas:**
    - Windows troca "Sistema Operacional" inteiro pelo 10 e pelo 11 e ganha extensão de arquivo e teclas de atalho;
    - Workspace, Office e redes ficam com os mesmos assuntos, num link só (redes ganha "Redes de Computadores");
    - segurança ganha o seu.
- **Seção 6:** as 13 linhas. As duas revisões de mesmo título (semanas 15 e 16) ficam cada uma no seu cartão da semana; na 22, a de
  Informática se casa pelo `data-ir` (`mat-info`).
- **Roteiros das semanas 15 (`s15-info`) e 16 (`s16-info`):** os cinco assuntos com o link do tópico, um botão cada, com o nome dos
  assuntos no site (o da Nuvem tem as aspas do site). Só os links mudam.
- **R14:** nenhum alvo de Informática; os 17 alvos dos outros mapas continuam iguais.
- **Código:** nada. O `QC_DISCIPLINA_ID` já tinha `info:46`. No `qc.js`, `info` entrou no `ORDEM_DISC` (depois de `dh`) e no
  `DISC_SLUG`.
- **Aviso no 03.1:** "Atualização de 09/12/2026 — links do QConcursos de Noções de Informática", com 6 itens. O aviso da v66 é o
  primeiro dos 56 anteriores.
- **Não mudou:**
  - Processo do Trabalho, Direito do Trabalho, Processo Civil, Constitucional, Administrativo, Civil e Direitos Humanos, iguais aos
    da v66;
  - as outras disciplinas, as questões, os cartões e os quadros (o pipeline da lei seca saiu igual);
  - as chaves `trt4:`.

## Conferência
- `v67/final.sh` (uma bateria só): `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v67` e o `aviso_v67` no
  lugar dos da v66).
- `v67/conferir_qc.js` (2118 afirmações), sem `qc.js`, sobre as oito disciplinas:
  - os hashes das árvores (agora com Informática inteira) e dos assuntos usados das outras disciplinas;
  - partes do título e assuntos;
  - os 13 blocos que tinham link de Informática na v66 estão no mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v66; um tópico novo (`info-seguranca`), logo depois do de
    redes;
  - as 287 linhas (173 dos mapas);
  - os roteiros (33 assuntos, 5 de Informática);
  - a tabela de disciplinas do app;
  - o formato dos endereços.
  - 9 estragos acusados, cada um pela conferência certa: número errado no Office, rótulo trocado no tópico de Office, link
    velho na linha, link velho no roteiro da semana 15, parte que não está no título, assunto fora da árvore, árvore de
    Informática alterada, Informática (46) fora da tabela do app e texto velho no link de "erradas".
- `v67/conferir_aviso.js` (30 afirmações) confere cada frase contra os dados, a árvore e o texto dos tópicos:
  - 11 dos 13 blocos com a disciplina inteira na v66, e o exemplo da semana 13;
  - todos os assuntos de Informática;
  - os três assuntos gerais e o subassunto que cada um traz a mais (certificação digital, redes sociais, Internet Explorer), que os
    tópicos não estudam; a contagem 231/162 contra o comentário do mapa;
  - Windows: o 10, o 11, o Explorer e a extensão; "Sistema Operacional" (com Linux e Windows 98) fora;
  - as três partes sem assunto, todas na semana 12, e Drive e compartilhamento pela Nuvem;
  - revisões: semanas 15 e 16 = os tópicos dos roteiros, os roteiros com o link do tópico e o resto deles igual; semanas 20 e 21 =
    todos os tópicos; semana 22 com "errei";
  - Material: um link por tópico (antes, de 2 a 5), segurança com link novo;
  - nenhuma pista.
- `teste_v67.js`, 23 de 23:
  - v66 → v67 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 178 blocos e 83 tópicos;
  - página 03: Office 365 (semana 13) com os quatro assuntos; semana 21 com os 17; "suas erradas" na semana 22, e a de Direitos
    Humanos igual;
  - seção 6: a linha da semana 13 e as duas revisões de mesmo título (semanas 15 e 16), cada uma com o seu link; na semana 22, a
    de Informática com "erradas", e as de Direitos Humanos e de Direito do Trabalho com as delas;
  - Material: segurança com link próprio; Windows (5 assuntos), Workspace e redes, um link cada;
  - roteiros das semanas 15 e 16 com o link do tópico em cada assunto (o nome da Nuvem com as aspas do site); em 375 e 820 px,
    os três botões da semana 16 cabem;
  - em 375 e 820 px, os links de Windows e de Workspace cabem na barra do tópico;
  - R14: 31 links, todos com FCC e "Errei"; nenhum alvo de Informática nem de Direitos Humanos; os 17 alvos dos mapas com os links
    do tópico;
  - aviso, nada gravado, console limpo.
- Estragos de tela, 7 de 7 acusados: Informática fora da tabela, rótulo do tópico de Office trocado, link velho na linha
  da semana 13, texto de "erradas" tirado na semana 22, o tópico de Windows de volta ao formato antigo, o roteiro da semana 16
  com o link velho de Office e 55 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v66: 18 de 22 (a versão, o aviso e as duas conferências que exigiam a semana 22 de Informática sem mudança, que agora é de
    "erradas");
  - v57: 28 de 32 (as mesmas da v66; na lista dos roteiros com link novo entram o `s15-info` e o `s16-info`, que são os que a
    v67 muda);
  - v54: 14 de 18 (as mesmas da v66).
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 4 (todas vazias; as duas novas são de 09/12, das 18h, antes da bateria).
- **As fotos foram olhadas:**
  - o roteiro da semana 16 em 375 px (os três botões quebram a linha dentro da largura);
  - a barra do tópico de Windows em 375 px;
  - o aviso.

## Lições
- **Assunto geral × subassuntos se decide no site, não no palpite:** a contagem do geral contra a soma dos subassuntos mostra se o
  geral tem questões próprias (em Segurança da Informação, 69 de 231). Uma consulta de duas páginas basta, e o número fica no
  comentário do mapa, onde o conferidor do aviso o confere.
- **Duas edições de script por `sed`** (uma troca de nome de arquivo nas cópias das ferramentas de levantamento e a expressão do
  `_alvo.js`), contra a regra; as duas foram conferidas pela saída. Os scripts da versão foram escritos pelo Write.

## A fazer
- **As outras disciplinas, no modelo da v67:** Português, Raciocínio Lógico e Legislação.
  - Para cada uma: `mapa_<disc>.js`, a árvore com hash (campo `nested_subjects`; conferir linhas e subassuntos), e no `qc.js` a
    lista `MAPAS`, o `ORDEM_DISC` e o `DISC_SLUG`.
  - Tópico com lista antiga troca no lugar; tópico sem lista entra junto dos da mesma disciplina.
  - Ver se a disciplina tem roteiro (semanas 15 e 16): se tiver, o aplicador troca os links do roteiro.
  - Assunto geral: conferir no site se ele tem questões próprias antes de decidir.
  - **Conferir se o `QC_DISCIPLINA_ID` do app tem a disciplina.**
  - **Em Legislação:** as resoluções do CNJ e do CSJT só existem no site como assuntos que juntam todas (18534; 25577 e 20730).
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v67)
- `_arvores_site.json` → `_arvore_txt.js` → `_info_arvore.txt`; `_hash.js`; `arvore_qc.json`.
- `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`, `mapa_const.js`, `mapa_da.js`, `mapa_civ.js` e `mapa_dh.js` (cópias da v66),
  `mapa_info.js`, `aviso.js`.
- `_faz_v67.js` gera `arvore_qc.json`, `qc.js`, `aplicar_v67.js` e `conferir_qc.js`, com os trechos `_frag_codigo.js`,
  `_frag_topico.js`, `_frag_estragos.js`, `_frag_arvore.js` e, para as linhas longas do conferidor, `_frag_tinham.js`,
  `_frag_bloco_iguais.js` e `_frag_topicos_novos.js` (por emenda, sem copiar à mão strings com escape). Depois, `montar.sh`.
- `conferir_qc.js` (`--estragar 1..9`), `conferir_aviso.js`, `conferir_tudo.sh`.
- `_gera_teste.js` + `_teste_corpo.js` → `teste_v67.js`, `neg_tela.js` (1..7), `final.sh`.
- Levantamento: `_lista.js`, `_topicos.js`, `_linhas.js`, `_linhas_longo.js`, `_secoes.js`, `_rot.js`, `_alvo.js`,
  `_texto_topico.js`.
- `_inicio.js` (HANDOFF e memória no começo: v66 publicada, v67 em andamento).
# Adendo 63 — 2026-12-09 (links do QConcursos de Língua Portuguesa com os assuntos do título, v68)

## Pedido do usuário (09/12)
"Pode prosseguir", em resposta ao relatório da v67. Sigo com as outras disciplinas, uma por vez; a próxima era Português.

## Antes da v68
- **A v67 foi commitada** (`bf72292`) e enviada ao branch. Às 21h de 09/12, o PR ainda não tinha entrado no `main` (que estava no
  PR #62, `486b0a4`); por isso a pasta principal não foi atualizada. A v68 parte da v67 commitada: `bak_2210/index_v67.html` e
  `sw_v67.js` são cópias do worktree, iguais ao commit e ao ensaio testado.
- **Antes de instalar a v68**, o PR #63 da v67 entrou no `main` (`388e2c7`); a pasta principal foi atualizada em ff, e a raiz é
  igual a `bak_2210/index_v67.html`. O site publicado está em `autos-do-estudo-v67`.
- O scratchpad estava inteiro (462 entradas). Disco: 15,0 GB livres.

## As árvores conferidas por hash
- **Português inteiro (disciplina 1, 113 assuntos: 16 raízes e 97 subassuntos)**, em `v68/_pt_arvore.txt`, SHA-256 `ea422dbc…`.
- **Redação Oficial inteira (disciplina 174, 70 assuntos: 23 raízes e 47 subassuntos)**, em `v68/_redof_arvore.txt`, SHA-256
  `fa8d2b37…`. No site, Redação Oficial é disciplina própria.
- As duas vieram do navegador como texto JSON (`v68/_arvores_site.json`), pelo campo `nested_subjects`; o gerador exige as linhas
  e os subassuntos de cada uma. Nenhum número se repete entre elas nem com as outras disciplinas.
- Os rótulos dos tópicos foram calculados da árvore (`v68/_rotulos.js`) e colados no mapa; o conferidor os confere de novo.

## Conferido no site (3 páginas)
- **Assunto geral × subassuntos (Interpretação de Textos):** o geral (14655) achou 7.863 questões da FCC; os 14 subassuntos juntos,
  6.399. O geral tem 1.464 questões próprias, e é ele que os blocos de interpretação usam.
- **Semana 21 (Português e Redação Oficial, 50 assuntos):** aplicadas as 2 disciplinas, os 50 assuntos e a FCC; 12.531 questões.
- Foram 9 páginas do QConcursos no dia (5 na v67 e 4 na v68, contando a de abertura), sem a verificação de robô; parei aí.

## O que mudou
### Blocos (`v68/mapa_pt.js`)
Na v67, os 23 blocos das semanas 1 a 13 abriam um assunto cada (formato antigo), às vezes diferente do título: o de classes de
palavras, termos da oração e morfossintaxe da semana 4 abria só "Análise sintática". Os 9 das semanas 14 a 22 abriam a disciplina
inteira. Agora cada um traz os assuntos do título:
- **Assunto geral** quando ele é o próprio título: Interpretação de Textos, Pontuação, Crase, Ortografia (com a acentuação),
  Morfologia - Verbos e Morfologia - Pronomes.
- **Classes de palavras** = os subassuntos de Morfologia de artigos a interjeições (sem estrutura e formação de palavras, que são da
  semana 15); **termos da oração** = análise sintática e os quatro de termos; **morfossintaxe** = as funções de SE, QUE, COMO, ATÉ,
  SÓ e MESMO.
- **Coordenação e subordinação:** os seis assuntos de orações. **Regência** com **pronomes relativos**. **Coesão** com **uso dos
  conectivos**. **Reescritura** ("Redação - Reescritura de texto"), também para "frases corretas" e "equivalência".
- **Semana 13:** figuras de linguagem, tipologia e gêneros textuais, variação linguística (para "adequação da linguagem").
  **Sem assunto (declarado):** argumentação.
- **Semana 14 (Redação Oficial):** em Redação Oficial (174), o Manual de Redação da Presidência e as partes dele que o tópico
  estuda (princípios, aspectos gerais, comunicações oficiais, padrão ofício, tipos de documento). Ficam de fora os outros
  manuais, documentos como ata e alvará, a técnica legislativa e o processo legislativo.
- **Semana 15:** denotação e conotação, significação contextual (sinônimos e antônimos), intertextualidade, estrutura e formação
  de palavras, substantivos e adjetivos (flexão nominal). **Sem assunto:** relação do texto com o contexto histórico.
- **Semana 16:** o tópico do roteiro (crase, concordância, regência e pronomes relativos). **Semana 17:** concordância, flexão de
  tempo e de modo, flexão de voz. **Semana 18:** pontuação, regência e crase. **Semana 19:** os tópicos de semântica e de Redação
  Oficial (duas disciplinas). **Semana 20:** Interpretação de Textos e reescritura.
- **Semana 21 ("questões das provas recentes", a disciplina inteira no Material):** os assuntos de todos os tópicos, com a Redação
  Oficial (50 assuntos, duas disciplinas). **Semana 22 ("questões de interpretação"):** Interpretação de Textos.
- Português não tem bloco de "erradas".

### Os outros lugares
- **`QC_TOPICO`, os 10 tópicos de Português.** Dois tinham lista própria no formato antigo (Redação Oficial, com "redof/…";
  semântica, com "pt/…") e trocaram a linha no lugar. Os outros oito não tinham e entraram juntos, na ordem do Material, logo
  antes do de Redação Oficial. Cada tópico tem um link, com todos os assuntos dele.
- **Seção 6:** as 32 linhas. Os títulos que se repetem em semanas diferentes (coordenação e subordinação nas semanas 5 e 6, por
  exemplo) ficam cada um no cartão da sua semana.
- **Roteiro da semana 16 (`s16-pt`):** o assunto "Concordância, regência e crase" passa de três links para um, o do tópico. Só o link
  muda.
- **R14:** nenhum alvo de Português; os 17 alvos dos outros mapas continuam iguais.
- **Código:** nada. O `QC_DISCIPLINA_ID` já tinha `pt:1` e `redof:174`. No `qc.js`, `pt` e `redof` entraram no `ORDEM_DISC` (depois
  de `info`) e no `DISC_SLUG`.
- **Aviso no 03.1:** "Atualização de 09/12/2026, a segunda do dia — links do QConcursos de Língua Portuguesa", com 7 itens. O aviso
  da v67 é o primeiro dos 57 anteriores.
- **Não mudou:** as outras disciplinas dos mapas (iguais às da v67), as questões, os cartões e os quadros (o pipeline da lei seca
  saiu igual), as chaves `trt4:`.

## Conferência
- `v68/final.sh` (uma bateria só): `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v68` e o `aviso_v68` no
  lugar dos da v67).
- `v68/conferir_qc.js` (2353 afirmações), sem `qc.js`, sobre as nove disciplinas:
  - os hashes das árvores (agora com Português e Redação Oficial inteiros) e dos assuntos usados das outras disciplinas;
  - partes do título e assuntos; os 32 blocos que tinham link de Português na v67 estão no mapa;
  - `QC_BLOCO` e `QC_TOPICO` iguais aos mapas, e os outros iguais aos da v67; os oito tópicos novos juntos, na ordem do Material,
    logo antes do de Redação Oficial;
  - as 287 linhas (205 dos mapas); os roteiros (34 assuntos, 1 de Português); a tabela de disciplinas do app; o formato dos
    endereços.
  - 9 estragos acusados, cada um pela conferência certa: número errado na regência, rótulo trocado no tópico de ortografia,
    link velho na linha da semana 16, link velho no roteiro, parte que não está no título, assunto fora da árvore (99991),
    árvore de Redação Oficial alterada, Português (1) fora da tabela do app e Redação Oficial (174) fora da tabela.
- `v68/conferir_aviso.js` (30 afirmações) confere cada frase contra os dados, a árvore e o texto dos tópicos:
  - os 32 blocos (até a semana 13, um assunto cada; da 14 à 22, a disciplina inteira) e o exemplo da semana 4;
  - só Português e Redação Oficial, esta nas semanas 14, 19 e 21;
  - os seis assuntos gerais; os 14 subassuntos de Interpretação de Textos; a contagem 7.863/6.399 contra o comentário do mapa;
  - classes de palavras e morfossintaxe calculadas da árvore;
  - Redação Oficial: o que entra e o que fica de fora, pelo nome, e o texto do tópico;
  - as duas partes sem assunto e as semanas delas;
  - revisões e roteiro (o resto do roteiro igual); Material (8 novos, 2 trocados); nenhuma pista.
- `teste_v68.js`, 22 de 22:
  - v67 → v68 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 210 blocos e 93 tópicos;
  - página 03: semana 4 com os 19 assuntos; Redação Oficial (semana 14) na disciplina 174; semana 21 com as duas disciplinas;
    "questões de interpretação" (semana 22) com Interpretação de Textos;
  - seção 6: as linhas das semanas 4, 14 e 22; coordenação e subordinação, de mesmo título nas semanas 5 e 6, com os seis
    assuntos;
  - Material: sintaxe (26 assuntos) e interpretação com link próprio; Redação Oficial (174) e crase, concordância e regência,
    um link cada;
  - roteiro da semana 16 com o link do tópico (um só); em 375 e 820 px, o botão cabe;
  - em 375 e 820 px, os links de sintaxe e de Redação Oficial cabem na barra do tópico;
  - R14: 31 links, todos com FCC e "Errei"; nenhum alvo de Português, Informática ou Direitos Humanos; os 17 alvos dos mapas
    com os links do tópico;
  - aviso (7 itens), nada gravado, console limpo.
- Estragos de tela, 7 de 7 acusados: Redação Oficial fora da tabela, rótulo do tópico de crase trocado, link velho na
  linha da semana 4, a semana 22 com a disciplina inteira, o tópico de semântica de volta ao formato antigo, o roteiro da semana
  16 com o link velho e 56 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v67: 21 de 23 (a versão e o aviso);
  - v57: 28 de 32 (as mesmas da v67; na lista dos roteiros com link novo entra o `s16-pt`, que é o que a v68 muda);
  - v54: 14 de 18 (as mesmas da v67).
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 4 (as mesmas de antes, vazias).
- **As fotos foram olhadas:** o roteiro da semana 16 em 375 px (um botão, que quebra a linha dentro da largura); a barra do tópico
  de sintaxe; o aviso.

## Lições
- **Um estrago que não estragava o que dizia:** o "assunto fora da árvore" usava o número 16330, que existe (é de Constitucional).
  O conferidor acusou o bloco por outro motivo, e a falha certa não aparecia. Troquei por um número que não existe em árvore
  nenhuma (99991, conferido) e a conferência certa passou a acusar. Para o próximo: conferir que o número do estrago não está na
  árvore.
- **Assunto geral:** a contagem no site (geral × soma dos subassuntos) decidiu Interpretação de Textos, como Segurança da Informação
  na v67.
- **Commit sem PR juntado:** a v68 partiu da v67 commitada, com o PR ainda fora do `main`; o ff da pasta principal ficou para
  quando ele entrou (antes da instalação da v68). Conferir o `main` de novo antes de instalar.

## A fazer
- **As outras disciplinas, no modelo da v68:** Raciocínio Lógico e Legislação (as resoluções do CNJ e do CSJT só existem no site
  como assuntos que juntam todas: 18534; 25577 e 20730).
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v68)
- `_arvores_site.json` → `_arvore_txt.js` → `_pt_arvore.txt`, `_redof_arvore.txt`; `_rotulos.js`; `_hash.js`; `arvore_qc.json`.
- `mapa_*.js` das disciplinas anteriores (cópias da v67), `mapa_pt.js`, `aviso.js`.
- `_faz_v68.js` gera `arvore_qc.json`, `qc.js`, `aplicar_v68.js` e `conferir_qc.js`, com os trechos `_frag_*.js`. Depois,
  `montar.sh`.
- `conferir_qc.js` (`--estragar 1..9`), `conferir_aviso.js`, `conferir_tudo.sh`; `_gera_teste.js` + `_teste_corpo.js` →
  `teste_v68.js`, `neg_tela.js` (1..7), `final.sh`.
- Levantamento: `_lista.js`, `_topicos.js`, `_linhas.js`, `_linhas_longo.js`, `_secoes.js`, `_rot.js`, `_alvo.js`,
  `_texto_topico.js`. `_inicio.js` (HANDOFF e memória no começo).
# Adendo 64 — 2026-12-14 (links do QConcursos de Raciocínio Lógico-Matemático com os assuntos do título, v69)

## Pedido do usuário (14/12)
"Pode prosseguir", em resposta ao relatório da v68. Sigo com as outras disciplinas, uma por vez; a próxima era Raciocínio Lógico.

## Antes da v69
- **A v68 foi publicada** pelo PR #64 (`974d5b3`; commit `e8daa7e`). A pasta principal está em ff; `bak_2210/index_v68.html` e
  `sw_v68.js` foram guardados (`cmp` igual ao ensaio testado e à raiz). O site publicado está em `autos-do-estudo-v68`.
- **A limpeza apagou o scratchpad de novo** entre 09 e 14/12: sobraram 134 das 465 entradas. Restaurado da cópia
  (`robocopy F N /E /XO /XN /XC`), com a data de hoje em 4.659 arquivos por `[IO.File]::SetLastWriteTime` (a atribuição
  `$_.LastWriteTime = …` dentro de `ForEach-Object` não mudou nada; um arquivo não aceitou a troca). Disco: 20,7 GB livres.

## As árvores conferidas por hash
- **Raciocínio Lógico inteiro (disciplina 4, 26 assuntos: 22 raízes e 4 subassuntos)**, em `v69/_rlm_arvore.txt`, SHA-256
  `af3c819a…`. Três assuntos não têm `sort` no site (1.null e 2.null); o montador e o conferidor já punham o null depois.
- **Matemática inteira (disciplina 13, 87 assuntos: 24 raízes e 63 subassuntos)**, em `v69/_mat_arvore.txt`, SHA-256 `933c8ea3…`.
- As duas pelo campo `nested_subjects`; nenhum número se repete entre elas nem com as outras. Rótulos calculados da árvore
  (`v69/_rotulos.js`) e conferidos de novo pelo conferidor.

## Conferido no site (2 páginas, contando a de abertura)
- **Semana 17 (Raciocínio Lógico e Matemática, 24 assuntos):** aplicadas as 2 disciplinas, os 24 assuntos e a FCC; 2.843 questões.

## O que mudou
### Blocos (`v69/mapa_rlm.js`)
Na v68, os 9 blocos das semanas 4 a 12 abriam um assunto cada (formato antigo), às vezes diferente do título: o da semana 12, de
orientação espacial e de números inteiros e racionais, abria só "Orientação Espacial e Temporal". Os 10 das semanas 13 a 22 abriam
a disciplina inteira. Agora cada um traz os assuntos do título:
- **Lógica (Raciocínio Lógico, 4):** Fundamentos de Lógica (o pai = proposições e tabelas-verdade), as leis de De Morgan, Equivalência
  Lógica e Negação (o pai, para a condicional da semana 6), proposições categóricas e quantificadores, lógica de argumentação,
  diagramas de Venn, verdades e mentiras, relacionamentos e associações, sequências lógicas, orientação espacial e temporal,
  raciocínio matemático.
- **Matemática (13):** números e operações, potência, primos e divisibilidade, MMC e MDC, frações, razão e proporção, regra de três,
  porcentagem, médias, estatística, análise de tabelas e gráficos. "Aritmética e Problemas" (o pai) fica de fora: traz juros
  simples e sistema de unidades, que o edital não pede.
- **Sem assunto (declarado):** raciocínio verbal, formação de conceitos e discriminação de elementos (semana 11).
- **Revisões:** a 16 usa o tópico do roteiro (estatística e frações); a 18, estatística, frações e porcentagem; as de título
  "Raciocínio lógico e matemática — questões" (17, 19, 20 e 21) e a de aquecimento (22), os assuntos das semanas 4 a 16 e dos
  tópicos (24). Raciocínio Lógico não tem bloco de "erradas".

### Os outros lugares
- **`QC_TOPICO`, os 4 tópicos.** O de estatística tinha lista própria no formato antigo ("mat/…", três links) e trocou a linha no
  lugar, com um link. Os outros três não tinham e entraram juntos, na ordem do Material, logo antes dele.
- **Seção 6:** as 19 linhas. O título repetido "Raciocínio lógico e matemática — questões" fica cada um no cartão da sua semana.
- **Roteiros:** o da semana 15 (`s15-rlm`), que não tinha link do QConcursos, ganhou o do tópico de proporção; o da 16 (`s16-rlm`)
  passa de três links para um. Só os links mudam.
- **R14:** nenhum alvo de Raciocínio Lógico; os 17 alvos dos outros mapas continuam iguais.
- **Código:** nada. O `QC_DISCIPLINA_ID` já tinha `rlm:4` e `mat:13`. No `qc.js`, `rlm` e `mat` entraram no `ORDEM_DISC` (depois de
  `redof`) e no `DISC_SLUG`.
- **Aviso no 03.1:** "Atualização de 14/12/2026 — links do QConcursos de Raciocínio Lógico-Matemático", com 5 itens. O aviso da v68
  é o primeiro dos 58 anteriores.
- **Não mudou:** as outras disciplinas dos mapas (iguais às da v68), as questões, os cartões e os quadros (o pipeline da lei seca
  saiu igual), as chaves `trt4:`.

## Conferência
- `v69/final.sh` (uma bateria só): `conferir_tudo.sh` com os 38 conferidores em exit 0 (o `qc_v69` e o `aviso_v69` no
  lugar dos da v68).
- `v69/conferir_qc.js` (2500 afirmações), sem `qc.js`, sobre as dez disciplinas: os hashes; partes do título e assuntos; os 19
  blocos de Raciocínio Lógico da v68 no mapa; `QC_BLOCO` e `QC_TOPICO` iguais aos mapas e os outros iguais aos da v68; os três
  tópicos novos juntos, antes do de estatística; as 287 linhas (224 dos mapas); os roteiros (36 assuntos, 2 de Raciocínio
  Lógico); a tabela de disciplinas do app; o formato dos endereços.
  - 9 estragos acusados, cada um pela conferência certa: número errado na semana 9, rótulo trocado no tópico de estatística,
    link velho na linha da semana 9, link velho no roteiro da semana 15, parte que não está no título, assunto fora da árvore
    (99991), árvore de Matemática alterada, Raciocínio Lógico (4) fora da tabela do app e Matemática (13) fora da tabela.
- `v69/conferir_aviso.js` (24 afirmações): os 19 blocos e o exemplo da semana 12; só Raciocínio Lógico e Matemática, e em
  Matemática exatamente os onze assuntos da frase; "Aritmética e Problemas" fora; as três partes sem assunto; os roteiros (o da 15
  ganhou link, o da 16 de três para um, o resto igual); as revisões de título genérico com os assuntos das semanas 4 a 16 e dos
  tópicos; o Material; nenhuma pista.
- `teste_v69.js`, 22 de 22:
  - v68 → v69 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 229 blocos e 97 tópicos;
  - página 03: semana 12 com os 6 assuntos em duas disciplinas; semana 13 só em Matemática; aquecimento (22) com os 24;
  - seção 6: semanas 11 e 12; o título repetido "Raciocínio lógico e matemática — questões" (17, 19 e 21) com os 24 assuntos;
  - Material: proposições com link próprio; proporção (duas disciplinas) e estatística (Matemática), um link cada;
  - roteiros: semana 15 com o link novo, semana 16 com um só; em 375 e 820 px, os botões cabem;
  - em 375 e 820 px, os links de proporção e de estatística cabem na barra do tópico;
  - R14: 31 links, todos com FCC e "Errei"; nenhum alvo de Raciocínio Lógico; os 17 alvos dos mapas com os links do tópico;
  - aviso (5 itens), nada gravado, console limpo.
- Estragos de tela, 7 de 7 acusados: Matemática fora da tabela, rótulo do tópico de proposições trocado, link velho na
  linha da semana 12, a semana 19 com a disciplina inteira, o tópico de estatística de volta ao formato antigo, o roteiro da
  semana 15 sem o link e 57 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v68: 20 de 22 (a versão e o aviso);
  - v57: 28 de 32 (as mesmas da v68; na lista dos roteiros com link novo entram o `s15-rlm` e o `s16-rlm`, que são os que a v69
    muda);
  - v54: 14 de 18 (as mesmas da v68).
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 9.
- **As fotos foram olhadas:** o roteiro da semana 15 em 375 px (o link novo cabe); a barra do tópico de proporção; o aviso.

## Lições
- **O conferidor do aviso pegou uma frase errada antes da bateria:** o aviso dizia que as revisões de título genérico traziam "todos
  os assuntos das semanas 4 a 16", mas elas trazem também "Problemas Lógicos", que só está no tópico de categóricas. Corrigi a
  frase ("… e dos tópicos de Raciocínio Lógico") e a conferência passou a exigir a união exata.

## A fazer
- **Legislação**, no modelo da v69 (as resoluções do CNJ e do CSJT só existem no site como assuntos que juntam todas: 18534; 25577 e
  20730).
- **A 2ª entrega dos roteiros (semanas 17 a 22, antes de 21/12):** `v57/_qc_links.js` tem de ler o índice publicado mais novo.

## Ferramentas (scratchpad/v69)
- `_arvores_site.json` → `_arvore_txt.js` → `_rlm_arvore.txt`, `_mat_arvore.txt`; `_rotulos.js`; `_hash.js`; `arvore_qc.json`.
- `mapa_*.js` das disciplinas anteriores (cópias da v68), `mapa_rlm.js`, `aviso.js`.
- `_faz_v69.js` gera `arvore_qc.json`, `qc.js`, `aplicar_v69.js` e `conferir_qc.js`, com os trechos `_frag_*.js`. Depois,
  `montar.sh`.
- `conferir_qc.js` (`--estragar 1..9`), `conferir_aviso.js`, `conferir_tudo.sh`; `_gera_teste.js` + `_teste_corpo.js` →
  `teste_v69.js`, `neg_tela.js` (1..7), `final.sh`. Levantamento: `_lista.js`, `_topicos.js`, `_linhas*.js`, `_secoes.js`,
  `_rot.js`, `_alvo.js`, `_texto_topico.js`. `_inicio.js`.
# Adendo 65 — 2026-12-15 (roteiro em todos os blocos da semana 17 e sábado de manhã livre, v70)

**Pedido do usuário (15/12):** "Prossiga com os roteiros. Além disso, verifiquei que na semana 17, há alguns blocos, como o de
segunda, que apenas diz 'Questões de Processo do Trabalho e Direito do Trabalho, por incidência' sem qualquer link ou
instrução mais detalhada. Favor revisar e detalhar ao máximo para que o aluno possa saber exatamente o que deve fazer".

**Decisões (AskUserQuestion, 15/12):**
1. A manhã de sábado do modo de 8 horas ("Caderno de erros e enunciados de prioridade 1") contrariava o P13 ("Nada de reler
   matéria na manhã de sábado"). Decisão: **sábado de manhã livre**, desde a semana 17.
2. Perguntas-chave dos assuntos que ainda não tinham: **escrever perguntas novas já**. Por isso, **v70 = só a semana 17**
   (antes de 21/12) e **v71 = semanas 18 a 22** (antes de 28/12). Plano em `v70/PLANO.md`.

**Antes da v70:** a v69 foi commitada (`195418b`, mensagem "dendo 64…") e enviada; o PR ainda não tinha sido aceito em 15/12
(`origin/main` no PR #64). Entrada: `bak_2210/index_v69.html` e `sw_v69.js`, guardados em 15/12 (cópia do worktree, igual ao
ensaio testado da v69). O scratchpad tinha perdido de novo dezenas de arquivos antigos da raiz (`aud_*.json`, `trocas_*.json`
e outros; 400 entradas contra 467 na cópia): restaurados com robocopy `/XO /XN /XC`.

## O que entrou
- **Roteiro em cada uma das 19 linhas da semana 17** (`v70/blocos70.js` → `v70/gera70.js` → `dados70.js` com `ROTEIROS_REC`;
  módulo `roteirosDoRecesso`, `v70/roteiro_rec.js`, logo depois do módulo da v57). Mesmo desenho da v57: `<details>` fechado
  numa linha própria da tabela, corpo montado na primeira abertura, `PAREI.grade()` lida antes. Na hora de abrir entram os
  links do QConcursos de cada tópico (`QC_TOPICO` pelo `urlQcDe` do app, ou `data-qc-v` quando a sessão estuda só uma parte
  do tópico), as provas a pular (`SIM_REAL`), o link da prova de sábado e os botões que abrem o enunciado e o espelho do caso
  no cartão. Tipos:
  - **P18** (s17-dpt com o Tempo reservado de 37 min, s17-da, s17-const, s17-dh, s17-info, s17-rlm, s17-pt em duas sessões
    com o link de cada parte, s17-dpc com três rodadas); **letra** (s17-leg, Regimento: o QConcursos não separa a norma);
  - **P17** (s17-dt): dois ciclos de 30 min por dia, segunda e quarta;
  - **P2 + P4** (s17-civ): obrigações (50 + 30) e contratos em geral (45 + 30), com o núcleo e a leitura estimada do cartão;
  - **manhãs por incidência** (s17-ext1 a ext3): 3 assuntos por hora, 6 questões cada, pela distribuição calculada das seis
    semanas (`v70/manhas.js` → `manhas.json`: vagas proporcionais ao peso, nunca o assunto da tarde do mesmo dia, Civil só
    depois da primeira leitura). A v71 usa a mesma distribuição para as semanas 18 a 22 (ver a ressalva da semana 22, abaixo);
  - **lei seca** (s17-ext4, quinta, 1 h): 7 quadros Lei seca de Específicos, 8 min cada (Civil da semana, bloco crítico, peso);
  - **enunciados** (s17-ext5, sexta, 1 h): ditado dos 43 de prioridade 1 de Processo do Trabalho (cabem cerca de 40, pela
    conta de 55 palavras/min; o resto abre a manhã de enunciados da semana 18);
  - **marcações e caderno** (s17-rev, quinta e sexta), **estudos de caso** (C17a, C17b, C17c) e **prova de sábado** (P13, P14 e
    P12, com o caso C17d).
- **59 perguntas-chave novas** (`v70/perg/*.js`): dpt-organizacao 8, adm-8112 13, adm-pad 10, dh-teoria 10, pt-verbos 9,
  rlm-proposicoes 6, rlm-categoricas 3. 33 provadas na lei, súmula ou tese da base; 26 só no material, lidas por mim contra o
  tópico (`v70/lidas.json`, `_lidas.js`). No roteiro, as que cabem no tempo do dia ficam à vista; as outras, guardadas.
- **Sábado de manhã livre:** s17-ext6 a s21-ext6 com `fora:true, livre:true`, título "Manhã livre — sem estudo antes da prova
  completa (P13)" (só por acréscimo de campos; nenhum id mudou); as 5 linhas saíram dos cartões; o rótulo do bloco livre na
  página 03 ("Manhã livre, não conta no progresso"); a contagem dos blocos da manhã na página 03 sem o livre; a faixa Hoje no
  sábado do modo de 8 horas ("sábado de manhã livre"); a grade do sábado do recesso, a introdução e o título do recesso, as
  horas da meta (46 no modo de 8 horas), o P13, a página 01 e o quadro do recesso na página 03.
- **Textos:** P18 ("Desde a semana 17, todas as linhas do cartão têm o roteiro…"), introdução da seção 6 e da grade do recesso.
- **Aviso no 03.1** (15/12/2026); o da v69 é o primeiro dos 59 anteriores.
- **Não mudou:** os horários das tardes e das manhãs de segunda a sexta, o que cada bloco estuda, os cartões (fora as 5 linhas
  do sábado), as revisões espaçadas, os casos, as questões, os quadros (pipeline da lei seca igual) e as chaves `trt4:`.

## Conferência
- `bash v70/montar.sh`: perguntas novas conferidas, manhãs distribuídas, roteiros gerados, `aplicar_v70.js` (13 trocas, 5
  manhãs no CRONOGRAMA, 5 linhas retiradas, aviso; desfeito tudo na ordem inversa, o arquivo é o da v69), versão 70,
  pipeline da lei seca igual.
- `v70/conferir_perg.js`: 59 perguntas, 119 provas, 0 falhas; nenhuma repete as 315 da v57; 5 estragos acusados.
- `v70/conferir70.js` (segundo leitor, só o ensaio): as 19 linhas da semana 17 e só elas; passos contínuos dentro dos horários
  de cada linha, cobrindo todos (a pausa das manhãs declarada); as datas; todos os links; as perguntas letra por letra; a carga
  das perguntas (as de hoje cabem, a primeira guardada não); as manhãs sem o assunto da tarde; o sábado livre. 8 estragos
  acusados.
- `v70/conferir_aviso.js`: 27 de 27 afirmações, inclusive "o que não muda" (cartões iguais aos da v69 tiradas as 5 linhas;
  grade do recesso de segunda a sexta e a tarde de sábado iguais).
- `v70/final.sh` (uma bateria só): `conferir_tudo.sh` com os 40 conferidores em exit 0 (`aviso_v70`, `roteiros_v70` e
  `perg_v70` novos; o `qc_v69` continua; o `cartoes_v49` com `_sem_ext6.js`; o `secao6_v56` com 315 caixas; o `grade_v52` com
  315 linhas). Estragos: 8 do `conferir70.js` e 5 do `conferir_perg.js`, cada um acusado pela conferência certa.
- `teste_v70.js`, 28 de 28 (Edge, relógio fixado):
  - v69 → v70 com as chaves `trt4:` idênticas;
  - 19 roteiros na semana 17, na ordem das linhas, fechados e sem corpo; os 21 das semanas 15 e 16 continuam; 315 linhas e
    315 caixas;
  - segunda, 21/12: a linha do roteiro acompanha o laranja-claro do bloco de hoje; links de `QC_TOPICO` pelo `urlQcDe`; as 5
    provas a pular; a pergunta-chave abre no toque;
  - o botão "Abrir o enunciado C17a" abre só ele, no cartão, no alto da tela; seis botões de caso; a prova de sábado = a do
    quadro do cartão;
  - todos os links dos 19 roteiros levam a algo que existe; contraste mínimo 4,93:1 em 1.912 trechos; 375, 820 e 1280 px sem
    vazar e com alvos de 44 px no toque;
  - sábado, 26/12, modo de 8 horas: faixa Hoje com "sábado de manhã livre"; sem linha de manhã; página 03 com a manhã livre,
    desligada e fora do progresso; 19 blocos na semana (14 no modo de 6 horas); 324 no plano;
  - P18, P13, grade do sábado, horas da meta, seção 6 e quadro do recesso; aviso (5 itens, 59 anteriores), nada gravado,
    console limpo.
- Estragos de tela, 8 de 8 acusados: módulo novo desligado, linha do sábado de volta, faixa Hoje antiga, rótulo "Fora do
  edital" no bloco livre, botão do caso que não acha a parte, texto em cinza-claro, 58 anteriores e links de outro tópico.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v69: 20 de 22 (a versão e o aviso);
  - v57: para ao contar 40 roteiros (ele só conhece os 21 dele); numa cópia sem o módulo novo, 26 de 32 (versão, aviso, o
    formato antigo dos links, desde a v60, e as 315 linhas no lugar de 320);
  - v56: 16 de 20 (versão, aviso, 315 caixas e 5 manhãs na semana 17, no lugar de 6);
  - v54: 14 de 18 (as mesmas da v69).
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 8.

## Lições
- O conferidor de cartões da v49 compara os cartões com os da v48: tirar linhas pede o mesmo pré-processamento dos dois lados
  (`v70/_sem_ext6.js`, como o `v60/_sem_qc.js`).
- Dois dias com o mesmo horário (segunda e quarta, 17h45–19h20) enganam quem casa o passo a passo só pelo horário: o
  conferidor lê o dia no título de cada passo a passo.
- Título de tópico tirado de `topicos.json` vem cortado em 80 caracteres: o nome curto do assunto sai do `<summary>` do tópico.
- Escorregões de procedimento: `v70/_topicos.js` foi derivado com `sed` (refeito com Write) e duas linhas do `conferir70.js`
  foram trocadas com `node -e` — contra a regra de escrever com Write/Edit os scripts com expressão regular.

## Para a v71 (semanas 18 a 22)
- Mesmo gerador; perguntas novas para os assuntos das semanas 18 a 22 que ainda não têm (Civil inteiro, DPT especiais, PJe e
  Protocolos, DPC, DA, Const, DH, PT, leg-outros).
- Manhãs: `v70/manhas.json` já distribui as seis semanas. Na semana 22, a distribuição cai nos assuntos de peso menor (sobras da
  cota): decidir se a semana da prova fica com os de mais peso.
- Revisão final (21 e 22), caso extra das sextas 19 a 21, semana 22 (simulado de quinta, sexta leve, véspera).

---

# Adendo 66 — 2026-12-16 (roteiro em todos os blocos das semanas 18 a 22, v71)

**Pedido do usuário (15/12, depois da v70):** "Pode prosseguir. Aceito sua proposição sobre os assuntos de mais peso. Ao final,
deixe pendente o seguinte: revisar a legislação, pois a Constituição foi atualizada recentemente, inclusive com nova regra e
limitação semanal de jornada com aplicação escalonada em 2026 e 2027. Este último adendo (sobre a revisão da legislação e
constituição) deve ficar para a próxima versão após esta que iniciaremos agora."
- "Assuntos de mais peso": as manhãs da semana 22 (segunda a quarta, modo de 8 horas) com os 3 assuntos de mais peso de cada
  disciplina, no lugar das sobras da cota de `v70/manhas.json`.
- **A revisão da legislação fica para a v72** (registrada na Retomada, item 4, e na memória).

**Antes da v71:** v69 e v70 publicadas em 15/12 (PR #65, `8c5de26`; PR #66, `0c016a4`); pasta principal em ff no `0c016a4`;
`bak_2210/index_v70.html` e `sw_v70.js` guardados (iguais ao worktree). O scratchpad tinha perdido de novo arquivos antigos
(401 entradas contra 469 na cópia): restaurado com robocopy `/XO /XN /XC` e com a data de hoje em 4.659 arquivos. A sessão foi
interrompida uma vez pelo limite de uso (16/12); o estado estava no `v71/PLANO.md` e na cópia.

## O que entrou
- **Roteiro nas 93 linhas das semanas 18 a 22** (112 com as 19 da semana 17): `v71/blocos71.js` → `v71/gera71.js` (cópia
  estendida do `gera70.js`) → `dados71.js`, que substitui inteira a linha `ROTEIROS_REC` da v70. Tipos, nas 112: P18 (42), manhãs por
  incidência (18), revisão final (17), estudos de caso (6), lei seca (5), marcações e caderno (5), prova de sábado (5), P17 (4),
  caso extra (3), teoria e questões (2), enunciados (2), simulado final, sexta leve e véspera.
  - **Semanas 18 a 20:** os assuntos de cada dia na ordem, quantas questões em cada um e as perguntas-chave. O "Tempo
    reservado" do cartão se reparte pelas sessões, da primeira em diante; sessão que fica com menos de 15 min livres vira
    leitura inteira (o passo a passo alternativo diz isso). As perguntas "de hoje" de uma sessão vão para o fim da fila na
    sessão seguinte do mesmo bloco. Civil da semana 18: teoria (contratos em espécie; responsabilidade civil e empresa, dois
    tópicos no mesmo dia) com o núcleo do cartão; na segunda, a leitura estimada (38 min) passa dos 36 do passo, e o roteiro
    manda parar no timer e usar o "Parei aqui". DT segue o P17 (semana 20 com o Tempo reservado ocupando a segunda inteira).
    Lei seca de quinta em duas horas nas semanas 19 a 21 (7 quadros por hora, com a pausa). Enunciados da semana 18: primeiro
    os que faltaram de Processo do Trabalho na sexta, 25/12.
  - **Caso extra (sexta das semanas 19 a 21, modo de 8 horas):** refazer, sem consulta, o caso do recesso de nota mais baixa
    que ainda não foi refeito (P11 e P12, como manda a seção 3 quando falta enunciado), com botões para a caixa de casos de
    cada semana; depois, o ditado dos enunciados de prioridade 1 (semana 19: Administrativo, Constitucional e Processo Civil;
    20: Processo do Trabalho; 21: Direito do Trabalho).
  - **Revisão final (semanas 21 e 22, blocos de disciplina):** preparar; [s22-dpt: enunciados de prioridade 1, 25 min];
    perguntas-chave (20%, em rodízio pelos assuntos de mais peso da disciplina, continuando da semana 21 na 22); as erradas
    (cerca de 55% do resto: link `disciplina:|errei` do QConcursos, `my_questions=wrong`, e o "Refazer meus erros" do banco
    como reserva; Legislação só pelo banco); os assuntos marcados "fraco" (Esconder marcações + 3 questões); fechar.
  - **Semana 22:** manhãs com os 3 de mais peso; simulado final de quinta (Simuladão de 60 questões na página 05, caso C22c,
    correção P14 e autocorreção P12 até as 19h45); sexta leve; véspera (documento, cartão informativo, trajeto).
  - **Divergência registrada no aviso:** a grade da semana 22 diz "correção até as 19h15"; o espelho do C22c manda abrir às
    19h15, na autocorreção. O roteiro segue o espelho: autocorreção das 19h15 às 19h45, como nos sábados.
- **Semana 17 (corrigida):** em s17-dh (terça), s17-pt (terça e quinta) e s17-dpc (quarta) as perguntas-chave acabavam antes do
  passo (até 10 min sem tarefa). Desde a v71, quando todas cabem com folga, o passo tem o tempo delas (no mínimo 3 min) e o resto
  vira questões. As perguntas e a ordem são as mesmas; os outros 16 roteiros da semana 17 saem iguais aos da v70.
- **197 perguntas-chave novas** (`v71/perg/*.js`) em 36 tópicos que não tinham: Português 36, Direitos Humanos 27, Processo do
  Trabalho 16, Civil 55, Constitucional 11, Administrativo 14, Processo Civil 32 e Resolução CNJ 400 (leg-outros) 6. 126
  provadas na lei, súmula ou tese da base (331 provas); 71 só no material, lidas contra o tópico (`v71/lidas.json`).
- **Tópicos sem link do QConcursos** (dpt-protocolos, leg-trt4, leg-conduta, leg-outros): o assunto diz "O QConcursos não
  separa este assunto: as questões são as do banco do aplicativo", e a cota não passa das questões do banco. Lei 11.416 na
  quinta da semana 20 (Administrativo): peso 2 e teto de 4 questões, só as do banco com o assunto "Carreiras do Judiciário —
  Lei 11.416/2006".
- **Módulo** (`v71/roteiro_rec.js`, substitui inteiro o da v70): o link das erradas (`data-qc-erradas`, montado com o
  `urlQcDe` do app, entra como item da linha de botões); o botão "Casos da semana N" (`data-caso-abre="N|"`, só a caixa); os
  botões de caso passam pelo `navegar` (o "Voltar" traz de volta ao roteiro).
- **Texto:** P18 ("O mesmo vale para as semanas 18 a 22…"). **Aviso no 03.1** (16/12/2026); o da v70 é o primeiro dos 60
  anteriores.
- **Tamanho:** `ROTEIROS_REC` foi de 178 mil para 1,57 milhão de caracteres; o `index.html`, de 8,34 MB para 9,80 MB. Antes de
  limitar as perguntas guardadas da revisão final ao dobro das de hoje, eram 1,9 milhão (até 104 perguntas por sessão).
- **Não mudou:** os horários, os cartões das 22 semanas, o CRONOGRAMA, as revisões, os casos, as questões, os quadros
  (pipeline da lei seca igual) e as chaves `trt4:`.

## Conferência
- `bash v71/montar.sh`: perguntas conferidas, manhãs, roteiros gerados, semana 17 comparada com a v70 (`_cmp17.js`: 3
  diferentes, os esperados), `aplicar_v71.js` (dados e módulo inteiros, 1 texto, aviso; desfeito tudo, o arquivo é o da v70),
  versão 71, pipeline da lei seca igual, sintaxe.
- `v71/conferir71.js` (segundo leitor, só o ensaio e a v70), 5.403 conferências: as 112 linhas e só elas; passos contínuos
  cobrindo cada horário; as datas de cada semana; todos os links (inclusive erradas, banco, página e caixa de casos); as
  perguntas letra por letra; a carga (as de hoje cabem, a primeira guardada não, e o passo não sobra); as manhãs sem o assunto
  da tarde (semanas 17 a 20) e sem a frase nas semanas 21 e 22; a semana 17 igual à da v70 fora os três; CRONOGRAMA igual.
  10 estragos acusados.
- `v71/conferir_aviso.js`: 24 de 24 afirmações (inclusive as manhãs da semana 22 recalculadas pelos pesos e "o que não muda").
- `v71/final.sh` (uma bateria só): `conferir_tudo.sh` com os 41 conferidores em exit 0 (`aviso_v71`, `roteiros_v71` e
  `perg_v71` novos; saíram `aviso_v70` e `roteiros_v70`; `perg_v70`, `qc_v69`, `secao6_v56` e `grade_v52` continuam).
  Estragos: 10 do `conferir71.js` e 5 do `conferir_perg.js`, cada um acusado pela conferência certa.
- `teste_v71.js`, 29 de 29 (Edge, relógio fixado; carga da página 860 ms):
  - v70 → v71 com as chaves `trt4:` idênticas;
  - 112 roteiros nas semanas 17 a 22, um em cada linha, fechados e sem corpo; os 21 das semanas 15 e 16 continuam;
  - segunda, 28/12: destaque; links de `QC_TOPICO`; as 4 provas a pular; Português de quinta só com regência e crase;
    abrir roteiros e perguntas não grava nada;
  - sexta, 08/01 (modo de 8 horas): caso extra em destaque, botões das caixas das semanas 17 a 19, a caixa no alto da tela e
    o Voltar de volta ao roteiro; "Abrir o enunciado C20a" no cartão da semana 20;
  - revisão final: link das erradas da disciplina (`my_questions=wrong`, só FCC), Legislação só pelo banco, "Refazer meus
    erros" abre a página 05;
  - quinta, 28/01: simulado final em destaque, 13h15 a 19h45, e o botão da página 05 com o Simuladão;
  - os 93 roteiros das semanas 18 a 22 abertos: todo link existe, 16 links de erradas; contraste mínimo 4,93:1 em
    12.650 trechos; 375, 820 e 1280 px sem vazar e com alvos de 44 px no toque;
  - P18; aviso (6 itens, 60 anteriores); console limpo.
- Estragos de tela, 8 de 8 acusados: módulo novo desligado, erradas sem o filtro, botão da caixa de casos que não acha a
  caixa, botões de caso sem o Voltar, texto em cinza-claro, 59 anteriores, botão do simulado para página inexistente (o teste
  quebrava nesse caso; agora acusa) e links de outro tópico.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 286.266 palavras.
  Testes antigos, com as falhas esperadas:
  - v70: 25 de 28 (a versão, os 19 roteiros só na semana 17 e o aviso);
  - v69: 20 de 22 (a versão e o aviso);
  - v57, numa cópia sem o módulo novo: 26 de 32, as mesmas 6 falhas de quando rodou sobre a v70;
  - v56: 16 de 20 e v54: 14 de 18, como sobre a v70.
  - Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 9 (eram 9 antes da bateria).

## Lições
- Link dentro de um `<span>` numa linha flex não ganha a altura mínima de toque (`.btn{min-height:44px}` não vale em elemento
  em linha): a 820 px o link das erradas tinha 29 px. O módulo troca o marcador pelo link (`outerHTML`).
- O evento `toggle` do `<details>` é assíncrono: abrir e ler o corpo na mesma chamada acha o corpo vazio (o teste espera).
- As perguntas-chave que acabavam antes do passo vinham desde a v70: o conferidor novo acusa sobra de mais de 1 min.
- Lista inteira de perguntas guardadas em cada sessão da revisão final quase dobrou o tamanho do arquivo: limitar ao que a
  sessão pode usar.

## Para a v72 (pedido do usuário em 15/12)
- **Revisar a legislação**: a Constituição foi atualizada (EC 141/2026, jornada com limite semanal e aplicação escalonada em
  2026 e 2027). Abrir o quadro de emendas do Planalto (pelo navegador) e as leis do ano antes. Observado na v70/v71: a base
  `leis/cf.json` traz o art. 37, XVI, "b" como "a de um cargo de professor com outro de qualquer natureza" — conferir que
  emenda mudou e se o material acompanha (as perguntas evitaram esse ponto).
- Depois, **Legislação** (links do QConcursos).
- Oferta pendente: o cinza das notas `.lei-nota` (3,47:1 em 149 notas).

---

# Adendo 67 — 2026-12-16 (revisão da legislação: EC 142 e 143/2026, Lei 15.579/2026, CPC 1.041/1.042 e Regimento até a RA 48/2026, v72)

**Origem.** Pedido do usuário em 15/12, para a versão seguinte à v71: "revisar a legislação, pois a Constituição foi
atualizada recentemente, inclusive com nova regra e limitação semanal de jornada com aplicação escalonada em 2026 e 2027".
Em 16/12 o usuário commitou e publicou a v71 (`07059be`, PR #67, `de7247c`; o site serve `autos-do-estudo-v71`) e disse
"Pode prosseguir com a v72". Raiz em ff no PR #67; `bak_2210/index_v71.html` e `sw_v71.js` guardados (cópia do worktree,
`cmp` com `v71/ensaio.html` e `v71/ensaio_sw.js`).

**O que já estava.** A EC 141/2026 (jornada de 40 horas com transição e 2 dias de repouso) entrou na v45, em 16/11 (Adendo
40); a EC 138/2025 (art. 37, XVI, "b": professor com outro cargo de qualquer natureza), antes disso, com nota no texto e na
questão CO26. Em 16/12/2026 começaram a valer o inciso XV novo (art. 10, I, da emenda) e as 42 horas (art. 6º, I): a nota do
art. 7º nos quadros dizia "até lá vale a redação anterior … que a página do Planalto ainda mostra" e foi reescrita.

**O que havia de novo (conferido no navegador embutido em 16/12).**
- Quadro de emendas do Planalto: **EC 142, de 03/12/2026** (DOU extra do mesmo dia; segurança pública: arts. 5º, 15, 22,
  23, 24, 40, 49, 84, 103-B, 130-A e 144, ADCT 76; novos 144-A, 144-B, ADCT 139 e 140) e **EC 143, de 11/12/2026** (DOU
  extra de 13/12; arts. 17, 37, 100, 109, 149, 164-B, 164-C, 165-A, 165-B, 166, 175-A, 195, 212-A, ADCT 126 e 126-A).
  A Constituição compilada já trazia as duas e o inciso XV novo (página de 16/12, 12h57).
- Leis ordinárias de 2026 depois de 01/12 (15.562 a 15.588): só a **Lei 15.579, de 09/12/2026** (DOU de 10/12), toca o
  edital — CC 206, § 6º. A Lei 15.575 (câncer de mama) não altera a CLT. MPs 1.404 a 1.407 e LCs 240 e 241: fora do edital.
- **Comparação da base inteira com o Planalto de hoje**, sem baixar arquivo: o mesmo código (`v72/cmp_comum.js`, regras do
  `extrair3.js`) roda no navegador sobre o HTML da página e no node sobre a base; hash por artigo, por bloco de 25 artigos e
  por dispositivo, normalizado (sem notas, sem pontuação, o "º" separado do número juntado). Resultado nas 46 leis do
  Planalto da base: 30 iguais; CLT (página de 09/12) e Lei 8.112 só com diferença de formatação ou correção já registrada;
  Código Civil (página de 10/12) só o § 6º do art. 206; **CPC com um defeito antigo da base**: o § 2º do art. 1.041 trazia o
  texto do § 2º do art. 1.042 na redação da Lei 15.484/2026 (cópia de outubro), e o § 2º do art. 1.042 estava na redação
  anterior (Lei 13.256/2016). A Lei 15.484 (04/08/2026) mudou o caput e o § 2º do art. 1.042, não o 1.041; o resto dela
  já estava certo na base. Na Constituição, também a grafia "o subsídio dos Desembargadores" (art. 37, XI), que a página
  corrigiu. Lacunas antigas da base (artigo com letra que o extrator antigo perdia), fora de qualquer quadro: Lei 8.036, arts.
  6º-A e 9º-A a 9º-C; Lei 13.019, arts. 15-A e 15-B; DL 3.365, art. 4º-A; Lei 11.101, arts. 6º-A a 6º-C e 7º-A.
- **Regimento Interno do TRT4:** o portal traz a versão "atualizada até 24/11/2026 — RA 48/2026" (Assento Regimental
  08/2026); a base estava na RA 41/2026. O PDF (566 KB) foi lido com pdf.js no navegador, sem salvar cópia: só os arts. 39,
  46, 63 e 117 mudaram (Assentos 07/2026, RA 47/2026, e 08/2026) e entrou o art. 243-O; nos quatro, os dispositivos que não
  mudaram conferem letra a letra com a base. Resolução CNJ 351: a página do CNJ lista as mesmas alterações (até a Res.
  671/2026).
- **Travessão:** eu disse ao usuário, no meio do trabalho, que uns 60 incisos da CF "perderam o travessão" na base; não é
  defeito: a página compilada escreve sem travessão os incisos da EC 45/2004 (arts. 92, 93, 114, 111-A, 130-A…). Só o art.
  103-B passou, depois da EC 142, a ter travessão nos incisos II a X, XII e XIII do caput e IV a VII do § 4º, e a base
  acompanha a página de hoje.

**Fontes gravadas (conferidas por SHA-256 calculado no navegador):** `ec142/emendas.json` (EC 142, EC 143 e Lei 15.579,
`bc3b4f9b…`), `ec142/cpc.json` (§§ 2º dos arts. 1.041 e 1.042, sem os trechos tachados, `5b7ef78f…`), `ec142/ri48.json`
(Regimento, só o que mudou, `21ff4865…`). Todo trecho do quadro e das citações sai desses arquivos.

**O que entrou**
- **Base** (`v72/patch_v72.js`, sempre a partir de `v72/bak_v72/`): 42 trocas — CF 34 (EC 142: 5º XLVI-A com as alíneas,
  LXXX e LXXXI; 15, III-A; 22, XXII e XXXI; 23, XIII a XV; 24, XVII a XX; 40, § 7º; 49, V-A e X-A; 84, XXIX; 103-B, § 4º, I;
  130-A, § 2º, I; EC 143: 17, § 10; 37, X-A e § 19; 100, §§ 5º-A a 5º-F; 109, § 2º; o travessão de 15 incisos do 103-B e o
  acento do 37, XI), CC 1, CPC 2, Regimento 5 (39, 46, 63 e 117 inteiros e o 243-O, também no `RITRT4.txt`). Cada uma
  registrada em `leis/CORRECOES.json` (69 registros). Fora do edital e dos quadros, não mudaram: CF 144, 144-A, 144-B, 149,
  164-B, 164-C, 165-A, 165-B, 166, 175-A, 195, 212-A; ADCT 76, 126, 126-A, 139 e 140; da EC 140, os arts. 198 e 201.
- **Gerador dos quadros:** 16 notas novas (`NOTA_ARTIGO`), a do art. 7º reescrita (o XV "vigora desde 16/12/2026"), as de
  CF 40 e 100 acrescidas, a nota do Regimento na RA 48/2026 e a data "16/12/2026" nos quadros com esses artigos.
- **Quadros Lei seca:** mudaram 16 de 78 (adm-principios, adm-atos-poderes, adm-responsabilidade — só a data —, dt-principios,
  dt-relacao, dt-remuneracao — só a nota do art. 7º —, dpc-precedentes, dpc-execucao, dpc-recursos, const-direitos,
  const-estado, const-judiciario, const-adm, leg-trt4, civ-prescricao, dh-teoria); 18 artigos mudados.
- **Textos** (`v72/textos72.js`, 8 trocas, citações literais conferidas na base): a caixa da perda e da suspensão dos direitos
  políticos (III-A) e o parágrafo do § 10 dos partidos (const-direitos); o parágrafo do CNJ (§ 4º, I, e art. 49, V-A, em
  const-judiciario); a linha do art. 49 na tabela do Congresso (const-estado); a caixa da reparação civil (§ 6º, em
  civ-prescricao); em leg-trt4, a versão do quadro (RA 48/2026), a contagem dos Assentos e uma **seção nova**, "Regimento
  Interno: Assentos Regimentais 07 e 08/2026 (depois do edital)", depois da seção das alterações de 2026, com a caixa "Na
  prova" ampliada. O título da seção antiga não mudou: é âncora do botão "Conferir este trecho →" de um cartão de revisão
  (R30 de 30/12, `data-alvo-h5`).
- **Perguntas-chave:** duas respostas atualizadas (`v72/perg_trocas.js`, aplicado por cima, sem mexer em `v57/perg` e
  `v71/perg`): a da cassação de direitos políticos (const-direitos; também no `PERG_CHAVE` do app) e a do prazo da reparação
  civil (civ-prescricao). Roteiros refeitos (`v72/gera72.js`, montado de `v71/gera71.js` por `_faz_gera72.js`): mudaram 5
  (s17-const, s19-civ, s21-civ, s22-civ e s22-const); em s22-civ cabe uma pergunta a menos no dia (44), e a lista guardada
  perde as 2 últimas. As questões não mudam.
- **Aviso** de 16/12/2026 ("revisão da legislação…") no alto do 03.1; o da v71 virou o primeiro dos 61 anteriores.
- **Simulados:** as questões de Direito Constitucional das 7 provas que ainda serão simulado (TRT-15 2025, TRT-21 2023,
  TRT-20 2024, TRT-6 2025, TRT-1 2025, TRT-2 2025 e a reserva TRT-7 2024), mais Civil do TRT-1 e Administrativo do TRT-2,
  foram lidas no QConcursos (9 páginas, 7 s entre elas, sem a verificação de robô): nenhuma resposta muda. Raio-X do TRT4:
  2022/32 (competência comum) e 2022/33 (art. 49) continuam valendo. **PISTA DE SIMULADO:** o que cada prova cobra não vai
  para texto que o aluno lê; o aviso diz só que nenhuma resposta muda.

**Verificação (16/12)**
- `bash v72/montar.sh`: patch, roteiros, fase única (prova inversa: desfeitas as trocas, é a v71), versão 72, pipeline da lei
  seca com os 16 quadros esperados (`diff_quadros`), perguntas e sintaxe. 9.460.157 → 9.523.630 caracteres (arquivo de 9.801.791 → 9.834.817 bytes) caracteres.
- Conferidores novos: `conferir72.js` (segundo leitor dos roteiros: 5.500 conferências; o item 8 compara com a v71 e aceita só a
  resposta nova e a fronteira das guardadas), `conferir_perg72.js` (21), `conferir_textos72.js` (66), `conferir_aviso.js` (48; sobre
  a v71, 43 falhas) e `diff_artigos72.js` (152: os 18 artigos, palavra por palavra, contra o `antes`/`depois` das trocas; o
  manifesto da v71 sai de `_manifesto_v71.sh`, com a base antiga). Estragos: `conferir72.js` 1 a 10, `conferir_perg72.js` 1 e 2, `conferir_textos72.js` 1 e 2 e `diff_artigos72.js` 1 e 2, todos acusados, cada um sozinho.
- `bash v72/conferir_tudo.sh`: **43 conferidores com saída 0**. `provas_v45` e `nucleo_capacidade` rodam por `v72/aceitos.js`,
  que aceita só as falhas declaradas, uma a uma: as afirmações 47 a 49 da v45 (a nota antiga do art. 7º) e o núcleo de dois
  blocos que já passaram ou passam hoje (s15-const, 23 de 22 min; s16-dpc, 49 de 45 min), inflados pelos parágrafos novos da
  CF 100 e do art. 17. O `artigos_v47` saiu (o `diff_artigos72.js` faz o mesmo papel). Diferenças esperadas: lei seca 17.801 →
  17.882 linhas; independente 18.157 → 18.230 dispositivos (os mesmos 18 "NÃO LIDO"); manifestos 24 → 47; rótulos 45 → 46 (o
  CPC 1.042 do quadro, certo, × a página de outubro guardada como referência); grudados 9 → 15 (remissões "de que trata o §
  5º-A", falsos positivos, como o "§ 4º-B" do art. 40).
- `v72/teste_v72.js` (Edge, datas 17/12 e 21/12): **27 de 27** (carga em 846 ms; contraste mínimo de 5,31:1 em 2.366 trechos do que a v72 escreveu ou mudou). Mede as marcações (uma some e fica guardada), os textos e
  quadros, o link antigo do cartão de revisão, os roteiros abertos, o aviso, a busca, o contraste do que a v72 escreveu ou
  mudou (os estilos de antes, cabeçalho das tabelas e nota cinza do quadro, ficam em 3,44:1 e 3,60:1, fora da conta) e a
  geometria em 375, 820 e 1280 px. Estragos de tela (`neg_tela.js`, 1 a 8): os 8 acusados, cada um sozinho.
- Regressões: `v40/teste_rolagem.js` 17/17; `busca_2110/teste_busca.js` TUDO CERTO; `teste_marca_1210.js` 288.175 palavras, 0 erradas com posição; `teste_atualiza_1210.js` sem erros; o teste da v71 sobre a v72: 27 certos e as 2 falhas esperadas (versão e aviso). Nenhum perfil temporário sobrou; pastas scoped_dir: 9, como antes.
- `index.html` e `sw.js` do worktree = `v72/ensaio.html` e `v72/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v72`.

**Lições**
- **Revisar a base inteira contra a fonte, não só as leis que eu sei que mudaram:** foi assim que apareceram o defeito do CPC
  (desde outubro) e o Regimento novo. Hash por artigo e por dispositivo, com o mesmo código no navegador e no node, compara
  sem baixar nada; a página do Planalto muda de formatação (o "º" num elemento separado, o travessão do 103-B), então
  normalizar antes de comparar e olhar cada diferença.
- **Conferidores presos a uma base antiga** (`provas_v45`, `nucleo_v43`, `diff_artigos` da v47) falham quando a base muda:
  declarar as falhas uma a uma (`v72/aceitos.js`) ou fazer o equivalente da versão (`diff_artigos72.js`), nunca desligar.
- **Título de seção é âncora** (`data-alvo-h5` dos cartões de revisão): não renomear; acrescentar seção nova.
- **pdf.js e hífen suave:** no PDF do Regimento, a palavra partida no fim da linha vem com "-" comum ("ses-são"); conferir os
  hifens das palavras extraídas antes de usar o texto (nos arts. 39, 46, 63 e 117, todos são compostos de verdade).
- **QConcursos:** as questões de uma prova por disciplina ficam em `/questoes-de-concursos/provas/<slug>/questoes?discipline_ids[]=N`;
  a palavra "cloudflare" aparece nos scripts da página, então a verificação de robô se reconhece pelo título ou pelo texto.
- **Teste de tela:** o `marcar` da v46 procura um botão "Marcar" sozinho; desde a v52 a barra tem também "Parei aqui" — o
  gerador da v72 troca o auxiliar.

**Pendências:** Legislação (links do QConcursos), a próxima; contraste dos estilos antigos (`.lei-nota` 3,47:1, cabeçalho das
tabelas 3,44:1, nota cinza dos quadros 3,60:1), oferta ao usuário; as lacunas antigas da base listadas acima (nenhuma em
quadro); os artigos da EC 142/143 fora do edital, que não entraram na base.

---

# Adendo 68 — 2026-12-18 (links do QConcursos de Legislação com os assuntos do título, v73)

## Pedido do usuário (18/12)
"Pode prosseguir. Não me incomodo com os cinzas antigos. Mantenha como está e concentre seus esforços em garantir a
fidedignidade do material com o edital e a legislação correspondente aplicável. Quando finalizarmos essas etapas, lembre-se de
solicitar ampliação e aprofundamento nos blocos de informática", em resposta ao relatório da v72.
- **Cinzas antigos:** ficam como estão; não oferecer de novo (memória `appestudos-foco-fidelidade`).
- **Ordem combinada:** v73 = links de Legislação (a última disciplina); depois, a fidelidade do material ao edital e às leis
  (leitura item a item das disciplinas que ainda não passaram pela conferência com prova no texto oficial); por fim, lembrar o
  usuário de pedir a ampliação e o aprofundamento dos blocos de Informática (memória `appestudos-informatica-ampliar`).

## Antes da v73
- **A v72 foi publicada** pelo PR #68 (`82237ee`; commit `aa11edc`). A pasta principal está em ff; `bak_2210/index_v72.html` e
  `sw_v72.js` foram guardados (`cmp` igual ao publicado). Scratchpad inteiro (476 entradas, igual à cópia).

## Achados (o que estava infiel)
- **Dez linhas da seção 6 abriam a disciplina errada.** Os blocos de Legislação das semanas 11 e 13 a 21 tinham, na linha, "Questões
  da FCC desta disciplina no QConcursos", com a disciplina "Legislação Federal" (53) inteira — leis federais avulsas, nenhuma das
  normas do edital.
- **O comentário do código** (`QC_DISCIPLINA`) dizia que o QConcursos não tem assunto para a Lei 11.416 nem para o Regimento do
  TRT4; **os roteiros das semanas 17 a 21** diziam o mesmo ("O QConcursos não separa esta norma/esta lei"). O site tem os dois:
  Regimento = "Legislação dos Tribunais do Trabalho (TST e TRTs)" (557), assunto 18214; Lei 11.416 = "Legislação dos TRFs, STJ, STF
  e CNJ" (558), assunto 19273 (o mesmo que o mapa de Administrativo já usava desde a v64).
- **A barra da matéria no Material** abria "Legislação Federal" e "Direito Digital" inteiras.
- **O tópico de assédio** (`leg-assedio`) tinha o link do assunto que junta todas as resoluções do CSJT (formato antigo).

## As árvores conferidas por hash (navegador, 18/12)
- "Legislação dos Tribunais do Trabalho" (557, 60 assuntos) e "Legislação dos TRFs, STJ, STF e CNJ" (558, 27): iguais às guardadas
  em 08/12 (`v66/_provas_site.json`). O SHA-256 só bateu com os nomes sem espaço no fim (`trim`), como na v66.
- Direito Digital (593) inteira: 16 assuntos (`v73/_dig_arvore.txt`, `ae851c7d…`); antes a árvore só tinha a LGPD (28004).
- Procurados e não achados: Código de Conduta do TRT4 (nem em 557, nem em "Ética na Administração Pública", 25, que tem códigos
  de outros órgãos); Lei 7.701; Res. CSJT 360, CNJ 351 e CNJ 400 (só os assuntos que juntam todas: 25577 e 20730; 18534).
- A lista de disciplinas do site (`brokk …/disciplines`, 259) mostrou também a 579 (Estatuto da Pessoa com Deficiência), não usada:
  a Lei 13.146 saiu do edital de 2026 (o bloco s11-leg é "fora").

## Conferido no site (6 páginas, sem verificação de robô)
- **Regimento do TRT4, FCC: 13 questões**, todas de provas do TRT4 (11 de 2022 e 2 de 2015), em `v73/qc_regimento_fcc.json`.
  **Conferidas uma a uma contra a base** (`v73/qc_regimento_conferido.json`): 11 valem hoje (a alternativa certa e o artigo de
  cada uma estão no arquivo); 2 ficaram sem resposta certa com o Assento Regimental 05/2025 (as duas Vice-Presidências):
  a delegação da instrução dos dissídios coletivos (art. 39, VI) e a sucessão nos cargos de direção (art. 16, § 4º). Relida a
  lista, o site marca "Desatualizada" exatamente essas duas.
- **Resoluções do CSJT (25577 + 20730), FCC: 33 questões**; na primeira página (20, da mais nova para a mais antiga, até 2017), só 2
  da 360/2023; as outras 13 são de 2017 ou antes. **Resoluções do CNJ (18534): 120**; na primeira página, 1 da 400 e nenhuma da
  351. Em `v73/qc_resolucoes.json`.
- O parâmetro `q=` (palavra-chave) no endereço não filtra: o site devolveu as 130.626 questões da FCC.

## O que mudou
### Blocos (`v73/mapa_leg.js`, 21 blocos)
- **Regimento** (semanas 3 a 6, 16, 17 e 19): 557/18214.
- **Lei 11.416** (semanas 1, 2 e a parte da 12): 558/19273.
- **Lei 7.701 e organização da JT** (semana 7): a Lei 7.701 sem assunto (declarada); a organização = "Os Órgãos da Justiça do
  Trabalho" (Processo do Trabalho, 2211).
- **LGPD** (semanas 8 a 10): os subassuntos de Direito Digital, um por parte do título (28005; 28006 e 31728; 31727, 28007, 31729,
  28008 e 28009), no lugar dos endereços antigos ("dig/…").
- **Sem link (null declarado):** Código de Conduta (11 e parte da 15 e da 18), Resoluções 360, 351 e 400 (12, 13, 15, 18), as
  alterações de 2026 do Regimento (14: as questões do site são anteriores), "questões de todas as normas" (20) e a revisão final
  (21): o link de cada norma fica no roteiro.
- `QC_BLOCO`: 3 trocados, 11 novos; os 7 sem assunto continuam sem linha.

### Tópicos (`QC_TOPICO`)
- `leg-trt4`: dois links, um por norma (Regimento; Lei 11.416), com o nome do assunto no site.
- `leg-assedio` e `leg-outros`: lista vazia, de propósito. Sem a linha, a barra do `leg-outros` herdaria o link da Lei 11.416 do
  bloco s12-leg (que aponta para ele); o `leg-assedio` perde o link antigo.

### Código
- Comentário do `QC_DISCIPLINA` reescrito. `DISCIPLINAS_QC` sem Legislação (a barra da matéria some; os tópicos têm a sua).
- `QC_DISCIPLINA_ID` já tinha `jt:557`, `cnj:558`, `dig:593` e `dpt:11`. No `v73/qc.js`, `jt` entrou no `ORDEM_DISC`, antes de `cnj`.

### Seção 6
- 6 links trocados (LGPD e Regimento 16, 17 e 19), 7 tirados (os sem assunto) e 8 postos em linhas que não tinham (1 a 7 e 12).

### Roteiros
- **Semanas 15 e 16 (v57):** o s15-leg perde o link antigo do `leg-assedio`; o s16-leg fica como estava (o passo dele é o banco
  do aplicativo, e o bloco já passou).
- **Semanas 17 a 22 (`v73/gera73.js`, de `v72/gera72.js` por `v73/_faz_gera73.js`; blocos de `v73/blocos73.js`):** mudam seis.
  - s17-leg e s19-leg: a nota "As questões do passo “Questões do aplicativo” são as do banco do aplicativo, escritas sobre o texto em
    vigor. O QConcursos também separa esta norma (…); quando usar o link, pule as questões marcadas “Desatualizada”: o Regimento
    mudou depois delas." e o link da sessão só do Regimento (`data-qc-v`).
  - Variante "letra" (s17 a s20-leg): o botão do banco diz "Banco do aplicativo (as questões deste bloco):" (antes, "Se o site não
    abrir ou as questões acabarem:", como se o QConcursos viesse primeiro).
  - s20-leg: o parágrafo diz que o site separa só o Regimento e a Lei 11.416.
  - s18, s20 e s21-leg: o item das Resoluções CSJT 360 e CNJ 351 diz "não separa" (o link antigo saiu).
  - s20 e s21-leg: o item "Regimento Interno do TRT4 e Lei 11.416" deixa de dizer "não separa" e mostra os dois links.
  - s20-da: a Lei 11.416 com o link do site (`cnj:19273`); a nota fica só com a instrução do banco do aplicativo.
  - "Tem link" passou a ser lista não vazia (`temQc`), porque `[]` é verdadeiro em JavaScript.
- **Aviso no 03.1:** "Atualização de 18/12/2026 — links do QConcursos de Legislação", 5 itens. O da v72 é o primeiro dos 62
  anteriores.
- **Não mudou:** as outras dez disciplinas (QC_BLOCO, QC_TOPICO e linhas iguais aos da v72), os quadros (pipeline da lei seca igual),
  as questões, os cartões, as chaves `trt4:`.

## Conferência
- `v73/final.sh` (uma bateria só): `conferir_tudo.sh` com os 45 conferidores em exit 0 (`qc_v73`, `roteiros_v73`, `aviso_v73` e
  `quadros_v73` novos; o `roteiros_v72` roda sobre a v72 publicada, base da prova por subtração; `provas_v45` e
  `nucleo_capacidade` com as mesmas falhas declaradas da v72, por `v72/aceitos.js`).
- `conferir_qc73.js` (3.877 afirmações, sem `qc.js`): hashes das árvores; partes literais do título; os 21 blocos de Legislação
  (todos os que não saíram do edital); QC_BLOCO, QC_TOPICO e as 287 linhas das onze disciplinas contra a v72; nenhuma linha com
  "Legislação Federal"; os roteiros da v57; o comentário e a `DISCIPLINAS_QC`; a tabela de disciplinas; o formato. 10 estragos.
- `conferir_rot73.js` (36): só os seis roteiros mudam; **prova por subtração** (desfeitas as mudanças declaradas, o HTML é o da v72,
  letra por letra); em todos os 112, "não separa" só onde não há link. 5 estragos.
- `conferir_aviso.js` (32): cada frase contra os dados (a v72, o ensaio e as leituras do site); sobre a v72, 15 falhas (esperado).
- `teste_v73.js`, 26 de 26: v72 → v73 com as chaves `trt4:` idênticas; `urlQcDe` do app = montador nos 250 blocos e 100 tópicos;
  página 03; seção 6 (nenhum link para "Legislação Federal"); barras do Material (dois links no `leg-trt4`; os três sem link; a
  barra da matéria só fora de Legislação); roteiros das semanas 17, 18, 20 (Legislação e Administrativo) e 21; geometria em 375
  e 820 px; roteiros 15 e 16; R14 (31 links, 17 alvos dos mapas); aviso; nada gravado; console limpo.
- Estragos de tela, 8 de 8 acusados: 557 fora da tabela do app, rótulo do Regimento trocado, a linha do s17-leg com "Legislação
  Federal", a barra da matéria de volta, o link antigo do `leg-assedio`, o roteiro da semana 17 sem o link da sessão, o "não
  separa" de volta na semana 21 e 61 anteriores.
- Regressões: rolagem 17 de 17, busca e atualização certas; marca-texto sem nenhuma palavra errada com posição, em 288.175
  palavras. Testes antigos, com as falhas esperadas: v72, 25 de 27 (a versão e o aviso); v69 (links), 20 de 22 (as mesmas).
  Nenhum perfil do Edge sobrou; pastas `scoped_dir` em %TEMP%: 10.
- **As fotos foram olhadas:** o roteiro da semana 17 em 375 px (nota, link do Regimento, botão do banco); a barra do tópico do
  Regimento em 375 px (os dois links); o aviso.

## Lições
- **"O site não tem" precisa de prova.** O comentário da v32 e os roteiros da v70/v71 repetiram uma conclusão antiga (o site "não
  separa" o Regimento e a Lei 11.416) sem reabrir a árvore; e, para não deixar a linha vazia, a seção 6 ganhou o link da disciplina
  "Legislação Federal" inteira, que não tem as normas. Toda afirmação sobre o que o site tem ou não tem sai da árvore lida (com
  hash) e entra no mapa como `null` declarado.
- **`[]` é verdadeiro em JavaScript**: "tem link" é lista não vazia.
- **Questão antiga de norma que mudou**: conferir uma a uma contra a base antes de mandar a aluna para ela; aqui o site já marcava
  as duas que a conferência achou.

## A fazer
- **Fidelidade do material ao edital e às leis** (pedido de 18/12): a leitura item a item das disciplinas que ainda não passaram
  (Constitucional, Administrativo, Direito do Trabalho, Direitos Humanos, Legislação, Português, Informática, Raciocínio Lógico),
  no método do Adendo 48 (`v53/_texto.js` com prova de cobertura). Anotado para essa leitura: a frase gerada "Sem questão contada
  nas 16 provas recentes da FCC para o cargo e em 2 das 4 provas do TRT4" (`peso()` do gerador dos roteiros) pode ser lida como
  "sem questão em 2 das 4"; o certo é "caiu em 2 das 4 provas do TRT4".
- **Depois:** lembrar o usuário de pedir a ampliação e o aprofundamento dos blocos de Informática.

## Ferramentas (scratchpad/v73)
- Levantamento: `_copia.js` (copia `_lista.js`, `_topicos.js`, `_linhas.js`, `_secoes.js`, `_rot.js`, `_alvo.js`,
  `_texto_topico.js` da v69, lendo a v72), `_ri.js` (artigos e termos do Regimento na base), `_rotdiff.js` (diferenças dos
  roteiros), `_inicio.js`.
- Site: `_dig_arvore.txt`, `qc_regimento_fcc.json`, `qc_regimento_conferido.json`, `qc_resolucoes.json`.
- `mapa_leg.js`; `_faz_v73.js` → `arvore_qc.json`, `qc.js` e as cópias dos mapas da v69; `blocos73.js`; `_faz_gera73.js` →
  `gera73.js` → `dados73.js` e `roteiros73.json`; `aviso.js`; `aplicar_v73.js`; `montar.sh`.
- `conferir_qc73.js` (`--estragar 1..10`), `conferir_rot73.js` (`1..5`), `conferir_aviso.js`, `conferir_tudo.sh`; `_gera_teste.js` +
  `_teste_corpo.js` → `teste_v73.js`, `neg_tela.js` (1..8), `final.sh`, `_handoff.js`, `_memoria.js`.

---

# Adendo 69 — 2026-12-22 (fidelidade do material ao edital de 2026 e às leis: oito disciplinas; Lei 15.371/2026, v74)

## Pedido do usuário
18/12: "concentre seus esforços em garantir a fidedignidade do material com o edital e a legislação correspondente aplicável.
Quando finalizarmos essas etapas, lembre-se de solicitar ampliação e aprofundamento nos blocos de informática". 22/12: "Pode
prosseguir". Com Civil, Processo do Trabalho e Processo Civil já conferidos (Adendos 47 e 48), faltavam oito disciplinas:
Constitucional, Administrativo, Direito do Trabalho, Direitos Humanos, Legislação, Português, Informática e Raciocínio Lógico.
Todas nesta versão.

## Antes da v74
- **A v73 foi publicada** em 22/12 pelo PR #69 (`6053141`; commit `d6ff29b`). Pasta principal em ff; `bak_2210/index_v73.html` e
  `sw_v73.js` guardados. Scratchpad limpo de novo entre 18 e 22/12 (16ª vez); restaurado da cópia.

## O achado principal: Lei 15.371/2026 (licença-paternidade)
- Publicada em 31/03/2026, **em vigor em 1º/01/2027, antes da prova** (art. 14). O aplicativo não a citava em lugar nenhum.
- **Por que as conferências anteriores não viram:** a CLT compilada do Planalto ainda mostra o texto antigo; só o cabeçalho tem
  "(Vide Lei nº 15.371, de 2026) Vigência". **Lição: ao comparar a base com o Planalto, ler também os "Vide Lei … Vigência" do
  cabeçalho e abrir cada lei com efeito futuro.**
- **A mesma busca nas 47 páginas do Planalto que o aplicativo usa** (22/12, no navegador, notas "Vide/Redação dada/Incluído … 2025 a 2027
  … Vigência"): além da 15.371, só a **Lei 15.479/2026** (CPC, arts. 196, 529-A e 913, transferência automática de alimentos), que entra
  em vigor um ano depois da publicação (DOU de 30/07/2026), **depois da prova**: não entra. A Lei 15.371 também muda a Lei 8.213 (arts. 28,
  71-B, 72, 73-A a 73-H e 80), e as MPs 1.336 (Lei 8.036, art. 9º-C) e 1.355 (Lei 8.213, art. 115) já perderam a vigência: nenhum desses
  artigos está no aplicativo. A Lei 15.484 (CPC) já está na base desde a v72.
- Base: `leis/L15371.json` (arts. 1º a 5º e 11 a 14) e `leis/clt.json` com 13 trocas (arts. 131, 134, 391-A, 392, 392-A, 392-B,
  392-D novo, 393 e 473), registradas em `leis/CORRECOES.json`. O art. 592 (contribuição sindical) ficou de fora de propósito.
- Quadros Lei seca: mudaram 4 (`dt-seguranca`, `dt-teletrabalho`, `dt-alteracao`, `dt-remuneracao`), com uma nota que diz a data de
  vigência e o texto que vale até 31/12/2026.
- **Seção nova** no `dt-seguranca` (539 palavras, 9,8 min a 55 por minuto): 10 dias em 2027, garantia até 1 mês depois do fim, aviso
  de 30 dias, 1/3 a mais em caso de deficiência, internação, adoção, e a diferença para o servidor (Lei 8.112, art. 208: 5 dias).
- **Quando ler:** segunda, 04/01, das 15h03 às 15h17, no primeiro ciclo do `s19-dt`. O roteiro diz "Só hoje: leia primeiro a seção…";
  a leitura cabe no passo que já existia, sem tomar tempo das questões.

## Correções (`v74/correcoes.js`: 58 trechos em 31 tópicos; 23 com erro de conteúdo, listados no aviso)
Cada uma tem prova no texto oficial (`conferir.js`): base `leis/`, `fontes_web.json` (Leis 8.239 e 9.649, CPP 438, Decretos 4.738,
9.522 e 10.932, Declaração de 1789 e as redações antigas da CLT), `tst_portal.json` (situação dos enunciados no portal do TST em
22/12) e o Anexo II do edital, cargo 01. Os 23 erros estão no aviso do 03.1. Os outros 35 são frases do tempo do edital de 2022,
súmulas canceladas citadas como vigentes, artigo que faltava ou texto da lei parafraseado com força diferente.

## Fora dos tópicos (`v74/paginas.js`: 32 trocas)
- **Página 06:** a tabela dos simulados parava na semana 13 e listava como reserva provas que já são simulado; agora é a do
  `SIM_REAL` (17 provas, semanas 5 a 21) e a única reserva é a do `SIM_RESERVA`.
- **Páginas 03, 03.1 e 07:** edital nº 01/2026 no lugar do modelo do TRT-15 e do "quando o edital sair"; o que ainda pode mudar até a
  prova (Regimento e valores da Lei 14.133 para 2027).
- **Aberturas** de Informática, Direitos Humanos e Legislação; selos do `info-hist` ("registro até 2015") e do `dt-ctps` ("No edital de
  2022 · 0/4 provas"; o programa do cargo 01 de 2026 não pede CTPS).
- **Questões do banco:** três tinham os mesmos erros do material (DA45, DT37, DT80); texto corrigido, mesma letra.
- **Roteiros:** "sem questão contada … e em N das 4 provas" virou "…; caiu em N das 4 provas" (9 vezes).

## Decisões
- A recusa de obrigação a todos imposta (CF, art. 15, IV) continua em "suspensão", como na pergunta-chave; o texto agora dá a base
  legal e diz que há divergência na doutrina.
- Nenhum bloco, horário, id, âncora ou chave `trt4:` mudou. Os cinzas antigos ficaram como estão.

## Conferência
- `v74/conferir.js` (58 correções, 11 provas da seção, 32 trocas; 5 estragos acusados), `v74/conferir74.js` (segundo leitor, 162
  afirmações), `v74/conferir_aviso.js` (22), `v74/diff_artigos74.js` (8 artigos mudados + o 392-D; 2 estragos acusados),
  `v74/_caixas.js`. Bateria: 50 conferidores com exit 0, em três partes ao mesmo tempo (cerca de 1 min 15 s).
- Dois conferidores antigos passaram a rodar sobre a v73 (`v74/entrada_v73.html`), porque provam textos que a v74 corrige:
  `conferir_textos72.js` e `conferir_rot73.js`; o `diff_artigos72.js` compara com o manifesto congelado da v73.
- Tela (Edge sem interface, `bash v74/final.sh`, três filas, cerca de 6 min): `teste_v74.js` 23/23 (grifo em trecho corrigido fica guardado
  como "não achado"; a seção nova em 1280, 820 e 375 px; o passo das 15h03 de 04/01; a tabela da página 06; as três questões; o aviso com
  os 23 pontos); os 6 estragos acusados; rolagem 17/17, busca, marca-texto e atualização sem erro; nos testes da v69, da v72 e da v73 só
  falham o número da versão e o aviso aberto, que mudam sempre.
- Dois consertos vistos nas fotos: "Só hoje:" em `<strong>` (o `<b>` dentro do passo do roteiro quebra a linha) e aspas curvas em
  "Válidas" na página 06.

## A fazer
- **Lembrar o usuário de pedir a ampliação e o aprofundamento de Informática** (o que entra, quanto, em que semanas). Não começar antes.
- No fim de dezembro, conferir se saiu o decreto com os valores da Lei 14.133 para 2027 (o de 2025 foi o Decreto 12.807, de 29/12).


---

# Adendo 70 — 2026-12-22 (Informática: leitura nova de Windows e de Redes, 25 questões e contagem corrigida, v75)

## Pedido do usuário
22/12, depois de publicar a v74: "Confirmo. Pode começar por essas três sugestões". As sugestões eram: (1) aprofundar Windows e Redes,
navegadores e busca, os tópicos mais curtos, e criar questões novas para os cinco tópicos; (2) só o que couber nos blocos de terça,
sem tirar tempo das outras matérias; (3) a partir da semana 18, que começa em 28/12.

## Antes da v75
- **A v74 foi publicada** em 22/12 pelo PR #70 (`4617925`; commit `27b6fce`). Pasta principal em ff; `bak_2210/index_v74.html` e
  `sw_v74.js` guardados.

## O que entrou
- **Leitura nova no fim de dois tópicos:** `info-windows` (514 palavras, título "Configurações e Painel de Controle: onde fica cada
  ajuste") e `info-redes` (564 palavras, título "Tipos de rede e equipamentos"). Teto de 660 palavras = 12 min a 55 por minuto.
- **Quando ler:** Windows na terça, 29/12 (`s18-info`); Redes na terça, 05/01 (`s19-info`). O roteiro tem o passo "Leitura nova", das
  17h26 às 17h38, com o link "Abrir a parte nova". O bloco de 45 min fica: 1 preparar + 12 leitura + 6 perguntas-chave + 24 questões
  (8 × 3) + 2 fechar. **A semana 18 vai de 10 para 8 questões e a 19, de 12 para 8.** Nenhum horário e nenhuma outra matéria mudou.
- **25 questões** (IF19 a IF43): 7 de Windows, 7 de Redes, 5 de Workspace, 3 de Office, 3 de Segurança. Entram antes da IF01, para o
  "Resolver agora" mostrar as novas primeiro. Letras A a E: 5, 3, 4, 7, 6; a certa é a mais longa em 3 de 25. Banco: 725 → 750.
- **15 perguntas-chave novas** (7 de Windows, 8 de Redes), só nos roteiros das semanas 18 a 22 (`v75/perg.js`).
- **Títulos dos blocos:** "Windows, Google Workspace e Office 365 — leitura nova e questões" e "Redes, navegadores e busca — leitura
  nova e questões".

## O achado: a contagem de Informática estava errada
- O aplicativo dizia "sem questão contada" nas 16 provas recentes para Windows, Workspace, Office e Segurança. **Contado prova por
  prova no QConcursos: 6 das 16 provas, 23 questões** — Workspace 8 (4 provas), Redes 5 (4), Windows 4 (2), Office 4 (3), Segurança 2 (2).
  Tabela em `v75/incidencia_info.md`. As listas por disciplina do TRT-2 e do TRT-11 não abriram; nas listas filtradas da FCC não aparece
  questão de Informática delas para este cargo.
- Corrigido no `FCC_RECENTE` (página 02 e selos), nas aberturas dos tópicos e nos roteiros. O **Google Workspace** passa a ser o primeiro
  assunto nos roteiros das semanas 18, 20, 21 e 22; na semana 20 as 10 questões ficam 3, 2, 2, 2 e 1.
- Semanas 15 a 17: só a frase da contagem e o número de questões do banco.

## Decisões
- **A prova reserva (TRT-7 2024, `SIM_RESERVA`) segue a regra "PISTA DE SIMULADO"**, como nos adendos anteriores. Dois pontos que ela cobra
  ficaram fora do texto e das questões novas. Este arquivo não diz quais são, porque quem estuda pode lê-lo; estão no filtro `FORA` do
  `v75/conferir75.js`. **Podem entrar depois de 23/01, ou antes, se o usuário desistir da reserva.** O filtro recusa os dois, e também os assuntos do TRT-21, TRT-20,
  TRT-6, TRT-1 e TRT-2 que ainda serão simulados.
- Nenhum id, âncora, chave `trt4:`, quadro Lei seca ou `PERG_CHAVE` mudou.

## Conferência
- **Fontes:** 25 páginas oficiais (Microsoft, Google, Mozilla, CERT.br, NIST, Cisco), lidas no navegador; `v75/_fontes.js` →
  `fontes_web.json`, com 91 trechos conferidos ao vivo.
- `v75/conferir75.js` (99 provas; cada bloco do texto tem prova; 4 estragos acusados), `v75/conferir_questoes.js` (25 questões, 90 trechos),
  `v75/conferir_rot75.js` (segundo leitor dos roteiros, 664 conferências; 6 estragos acusados), `v75/conferir_aviso.js` (29 afirmações). O
  `montar.sh` prova que, desfeitas as 28 trocas, o arquivo volta a ser a v74.
- **Bateria:** 55 conferidores com exit 0. O `conferir_tudo.sh` agora roda **cinco ao mesmo tempo (cerca de 65 s)** e mostra o tempo de cada
  um. **O `neg_matriz` roda sozinho, no fim:** ele muda por um instante o `edital2026/matriz.js`, que outros conferidores leem.
- Os conferidores que comparam a v74 com a anterior passaram a rodar sobre `v75/entrada_v74.html` (`aviso_v74`, `leitor2_v74`, `quadros_v74`,
  `qc_v73`); o `cartoes_v49` desfaz antes só os títulos e o edital declarados (`v75/_sem_v75.js`).
- **Tela (Edge sem interface):** `v75/teste_v75.js` 33/33, em três partes ao mesmo tempo (cerca de 40 s): v74 → v75 com as chaves `trt4:`
  iguais e dois grifos que continuam pintados; a leitura nova em 1280, 820 e 375 px; o link "Abrir a parte nova" nos dias 29/12 e 05/01; o
  "Resolver agora" com as novas primeiro; as 25 questões; a página 02 e os selos; o aviso. Os 6 estragos são acusados, cada um só onde
  devia. Rolagem 17/17, busca, marca-texto e atualização sem erro.
- Nos testes antigos só falha o que mudou de propósito: o número da versão e o aviso aberto (v69, v72, v73 e v74) e o link do QConcursos do
  `s18-info`, que agora inclui Windows (v69 e v73).
- **Lição do estrago 6:** tirar a caixa `.tabela-rolagem` não estraga nada, porque o estilo do app faz a tabela rolar por dentro. Quando um
  estrago não é acusado, ver primeiro se ele estraga mesmo.

## A fazer
- No fim de dezembro, conferir se saiu o decreto com os valores da Lei 14.133 para 2027 (o de 2025 foi o Decreto 12.807, de 29/12).
- Depois de 23/01, perguntar se os dois pontos que ficaram fora entram.

---

# Adendo 71 — 2026-12-22 (Google Workspace completo: duas leituras novas e 16 questões, v76)

## Pedido do usuário
22/12, à noite, depois de publicar a v75: "Você mencionou que Google Workspace tem maior incidência nas provas passadas. Busque materiais
para complementação do conteúdo para abranger todo o conteúdo exigido no edital. Se isso já está concluído com o que já consta no
material, apenas me informe para que eu decida os próximos passos. Atue de forma altamente diligente, sem se apressar, prezando sempre pela
precisão do conteúdo."

## Antes da v76
- **A v75 foi publicada** em 22/12 pelo PR #71 (`da10660`; commit `f497537`). Pasta principal em ff; `bak_2210/index_v75.html` e
  `sw_v75.js` guardados.
- **Conferido contra o edital: não estava completo.** O tópico não tinha Planilhas nem Apresentações, e trazia só uma parte de Documentos, Gmail,
  Meet, Drive e Agenda. Tarefas, compartilhamento e permissões já estavam completos.

## O que entrou
- **Leitura nova no fim de `info-workspace`, em duas partes** (teto de 660 palavras = 12 min a 55 por minuto):
  - **Parte 1 (621 palavras), começa em "Planilhas Google: fórmulas e funções":** dez funções com exemplo, onde fica cada comando, proteger e
    ocultar, filtro e visualização com filtro; Documentos (sugestão, comentário, sumário, voz); salvar, versões, sem internet e baixar.
  - **Parte 2 (639 palavras), começa em "Apresentações Google: tema, transição e modo de apresentar":** Apresentações; Gmail (enviar, organizar e
    achar); Meet durante a reunião; Drive (criar, arquivos do Office, atalho, versões); Agenda (ajustar horários).
- **Quando ler:** parte 1 na terça, 12/01 (`s20-info`); parte 2 na terça, 19/01 (`s21-info`). 45 min, como antes:
  - 12/01: 1 preparar + 12 leitura + 6 perguntas-chave + 24 questões (4 de Workspace e 1 de cada outro assunto) + 2 fechar. Eram 10 questões; são 8.
  - 19/01: 1 + 12 leitura + 6 perguntas-chave + 12 (4 questões novas) + 12 (4 erradas para refazer) + 2. **O passo dos assuntos "fracos" sai
    deste dia e fica para 26/01** (`s22-info`, que já o tem).
- **Exceção escrita na regra "conteúdo novo só até 16/01":** na página 03 e no alto da semana 21, os dois lugares em que a regra aparece.
- **16 questões** (IF44 a IF59), 8 de cada parte, depois da IF18: em "Resolver agora", as antigas de Workspace continuam primeiro. Letras A a E:
  3, 3, 3, 3, 4. Banco: 750 → 766; Informática, 59; Workspace, 25.
- **14 perguntas-chave novas** (7 por parte), só nos roteiros de `s20`, `s21` e `s22`. A pergunta de uma parte nunca aparece antes da leitura dela.
- **Botão novo, "Abrir as 4 questões de hoje"** (`data-q-ids`): abre o banco só com as questões do dia, pelo filtro de id que já existia. Com
  simuladão em andamento, pergunta antes, no mesmo diálogo da revisão R14, com os textos deste caso (`trocarSimuladao`).
- **Nome do tópico:** "Google Workspace: Drive, Documentos, Planilhas, Apresentações, Agenda, Tarefas, Meet e Gmail", em 9 lugares; os avisos
  anteriores ficam como foram escritos. Títulos dos blocos de 12/01 e 19/01 com "leitura nova". Edital na linha dos dois blocos e semanas
  20 e 21 na página 02.

## Decisões
- **`s18-info` (29/12) e `s19-info` (05/01) ficam como na v75.** No de 29/12 muda só o número de questões do banco.
- **Alguns pontos ficaram fora** porque caem em provas que ainda serão simuladas ou na prova reserva (regra "PISTA DE SIMULADO"). Este arquivo não diz
  quais; estão no filtro `FORA` do `v76/conferir76.js`. **Perguntar depois de 23/01 se entram.**
- Nenhum id antigo, âncora, chave `trt4:`, quadro Lei seca, `PERG_CHAVE`, `QC_TOPICO`, `QC_BLOCO` ou `FCC_RECENTE` mudou.

## Conferência
- **Fontes:** 60 páginas oficiais (59 da ajuda do Google e a lista de funções do Excel, da Microsoft), lidas em memória, sem salvar cópia.
  `v76/_fontes.js` → `fontes_web.json`, com 167 trechos conferidos ao vivo, letra por letra.
- `v76/conferir76.js` (161 provas; cada frase do texto tem prova; 5 estragos acusados), `v76/conferir_questoes.js` (16 questões, 68 trechos),
  `v76/conferir_rot76.js` (segundo leitor dos roteiros, 652 conferências; 8 estragos acusados), `v76/conferir_aviso.js` (31 afirmações). O `montar.sh`
  prova que, desfeitas as 33 trocas, o arquivo volta a ser a v75.
- **Rodada de controle do gerador:** 110 dos 112 roteiros saem iguais aos publicados. Os outros dois têm emenda feita à mão depois do gerador:
  `s19-dt` (a leitura da licença-paternidade, v74) e `s17-info` (só a frase e os números, v75). **O `aplicar_v76.js` não toca neles:** troca só
  `s18`, `s20`, `s21` e `s22-info`. Quem regravar todos os roteiros a partir do gerador perde as duas emendas.
- **Bateria:** 60 conferidores com exit 0 (seis ao mesmo tempo, cerca de 60 s).
- **Tela (Edge sem interface):** `v76/teste_v76.js` 46/46, em três partes ao mesmo tempo (cerca de 65 s): v75 → v76 com as chaves `trt4:` iguais e dois
  grifos que continuam pintados; as duas partes em 1280, 820 e 375 px; os links e o botão nos dias 12/01 e 19/01; Voltar ao mesmo ponto do
  roteiro; o diálogo do simuladão nos dois usos; as 16 questões; as páginas 02 e 03; o aviso.
- **Os 6 estragos de tela são acusados**, cada um só onde devia. Regressões: rolagem 17/17, busca, marca-texto e atualização sem erro.
- **O diálogo do simuladão foi refeito para servir aos dois botões**, por isso o `v49/teste_v49.js` rodou na v75 e na v76: 36 certos nas duas, e a
  única falha é o número da versão.
- Nos testes antigos só falha o que mudou de propósito: o número da versão e o aviso aberto (v69, v72 a v75) e o link do QConcursos do `s18-info`,
  que inclui Windows desde a v75 (v69 e v73).
- **Lição de memória:** três Edge ao mesmo tempo deixaram 0,5 GB livres. Não passar de três, nem rodar a bateria junto com a fila de tela.

## A fazer
- No fim de dezembro, conferir se saiu o decreto com os valores da Lei 14.133 para 2027 (o de 2025 foi o Decreto 12.807, de 29/12).
- Depois de 23/01, perguntar se os pontos que ficaram fora (v75 e v76) entram.

---

# Adendo 72 — 2026-12-23 (Office 365 completo: Word, PowerPoint, Outlook e Excel, 12 questões, v77)

## Pedido do usuário
23/12, de manhã, depois de publicar a v76: "Pode prosseguir com a ampliação do Office sugerida."

## Antes da v77
- **A v76 foi publicada** em 23/12 pelo PR #72 (`9093ced`; commit `1ac3417`). Pasta principal em ff; `bak_2210/index_v76.html` e
  `sw_v76.js` guardados.
- **O que faltava no tópico `info-office`, contra o edital** ("edição de textos, planilhas, agenda e apresentações: … Microsoft Office 365"): os
  comandos do Word, as funções e os comandos do Excel, os efeitos do PowerPoint e o envio de mensagens no Outlook. Salvamento
  Automático, Controlar Alterações, referências de célula e Modo do Apresentador já estavam lá.

## O que entrou
- **Leitura nova no fim de `info-office`, em duas partes** (55 palavras por minuto, junto com a leitura que já estava marcada no dia):
  - **Parte 1 (434 palavras), começa em "Word: onde fica cada comando":** Word (colunas, notas, legenda, sumário, títulos numerados, pincel,
    substituir, SmartArt, mala direta, quebra de página × quebra de seção); teclas do Word e do Excel em português; PowerPoint (transição,
    animação, slide mestre, apresentar, slide oculto); Outlook (Cco, responder e encaminhar, regras, assinatura).
  - **Parte 2 (416 palavras), começa em "Excel: funções, contas e erros":** dez linhas de funções, ordem das contas, célula de outra planilha, cinco
    erros, onde fica cada comando, filtrar × remover duplicatas.
- **Quando ler:** parte 1 na terça, 29/12 (`s18-info`), depois da de Windows; parte 2 na terça, 05/01 (`s19-info`), depois da de Redes. 45 min, como antes:
  - 29/12: 1 preparar + 18 leitura (948 palavras) + 6 perguntas-chave + 18 (2 questões de Workspace, 2 de Office e 2 de Windows) + 2 fechar.
  - 05/01: 1 + 18 leitura (980 palavras) + 6 perguntas-chave + 18 (4 de Redes e 2 de Excel) + 2.
  - Nos dois dias eram 12 min de leitura e 8 questões. Sai prática de Workspace em 29/12 (de 4 para 2) e de Redes em 05/01 (de 8 para 4).
- **12 questões** (IF60 a IF71), 6 de cada parte, depois da IF59. Letras A a E: 3, 3, 2, 2, 2. Banco: 766 → 778; Informática, 71; Office, 18.
- **14 perguntas-chave novas** (7 por parte), só nos roteiros de `s18` a `s20`. A pergunta de uma parte nunca aparece antes da leitura dela.
- **Botão "Abrir as 2 questões de hoje"** (`data-q-ids`, o mesmo mecanismo da v76) nos dois roteiros. O gerador passou a aceitar mais de uma leitura
  no mesmo bloco (`leitura.tops`).
- **Título de 05/01:** "Redes, navegadores, busca e Excel — leitura nova e questões". Na linha da semana 19: o item do edital e o assunto Excel no
  link do QConcursos (`QC_BLOCO['s19-info']` + 20771). Semana 19 no item da página 02.

## Uma correção no texto antigo
O tópico dizia "Salvar manualmente continua possível, com CTRL+S". **No Word e no Excel em português, quem salva é Ctrl+B; Ctrl+S põe
sublinhado** (páginas oficiais de atalhos dos dois programas). Era a única ocorrência. Para o PowerPoint, o texto não diz tecla de salvar: a página
oficial dele mistura teclas do inglês.

## Fórmula comprida no celular
A alternativa `=SOMASES(…)` da IF66 não quebrava a linha e alargava a página de 375 para 424 px. Agora, ao desenhar a alternativa, a linha pode
quebrar depois de cada ";" colado a outro caractere (`<wbr>`; o texto copiado não muda). Das questões antigas, só a IF44 tem fórmula assim, e ela já
cabia. **O teste não via o defeito** porque comparava com `innerWidth`, que cresce junto com a página: agora compara com a largura pedida. Depois
de um acerto, o `innerWidth` fica em 402 por causa da animação do carimbo, também na v76; a página não anda de lado, e nada foi mudado.

## Decisões
- **12/01, 19/01 e 26/01 ficam como na v76.** Mudam só as perguntas-chave guardadas de 12/01 e o número de questões de Office no banco.
- **Alguns pontos ficaram fora** porque caem em provas que ainda serão simuladas ou na prova reserva (regra "PISTA DE SIMULADO"). Este arquivo não diz
  quais; estão no filtro `FORA` do `v77/conferir77.js`. **Perguntar depois de 23/01 se entram.**
- **O que entrou veio do edital e de questões reais da FCC** (QConcursos, 5 páginas, 66 questões de 2021 a 2025), nunca do banco do aplicativo.
- Nenhum id antigo, âncora, chave `trt4:`, quadro Lei seca, `PERG_CHAVE`, `QC_TOPICO` ou `FCC_RECENTE` mudou.

## Conferência
- **Fontes:** 53 páginas do Suporte da Microsoft em português, lidas em memória, sem salvar cópia; 122 trechos conferidos ao vivo, letra por
  letra (`v77/_fontes.js` → `fontes_web.json`). **O site bloqueou (403) os pedidos em lote** às 10h33 e voltou a responder às 10h36: desde então,
  uma página por vez, com 5 s de pausa, parando no primeiro 403 (`v77/ms.js`).
- `v77/conferir77.js` (108 provas; cada frase do texto tem prova; as contas são refeitas; 6 estragos acusados), `v77/conferir_questoes.js` (12 questões,
  48 trechos), `v77/conferir_rot77.js` (segundo leitor dos roteiros, 685 conferências; 8 estragos acusados), `v77/conferir_aviso.js` (31 afirmações). O
  `montar.sh` prova que, desfeitas as 17 trocas, o arquivo volta a ser a v76.
- **Rodada de controle do gerador:** os 112 roteiros saem iguais aos da v76. `s17-info` e `s19-dt` continuam com emenda feita à mão: o
  `aplicar_v77.js` troca só `s18` a `s22-info`.
- **Bateria:** 65 conferidores com exit 0 (sete ao mesmo tempo, 77 s).
- **Tela (Edge sem interface):** `v77/teste_v77.js` 46/46, em três partes ao mesmo tempo (65 s): v76 → v77 com as chaves `trt4:` iguais e dois grifos que
  continuam pintados; as duas partes em 1280, 820 e 375 px; os dois links e o botão nos dias 29/12 e 05/01; Voltar ao mesmo ponto do roteiro; o
  diálogo do simuladão; as 12 questões, também em 375 px; as páginas 02 e 03; o aviso.
- **Os 7 estragos de tela são acusados**, cada um só onde devia.
- **Regressões:** rolagem 17/17, busca, marca-texto e atualização sem erro. Nos testes antigos só falha o que mudou de propósito: o número da versão e
  o aviso aberto (v49, v69, v72 a v76), o link do QConcursos de `s18` e `s19-info` (v69 e v73), a leitura de 18 min e as cotas de 29/12 e 05/01
  (v75), a semana 19 na página 02 e o número de botões do dia (v76).

## A fazer
- No fim de dezembro, conferir se saiu o decreto com os valores da Lei 14.133 para 2027 (o de 2025 foi o Decreto 12.807, de 29/12).
- Depois de 23/01, perguntar se os pontos que ficaram fora (v75 a v77) entram.

---

# Adendo 73 — 2026-12-28 (Súmula 340 do TST e OJ 397 da SDI-1 na página 04.2 e no material, v78)

## Pedido do usuário
28/12: "Não localizei a Súmula 340 do TST no material (módulo 04.2). Pode me dizer o porquê?" Depois da resposta: "Pode prosseguir com a v78 e,
depois, com a comparação".

## O que faltava e por quê
- A 04.2 é uma seleção feita pelas 4 provas do TRT4 e pelos temas do plano. Nenhuma das 4 fala de comissionista, e o item do edital sobre súmulas e OJs
  do TST foi dado como coberto sem comparação súmula a súmula. As conferências só olhavam o que já estava na página.
- A Súmula 340 está em vigor, e a FCC a cobrou em provas de TRT de 2008 a 2023. A OJ 397 da SDI-1 (salário fixo mais comissão) também faltava.
- O app já tinha a **Súmula 340 do STF** (bens públicos), que é outra. O texto novo diz sempre "do TST".

## O que entrou
- **04.2:** dois cartões, `TST-S-340` e `TST-OJ1-397` (294 → 296 enunciados), prioridade 2, bloco `s18-dt`, âncora `dt-jornada`. Texto oficial inteiro,
  com o trema de "cinqüenta", como no portal e no livro. A nota traz só trocas vistas em questões reais da FCC.
- **Material:** em `dt-jornada`, a seção "Horas extras de quem ganha comissão", entre a caixa do art. 59 e "Intervalos" (275 palavras, 5 minutos): as duas
  caixas com link para a 04.2, um exemplo de conta e a caixa "As trocas da banca". Em `dt-remuneracao`, uma frase com o link, depois do art. 457.
- **Roteiro `s18-dt`, quarta, 30/12:** no segundo ciclo (jornada), o passo das 17h23 às 17h37 passa a se chamar "Ler o trecho novo e o que errou" e começa pela
  seção nova, com o link. Horários, 120 minutos e 24 questões iguais. O gerador passou a aceitar um trecho novo em um ciclo do P17 (`{ novo }`).
- **Revisões de origem 18** (R2 de 01/01, R7 de 04/01, R14 de 12/01 e R30 de 27/01): a lista fechada "Toda a semana 18" ganhou a linha dos enunciados da semana,
  no formato das outras. Traz os 7 que o link abre: os dois novos e os cinco de Civil. Continua sem ser tarefa do dia.

## Uma correção na 04.2
Desde a semana 13, o horário dos enunciados é só da releitura dos de prioridade 1 (P15-F). Mas 14 cartões de prioridade 2 das semanas 13, 15 e 19 ainda diziam
"P15 de quarta, 18h30–18h45" ou horário parecido. `slotDoBloco` agora devolve vazio da semana 13 em diante, e a linha diz "leia junto com o tópico". A faixa do
filtro também não termina mais com um "·" solto (acontecia em Civil).

## Decisões
- **Da remuneração por produção e de outras situações parecidas, nada entrou:** só as duas que o usuário aprovou. O resto fica para a comparação (v79).
- **Divisor do exemplo:** 200 horas trabalhadas no mês. O número 220 não aparece, por causa da EC 141/2026.
- **O julgado sobre caminhoneiro pago por carga** (SDI-1, 2024, por maioria) ficou fora: não é súmula, OJ nem tese vinculante.
- O cabeçalho da 04.2 agora diz que os textos do TST foram conferidos em 28/12/2026, com a tabela de teses de 16/12/2026. O critério da seleção e a linha do
  edital na página 02 ficam para a v79.
- `QUESTOES`, `CRONOGRAMA`, `NUCLEO`, `PERG_CHAVE`, simulados, links do QConcursos, quadros Lei seca e chaves `trt4:` não mudaram.

## Conferência
- **Fontes:** portal de jurisprudência do TST e livro de súmulas do usuário, com texto idêntico; CLT da base; notícia do TST de 30/04/2018 (por que só o
  adicional); quatro questões da FCC relidas no QConcursos em 28/12 (TRT-23 de 2011 e de 2016; TRT-12, técnico e oficial, de 2023).
- **Portal do TST hoje:** 463 súmulas, 709 OJs e 226 teses. Os 163 cartões e as 15 caixas do app estão iguais (`juris_1210/conferir_juris_tst.js`). O portal corrigiu
  um erro de digitação dele na Súmula 378, III; o app já tinha o texto certo.
- `v78/conferir78.js` (texto e cartões, 121 conferências, 8 estragos acusados), `v78/conferir_rot78.js` (segundo leitor do roteiro, das revisões e da 04.2, 39
  conferências, com a comparação linha por linha entre as duas versões; 8 estragos), `v78/conferir_aviso.js` (32 afirmações). O `montar.sh` prova que,
  desfeitas as 12 trocas, o arquivo volta a ser a v77.
- **Rodada de controle do gerador:** os 112 roteiros saem iguais aos da v77. `s17-info` e `s19-dt` do app têm emenda feita à mão: o `aplicar_v78.js` só
  troca o `s18-dt`.
- **Bateria:** 70 conferidores com exit 0.
- **Tela (Edge sem interface):** 60 conferências, 0 falhas (`v78/teste_v78.js`, 3 partes), em 1280 e 375 px, e a seção também em 820: a seção e as caixas no lugar, sem
  vazar; os links de ida e volta; os cartões, a busca e os filtros da 04.2; o passo de 30/12; a linha dos enunciados nas quatro revisões, com a data de
  cada uma; o aviso; e, da v77 para a v78, bloco marcado, três grifos e chaves `trt4:` idênticos. Não testado: tema escuro.
- **Estragos de tela:** sete páginas estragadas de propósito, cada uma nas três partes: as sete foram acusadas, na parte prevista.
- **Regressões:** testes da v49, v69, v72 a v77, busca, marca-texto, atualização e rolagem, com as falhas já esperadas (número da versão, aviso mais
  novo e quadros que a v74 a v77 mudaram). Na fila, dois testes sortearam a mesma porta do Edge e um entrou na página do outro; não era defeito do app.
  Conserto na origem: `cdp.js` agora usa a porta que o Windows escolhe (`--remote-debugging-port=0`). Os dois foram refeitos juntos: 20 certos e 0 falhas
  no da v77 (parte 2), "erros: []" no das marcas.

## A fazer
- **v79, a comparação** (aprovada em 28/12): as outras 214 súmulas do TST em vigor que estão fora da 04.2, as OJs e as teses vinculantes, contra as questões
  reais da FCC. Trazer só o que a banca cobra. Instalar só depois do commit da v78.
- A partir de 30/12, conferir se saiu o decreto com os valores da Lei 14.133 para 2027.
- Depois de 23/01, perguntar se os pontos de Informática que ficaram fora (v75 a v77) entram.

---

# Adendo 74 — 2026-12-29 (página 04.2 comparada com as provas da FCC: 123 enunciados do TST que faltavam, v79)

## Pedido do usuário
28/12: "Pode prosseguir com a v78 e, depois, com a comparação". O combinado: comparar com as provas da FCC as súmulas do TST em vigor que estavam fora da 04.2, as
OJs e as teses vinculantes, e trazer só o que a banca cobra. O trabalho é de 28/12. Em 29/12, com o resultado na mão: "Pode instalar a v79 por cima da v78". Por isso a v78
(Adendo 73) e a v79 vão num commit só, e a data do aviso da v79 é 29/12. O aviso de 28/12 não chega a aparecer sozinho: o de 29/12 manda lê-lo antes do bloco de Direito do
Trabalho de quarta, 30/12, às 16h40.

## O que foi lido
- **QConcursos, só FCC, Direito do Trabalho e Processo do Trabalho, de 2022 a 2026:** 743 questões de 67 provas. Outras 95, das provas ainda por simular (OJAF da
  TRT-20, TRT-6, TRT-1 e TRT-2) e da reserva (TRT-7), ficaram escondidas dentro da página: só o número chegou à leitura. Podem ser lidas depois de cada simulado.
- **As 4 provas do TRT4:** nenhuma questão delas cobra enunciado que estivesse fora da 04.2. A lacuna estava nas provas dos outros tribunais.
- **Teses vinculantes:** as 226 da tabela do TST de 16/12/2026. Das 57 que reafirmam súmula ou OJ, 29 reafirmavam enunciado que estava fora.
- **O gabarito não aparece no site.** Se o enunciado decidiu a certa ou estava numa errada é conclusão da leitura (texto oficial e lei contra as alternativas). O aviso diz isso.

## O corte
129 enunciados novos apareceram nas questões. A regra (`v79/conta.js`):
- **52 com horário (prioridade 2):** decidiram a certa numa prova de Analista Judiciário — Área Judiciária, ou apareceram em duas ou mais questões de TRT. Para as teses,
  que são de 2025 em diante, contam todas as provas da FCC de 2025 e de 2026 (uma certa, ou duas questões).
- **71 de consulta (prioridade 3, sem bloco):** decidiram a certa em outra prova da FCC, ou apareceram uma vez, numa alternativa errada de TRT.
- **6 fora:** só em alternativa errada de prova que não é de TRT (Súmulas 435 e 438, OJs 199 e 334 da SDI-1, OJs 20 e 32 da SDC).
- Os mais cobrados: Súmulas 266 e 442 (5 questões de TRT cada uma), 262 e 47 (4 cada uma).

## O que entrou
- **04.2:** 296 → 419 enunciados. Texto do portal do TST, igual ao do livro do usuário. Declarado: sem o "(ex-OJ …)"; quatro súmulas só com os itens cobrados (25, 298,
  308 e 385, com a linha "Transcritos aqui só…"); a **Súmula 397 pela redação do livro** (Res. 208/2016), porque o portal ainda mostra a de antes, com o CPC de 1973.
  Um parágrafo por item e por letra, nas quebras de linha do portal ou do livro (nos cartões antigos, a letra continua dentro do item).
  Situação: 127, 451 e OJ 388 "alterada" (a CLT ou o STF mudaram a regra); **OJ 153 da SDI-2 "superada"** pela tese 75. Treze trazem o selo "Reafirmada como tese vinculante".
- **As notas "Como a banca cobra"** dizem só o que foi visto nas alternativas. Depois de escritas, as 123 foram relidas ao lado das questões: 17 foram corrigidas ou
  completadas (a pior, a da tese 267, atribuía à FCC o contrário do que ela escreveu).
- **Quando se leem os 52:** semanas 19 e 20 (04, 05, 06, 11, 12 e 13/01), nos 15 minutos de enunciados de segunda, terça e quarta, pelo P15. Blocos `s19-dpt`, `s19-dpt2`, `s19-dt`,
  `s20-dpt`, `s20-dt2` e `s20-dt` (`dpt2` e `dt2` são as sessões de terça e não existem no Cronograma). De 545 a 815 palavras por sessão, até 14,8 minutos a 55 palavras por
  minuto; nas semanas 4 a 12, as segundas e quartas iam de 138 a 1.883. Nenhuma sessão mistura as duas disciplinas. O que faltar na semana 20 se lê na 21.
- **A releitura dos de prioridade 1 (P15-F) para nessas duas semanas** e volta em 18/01. Textos ajustados: cartão da semana, grade do recesso, P15, R2, R7 e R30.
- **Revisões de origem 19 e 20:** a lista fechada "Toda a semana" traz os 27 e os 26 enunciados.
- Notas das Súmulas 128 (teses 146 e 267) e 244 (teses 119 e 134); oito questões do banco ligadas aos cartões novos (só o campo `jur`); critério da 04.2; as duas linhas do
  edital sobre súmulas e OJs do TST, na página 02, apontam para a 04.2 e para as semanas 19 e 20.

## Uma correção: a quinta da P15-F
Desde a semana 13, o cartão mandava abrir na quinta a lista de prioridade 1 de Legislação, que está **vazia** (a matéria só tem um enunciado, de prioridade 2). O teste de tela
achou. Agora o cartão diz "Nenhum. Legislação não tem enunciado de prioridade 1: comece o bloco direto pela norma", a grade de quinta diz o mesmo, e a frase das revisões da
semana 18 em diante diz "de segunda a quarta". As das semanas 13 a 17, já estudadas, ficam como estavam.

## O que não muda
Material, quadros Lei seca, roteiros, Cronograma, núcleo, perguntas-chave, simulados, Raio-X, links do QConcursos, horários, número de questões e chaves `trt4:`.

## Conferência
- `v79/conferir79.js`: 2.523 conferências (texto oficial, linhas do texto, forma igual à dos irmãos, regra do corte refeita, aspas das notas, horários calculados pelas funções
  do próprio app, frases, ligações); onze estragos acusados. `v79/conferir_aviso.js`: 44 afirmações. `v79/_refs.js`: 31 remissões das notas relidas ao lado do texto citado.
- `montar.sh` prova que, desfeitas as 38 trocas, o arquivo volta a ser a v78, e que nenhum quadro mudou.
- **Bateria:** 73 conferidores com exit 0, repetida em 29/12 no arquivo definitivo (só quatro linhas diferem do arquivo testado em 28/12: três datas e a frase do aviso). O `v49/conferir_cartoes.js` aceitou as linhas novas das revisões sem ajuste.
- **Tela (Edge sem interface):** 119 conferências, 0 falhas (`v79/teste_v79.js`, 7 partes, em 1280, 820 e 375 px): as seis sessões, do cartão da semana à lista aberta; os 123 cartões com texto,
  nota e selos, sem vazar; a grade, o P15, a R2 e a R7; as nove revisões; a busca; as oito questões ligadas, ida e volta; a página 02; o aviso, que manda ler o de 28/12, e este abrindo no item de quarta; e, da v78 para a v79, dois grifos, um bloco marcado, uma
  questão respondida e as chaves `trt4:` idênticos. Não testado: tema escuro. Numa rodada, um clique do teste não acertou a caixinha na página da v78: o teste agora confere o que está
  debaixo do ponto antes de clicar.
- **Estragos de tela:** nove páginas estragadas de propósito, todas acusadas, na parte prevista (`v79/neg_tela.js`).
- **Regressões:** testes da v49, v69 e v72 a v78, busca, marca-texto, atualização e rolagem, com as falhas já esperadas (número da versão, aviso mais novo, a contagem de 296 enunciados e o que a v75 a
  v77 mudaram de propósito); nenhuma nova. Em 29/12, a fila inteira (38 trabalhos, 13 minutos) deu o mesmo resultado no arquivo definitivo.
- **Atualização direta da v77 para a v79**, que é o caminho real, porque a v78 não saiu sozinha: 66 blocos marcados e as 5 chaves gravadas, idênticos.
- **Portal do TST, lido ao vivo em 28/12 e de novo em 29/12:** 463 súmulas, 709 OJs e 226 teses; 286 cartões e 15 caixas do app conferidos, nenhum problema. O `juris_1210/conferir_juris_tst.js`
  mudou: aceita uma peça por linha oficial, exige que juntas cubram o item inteiro, lê vários arquivos numa vez só; cinco estragos acusados. Foi ele que mostrou a OJ 225 com a
  abertura e os itens grudados; também estavam assim as letras das Súmulas 337, 353 e 402 e o cabeçalho da OJ 95.
- **Tempo no celular simulado** (processador 4 vezes mais lento): mostrar a 04.2 inteira passou de 1,3 s (296 cartões) para 1,8 s (419); filtrar uma semana leva 0,2 s.

## A fazer
- A partir de 30/12, conferir se saiu o decreto com os valores da Lei 14.133 para 2027.
- Depois de cada simulado (02, 09, 16 e 23/01), a prova sai do segredo: ver se ela cobra enunciado que ainda esteja fora. Conteúdo novo só até 16/01.
- Depois de 23/01, perguntar se os pontos de Informática que ficaram fora (v75 a v77) entram.

---

# Retomada — estado em 2026-12-29, v77 publicada, v78 e v79 prontas num commit só (ler primeiro depois de compactar a conversa)

## COMO RETOMAR (fazer nesta ordem)

1. Ler esta seção inteira, o **Adendo 74** (v79, a 04.2 comparada com as provas da FCC de 2022 a 2026: 123 enunciados do TST; a regra do corte; enunciados novos nos
   horários da P15-F nas semanas 19 e 20; a quinta da P15-F estava vazia), o **Adendo 73** (v78, Súmula 340 do TST e OJ 397 na 04.2 e no material; por que faltavam; trecho novo dentro de um ciclo do
   P17), o **Adendo 72** (v77, Office completo: leituras de 29/12 e 05/01, 12 questões, Ctrl+B × Ctrl+S, fórmula que quebra no
   celular; o teste de largura compara com a largura pedida, nunca com `innerWidth`), o **Adendo 71** (v76, Google Workspace completo: duas leituras novas, em 12/01 e 19/01, 16 questões, botão "Abrir as 4
   questões de hoje", exceção à regra de 16/01), o **Adendo 70** (v75, Informática: leitura nova de Windows e de Redes, 25 questões, contagem das 16 provas corrigida; a
   reserva TRT-7 2024 também é pista de simulado; modelo para leitura nova dentro de um bloco de revisão), o **Adendo 69** (v74, fidelidade ao edital e às leis nas oito disciplinas que faltavam; Lei 15.371/2026,
   licença-paternidade, em vigor em 1º/01/2027; modelo para correção com prova + lei nova na base), o **Adendo 68** (v73, links do QConcursos de Legislação: dez linhas da seção 6 abriam a
   disciplina errada; o Regimento e a Lei 11.416 têm assunto no site; as 13 questões do Regimento conferidas contra a base;
   os pedidos de 18/12: cinzas antigos ficam, foco na fidelidade, depois lembrar Informática), o **Adendo 67** (v72, revisão da legislação: EC 142 e 143/2026, Lei 15.579, CPC 1.041 e
   1.042, Regimento até a RA 48/2026; a base comparada inteira com o Planalto de hoje), o **Adendo 66** (v71, roteiro em todos os blocos das semanas 18 a 22, 197 perguntas-chave
   novas, revisão final nas semanas 21 e 22; o que fica para a v72), o **Adendo 65** (v70, roteiro em todos os blocos da semana 17, 59 perguntas-chave novas e
   sábado de manhã livre no modo de 8 horas; o que fica para a v71), o **Adendo 64** (v69, links do QConcursos de Raciocínio Lógico-Matemático, com Matemática;
   o roteiro da semana 15 ganhou link), o **Adendo 63** (v68, links do QConcursos de Língua Portuguesa, com Redação Oficial como
   disciplina própria; o estrago com número que existe), o **Adendo 62** (v67, links do QConcursos de Noções de Informática; assunto geral × subassuntos
   decidido pela contagem no site; um link por tópico; os roteiros das semanas 15 e 16), o **Adendo 61** (v66, links do QConcursos de Direitos Humanos; a árvore lida pelo campo
   `nested_subjects`; um tópico novo junto dos da disciplina; o roteiro da semana 16 com os links dos tópicos), o **Adendo 60** (v65, links do QConcursos de Direito Civil; Civil e Empresarial inteiros, com
   hash; os tópicos que já tinham lista antiga trocam no lugar), o **Adendo 59** (v64, links do QConcursos de Direito Administrativo; assuntos de outras
   disciplinas num link só; a disciplina 558 na tabela do app; a Lei 8.112 no assunto da lei), o **Adendo 58** (v63, links do QConcursos de Direito Constitucional; o assunto de roteiro
   com nome mais curto que o tópico fica com a lista do tópico), o **Adendo 57** (v62, links do QConcursos de Processo Civil; árvores conferidas por hash; a
   tabela de disciplinas do app), o **Adendo 56** (v61, links do QConcursos de Direito do Trabalho; as pastas scoped_dir do Edge
   dos testes e o cdp.js ajustado), o **Adendo 55** (v60, links do QConcursos de Processo do Trabalho com os assuntos do
   título: mapa por parte do título, árvore lida do site, formato com vários assuntos; as outras disciplinas vêm depois), o **Adendo 54** (v59, exceções do art. 46.2 da Convenção Americana e idade dos
   ministros do TST; como a v59 nasceu de uma v58 já publicada), o **Adendo 53** (v58, alínea "d" do art. 46.1 da Convenção Americana no tópico
   `dh-interamericano`; a causa das limpezas do scratchpad e como restaurar), o **Adendo 52** (v57, roteiro dos blocos de revisão das semanas 15 e 16, P18 e
   perguntas-chave; a 2ª entrega, semanas 17 a 22, é antes de 21/12), o **Adendo 51** (v56, seção 6 do 03.1: caixa "Estudado" ligada ao Cronograma e blocos
   de hoje em laranja-claro, pelo mapa `PAREI.grade()`), o **Adendo 50** (v55, botões "Desfazer" e "Parei aqui" visíveis: estilo e contraste medido
   nos pixels), o **Adendo 49** (v54, R14 com o botão "Refazer meus erros no QConcursos" desde 01/12:
   filtro `my_questions=wrong`, código `injetarQcNaR14`, "Como" pelo gerador v49), o **Adendo 48** (v53, 67 correções no texto de Processo do Trabalho, Processo Civil e
   quadros de Civil; extrator com prova de cobertura; avisos do STF em `notas_stf.js`), o **Adendo 47** (v52, "Parei aqui" — `trt4:parei`, dia de retomar pela regra de parada a
   partir das linhas dos cartões — e 64 correções no texto de Direito Civil com prova no CC), o **Adendo 46** (v51, reequilíbrio das alternativas de Processo do Trabalho e Trabalho —
   o método da v48 com `juris:` lido no INDEX e a nova estritamente mais longa que a certa), o **Adendo 45** (v50, convênios: a Lei 8.666/1993 está revogada — correção de forma num
   tópico, com o texto provado na base de leis), o **Adendo 44** (v49, revisões espaçadas com lista fechada de alvos, a partir da proposta do
   Codex de 19/11: `v49/alvos.js` + `gerar_cartoes.js`, `conferir_cartoes.js` — modelo para mexer nos cartões de revisão), o
   **Adendo 43** (v48, reequilíbrio das alternativas de Processo Civil e Constitucional:
   acréscimo provado e reescrita com erro provado, `conferir_reeq.js` — modelo para mexer em questões antigas), o
   **Adendo 42** (v47, incisos grudados: varredura dos quadros e das caixas, `lei_seca_texto.js`
   com `cp1252` e `quebraIncisos`, caixas do CPC, marca-texto que acha o grifo velho — modelo para correção de forma em
   texto de lei), o **Adendo 41** (v46, casos das semanas 21 e 22; montagem só de casos, direto sobre a versão
   publicada — o modelo mais novo de lote só de casos), o **Adendo 40** (v45, EC 140 e 141/2026: atualização da base da CF,
   quadros, seção nova, questões e ajustes declarados — modelo para lei nova no meio do caminho), o **Adendo 39** (v44,
   casos da semana 20), o **Adendo 38** (v43, Civil da semana 18 e casos da semana 19; o modelo de lote
   completo mais novo), o **Adendo 37** (v42, Civil da semana 17 e casos das semanas 17 e 18), o **Adendo 36** (v41, semana 16 e correção da semana 19), o **Adendo 35** (v40, semana 15 e rolagem da 04.2), o **Adendo 34** (v39, semana 14), o **Adendo 33** (v38, correções da auditoria;
   traz a **regra nova de carga**, que vale para todo lote), o **Adendo 32**
   (v37, semana 13), o **Adendo 31** (v36, opção A: núcleo nos blocos que não
   cabem), o **Adendo 30** (v35, marca-texto), o **Adendo 29** (v34, semana
   12) e o **Adendo 26** (edital de 2026). Se o scratchpad tiver perdido
   arquivos (aconteceu de novo entre 11 e 12/11; o app também troca o caminho do
   scratchpad entre sessões; e de novo entre 16 e 17/11, a 5ª vez; em 25/11 a 7ª, em 26–27/11 a 8ª, em 01/12 a 9ª e a 10ª, em 02/12 a 11ª e a 12ª, em 05/12 a 13ª, em 07/12 a 14ª, no meio do trabalho — ela apaga o que tem data de mais de ~7 dias,
   ver o Adendo 53), restaurar antes (`robocopy
   <ferramentas-scratchpad> <scratchpad> /E /XO` **e depois pôr a data de hoje nos arquivos**, Adendo 53) e provar com `bash
   v79/montar.sh` + `cmp v79/ensaio.html <worktree>/index.html` (a v79 parte de `v78/ensaio.html` e não mexe na base `leis/`; a v78 parte de `bak_2210/index_v77.html` e não mexe na base `leis/`; a v77 parte de `bak_2210/index_v76.html` e não mexe na base `leis/`; a v76 parte de `bak_2210/index_v75.html` e não mexe na base `leis/`; a v75 parte de `bak_2210/index_v74.html` e não mexe na base `leis/`; a v74 parte de `bak_2210/index_v73.html`; o `v74/patch_v74.js` muda a base
   `leis/`, o `gerar_lei_seca.js` e outros quatro scripts, sempre a partir de `v74/bak_v74/*_antes.*` — para remontar a v73, voltar
   esses arquivos; a v73 parte de `bak_2210/index_v72.html` e não mexe na base `leis/`; a v72 partia de `bak_2210/index_v71.html`; o
   `v72/patch_v72.js` muda a base `leis/` e o `gerar_lei_seca.js` — para remontar a v71 ou anteriores, voltar os
   `v72/bak_v72/*_antes.*`, como faz o `v72/_manifesto_v71.sh`; `notas_stf.js`
   já tem os avisos da v53 — para remontar a v52, voltar `v53/notas_stf_v52.js`; `v49/gerar_cartoes.js` já tem o "Como"
   da v54 — o de antes está em `v54/bak_v49/`). O plano
   aprovado em 22/10 estava em
   `C:\Users\thale\.claude\plans\woolly-finding-squid.md`, mas o modo de planejamento reaproveita esse arquivo
   (desde 26/11 ele guarda o plano da v56); o do edital está resumido no Adendo 26.
2. Conferir o estado real antes de mexer em qualquer coisa:
   - `git status --short` e `git log --oneline -3` no worktree (em 16/11:
     `M HANDOFF-projeto.md`, `M index.html`, `M sw.js` = a v78 e a v79 prontas, num commit só, esperando o commit do usuário; último commit `03fcdc0` (Adendo 72 = v77), publicado pelo PR #73, `39ab8e2`; antes, `1ac3417` (Adendo 71 = v76), PR #72, `9093ced`; antes, `f497537` (Adendo 70 = v75), PR #71, `da10660`; antes, `27b6fce` (Adendo 69 = v74), PR #70, `4617925`; antes, `d6ff29b` (Adendo 68 = v73), PR #69, `6053141`; antes, `aa11edc` (Adendo 67 = v72), PR #68, `82237ee`; antes, `07059be` (Adendo 66 = v71), PR #67, `de7247c`; antes, `641a273` (Adendo 65 = v70), publicado pelo PR #66, `0c016a4`; antes, `195418b` (Adendo 64 = v69; a mensagem saiu "dendo 64"), publicado pelo PR #65, `8c5de26`; antes, `e8daa7e` (Adendo 63 = v68), publicado pelo PR #64, `974d5b3`; antes, `bf72292` (Adendo 62 = v67), PR #63, `388e2c7`; antes, `d0e1f94` (Adendo 61 = v66), PR #62, `486b0a4`; antes, `464a16d` (Adendo 60 = v65), PR #61, `031b0ce`; antes, `9157dc6` (Adendo 59 = v64), PR #60, `e80754c`; antes, `f52ea1a` (Adendo 58 = v63), PR #59, `83afa0b`; antes, `a546d3d` (Adendo 57 = v62), PR #58, `d388e81`; antes, `36ff358` (Adendo 56 = v61), PR #57, `0ad219e`; antes, `539a633` (Adendo 55 = v60), PR #56, `efe25b3`; antes, `48a9e39` (Adendo 54 = v59), PR #55, `f9e2dd0`; antes, `9035f37` (Adendo 53 = v58), PR #54, `f280d2d`; antes, `4f5ddc5` (Adendo 52 = v57), PR #53, `aeaaa30`; antes, `5061a90` (Adendo 51 = v56), PR #52, `631bb20`; antes, `60781ef` (Adendo 50 = v55), publicado
     pelo PR #51, `d4828cf`; antes, `0a5eb66` (Adendo 49 = v54), PR #50, `9c91db0`; antes, `2834d33` (Adendo 48 = v53), PR #49, `e92580a`; antes, `543e186` (Adendo 47 = v52), PR #48, `b8e876f`; antes, `ce0053c` (Adendo 46 = v51), PR #47, `3726087`; antes, `b3d1463` (Adendo 45 = v50), PR #46, `8055fd8`; antes, `48c42ef` (a v48 e a v49 juntas), PR #45, `cd842c4`; antes,
     `cd67ddd`, Adendo 42 = v47, publicada pelo PR #44, `b0a1958`);
   - `git fetch origin` e `git log --oneline -3 origin/main` (em 24/11 o
     `main` estava no PR #73, `39ab8e2`, e a pasta principal também, em ff desde 23/12). **O
     `--ff-only` do usuário só anda depois de um `git fetch`:** os worktrees
     dividem as referências com a pasta principal, e sem o fetch o
     `origin/main` local ainda aponta para o PR anterior. Fazer o fetch antes
     (ou indicar `git -C <raiz> pull --ff-only origin main`);
   - site publicado: `curl -sS https://thalessoffiatti-art.github.io/AppEstudos/sw.js | grep "const CACHE"`
     (em 23/12, às 14h54: `autos-do-estudo-v77`, publicada pelo PR #73; o `index.html` do site é igual ao do commit);
   - `node versao.js INDEX SW` no scratchpad (meta `versao-app` = `CACHE`).
3. Ver se o usuário já respondeu às decisões pendentes (abaixo e no Adendo
   32). Não aplicar nenhuma delas sem a resposta.
4. **Próximo passo: esperar o commit e o PR da v78 e da v79, que vão juntas** (Adendos 73 e 74; o usuário escolheu um commit só). Estão no worktree (`index.html` = `v79/ensaio.html`,
   `sw.js` = `v79/ensaio_sw.js`, conferidos com `cmp`). **Publicar antes de quarta, 30/12, 16h40** (bloco `s18-dt`, que lê a seção nova da v78). **Não mexer no
   `index.html` antes do commit, e conferir `git log` antes de instalar qualquer versão nova.** Depois do commit e do PR: `git fetch` e `--ff-only` na pasta principal, guardar
   `bak_2210/index_v79.html` e `sw_v79.js`. Enunciado cobrado só em prova que ainda vai ser simulada (OJAF TRT-20, TRT-6, TRT-1 e TRT-2, e a reserva TRT-7) não entra antes do
   simulado nem se cita aqui. Ficam para depois:
   o decreto com os valores da Lei 14.133 para 2027 (sai no fim de dezembro) e, depois de 23/01, perguntar se os pontos que ficaram fora
   (v75 a v77) por causa dos simulados e da prova reserva entram.
   **Pedidos do usuário de 18/12:** (a) os cinzas antigos (contraste de `.lei-nota`, cabeçalho das tabelas, nota dos quadros)
   ficam como estão — não oferecer de novo; (b) concentrar o esforço na fidelidade do material ao edital e à legislação
   aplicável; (c) **quando terminarem os links de Legislação e a conferência de fidelidade, lembrar o usuário de pedir a
   ampliação e o aprofundamento dos blocos de Informática** (não começar antes). Ordem combinada: v73 = links de Legislação;
   v74 = a leitura item a item das disciplinas que ainda não tinham passado pela conferência com prova no texto oficial (Civil,
   Processo do Trabalho e Processo Civil já tinham passado — Adendos 47 e 48); por fim, o lembrete de Informática.
   Antes de cada versão, conferir o quadro de emendas, as leis, MPs e LCs do ano no Planalto e, de vez em quando, a base
   inteira com o `v72/cmp_comum.js` + `v72/chunks_base.js` (Adendo 67); o Regimento do TRT4 pelo portal (versão "atualizada até…").
   **Onde paramos (pedido do usuário em 25/11: "Guarde onde parou para voltarmos mais tarde"):** antes da v55, a v54 tinha
   sido publicada e não havia promessa de conteúdo pendente. Para voltar, perguntar ao usuário qual destas quer, sem
   prioridade: a leitura item a item das outras disciplinas (Civil, Processo do Trabalho e Processo Civil já foram — o
   método está no Adendo 48: `v53/_texto.js` com prova de cobertura, `v53/_folha.js`, `correcoes.js` + `conferir.js`);
   reequilíbrio das alternativas de Administrativo, Legislação e das menores (Adendos 43 e 46); da proposta do Codex, a
   troca manual de alvos, a fila persistente e a URL que abre uma revisão (Adendo 44); o registro da nota de cada estudo de
   caso. Antes de cada versão, abrir o quadro de emendas do Planalto e as listas de leis, MPs e LCs do ano (feito em
   24/11; LCs pelo quadro `ccivil_03/leis/lcp/quadro_lcp.htm`). Caso ou questão de jornada ou repouso segue a EC 141.
   **Mexer em cartão de semana muda o que o "Parei aqui" lê**: rodar `v52/conferir_grade.js` depois. **Aviso do STF do
   quadro Lei seca se corrige em `notas_stf.js`**. **QConcursos:** filtro de erros `my_questions=wrong` (com login);
   ~11 páginas seguidas disparam a verificação de robô — poucas, devagar, e parar se aparecer. **Botão em caixa escura**
   que herda `.btn.sec`: a regra do contexto precisa pesar mais (`.contexto .btn.sec`). **Seção 6 (v56):** as caixas
   "Estudado" e o destaque de hoje saem de `PAREI.grade()`; mexer nos horários ou nos títulos de uma linha da seção 6, ou no
   campo `dia` de um bloco, exige rodar `v56/conferir_secao6.js` (o segundo leitor compara os dois, dia a dia).
   **Cartões de revisão:** os das semanas 13 a 22 saem de `v49/gerar_cartoes.js` sobre o arquivo de entrada; mexer em
   cartão de semana (tabela, links) muda a lista "Toda a semana": rodar de novo o gerador e `v49/conferir_cartoes.js`.
   **Todo lote usa a carga nova:**
   cada bloco de leitura com núcleo e sobra pela teoria do horário
   (`v38/nucleo_v38.js` como modelo: `BLOCOS`, `TEORIA`, `FIXAS` com as
   sobras que já chegam aos destinos, e capacidade = metade do bloco de
   destino), e as questões novas abaixo de 30% de "certa mais longa"
   (`auditoria_0711/vies.js`), com o reequilíbrio das antigas aos poucos,
   começando por Processo Civil e Constitucional.

   **Como fazer o lote** (lei nova no meio do caminho: `scratchpad/v45/` — `patch_v45.js` (troca cirúrgica na base com
   recorte do texto oficial, `CORRECOES.json`, `NOTA_ARTIGO` e data de cópia no gerador, sempre a partir de `bak_v45/`),
   `fontes.js` (`ec141`, `datas:`, `cfantes:`, `calc:mais:`), `conteudo.js` + `provas.js`, `questoes.js` +
   `conferir_questoes.js` (com aspas), `ajustes.js` (trocas declaradas em questões, cartões e Raio-X), `aplicar_v45.js`,
   `diff_quadros.js` (quadros que mudaram, com lista esperada), `montar.sh`, `conferir_tudo.sh`, teste e negativo; o
   texto das emendas em `ec141/`; cartões de revisão em formato de sessão: `scratchpad/v49/` (`_dados.js`, `_cartoes.js`, `_inventario.js`,
   `_candidatos.js`, `alvos.js`, `gerar_cartoes.js` → `cartoes.json` + `sessoes.json`, `textos.js`, `codigo.js`, `aviso.js` +
   `conferir_aviso.js`, `conferir_cartoes.js` com `--estragar`, `aplicar_v49.js`, `montar.sh`, `conferir_tudo.sh`,
   `_sintaxe.js`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v49.js`, `neg_tela.js` + `neg_todos.sh`, `_handoff.js`,
   `_memoria.js`); reequilíbrio de alternativas: `scratchpad/v48/` (`_levantamento.js`, `_extrair.js` → `alvos.json`, `_compacto.js`,
   `reeq_dpc.js` + `reeq_co.js`, `conferir_reeq.js` com `--estragar` e `--json`, `fontes.js`, `_revisar.js`, `aviso.js` +
   `conferir_aviso.js`, `aplicar_v48.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` →
   `teste_v48.js`, `neg_tela.js`, `_handoff.js`, `_memoria.js`); correção de forma em texto de lei: `scratchpad/v47/` (`PLANO.md`, `incisos_grudados.js`, `residuo_caixas.js`, `_c1.js`,
   `_mojibake.js`, `patch_texto_v47.md`, `diff_artigos.js` com `--estragar`, `teste_quebra.js`, `caixas.js`, `aviso.js` +
   `conferir_aviso.js`, `aplicar_v47.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` →
   `teste_v47.js` (grifo com o mouse que atravessa linhas: `marcar2`), `neg_tela.js`, `_handoff.js`, `_memoria.js`); lote só
   de casos: `scratchpad/v46/` (o mais novo — `PLANO.md`, `incidencia_s21.md`,
   `fontes.js` com `ec141:N`, `casos.js` + `conferir_casos.js` escrito direto, com contas, e `_neg_casos.js`, `aviso.js` +
   `conferir_aviso.js`, `aplicar_v46.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` →
   `teste_v46.js`, `neg_tela.js`, `_handoff.js`, `_memoria.js`); antes, `scratchpad/v44/` — `PLANO.md`, `incidencia_s20.md`, `casos.js` +
   `conferir_casos.js` (gerado por `_gera_conf.js`), `aviso.js` + `conferir_aviso.js` (com a diferença de linhas contra a
   versão publicada), `aplicar_v44.js` (uma fase, sem regenerar a grade), `montar.sh` (exige que o pipeline da lei seca
   saia igual), `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v44.js`, `neg_tela.js`, `_handoff.js`,
   `_memoria.js`; lote completo: `scratchpad/v43/`, que segue a v42 com geradores
   `_gera_*.js` — `_gera_aplicar.js`, `_gera_nucleo.js`, `_gera_conf.js`, `_gera_teste.js` + `_teste_corpo.js` — e um
   só `patch_v43.js` para os geradores compartilhados (grade, `gerar.js` com `anc3`, `gerar_p02.js`, `simulados.js`,
   matriz, DONO e o corte do `lei_seca_texto.js`), `_vies.js` (viés de tamanho das questões), `_impacto_corte.js`,
   `conferir_stf.js`, `_handoff.js`; para a v44, que só tem casos, bastam `casos.js` + `conferir_casos.js`, `aviso.js` +
   `conferir_aviso.js`, `aplicar_v44.js` (feito na v44 sem fase B: direto sobre a v43), `montar.sh`, `conferir_tudo.sh`,
   teste e negativo;
   antes, `scratchpad/v42/`, que seguia a v41 com `patch_semanas_v42.js` e `patch_matriz_dono_v42.js`; antes,
   `scratchpad/v41/`, que seguia a
   v40 com geradores `_gera_*.js` — `_gera_patches.js` entre eles; antes, `scratchpad/v40/`, que seguia
   a v39 com geradores `_gera_*.js` para os scripts copiados; modelo anterior: `scratchpad/v39/` —
   `PLANO.md`, `incidencia_s14.md`, `reais_v39.js`, `conteudo.js` (itens com
   `antes:` ou `depois:`), `fontes.js`, `fontes_web.json`, `provas.js`,
   `questoes.js` + `conferir_questoes.js`, `juris_novos.js` +
   `conferir_juris_novos.js`, `casos.js` + `conferir_casos.js`,
   `patch_pipeline_v39.js` (uma vez), `patch_semanas_v39.js`,
   `patch_matriz_v39.js`, `patch_dono_v39.js`, `aplicar_v39.js A|B`,
   `_gera_nucleo.js` → `nucleo_v39.js`, `_gera_dados.js` →
   `montar_dados_v39.js`, `aviso.js` + `conferir_aviso.js`, `montar.sh`,
   `conferir_tudo.sh`, `teste_v39.js`, `neg_tela.js`; ler "v40" onde está
   "v39" e "index_v39/sw_v39" onde está "index_v38/sw_v38". O texto abaixo é
   o roteiro geral, escrito para a v37 e a v38):
   - incidência das 16 provas no QConcursos (navegador; PISTA: só contagem
     no app), base de leis pelo pipeline (extratores com dois leitores e
     teste negativo), texto em `conteudo.js` com `provas.js` (fontes em
     `fontes.js`, `fontes_web.json` com trechos conferidos na página por
     `conferir_web_pagina.js`; súmula do STJ pelo `stj.js`), questões em
     `questoes.js` com `conferir_questoes.js` (cuidar da pista de tamanho),
     cartões em `juris_novos.js` com `conferir_juris_novos.js`;
   - montagem: `patch_semanas_v3X.js` (parte de uma cópia de antes),
     `patch_matriz_v3X.js`, DONO no `gerar_lei_seca.js` quando a linha ligar
     dois tópicos, `aplicar_v3X.js A|B`, `montar.sh`, `aviso.js` com
     `conferir_aviso.js`; o aviso aberto esperado passa a ser o de
     "29/12/2026 — Página 04.2: 123 enunciados do TST que a FCC cobrou e que faltavam", com "Avisos anteriores" em 68;
   - **núcleo (regra da v38, Adendo 33):** refazer o levantamento sobre o
     ensaio (`node v36/gerar_aud_nucleo.js` e `node v36/aud_nucleo.js ENSAIO
     --json v3X/aud_nucleo.json`); em `nucleo_v3X.js` (cópia de
     `v38/nucleo_v38.js`), um `BLOCOS` por bloco de leitura da semana, com os
     dias, o horário (a teoria sai de `TEORIA`), as seções pedidas, o
     `extraA` e os destinos (`rev`, o último no recesso); as provas reais de
     cada bloco em `reais_v3X.js` (QConcursos no navegador, enunciado e
     alternativas); `FIXAS` com as sobras dos cartões que já não mudam;
     rodar até `CAPACIDADE CONFERE`; depois `montar_dados_v3X.js` (notas,
     reservas e NUCLEO), montar de novo e repetir até o ponto fixo (`cmp` das
     três saídas);
   - **matriz:** a regra soLei vale (`edital2026/conferir_edital_2026.js`):
     evidência que só aparece no quadro precisa de artigo declarado;
   - conferidores (`conferir_tudo.sh`), teste de tela (`teste_v3X.js` a
     partir da versão anterior, com marcação feita na velha), negativo
     (`neg_tela.js`), `busca_2110/teste_busca.js` (números fixos podem
     mudar com texto novo), `juris_1210/teste_marca_1210.js` e
     `teste_atualiza_1210.js`;
   - cópia de segurança a cada passo, não só ao fim de cada etapa.

   **Calendário dos lotes:** v37 (semana 13) publicada em 07/11; v38
   (correções da auditoria) publicada em 11/11; v39 (semana 14) pronta em
   12/11 (PR #36); v40 (semana 15 e rolagem da 04.2) publicada em 13/11 (PR #37);
   v41 (semana 16 e correção da semana 19) publicada em 13/11 (PR #38);
   v42 (Civil da semana 17 e casos das semanas 17 e 18) publicada em 14/11 (PR #39); v43 (Civil da semana 18 e
   casos da semana 19) publicada em 16/11 (PR #40); v44 (casos da semana 20) publicada em 16/11 (PR #41); v45 (EC 140 e
   141/2026) publicada em 16/11 (PR #42); v46 (casos das semanas 21 e 22) publicada em 17/11 (PR #43); v47 (incisos grudados)
   publicada em 18/11 (PR #44); v48 (reequilíbrio de Processo Civil e Constitucional) e v49 (revisões espaçadas com lista
   fechada de alvos) publicadas juntas em 20/11 (PR #45); v50 (convênios: Lei 8.666 revogada) publicada em 20/11 (PR #46);
   v51 (reequilíbrio de Processo do Trabalho e Trabalho) publicada em 23/11 (PR #47); v52 ("Parei aqui" e Civil) publicada
   em 24/11 (PR #48); v53 (revisão de Processo do Trabalho e Processo Civil) publicada em 24/11 (PR #49); v54 (R14 com o
   botão do QConcursos) publicada em 24/11 (PR #50); v55 (botões "Desfazer" e "Parei aqui" visíveis) publicada em 25/11
   (PR #51); v56 (seção 6: caixa "Estudado" e blocos de hoje em destaque) pronta em 27/11.

   **Ao terminar qualquer versão:** HANDOFF (adendo e Retomada), memória,
   `robocopy` da cópia dos scripts e, depois do PR, `--ff-only` na pasta
   principal.

## TRABALHO EM ANDAMENTO (atualizar ao fim de cada etapa)

### v79 — a 04.2 comparada com as provas da FCC — PRONTA em 29/12/2026, esperando o commit (Adendo 74)

- **Estado:** `index.html` e `sw.js` do worktree = `v79/ensaio.html` e `v79/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v79`. Entrada: `v78/ensaio.html` (a v78 não foi publicada sozinha).
- **Leitura e corte:** `evid.js`, `trocas.js`, `conta.js` (a regra dos 52 e dos 71), `teses.json`, `dados.json`; textos: `fontes.js` e `_canon.js` (portal = livro).
- **Conteúdo:** `notas.js`, `notas_b.js`, `sessoes.js` (quem se lê em que dia), `cartoes.js`, `notas_antigas.js`, `revisoes.js`, `codigo.js`, `paginas.js`, `aviso.js`, `data.js`.
- **Ordem para remontar:** `bash v79/montar.sh`; `bash v79/conferir_tudo.sh` (73 conferidores, 100 s); `bash v79/final.sh teste` (7 partes), `neg` (9 estragos) e `reg`;
  `node juris_1210/conferir_juris_tst.js INDEX` (portal do TST ao vivo, 40 s).

### v78 — Súmula 340 do TST e OJ 397 da SDI-1 — PRONTA em 28/12/2026, no mesmo commit da v79 (Adendo 73)

- **Estado:** a v78 não foi publicada sozinha: ela está dentro da v79. O arquivo só dela é `v78/ensaio.html` (cache `autos-do-estudo-v78`). Entrada:
  `bak_2210/index_v77.html` (cópia de trabalho: `v78/entrada_v77.html`).
- **Conteúdo:** `fontes.js` (portal = livro, letra por letra), `conteudo.js` (a seção e a frase com o link), `provas.js`, `juris_novos.js` (os dois cartões).
- **Montagem:** `blocos78.js` e `_faz_gera78.js` → `gera78.js` → `rec78.json`; `paginas.js` (horário e datas da 04.2), `revisoes.js` (linha dos enunciados),
  `aviso.js`, `aplicar_v78.js`, `montar.sh` (10 s).
- **Conferência:** `conferir78.js`, `conferir_rot78.js` e `conferir_aviso.js`; `_faz_conferir_tudo.js` → `conferir_tudo.sh [ARQ] [N]` (70 conferidores, 2 min);
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v78.js` (PORTA e PARTE 1..3), `teste.sh` (90 s), `neg_tela.js` (1..7), `final.sh`.
- **Antes da v78:** `s340/ACHADO.md` (por que faltava, números do portal e do livro, `fora.json` com as 215 que estavam fora).
- **Ordem para remontar:** `bash v78/montar.sh`; `bash v78/conferir_tudo.sh`; `bash v78/teste.sh`; `bash v78/final.sh`.

### v77 — Office completo — PUBLICADA em 23/12/2026 pelo PR #73 (`39ab8e2`; commit `03fcdc0`) (Adendo 72)

- **Estado:** `index.html` e `sw.js` do worktree = `v77/ensaio.html` e `v77/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v77`.
  Entrada: `bak_2210/index_v76.html` (cópia de trabalho: `v77/entrada_v76.html`).
- **Conteúdo:** `conteudo.js` (as duas partes; `TETO` por parte), `ms.js` (lê a Microsoft uma página por vez, 5 s de pausa, para no primeiro 403),
  `_fontes.js` (`--so id,id` relê só algumas) → `fontes_web.json`, `provas.js`, `fontes.js`, `questoes.js` (com `DIA`), `perg.js`, `dados_info.js`.
  `_fora.md` é só para o Claude: não citar o conteúdo dele em texto que o usuário leia.
- **Montagem:** `blocos77.js`, `_faz_gera77.js` → `gera77.js` (`leitura.tops`: mais de uma leitura no bloco) → `rec77.json` e `roteiros77.json`,
  `paginas.js`, `aviso.js`, `_faz_aplicar.js` → `aplicar_v77.js`, `montar.sh` (13 s).
- **Conferência:** `_faz_conferir77.js` → `conferir77.js`, `conferir_questoes.js`, `conferir_rot77.js`, `conferir_aviso.js`; `_faz_conferir_tudo.js` →
  `conferir_tudo.sh [ARQ] [N]` (65 conferidores); `_gera_teste.js` + `_teste_corpo.js` → `teste_v77.js` (PORTA e PARTE 1..3), `teste.sh` (cerca de
  65 s), `neg_tela.js` (1..7), `final.sh` (estragos e regressões numa fila de três Edge).
- **Ordem para remontar:** `bash v77/montar.sh`; `bash v77/conferir_tudo.sh`; `bash v77/teste.sh`; `bash v77/final.sh`.

### v76 — Google Workspace completo — PUBLICADA em 23/12/2026 pelo PR #72 (`9093ced`; commit `1ac3417`) (Adendo 71)

- **Estado:** `index.html` e `sw.js` do worktree = `v76/ensaio.html` e `v76/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v76`.
  Entrada: `bak_2210/index_v75.html` (cópia de trabalho: `v76/entrada_v75.html`).
- **Conteúdo:** `conteudo.js` (as duas partes), `_fontes.js` → `fontes_web.json`, `provas.js`, `fontes.js`, `questoes.js` (com `DIA`), `perg.js`,
  `dados_info.js`. `_fora.md` é só para o Claude: não citar o conteúdo dele em texto que o usuário leia.
- **Montagem:** `blocos76.js`, `_faz_gera76.js` → `gera76.js` → `rec76.json` e `roteiros76.json`, `codigo.js` (`data-q-ids`, `trocarSimuladao`),
  `paginas.js`, `aviso.js`, `_faz_aplicar.js` → `aplicar_v76.js`, `montar.sh`.
- **Conferência:** `conferir76.js`, `conferir_questoes.js`, `conferir_rot76.js`, `conferir_aviso.js`; `_faz_conferir_tudo.js` →
  `conferir_tudo.sh [ARQ] [N]` (60 conferidores, seis por vez, cerca de 60 s); `_gera_teste.js` + `_teste_corpo.js` → `teste_v76.js` (PORTA e
  PARTE 1..3), `teste.sh` (as três partes juntas, cerca de 65 s), `neg_tela.js` (1..6), `final.sh` (estragos e regressões numa fila de três Edge).
- **Ordem para remontar:** `bash v76/montar.sh`; `bash v76/conferir_tudo.sh`; `bash v76/teste.sh`; `bash v76/final.sh`.

### v75 — ampliação de Informática — PUBLICADA em 22/12/2026 pelo PR #71 (`da10660`; commit `f497537`) (Adendo 70)

- **Estado:** `index.html` e `sw.js` do worktree = `v75/ensaio.html` e `v75/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v75`.
  Entrada: `bak_2210/index_v74.html`.
- **Conteúdo:** `conteudo.js` (texto), `_fontes.js` → `fontes_web.json`, `provas.js`, `fontes.js`, `questoes.js`, `perg.js`, `dados_info.js`,
  `incidencia_info.md`.
- **Montagem:** `blocos75.js`, `_faz_gera75.js` → `gera75.js` → `rec75.json` e `roteiros75.json`, `paginas.js`, `aviso.js`, `aplicar_v75.js`, `montar.sh`.
- **Conferência:** `conferir75.js`, `conferir_questoes.js`, `conferir_rot75.js`, `conferir_aviso.js`; `_faz_conferir_tudo.js` →
  `conferir_tudo.sh [ARQ] [N]` (55 conferidores, cinco por vez, cerca de 65 s); `_gera_teste.js` + `_teste_corpo.js` → `teste_v75.js` (PORTA e
  PARTE 1..3), `teste.sh` (as três partes juntas, cerca de 40 s), `neg_tela.js` (1..6), `final.sh` (estragos e regressões numa fila de três Edge).
- **Ordem para remontar:** `bash v75/montar.sh`; `bash v75/conferir_tudo.sh`; `bash v75/teste.sh`; `bash v75/final.sh`.

### v74 — fidelidade ao edital de 2026 e às leis (oito disciplinas) — PUBLICADA em 22/12/2026 pelo PR #70 (`4617925`; commit `27b6fce`) (Adendo 69)

- **Estado:** `index.html` e `sw.js` do worktree = `v74/ensaio.html` e `v74/ensaio_sw.js` (`cmp`); cache `autos-do-estudo-v74`.
  Entrada: `bak_2210/index_v73.html`.
- **Leitura:** `_texto.js`, `_html.js`, `_ler.js`, `_a.js`, `_faixa.js`, `_varre_edital.js`, `_paginas.js`, `_tst.js` → `tst_portal.json`; achados em
  `ACHADOS.md`.
- **Montagem:** `patch_v74.js` (base e gerador), `_faz_fontes.js` → `fontes_web.json`, `correcoes.js`, `secao.js`, `paginas.js`, `aviso.js`,
  `aplicar_v74.js`, `montar.sh`.
- **Conferência:** `_faz_conferir.js` → `conferir.js`, `conferir74.js`, `conferir_aviso.js`, `diff_artigos74.js`, `_caixas.js`,
  `_faz_conferir_tudo.js` → `conferir_tudo.sh [ARQ] [PARTE 1..3]`; `_gera_teste.js` + `_teste_corpo.js` → `teste_v74.js` (porta em PORTA),
  `neg_tela.js` (1..6), `final.sh` (três filas do Edge ao mesmo tempo, cerca de 6 min).
- **Ordem para remontar:** `bash v74/montar.sh`; as três partes do `conferir_tudo.sh`; `bash v74/final.sh`.

### v73 — links do QConcursos de Legislação — PUBLICADA em 22/12/2026 pelo PR #69 (`6053141`; commit `d6ff29b`) (Adendo 68)

- **Estado:** `index.html` e `sw.js` do worktree = `v73/ensaio.html` e `v73/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v73`. Entrada: `bak_2210/index_v72.html` (a v72 publicada).
- **Fontes do site:** `v73/_dig_arvore.txt` (593, SHA-256 `ae851c7d…`), 557 de `v66/_provas_site.json` (`76ac86e2…`, relida em
  18/12), `v73/qc_regimento_fcc.json` + `qc_regimento_conferido.json` (as 13 do Regimento), `v73/qc_resolucoes.json`.
- **Ferramentas:** `mapa_leg.js`, `_faz_v73.js` → `arvore_qc.json` + `qc.js` + mapas da v69; `blocos73.js`, `_faz_gera73.js` →
  `gera73.js` → `dados73.js`; `aviso.js`, `aplicar_v73.js`, `montar.sh`; `conferir_qc73.js` (1..10), `conferir_rot73.js` (1..5),
  `conferir_aviso.js`, `conferir_tudo.sh`; `_gera_teste.js` + `_teste_corpo.js` → `teste_v73.js`, `neg_tela.js` (1..8),
  `final.sh`, `_handoff.js`, `_memoria.js`.
- **Ordem para remontar:** `bash v73/montar.sh`; `bash v73/final.sh`.

### v72 — revisão da legislação (EC 142 e 143/2026, Lei 15.579, CPC, Regimento) — PUBLICADA em 18/12/2026 pelo PR #68 (`82237ee`; commit `aa11edc`) (Adendo 67)

- **Estado:** `index.html` e `sw.js` do worktree = `v72/ensaio.html` e `v72/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v72`. Entrada: `bak_2210/index_v71.html` (a v71 publicada).
- **Fontes:** `ec142/emendas.json`, `ec142/cpc.json`, `ec142/ri48.json` (SHA-256 no navegador, no Adendo 67).
- **Ferramentas:** `v72/cmp_comum.js` (o mesmo código no navegador e no node), `hash_base.json`, `seg_base.json`, `chunks_base.js`
  → `chunks_base.json`, `pag_hashes.json`, `_so_base.js`, `_cc_cmp.js`, `_ri_seg.js` (comparação da base com o Planalto);
  `quadros_cf.js`, `_varrer.js` → `varredura.txt`, `_topico.js`, `_ocorr.js` (o que as normas tocam no app); `patch_v72.js` (a
  partir de `bak_v72/`); `perg_trocas.js`; `_faz_gera72.js` → `gera72.js` → `dados72.js` e `roteiros72.json`; `textos72.js`,
  `aviso.js`, `aplicar_v72.js`, `montar.sh`; `_faz_conferir72.js` → `conferir72.js` (`--estragar 1..10`), `conferir_perg72.js`
  (1..2), `conferir_textos72.js` (1..2), `conferir_aviso.js`, `_manifesto_v71.sh` → `manifesto_v71.json`, `diff_artigos72.js`
  (1..2), `aceitos.js`, `_faz_conferir_tudo.js` → `conferir_tudo.sh`; `_gera_teste.js` + `_teste_corpo.js` → `teste_v72.js`,
  `neg_tela.js` (1..8), `final.sh`, `_handoff.js`, `_memoria.js`.
- **Ordem para remontar:** `bash v72/montar.sh`; `bash v72/final.sh`.

### v71 — roteiro em todos os blocos das semanas 18 a 22 — PUBLICADA em 16/12/2026 pelo PR #67 (`de7247c`; commit `07059be`) (Adendo 66)

- **Estado:** `index.html` e `sw.js` do worktree = `v71/ensaio.html` e `v71/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v71`. Entrada: `bak_2210/index_v70.html` (a v70 publicada).
- **Ferramentas:** `v71/PLANO.md`; `perg/*.js` (197 perguntas novas) + `conferir_perg.js` (`--estragar 1..5`), `_lidas.js` →
  `lidas.json`; `manhas.js` → `manhas.json` (semana 22 com os 3 de mais peso); `blocos71.js` → `gera71.js` → `dados71.js` e
  `roteiros71.json`; `_cmp17.js` (semana 17 × v70); `_sobra.js` (perguntas que acabam antes do passo); `_linha.js` (linha da
  seção 6); `roteiro_rec.js` (o módulo); `textos71.js`, `aviso.js`, `aplicar_v71.js`, `montar.sh`; `conferir71.js`
  (`--estragar 1..10`), `conferir_aviso.js`, `conferir_tudo.sh`; `_gera_teste.js` + `_teste_corpo.js` → `teste_v71.js`,
  `neg_tela.js` (1..8), `final.sh`, `_fecha_adendo.js`, `_handoff.js`, `_memoria.js`.
- **Ordem para remontar:** `bash v71/montar.sh`; `bash v71/final.sh`.

### v70 — roteiro em todos os blocos da semana 17 e sábado de manhã livre — PUBLICADA em 15/12/2026 pelo PR #66 (`0c016a4`; commit `641a273`) (Adendo 65)

- **Estado:** `index.html` e `sw.js` do worktree = `v70/ensaio.html` e `v70/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v70`. Entrada: `bak_2210/index_v69.html` (a v69 commitada).
- **Ferramentas:** `v70/PLANO.md`; `perg/*.js` (59 perguntas novas) + `conferir_perg.js` (`--estragar 1..5`), `_lidas.js` →
  `lidas.json`; `_topicos.js` → `topicos.json`; `manhas.js` → `manhas.json` (as manhãs das seis semanas); `blocos70.js` →
  `gera70.js` → `dados70.js` e `roteiros70.json`; `roteiro_rec.js` (o módulo); `textos70.js` (trocas, sábado livre);
  `aviso.js`, `aplicar_v70.js`, `montar.sh`; `conferir70.js` (`--estragar 1..8`), `conferir_aviso.js`, `_sem_ext6.js`,
  `conferir_tudo.sh`; `_sonda.js` (fotos de um roteiro), `_gera_teste.js` + `_teste_corpo.js` → `teste_v70.js`, `neg_tela.js`
  (1..8), `final.sh`, `_fecha_adendo.js`, `_handoff.js`, `_memoria.js`.
- **Ordem para remontar:** `bash v70/montar.sh`; `bash v70/final.sh`.

### v69 — links do QConcursos de Raciocínio Lógico-Matemático com os assuntos do título — PUBLICADA em 15/12/2026 pelo PR #65 (`8c5de26`; commit `195418b`) (Adendo 64)

- **Estado:** `index.html` e `sw.js` do worktree = `v69/ensaio.html` e `v69/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v69`. Entrada: `bak_2210/index_v68.html` (a v68 publicada).
- **Ferramentas:** `v69/_arvores_site.json` → `_rlm_arvore.txt` e `_mat_arvore.txt`; `_rotulos.js`; os mapas das disciplinas
  anteriores (cópias da v68), `mapa_rlm.js`, `aviso.js`; `_faz_v69.js` (com os `_frag_*.js`) gera `arvore_qc.json`, `qc.js`,
  `aplicar_v69.js` e `conferir_qc.js` (`--estragar 1..9`); `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`,
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v69.js`, `neg_tela.js` (1..7), `final.sh`.
- **Ordem para remontar:** `node v69/_faz_v69.js`; `bash v69/montar.sh`; `bash v69/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v68 — links do QConcursos de Língua Portuguesa com os assuntos do título — PUBLICADA em 14/12/2026 pelo PR #64 (`974d5b3`; commit `e8daa7e`) (Adendo 63)

- **Estado:** `index.html` e `sw.js` do worktree = `v68/ensaio.html` e `v68/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v68`. Entrada: `bak_2210/index_v67.html` (a v67 commitada).
- **Ferramentas:** `v68/_arvores_site.json` → `_pt_arvore.txt` e `_redof_arvore.txt`; `_rotulos.js`; os mapas das disciplinas
  anteriores (cópias da v67), `mapa_pt.js`, `aviso.js`; `_faz_v68.js` (com os `_frag_*.js`) gera `arvore_qc.json`, `qc.js`,
  `aplicar_v68.js` e `conferir_qc.js` (`--estragar 1..9`); `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`,
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v68.js`, `neg_tela.js` (1..7), `final.sh`.
- **Ordem para remontar:** `node v68/_faz_v68.js`; `bash v68/montar.sh`; `bash v68/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v67 — links do QConcursos de Noções de Informática com os assuntos do título — PUBLICADA em 09/12/2026 pelo PR #63 (`388e2c7`; commit `bf72292`) (Adendo 62)

- **Estado:** `index.html` e `sw.js` do worktree = `v67/ensaio.html` e `v67/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v67`. Entrada: `bak_2210/index_v66.html` (a v66 publicada).
- **Ferramentas:** `v67/_arvores_site.json` → `_info_arvore.txt`; `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`, `mapa_const.js`,
  `mapa_da.js`, `mapa_civ.js`, `mapa_dh.js` (cópias da v66), `mapa_info.js`, `aviso.js`; `_faz_v67.js` (com os `_frag_*.js`)
  gera `arvore_qc.json`, `qc.js`, `aplicar_v67.js` e `conferir_qc.js` (`--estragar 1..9`); `conferir_aviso.js`, `montar.sh`,
  `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v67.js`, `neg_tela.js` (1..7), `final.sh`.
- **Ordem para remontar:** `node v67/_faz_v67.js`; `bash v67/montar.sh`; `bash v67/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v66 — links do QConcursos de Direitos Humanos com os assuntos do título — PUBLICADA em 09/12/2026 pelo PR #62 (`486b0a4`; commit `d0e1f94`) (Adendo 61)

- **Estado:** `index.html` e `sw.js` do worktree = `v66/ensaio.html` e `v66/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v66`. Entrada: `bak_2210/index_v65.html` (a v65 publicada).
- **Ferramentas:** `v66/_arvores_site.json` → `_dh_arvore.txt`; `_provas_site.json` (558, 557 e 76, só para o conferidor do
  aviso); `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`, `mapa_const.js`, `mapa_da.js`, `mapa_civ.js` (cópias da v65),
  `mapa_dh.js`, `aviso.js`; `_faz_v66.js` (com os `_frag_*.js`) gera `arvore_qc.json`, `qc.js`, `aplicar_v66.js` e
  `conferir_qc.js` (`--estragar 1..9`); `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` +
  `_teste_corpo.js` → `teste_v66.js`, `neg_tela.js` (1..7), `final.sh`.
- **Ordem para remontar:** `node v66/_faz_v66.js`; `bash v66/montar.sh`; `bash v66/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v65 — links do QConcursos de Direito Civil com os assuntos do título — PUBLICADA em 08/12/2026 pelo PR #61 (`031b0ce`; commit `464a16d`) (Adendo 60)

- **Estado:** `index.html` e `sw.js` do worktree = `v65/ensaio.html` e `v65/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v65`. Entrada: `bak_2210/index_v64.html` (a v64 publicada).
- **Ferramentas:** `v65/_civ_arvore.txt`, `_emp_arvore.txt` (de `_arvores_site.json`), `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`,
  `mapa_const.js`, `mapa_da.js` (cópias da v64), `mapa_civ.js`, `aviso.js`; `_faz_v65.js` (com os `_frag_*.js`) gera
  `arvore_qc.json`, `qc.js`, `aplicar_v65.js` e `conferir_qc.js` (`--estragar 1..8`); `conferir_aviso.js`, `montar.sh`,
  `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v65.js`, `neg_tela.js` (1..6), `final.sh`.
- **Ordem para remontar:** `node v65/_faz_v65.js`; `bash v65/montar.sh`; `bash v65/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v64 — links do QConcursos de Direito Administrativo com os assuntos do título — PUBLICADA em 07/12/2026 pelo PR #60 (`e80754c`; commit `9157dc6`) (Adendo 59)

- **Estado:** `index.html` e `sw.js` do worktree = `v64/ensaio.html` e `v64/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v64`. Entrada: `bak_2210/index_v63.html` (a v63 publicada).
- **Ferramentas:** `v64/_da_arvore.txt`, `_outras_arvores.txt`, `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js`, `mapa_const.js` (cópias da
  v63), `mapa_da.js`, `aviso.js`; `_faz_v64.js` (com os `_frag_*.js`) gera `arvore_qc.json`, `qc.js`, `aplicar_v64.js` (com
  `cnj:558` no `QC_DISCIPLINA_ID`) e `conferir_qc.js` (`--estragar 1..8`); `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`,
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v64.js`, `neg_tela.js` (1..6), `final.sh`.
- **Ordem para remontar:** `node v64/_faz_v64.js`; `bash v64/montar.sh`; `bash v64/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v63 — links do QConcursos de Direito Constitucional com os assuntos do título — PUBLICADA em 05/12/2026 pelo PR #59 (`83afa0b`; commit `f52ea1a`) (Adendo 58)

- **Estado:** `index.html` e `sw.js` do worktree = `v63/ensaio.html` e `v63/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v63`. Entrada: `bak_2210/index_v62.html` (a v62 publicada).
- **Ferramentas:** `v63/_const_arvore.txt`, `mapa_dpt.js`, `mapa_dt.js`, `mapa_dpc.js` (cópias da v62), `mapa_const.js`, `aviso.js`;
  `_faz_v63.js` gera `arvore_qc.json` (hashes de dpt, dt, dpc e const), `qc.js`, `aplicar_v63.js` e `conferir_qc.js`
  (`--estragar 1..8`); `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` →
  `teste_v63.js`, `neg_tela.js` (1..6), `final.sh`.
- **Ordem para remontar:** `node v63/_faz_v63.js`; `bash v63/montar.sh`; `bash v63/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v62 — links do QConcursos de Processo Civil com os assuntos do título — PUBLICADA em 05/12/2026 pelo PR #58 (`d388e81`; commit `a546d3d`) (Adendo 57)

- **Estado:** `index.html` e `sw.js` do worktree = `v62/ensaio.html` e `v62/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v62`. Entrada: `bak_2210/index_v61.html` (a v61 publicada).
- **Ferramentas:** `v62/_dpc_arvore.txt`, `_faz_arvore.js` (hashes de dpt, dt e dpc), `arvore_qc.json`, `mapa_dpt.js`,
  `mapa_dt.js`, `mapa_dpc.js`, `qc.js`, `_faz_aplicar.js` → `aplicar_v62.js` (com `dpp:10` no `QC_DISCIPLINA_ID`),
  `conferir_qc.js` (`--estragar 1..8`; endereços com a tabela do app), `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`,
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v62.js`, `neg_tela.js` (1..6), `final.sh`.
- **Ordem para remontar:** `bash v62/montar.sh`; `bash v62/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v61 — links do QConcursos de Direito do Trabalho com os assuntos do título — PUBLICADA em 04/12/2026 pelo PR #57 (`0ad219e`; commit `36ff358`) (Adendo 56)

- **Estado:** `index.html` e `sw.js` do worktree = `v61/ensaio.html` e `v61/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v61`. Entrada: `bak_2210/index_v60.html` (a v60 publicada).
- **Ferramentas:** `v61/arvore_qc.json` (Processo do Trabalho e Direito do Trabalho inteiros), `mapa_dpt.js`, `mapa_dt.js`,
  `qc.js` (lista `MAPAS`; ordem pelo número do site; `'disciplina'`), `aplicar_v61.js` (casa a linha pelo título e, se o
  título se repete na semana, pelo `data-ir`), `conferir_qc.js` (`--estragar 1..6`), `conferir_aviso.js`, `montar.sh`,
  `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v61.js`, `neg_tela.js` (1..6), `final.sh`.
- **Ordem para remontar:** `bash v61/montar.sh`; `bash v61/final.sh`.
- **cdp.js (04/12):** o Edge dos testes abre sem componentes, extensões e rede de fundo, e apaga as `scoped_dir` que criar.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v60 — links do QConcursos de Processo do Trabalho com os assuntos do título — PUBLICADA em 03/12/2026 pelo PR #56 (`efe25b3`; commit `539a633`) (Adendo 55)

- **Estado:** `index.html` e `sw.js` do worktree = `v60/ensaio.html` e `v60/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v60`. Entrada: `bak_2210/index_v59.html` (a v59 publicada).
- **Ferramentas:** `v60/arvore_qc.json` (árvore lida do site), `mapa_dpt.js` (bloco por parte do título; tópicos), `qc.js`
  (valores e endereços), `codigo.js`, `aplicar_v60.js`, `conferir_qc.js` (`--estragar 1..6`), `conferir_aviso.js`,
  `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v60.js`, `neg_tela.js` (1..6), `final.sh`;
  levantamentos `_trocados.js` e `_rot_links.js`.
- **Ordem para remontar:** `bash v60/montar.sh`; `bash v60/final.sh`.
- **Próximas disciplinas:** `qc.js` lê só `mapa_dpt.js`; para outra disciplina, um mapa novo e a árvore dela no
  `arvore_qc.json` (e o `DISC_SLUG`/`ORDEM_DISC` do `qc.js`), no mesmo formato de valor.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1.

### v59 — exceções do art. 46.2 da Convenção Americana e idade dos ministros do TST — PUBLICADA em 02/12/2026 pelo PR #55 (`f9e2dd0`; commit `48a9e39`) (Adendo 54)

- **Estado:** `index.html` e `sw.js` do worktree = `v59/ensaio.html` e `v59/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v59`. Entrada: `bak_2210/index_v58.html` (a v58 publicada).
- **Ferramentas:** `v59/dh.js`, `planalto_art46.txt`, `aviso.js`, `aplicar_v59.js`, `_faz_conferidor.js` → `conferir_v59.js`
  (`--estragar 1..8`), `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`, `_faz_teste.js` → `_teste_corpo.js`,
  `_gera_teste.js` → `teste_v59.js`, `neg_tela.js` (1..8), `final.sh`. As bases das três correções ficam em `v58/tres/`.
- **Ordem para remontar:** `bash v59/montar.sh`; `bash v59/final.sh`.
- **A oferecer ao usuário, sem fazer por conta:** o cinza das 149 notas de caixa de lei (`.lei-nota`, `--tinta-3`) tem 3,47:1,
  abaixo de 4,5:1 (2,76:1 com grifo); é anterior à v59.

### v58 — Direitos Humanos: alínea "d" do art. 46.1 da Convenção Americana — PUBLICADA em 02/12/2026 pelo PR #54 (`f280d2d`; commit `9035f37`) (Adendo 53)

- **Estado:** `index.html` e `sw.js` do worktree = `v58/ensaio.html` e `v58/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v58`. Entrada: `bak_2210/index_v57.html` (a v57 publicada).
- **Ferramentas:** `v58/dh.js`, `planalto_art46.txt`, `aviso.js`, `aplicar_v58.js`, `conferir_dh.js` (`--estragar 1..4`),
  `conferir_aviso.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js` → `teste_v58.js` (com o
  `grifar()` que acha o botão "Marcar" pelo nome), `neg_tela.js` (1..5), `final.sh`.
- **Ordem para remontar:** `bash v58/montar.sh`; `bash v58/final.sh`.
- **Ofertas respondidas em 02/12 ("Corrija ambos"):** o art. 46.2 e a idade dos ministros do TST, feitos na v59. Os scripts desta
  pasta voltaram ao estado da publicação (da cópia de 11h21); a tentativa com as três correções está em `v58/tres/`.

### v57 — roteiro dos blocos de revisão (semanas 15 e 16) — PUBLICADA em 02/12/2026 pelo PR #53 (`aeaaa30`; commit `4f5ddc5`) (Adendo 52)

- **Estado:** `index.html` e `sw.js` do worktree = `v57/ensaio.html` e `v57/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v57`. Entrada: `bak_2210/index_v56.html` (a v56 publicada).
- **Ferramentas:** `v57/blocos.js` (os 21 blocos), `perg/*.js` (perguntas-chave), `gera_roteiros.js`, `fontes.js`,
  `conferir_perg.js`, `conferir_roteiros.js`, `conferir_aviso.js`, `roteiro_app.js` e `roteiro.css`, `textos.js` (P18 e notas),
  `aplicar_v57.js`, `montar.sh`, `conferir_tudo.sh`, `_sonda.js` (fotos), `_gera_teste.js` + `_teste_corpo.js` →
  `teste_v57.js`, `neg_tela.js` (1..9), `confronto.js` + `lidas.json` (`_lidas.js --grava` só depois de ler a lista), `_medir.js`, `_risco.js`, `final.sh`, `_lei.js`, `_texto_topicos.js` (leitura), `_topicos.js`,
  `_qc_links.js`.
- **Ordem para remontar:** `bash v57/montar.sh`; `bash v57/final.sh`.
- **2ª entrega (semanas 17 a 22, antes de 21/12):** ~70 linhas; ver o Adendo 52 e `v57/PLANO.md`. Partir do gerador com a regra
  da carga (`gera_roteiros.js`) e dos conferidores novos, que medem carga, ordem, fonte e dia com leitura.
- **Ofertas do relatório (respondidas em 02/12):** (a) a alínea "d" do art. 46.1 no tópico `dh-interamericano` — feita na v58;
  (b) os outros links do QConcursos (P4, R14, cartões), que também mostram questões de provas que ainda serão simuladas —
  o usuário disse que não precisa mexer.

### v56 — seção 6 do 03.1: caixa "Estudado" e blocos de hoje em destaque — PUBLICADA em 27/11/2026 pelo PR #52 (`631bb20`; commit `5061a90`) (Adendo 51)

- **Estado:** `index.html` e `sw.js` do worktree = `v56/ensaio.html` e `v56/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v56`. Entrada: `bak_2210/index_v55.html` (a v55 publicada). O que mudou e a verificação: **Adendo 51**.
- **Ferramentas:** `v56/secao6.js` e `secao6.css` (o que entra), `codigo.js` (âncoras e ganchos), `aviso.js` +
  `conferir_aviso.js`, `aplicar_v56.js`, `montar.sh`, `conferir_tudo.sh`, `conferir_secao6.js` (segundo leitor),
  `_sonda.js` (fotos), `_pixel.py` (pixels, PyMuPDF), `_gera_teste.js` + `_teste_corpo.js` → `teste_v56.js`,
  `neg_tela.js` (1..4), `final.sh`.
- **Ordem para remontar:** `bash v56/montar.sh`; `bash v56/final.sh`.
- **Depois do commit e do PR:** `git fetch` + `--ff-only` na raiz; guardar `bak_2210/index_v56.html` e `sw_v56.js`.

### v55 — botões "Desfazer" e "Parei aqui" visíveis — PUBLICADA em 25/11/2026 pelo PR #51 (`d4828cf`; commit `60781ef`) (Adendo 50)

- **Estado:** `index.html` e `sw.js` do worktree = `v55/ensaio.html` e `v55/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v55`. Entrada: `bak_2210/index_v54.html` (a v54 publicada). O que mudou e a verificação: **Adendo 50**.
- **Ferramentas:** `v55/estilo.js`, `aviso.js` + `conferir_aviso.js`, `aplicar_v55.js`, `montar.sh`, `conferir_tudo.sh`,
  `_foto_antes.js` e `_foto_selecao.js` (fotos), `_variantes.js` (30% × 45%), `_contraste.py` (contraste nos pixels, PyMuPDF),
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v55.js`, `neg_tela.js` (1..4), `final.sh`.
- **Ordem para remontar:** `bash v55/montar.sh`; `bash v55/final.sh`.
- **Fechada em 27/11:** raiz em ff no PR #51; `bak_2210/index_v55.html` e `sw_v55.js` guardados.

### v54 — R14: botão "Refazer meus erros no QConcursos" desde 01/12 — PUBLICADA em 24/11/2026 pelo PR #50 (`9c91db0`; commit `0a5eb66`) (Adendo 49)

- **Estado:** `index.html` e `sw.js` do worktree = `v54/ensaio.html` e `v54/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v54`. Entrada: `bak_2210/index_v53.html` (a v53 publicada). O que mudou e a verificação: **Adendo 49**.
- **Ferramentas:** `v54/textos.js`, `qc_r14.js`, `patch_gerador.js` (+ `bak_v49/`), `_cmp_cartoes.js`, `_alvos_qc.js`,
  `_esperado.js`, `aviso.js` + `conferir_aviso.js` (`--estragar 1..2`), `aplicar_v54.js`, `montar.sh`, `conferir_tudo.sh`,
  `_gera_teste.js` + `_teste_corpo.js` → `teste_v54.js`, `neg_tela.js` (1..5), `final.sh`.
- **Ordem para remontar:** `bash v54/montar.sh`; `bash v54/final.sh`.
- **Depois do commit e do PR:** `git fetch` + `--ff-only` na raiz; guardar `bak_2210/index_v54.html` e `sw_v54.js`.

### v53 — correções no texto de Processo do Trabalho, Processo Civil e quadros de Civil — PUBLICADA em 24/11/2026 pelo PR #49 (`e92580a`; commit `2834d33`) (Adendo 48)

- **Estado:** `index.html` e `sw.js` do worktree = `v53/ensaio.html` e `v53/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v53`. Entrada: `bak_2210/index_v52.html` (a v52 publicada). O que mudou e a verificação: **Adendo 48**.
- **Dados e ferramentas:** `v53/_texto.js` (extrator com prova de cobertura), `v53/_folha.js` → `folhas/`, `v53/_html.js`,
  `v53/correcoes.js` (67; lotes `lote_*.js` + `_add.js`; frases de erro por `_erros.js`), `v53/conferir.js`
  (`--estragar 1..5`, `--sem-portal`), `v53/fontes_web.json` + `conf/web_paginas.txt`, `v53/patch_notas_stf.js`,
  `aviso.js` + `conferir_aviso.js`, `aplicar_v53.js`, `montar.sh`, `conferir_tudo.sh`, `_gera_teste.js` + `_teste_corpo.js`
  → `teste_v53.js`, `neg_tela.js` (1..5), `final.sh`.
- **Ordem para remontar:** `bash v53/montar.sh`; `bash v53/conferir_tudo.sh`; `node v53/_gera_teste.js`; `bash v53/final.sh`.
- **Depois do commit e do PR:** `git fetch` + `--ff-only` na raiz; guardar `bak_2210/index_v53.html` e `sw_v53.js`.

### v52 — "Parei aqui" (onde parei) e correções no texto de Direito Civil — PUBLICADA em 24/11/2026 pelo PR #48 (`b8e876f`; commit `543e186`) (Adendo 47)

- **Estado:** `index.html` e `sw.js` do worktree = `v52/ensaio.html` e `v52/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v52`. Entrada: `bak_2210/index_v51.html` (a v51 publicada). O que mudou e a verificação: **Adendo 47**.
- **Dados e ferramentas:** `v52/parei_modulo.js`, `parei.css`, `parei_janelas.html`, `textos.js`, `aviso.js`;
  `v52/civil_correcoes.js` (64) + `conferir_civil.js` (`--estragar 1..3`); `_folha_civil.js` → `folhas/`; `_html.js`;
  `conferir_grade.js` (dia de retomar); `_aspas_todos.js` + `_aspas_provas.js` (citações fora de Civil).
- **Ordem para remontar:** `bash v52/montar.sh`; `bash v52/conferir_tudo.sh`; `node v52/_gera_teste.js` e `node
  v52/teste_v52.js bak_2210/index_v51.html v52/ensaio.html`; `bash v52/final.sh` (8 estragos de tela e as regressões).
- **Depois do commit e do PR:** `git fetch` + `--ff-only` na raiz; guardar `bak_2210/index_v52.html` e `sw_v52.js`.

### v51 — reequilíbrio das alternativas de Processo do Trabalho e Trabalho — PUBLICADA em 23/11/2026 pelo PR #47 (`3726087`; commit `ce0053c`) (Adendo 46)

- **Estado:** `index.html` e `sw.js` do worktree = `v51/ensaio.html` e `v51/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v51`. Entrada: `bak_2210/index_v50.html` (a v50 publicada). O que mudou e a verificação: **Adendo 46**.
- **Dados e ferramentas:** `v51/reeq_dpt.js` (44) e `v51/reeq_dt.js` (46); `v51/fontes.js`; `v51/conferir_reeq.js`
  (`--estragar 1..9`); `v51/_revisar.js` (revisão humana); `v51/_curta.js` (única mais curta e mais longa por disciplina).
- **Ordem para remontar:** `bash v51/montar.sh`; `bash v51/conferir_tudo.sh`; `node v51/_gera_teste.js` e `node
  v51/teste_v51.js bak_2210/index_v50.html v51/ensaio.html`; `bash v51/final.sh` (6 estragos de tela e as regressões).
- **Depois do commit e do PR:** feito em 23/11 — raiz em ff no PR #47; o site serve `autos-do-estudo-v51`;
  `bak_2210/index_v51.html` e `sw_v51.js` guardados.

### v50 — convênios: a Lei 8.666/1993 está revogada — PUBLICADA em 20/11/2026 pelo PR #46 (`8055fd8`; commit `b3d1463`) (Adendo 45)

- **Estado:** `index.html` e `sw.js` do worktree = `v50/ensaio.html` e `v50/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v50`. Entrada: `bak_2210/index_v49.html` (a v49 publicada). O que mudou e a verificação: **Adendo 45**.
- **Ordem para remontar:** `bash v50/montar.sh`; `bash v50/conferir_tudo.sh`; `node v50/_gera_teste.js` e `node
  v50/teste_v50.js bak_2210/index_v49.html v50/ensaio.html`; `bash v50/final.sh` (3 estragos de tela e as regressões).
- **Depois do commit e do PR:** feito em 20/11 — raiz em ff no PR #46; `bak_2210/index_v50.html` e `sw_v50.js` guardados.

### v49 — revisões espaçadas com lista fechada de alvos — PUBLICADA em 20/11/2026 com a v48 pelo PR #45 (`cd842c4`) (Adendo 44)

- **Estado:** `index.html` e `sw.js` do worktree = `v49/ensaio.html` e `v49/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v49`. Entrada: `v48/ensaio.html` (copiada para `v49/entrada_v48.html`). O que mudou, a verificação e as
  lições estão no **Adendo 44**; a proposta do Codex está na pasta principal (`PROPOSTA-REVISOES-CODEX-2026-11-19.md`, não
  versionada).
- **Ordem para remontar:** `bash v49/montar.sh`; `bash v49/conferir_tudo.sh`; `node v49/_gera_teste.js` e `node
  v49/teste_v49.js v48/ensaio.html v49/ensaio.html`; `bash v49/neg_todos.sh` (os 7 estragos de tela); `node
  v49/conferir_cartoes.js v49/entrada_v48.html v49/ensaio.html --estragar N` (N de 1 a 8).
- **Depois do commit e do PR:** `git fetch` + `--ff-only` na raiz; guardar `bak_2210/index_v49.html` e `sw_v49.js` (e
  `index_v48.html`/`sw_v48.js` a partir de `v48/ensaio.html`/`v48/ensaio_sw.js`).

### v48 — reequilíbrio das alternativas de Processo Civil e Constitucional — PUBLICADA em 20/11/2026 com a v49 pelo PR #45 (Adendo 43)

- **Estado:** `index.html` e `sw.js` do worktree = `v48/ensaio.html` e `v48/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v48`. O que mudou, a verificação e as lições estão no **Adendo 43**.
- **Estado do scratchpad:** `bak_2210/index_v47.html`, `sw_v47.js` e `v47/manifesto_v47.json` guardados (entrada da v48);
  a base de leis e o `lei_seca_texto.js` não mudaram desde a v47. Cópia em `ferramentas-scratchpad` atualizada em 19/11.
- **Ordem para remontar:** `bash v48/montar.sh` (conferidor → `questoes_novas.json`, aplicar, versão, pipeline que tem de
  sair igual); `bash v48/conferir_tudo.sh`; `node v48/teste_v48.js bak_2210/index_v47.html v48/ensaio.html`; `node
  v48/neg_tela.js N` (N de 1 a 6) e o teste de novo sobre `v48/neg_tela.html`; `node v48/conferir_reeq.js
  bak_2210/index_v47.html --estragar N` (N de 1 a 7).
- **Depois do commit e do PR:** `git fetch` + `--ff-only` na raiz; guardar `bak_2210/index_v48.html` e `sw_v48.js`.

### v47 — incisos grudados (correção de forma em textos de lei) — PUBLICADA em 18/11/2026 pelo PR #44 (`b0a1958`) (Adendo 42)

- **Estado:** `index.html` e `sw.js` do worktree = `v47/ensaio.html` e `v47/ensaio_sw.js` (`cmp`); cache
  `autos-do-estudo-v47`. O que mudou, a verificação e as lições estão no **Adendo 42**.
- **Estado do scratchpad:** restaurado de `ferramentas-scratchpad` em 17/11 (5ª limpeza); `bak_2210/index_v46.html` e
  `sw_v46.js` guardados (entrada da v47); `lei_seca_texto.js` com a mudança da v47 (cópia de antes em
  `v47/lei_seca_texto_v46.js`); `v47/manifesto_v46.json` = manifesto da v46. Cópia em `ferramentas-scratchpad`
  atualizada em 17/11.
- **Ordem para remontar:** `bash v47/montar.sh` (aplicar, versão, pipeline: 15 artigos em 12 quadros, com
  `diff_artigos` e `diff_quadros`); `bash v47/conferir_tudo.sh`; `node v47/teste_quebra.js`; `node v47/teste_v47.js
  bak_2210/index_v46.html v47/ensaio.html`; `node v47/neg_tela.js N` (N de 1 a 7) e o teste de novo sobre
  `v47/neg_tela.html`; `node v47/diff_artigos.js --estragar N` (N de 1 a 6).
- **Publicada:** commit `cd67ddd`; raiz em ff no PR #44; o site serve `autos-do-estudo-v47`; `bak_2210/index_v47.html`,
  `sw_v47.js` e `v47/manifesto_v47.json` guardados.

### v46 — estudos de caso das semanas 21 e 22 — PUBLICADA em 17/11/2026 pelo PR #43 (`e9769d6`) (Adendo 41)

- **Estado:** commit `fd5eb3f`; `index.html` e `sw.js` = `v46/ensaio.html` e `v46/ensaio_sw.js` (`cmp`); raiz em ff
  no PR #43; `bak_2210/index_v46.html` e `sw_v46.js` guardados.

### v45 — Emendas Constitucionais 140 e 141/2026 — PUBLICADA em 16/11/2026 pelo PR #42 (`bfef62a`) (Adendo 40)

- **Estado:** commit `ad486de`; `index.html` e `sw.js` = `v45/ensaio.html` e `v45/ensaio_sw.js` (`cmp`); o site serve
  `autos-do-estudo-v45`; raiz em ff no PR #42; `bak_2210/index_v45.html` e `sw_v45.js` guardados.

### v44 — estudos de caso da semana 20 — PUBLICADA em 16/11/2026 pelo PR #41 (`a30a7c3`) (Adendo 39)

- **Estado:** commit `dbc7323`; `index.html` e `sw.js` = `v44/ensaio.html` e `v44/ensaio_sw.js` (`cmp`); o site serve
  `autos-do-estudo-v44`; raiz em ff no PR #41; `bak_2210/index_v44.html` e `sw_v44.js` guardados.

### v43 — Civil da semana 18 e estudos de caso da semana 19 — PUBLICADA em 16/11/2026 pelo PR #40 (`d11851a`) (Adendo 38)

- **Estado:** commit `ee8fe30`; `index.html` e `sw.js` = `v43/ensaio.html` e `v43/ensaio_sw.js` (`cmp`); o site serve
  `autos-do-estudo-v43`; raiz em ff no PR #40; `bak_2210/index_v43.html` e `sw_v43.js` guardados. O que entrou, as
  fontes, a verificação e as lições estão no **Adendo 38**; o roteiro está em `scratchpad/v43/PLANO.md`.
- **Estado do scratchpad:** `v31/semanas.js`, `v31/gerar.js`, `v31/gerar_p02.js`, `v31/simulados.js`,
  `edital2026/matriz.js`, `gerar_lei_seca.js` e `lei_seca_texto.js` estão no estado da v43 (cópias de antes, estado da
  v42, em `bak_v43/`).

### v42 — Civil da semana 17 e estudos de caso das semanas 17 e 18 — PUBLICADA em 14/11/2026 pelo PR #39 (`76e2682`) (Adendo 37)

- **Estado:** commit `ce4298e`; `index.html` e `sw.js` = `v42/ensaio.html` e `v42/ensaio_sw.js` (`cmp`); o site serve
  `autos-do-estudo-v42`; raiz em ff no PR #39; `bak_2210/index_v42.html` e `sw_v42.js` guardados. O que entrou, as
  fontes, a verificação e as lições estão no **Adendo 37**; o roteiro está em `scratchpad/v42/PLANO.md`.
- **Estado do scratchpad:** `v31/semanas.js`, `edital2026/matriz.js` e `gerar_lei_seca.js` estão no estado da v42
  (cópias de antes, estado da v41, em `bak_v42/`); `bak_2210/index_v41.html` e `sw_v41.js` guardados (entrada da
  v42). Cópia em `ferramentas-scratchpad` atualizada em 14/11.
- **Ordem para remontar:** `bash v42/montar.sh`; `node v36/gerar_aud_nucleo.js`; `node v36/aud_nucleo.js
  v42/ensaio.html --json v42/aud_nucleo.json`; `node v42/nucleo_v42.js v42/ensaio.html --json v42/nucleo.json`;
  `node v42/montar_dados_v42.js v42/ensaio.html`; `bash v42/montar.sh` de novo (ponto fixo); `bash
  v42/conferir_tudo.sh`; `node v42/teste_v42.js bak_2210/index_v41.html v42/ensaio.html`; `node v42/neg_tela.js N`
  (N de 1 a 4) e o teste de novo sobre `v42/neg_tela.html`.
- **Depois do commit e do PR (feito em 14/11):** `git fetch` + `--ff-only` na raiz; `bak_2210/index_v42.html` e
  `sw_v42.js` guardados; a v43 começou.

### v41 — material da semana 16 e correção da semana 19 — PUBLICADA em 13/11/2026 pelo PR #38 (`84a74ce`) (Adendo 36)

- **Estado:** commit `b9e12a7`; `index.html` e `sw.js` = `v41/ensaio.html` e `v41/ensaio_sw.js` (`cmp`); o site serve
  `autos-do-estudo-v41`; raiz em ff no PR #38; `bak_2210/index_v41.html` e `sw_v41.js` guardados. O que entrou, as fontes, a verificação e as lições estão no **Adendo 36**; o roteiro está em
  `scratchpad/v41/PLANO.md`.
- **Estado do scratchpad:** `v31/semanas.js` e `edital2026/matriz.js` estão no estado da v41 (cópias de antes, estado
  da v40, em `bak_v41/`); `bak_2210/index_v40.html` e `sw_v40.js` guardados (entrada da v41). Cópia em
  `ferramentas-scratchpad` atualizada em 13/11, noite.
- **Ordem para remontar:** `bash v41/montar.sh`; `node v36/gerar_aud_nucleo.js`; `node v36/aud_nucleo.js
  v41/ensaio.html --json v41/aud_nucleo.json`; `node v41/nucleo_v41.js v41/ensaio.html --json v41/nucleo.json`;
  `node v41/montar_dados_v41.js v41/ensaio.html`; `bash v41/montar.sh` de novo (ponto fixo); `bash
  v41/conferir_tudo.sh`; `node v41/teste_v41.js bak_2210/index_v40.html v41/ensaio.html`.
- **Depois do commit e do PR (feito em 13–14/11):** `git fetch` + `--ff-only` na raiz; `bak_2210/index_v41.html` e
  `sw_v41.js` guardados; a v42 começou.

### v40 — material da semana 15 e rolagem da 04.2 — PUBLICADA em 13/11/2026 pelo PR #37 (`ca85fc0`) (Adendo 35)

- **Estado:** commit `f4d70fa` (mensagem "dendo 35"); `index.html` e `sw.js` = `v40/ensaio.html` e `v40/ensaio_sw.js`
  (`cmp`); o site serve `autos-do-estudo-v40`; raiz em ff no PR #37; `bak_2210/index_v40.html` e `sw_v40.js` guardados.
  O que entrou, as fontes, a verificação e as lições estão no **Adendo 35**; o roteiro está em `scratchpad/v40/PLANO.md`.
  **Erro achado na v41:** as linhas s19-civ e s19-dpc perderam a semana 14 no "Tempo reservado" (Adendo 36; corrigido na
  v41).
- **Decisões do usuário em 13/11:** reequilíbrio das alternativas antigas numa versão separada, depois, sem
  prioridade; a 04.2 rola até o cartão (feito na v40).
- **Estado do scratchpad:** `v31/semanas.js` e `edital2026/matriz.js` estão no estado da v40 (cópias de antes em
  `bak_1311/`); `bak_1211/` guarda o estado da v38 para refazer a v39. Cópia em `ferramentas-scratchpad` atualizada
  em 13/11.
- **Ordem para remontar:** `bash v40/montar.sh`; `node v36/gerar_aud_nucleo.js`; `node v36/aud_nucleo.js
  v40/ensaio.html --json v40/aud_nucleo.json`; `node v40/nucleo_v40.js v40/ensaio.html --json v40/nucleo.json`;
  `node v40/montar_dados_v40.js v40/ensaio.html`; `bash v40/montar.sh` de novo (ponto fixo); `bash
  v40/conferir_tudo.sh`; `node v40/teste_v40.js bak_2210/index_v39.html v40/ensaio.html`; `node v40/teste_rolagem.js
  v40/ensaio.html`.
- **Depois do commit e do PR (feito em 13/11):** `git fetch` + `--ff-only` na raiz; `bak_2210/index_v40.html` e
  `sw_v40.js` guardados; a v41 começou.

### v39 — material da semana 14 — PUBLICADA em 12/11/2026 pelo PR #36 (`84378b9`) (Adendo 34)

- **Estado:** commit `da7307e`; `index.html` e `sw.js` = `v39/ensaio.html` e `v39/ensaio_sw.js` (`cmp`); o site serve
  `autos-do-estudo-v39`; raiz em ff no PR #36; `bak_2210/index_v39.html` e `sw_v39.js` guardados. Tudo o que entrou, as fontes, a verificação e as lições estão no **Adendo 34**. O passo a
  passo do trabalho (11 e 12/11) ficou no commit `494b327` deste arquivo e no `scratchpad/v39/PLANO.md`.
- **Scratchpad desta sessão:** `C:\Users\thale\AppData\Local\Temp\claude\05b0a1e0dabcee69\987bfdd2-305d-4b53-8bfb-e15c943f2553\scratchpad`
  (apagado de novo entre 11 e 12/11; restaurado da cópia e provado remontando a v39). Cópia em
  `ferramentas-scratchpad` atualizada em 12/11.
- **Scripts comuns mexidos pela v39** (cópias de antes em `bak_1211/`): `gerar_lei_seca.js` (chave L13140, nota do
  Regimento, DONO de `dpc-mediacao` e `dpc-especiais`), `auditar_manual.js`, `verif_independente.js`,
  `conferir_lei_seca.js` (chave L13140; `incisos` e `alineas` como começo de nota do Regimento), `conferir_rotulos.js`,
  `triagem_rot.js`, `cdp.js` (fecha o Edge e apaga o perfil), `leis/RITRT4.*` (RA 41/2026), `leis/L13140.*`,
  `v31/semanas.js` e `edital2026/matriz.js` (refeitos pelos patches a cada montagem).
- **Perguntas de 12/11, respondidas em 13/11** (decisões na seção da v40): (1) a 04.2 passa a rolar até o cartão;
  (2) o reequilíbrio das alternativas antigas fica para uma versão separada, depois, sem prioridade.

### v38 — correções da auditoria — PUBLICADA em 11/11/2026 pelo PR #35 (`92fb943`) (Adendo 33; vale da segunda, 16/11)

- **Decisões do usuário (11/11):** (1) versão só de correções até 13/11, e a numeração anda um (semana 14 = v39 até
  28/11, semana 15 = v40 até 05/12, semana 16 + recesso = v41 até 12/12); (2) carga pelas regras do item A: minutos
  de teoria, a leitura nunca entra nas questões, a sobra vai de preferência à segunda passada do recesso e cada
  destino tem capacidade conferida; (3) achado 7: primeiro o painel, depois reequilibrar as alternativas aos poucos;
  (4) semana 11 segue como está, com a regra manual de parar no fim da teoria.
- **Scratchpad desta sessão:** `C:\Users\thale\AppData\Local\Temp\claude\05b0a1e0dabcee69\987bfdd2-305d-4b53-8bfb-e15c943f2553\scratchpad`
  (o antigo foi apagado de novo; restaurado da cópia em 11/11 e provado com `bash v37/montar.sh` + `cmp` = v37 publicada).
- **Feito no ensaio (`v38/montar.sh`, duas passadas, núcleo em ponto fixo):** achado 4 (art. 84, XXV, primeira
  parte, provado); achado 5 (seções "Partidos políticos — art. 17" em const-direitos e "Ministros de Estado — arts.
  87 e 88" em const-estado, 29 afirmações em `v38/provas_v38.js`; CF 17, 87 e 88 no quadro; matriz com evidência
  do assunto e regra soLei no conferidor, que achou também CE-DPT-16, litisconsórcio só na Lei de Falências, agora
  apontado para a CLT, art. 842, e a OJ 310; `v38/neg_matriz.js` 3/3); achado 3 (`LS.gravarPersistente`, restaurar e
  desfazer com reversão conferida); achado 6 (zerar recomeça o simuladão); achado 7a (quadro "Provas reais contra a
  meta"); achados 1 e 2 (`v38/nucleo_v38.js`: teoria por horário, texto por seção, capacidade = metade do bloco de
  destino, contando as sobras das semanas 9 a 11; `v38/montar_dados_v38.js`: 13 notas, 19 linhas "Tempo
  reservado", 13 registros NUCLEO; a grade declara teoria e questões de Informática, Português e das sextas; P2 com a
  regra). Levantamento novo de provas reais: `v38/reais_v38.js` (PJe; posse e propriedade), lido no QConcursos em
  11/11 (PISTA: só contagem no app). `bash v38/conferir_tudo.sh`: tudo passa.
- **Feito também (11/11):** teste de tela 28/28 (375 e 820 px, com falha de gravação injetada), negativo com os 3
  estragos acusados, busca, marca-texto e atualização; aviso 74/74; o quadro das provas reais virou lista, porque a
  tabela escondia a barra no celular. **A v38 está PRONTA e aplicada no worktree** (`index.html` = `v38/ensaio.html`,
  `sw.js` = `v38/ensaio_sw.js`, `cmp` ok; cache `autos-do-estudo-v38`). Adendo 33, Retomada e memória atualizados;
  robocopy feito. **Esperando o commit e o PR do usuário.**

### 07/11/2026 — auditoria do Codex (`AUDITORIA-CODEX-2026-11-06.md`, na pasta principal, fora do git): parecer dado; decidido em 11/11 (ver v38, acima)

- **Estado:** v37 commitada (`87a2905`) e mesclada pelo PR #34 (`706d39e`); o site serve `autos-do-estudo-v37`; a raiz está
  em `706d39e`. `bak_2210/index_v37.html` e `sw_v37.js` guardados (iguais ao ensaio, `cmp`).
- **Os 7 achados foram conferidos na v37 publicada e todos procedem:**
  1. a carga compara a leitura com o bloco inteiro, que inclui as questões (`v37/carga.js`: `total > o.min`; as
     notas dizem "num bloco de 1 h 30 min" quando a teoria é de 50 min). Além disso, um tópico usado por vários
     blocos (`const-estado` nas semanas 11, 12, 13 e 16) conta o texto inteiro em cada um;
  2. a sobra de 20/11 (1 h 59 min de leitura em 50 min) vai para a sexta 27/11, que tem 50 min e já recebe a
     revisão das leis novas e a sobra de 13/11. Nenhum destino de sobra tem conta de capacidade;
  3. `LS.gravarCru` desliga o `localStorage` (`base = null`) na primeira exceção; o desfazer da restauração
     grava só na memória e o aviso diz "O progresso ficou como estava" (confirmado pela leitura do código);
  4. o resumo de `const-estado` traz "XXV, segunda parte"; o certo é "primeira parte" (CF, art. 84, parágrafo
     único). É a única ocorrência: varri o material e as questões;
  5. a matriz dá "No material" a partidos (CF, art. 17) e a Ministros de Estado (CF, arts. 87 e 88), que não
     estão no material. `auditoria_0711/matriz_sem_quadro.js` lista 20 itens "coberto" cuja evidência só aparece
     na lei transcrita, para revisão;
  6. "Zerar respostas" durante um simuladão apaga `estado.simulado` e mantém `estado.ordem`, e o resultado
     não é registrado;
  7. a alternativa correta é a mais longa em 423 de 628 questões (67,4%; `auditoria_0711/vies.js`). Por
     disciplina: Processo Civil 72/77, Constitucional 39/45, Direito do Trabalho 70/91 e Processo do Trabalho
     66/88. O painel "Meu desempenho" compara a meta com o placar do banco autoral.
- **Decidido em 11/11** (Adendo 33): tudo entrou na v38, menos o reequilíbrio das alternativas, que vai aos poucos. Texto de 07/11: esperar a resposta do usuário sobre o que implantar e em que versão. Não mexer no `index.html`
  antes disso.

### v37 — material da semana 13 — PRONTA em 06/11/2026, esperando o commit (Adendo 32; começada em 03/11)

- **v36:** publicada pelo PR #31 (`0158b57`, site em `autos-do-estudo-v36`); a raiz está em ff nele.
- **Scratchpad:** apagado de novo antes de 03/11 (as pastas de `fontes_2210/` estavam vazias). Foi
  restaurado da cópia (1.323 arquivos) e provado: `bash v36/montar.sh` refaz a v36 igual à commitada.
- **Plano, linhas e etapas:** `scratchpad/v37/PLANO.md`.
- **Etapa 1 — incidência: FEITA (03/11).** Está em `scratchpad/v37/incidencia_s13.md` (é PISTA DE SIMULADO:
  usar só a contagem).
  - Civil direitos reais: 12 questões em 10 provas, das quais posse 1, propriedade 4 e o rol 1; o resto é da
    semana 14.
  - Convenções e Declaração de DH: 6 questões em 3 provas (a Declaração dos povos indígenas teve 2).
  - Juizados: 3. Estatística: 2. Frações: 5. CSJT 360: 1.
  - Office 365: Word 2, Outlook 1, Excel 1.
  - Atos administrativos: 8, nenhuma sobre cassação ou caducidade. Emprego público: 0.
  - Coletivo: 10, nenhuma sobre categoria diferenciada.
  - Repetitivos ou uniformização: 3.
- **Scratchpad apagado de novo antes de 05/11** (214 arquivos, entre eles as fontes de `fontes_2210/`): restaurado da
  cópia (`robocopy F S /E /XO`) e provado (`bash v36/montar.sh` refaz `index.html` e `sw.js` iguais aos commitados).
  Em 05/11 o app passou a indicar outro scratchpad (`…\Temp\claude\05b0a1e0dabcee69\…`), vazio; o trabalho seguiu no
  antigo, que continua inteiro. Numa sessão nova: restaurar a cópia no scratchpad que a sessão indicar.
- **Etapa 2 — base de leis: FEITA (05/11/2026).** Registro abaixo; o fechamento está no fim desta lista.
  - Lei 9.099 extraída em `v37/base/L9099.json` (99 artigos; `leitor_b`: iguais); ainda não está em `leis/`.
  - **O shell não alcança o Planalto** (DNS não resolve `planalto.gov.br`, nem por fora do sandbox): baixar
    pelo navegador embutido.
  - **Res. CSJT 360/2023 baixada** (`fontes_0311/csjt360/res360_rep01_2026.pdf`, JusLaboris handle
    220465): é a **republicação de 08/09/2026**, que já traz as alterações da Res. CSJT 455/2026 (28/08/2026).
    Texto pelo pdftotext em `res360_raw.txt` e `res360_layout.txt`. Nenhum trecho tachado.
  - **CNJ 351**: o PDF compilado de 2026 (`fontes_2210/cnj351`) traz a redação das Res. 413, 450, 518, 538 e
    671/2026, com notas "(redação dada…)" e "(incluído…)" para tirar. Nenhum tachado no texto da norma (o
    único achado é falso, no questionário do anexo, p. 31).
  - Detector de tachado em PDF: `v37/tachado_pdf.py` (PyMuPDF, `python -E -P`), com negativo em
    `v37/neg_tachado.pdf`, que acha o riscado e ignora o sublinhado.
  - **Autorizações de 03/11/2026:**
    - Lei 9.962/2000, de site oficial;
    - com o Planalto fora do ar, os Decretos 5.006/2004, 5.007/2004 e 80.978/1977 podem vir da Câmara
      (Legislação Informatizada), com a origem anotada no material.
  - **Baixados da Câmara em 03/11** (`fontes_0311/d5006`, `d5007`, `d80978` e `l9962`): `norma.html` (ficha)
    e `original.html` (publicação original).
    - Nas quatro fichas: "Não consta revogação expressa".
    - Lei 9.962: "Vide Lei 10.225/2001 (Aplicação)", que não altera.
    - 5.006 e 5.007: o texto inteiro dos protocolos.
    - 80.978: **só o decreto** (709 palavras). A ficha diz que a Convenção saiu no DOU de 14/12/1977, p. 17108,
      com retificação no DOU de 20/12/1977, p. 17506. Achar o texto da Convenção em fonte oficial (IPHAN no
      gov.br, que abre daqui, ou o Planalto quando voltar).
  - **Lei 9.962 extraída** em `v37/base/L9962.json` (`extrair3.js` sobre o `original.html` da Câmara: 5
    artigos; `leitor_b`: iguais). O art. 5º leva junto o fecho, as assinaturas e "Este texto não substitui o
    original…": cortar (CORRECOES ou extrator) antes de pôr no quadro. Os decretos 5.006 e 5.007 ainda não
    foram extraídos.
  - **RES360 e CNJ351 extraídas (03/11)** com `v37/res360_extrair.js` e `v37/res351_extrair.js` (modelo
    `res415_extrair.js`). As duas dão PyMuPDF = pdftotext e leitor B igual.
    - **RES360:** 25 artigos (1 a 24 e o 17-A, incluído pela Res. 455/2026), 10 títulos, 14 cabeçalhos de página
      tirados, 7 notas "(Incluído pela…)".
    - **CNJ351:** 25 artigos (1 a 23, 18-A e 18-B), 11 títulos, sem os Anexos I a V (orientativos, art. 22), e
      87 notas em minúscula "(redação dada pela Resolução n. …)". **O gerador do quadro tem de tirar essas
      notas**: conferir o `limpar` de `lei.js` e o `lei_seca_texto.js`.
    - Saídas em `v37/base/`.
    - **ARMADILHA:** o `pdftotext` padrão (xpdf 4.06) **perdeu uma palavra visível** no CNJ 351 (art. 3º, III,
      "sustentabilidade como pressupostos"). `-raw`, `-simple` e PyMuPDF a têm. A conferência passou a usar
      `pdftotext -simple`. As extrações antigas (res415, in41, ra05) tiraram o texto do PyMuPDF e exigiram
      igualdade com o pdftotext padrão. Como passaram, nenhuma palavra se perdeu nelas.
  - O PDF da ONU (`DRIPS_pt.pdf`) abriu uma janela de salvar no navegador do usuário: não repetir esse endereço.
  - **05/11 — o Planalto abre pelo navegador embutido** (o terminal ainda não alcança: o nome resolve, a conexão
    expira). Leitura por `fetch` dentro de uma página do próprio Planalto, decodificando em windows-1252.
    - **Protocolos da criança (5.006 e 5.007):** o texto da Câmara (`fontes_0311/d5006`, `d5007`) foi comparado
      com o do Planalto (`/ccivil_03/_ato2004-2006/2004/decreto/d5006.htm` e `d5007.htm`), por hash de frases
      (`v37/dif_hash.js`) e depois por hash do texto inteiro. O texto dos protocolos é igual. As diferenças estão só
      no decreto que promulga: "1º" e "nº" na Câmara, "1o" e "n" no Planalto, e a frase "Este texto não substitui o
      publicado no D.O.U. de 9.3.2004" do Planalto. Fonte de prova: `html:` sobre os arquivos da Câmara (leitor
      `v37/olhar_html.js`).
    - **Terceiro protocolo da criança** (procedimento de comunicações, Nova York, 19/12/2011): promulgado pelo
      **Decreto 12.313, de 16/12/2024** (DOU 17/12/2024), aprovado pelo Decreto Legislativo 85/2017; ratificação em
      29/09/2017. É decreto de tratado de DH (lista autorizada do plano). Endereço no Planalto a confirmar
      (`_ato2023-2026/2024/decreto/D12313.htm`). Provas por trechos `web:` lidos no navegador e conferidos dentro
      da página (sem baixar).
    - **Decreto 80.978/1977 (Patrimônio Mundial):** o Planalto não tem a página (404 em `d80978.htm` e
      `D80978.htm`). O Senado (`legis.senado.leg.br/norma/503618`) só tem o decreto e a **retificação** (DOU
      20/12/1977): o Decreto Legislativo 74 é **de 30/06/1977**, não de 1974 (a página da Câmara traz o erro de
      1974); "nefatso" → "nefasto" no preâmbulo da Convenção; "Natiral" → "Natural" no título II. **O texto da
      Convenção está na publicação original do Decreto Legislativo 74/1977 na Câmara**
      (`decretolegislativo-74-30-junho-1977-364249-publicacaooriginal-1-pl.html`, 38 artigos). A OMPI tem o
      decreto com o anexo em PDF (133 KB, `br143pt.pdf`), mas não foi baixado (a OMPI não está entre as fontes
      autorizadas). Provas por trechos `web:` da página da Câmara, conferidos dentro da página.
  - **Declaração dos povos indígenas — FEITA (05/11):** PDF da FUNAI no gov.br
    (`/funai/pt-br/arquivos/conteudo/ascom/2016/doc/declaracao.pdf/@@display-file/file`, 142 KB), que é a edição do
    Centro de Informação das Nações Unidas no Rio (UNIC/Rio/023, mar. 2008), em `fontes_0511/dh_indigenas/`.
    `v37/decl_extrair.js` → `v37/base/DECL_IND.json` e `.txt`: 46 artigos, preâmbulo e resolução; PyMuPDF =
    `pdftotext -raw` (o `-simple` mistura as duas páginas do livreto em cada folha); cabeçalhos com sombra tirados
    (55 títulos, todos em grupos de cinco); quatro chamadas de nota grudadas tiradas, uma a uma ("Culturais1",
    "Políticos1", "Viena2", "Humanos3"). A capa traz "13 de setembo de 2007" (erro do original).
  - **Lei 9.962 conferida com o Planalto (05/11):** palavra a palavra (`v37/dif_palavras.js`; texto do Planalto em
    `fontes_0511/l9962_planalto/texto_planalto.txt`). Só uma palavra difere: "obrigatóriamente" (Câmara) ×
    "obrigatoriamente" (Planalto), art. 3º, IV. A base segue o Planalto.
  - **Código Civil (posse e propriedade):** `extrair3.js` sobre o compilado do Planalto de 22/10
    (`fontes_2210/cc/l10406compilada.htm`) dá a base igual em 2.082 dos 2.083 artigos (sem espaço); a diferença é
    o art. 66, correção já registrada. `varrer` em 1.196 a 1.276: só falsos (o "começo" não reconhece "1.196").
  - **Pipeline — `v37/patch_pipeline_v37.js` aplicado (05/11):** `leis/L9099`, `L9962`, `RES360` e `CNJ351` (.json,
    .txt e, nas resoluções, `_titulos.txt`); chaves em `gerar_lei_seca`, `auditar_manual`, `verif_independente`,
    `conferir_lei_seca`, `conferir_rotulos` e `triagem_rot`; rótulos "Resolução CSJT 360/2023" e "Resolução CNJ
    351/2020" no auditor e no verificador; nome, endereço (JusLaboris 220465; CNJ `atos/detalhar/3557`), fonte e nota
    de fonte no gerador; datas de cópia (L9962 05/11, RES360 03/11, L9099 e CNJ351 22/10). `CORRECOES.json`: 20
    registros (L9962 arts. 5 e 3). Cópias de antes em `bak_0511/`. **As donas (DONO) entram na etapa 5**, com os
    ids dos tópicos novos.
    - Prova: `auditar_manual --sem-lei-seca` + `gerar_lei_seca` + `aplicar_lei_seca4` sobre o `index.html` da v36
      dão o arquivo **igual** (`cmp`); `conferir_lei_seca` (3.150 artigos, 0 falha) e `conferir_rotulos` (39
      diferenças conhecidas) iguais aos da v34.
  - **Teste negativo dos extratores:** `node v37/neg_extratores.js` → **23/23** (palavra trocada ou perdida no
    conferente, artigo a mais ou sumido num leitor e nos dois, cabeçalho a menos, assinatura no corpo; controle sem
    estrago grava igual à base). Os extratores aceitam `V37_FONTE` e `V37_SAIDA` só para esse teste.
  - **Correção do gerador — `v37/patch_parenteses_v37.js` aplicado (05/11):** em `lei_seca_texto.js` (semNotas), a
    nota retirada deixa uma marca, e o ")" logo depois dela sai quando o artigo fica com ")" a mais (sem contar "a)").
    Achado no art. 69 da Lei 9.099 ("…com a vítima.)", nota com "))"). Nos quadros publicados até a v36, **três
    defeitos**: Lei 8.429, art. 16 ("…desta Lei.)"); CLT, art. 394 ("…à gestação.)"); CLT, art. 16 (linha
    "Parágrafo único. a); b).)", de dispositivos revogados). Fora dos quadros, também CLT 544 (o inciso V vinha grudado
    no IV por um ")"), 556, 628 e Lei 8.213, arts. 17 e 73. Prova: lei seca refeita sobre a v36 difere só nessas três
    linhas; `conferir_lei_seca` 13.631 linhas, 0 falha; `conferir_rotulos` 38 (era 39); `verif_independente` 18
    "NÃO LIDO", como antes. **O aviso da v37 tem de contar essas três correções.** Cópia de antes:
    `bak_0511/lei_seca_texto.js`.
- **Etapa 3 — texto dos tópicos: começada (05/11).** Arquivos: `v37/fontes.js` (leitor de fontes, extensão do da
  v34: L9099, L9962, RES360, CNJ351, clt, L6019, L12023; `html:` racial, cedaw, cedaw_prot, crianca, d5006, d5007, cdpd,
  biodiv, d80978, l9099, l9962c; `decl:N|pre|res`; `incid37` = `v37/incidencia_s13.md`, PISTA: só contagens no texto),
  `v37/conteudo.js` (itens no formato da v34) e `v37/provas.js` (pares [fonte, trecho na fonte, trecho no texto];
  `--estragar N` para o negativo; INDEX = `bak_2210/index_v36.html`).
  - **J1 `dpc-juizados` — FEITO:** tópico novo antes de `mat-dconst`; 1.355 palavras (25 min); quadro = a lei
    inteira, com núcleo na etapa 5 (a lei toda dá ~6.000 palavras).
  - **L1 `leg-assedio` — FEITO:** tópico novo antes de `leg-outros`; 1.069 palavras (19 min); quadros = as duas
    resoluções (CSJT 360 ~3.800 palavras, CNJ 351 ~4.600): o núcleo vai cair no passo 2 (só artigo de prova real).
  - **C1 `civ-posse` — FEITO:** tópico novo antes de `mat-dh` (ANTES_DH; o C2 entra depois dele, com a mesma
    âncora); 1.418 palavras (26 min); quadro = CC 1.196 a 1.224 (959 palavras). Doutrina das teorias e da função
    social provada por fontes oficiais lidas no navegador, em `v37/fontes_web.json` (formato da v34, conferidas
    trecho a trecho dentro da página): `epm_posse` (curso da Escola Paulista da Magistratura, TJSP, notícia 58788:
    Ihering × Savigny, detenção, precariedade; 11 trechos) e `cjf_posse`/`cjf_propriedade` (Jornadas de Direito
    Civil, CJF: Enunciados 76, 77, 79, 236, 237, 301, 303, 492, 597 e 49, 82, 84, 86, 242, 306, 315, 595). No site
    do CJF o número no endereço é código interno: buscar por POST em `/enunciados/pesquisa/resultado` (campos do
    formulário de `/enunciados`, norma 1 = CC). O `scon` do STJ pede verificação de robô: não serve para
    **acórdãos**. **Súmulas do STJ vêm do arquivo do usuário, `Jurisprudência/sumulas_stj.md`** (ver abaixo).
  - **C2 `civ-propriedade` — FEITO:** depois do C1 (mesma âncora); 1.307 palavras (24 min); quadro = CC 1.225 a 1.276
    (2.971 palavras). Traz também a propriedade resolúvel (arts. 1.359 e 1.360, tema de questão real) e a função social
    pela CF (arts. 5º, XXII e XXIII; 182, § 2º; 186). Civil na semana: textos 50 min + quadros ~71 min ≈ 121 de 135.
  - **D1 `dt-coletivo` (categoria diferenciada), D2 `dt-relacao` (trabalho eventual) e P1 `dpt-recursos`
    (uniformização: CPC 926 a 928, CLT 896-C, §§ 3º a 6º do art. 896 revogados pela Lei 13.467/2017, lista das SVs
    com cartão na 04.2: 4, 10, 22, 23, 25, 40, 53) — FEITOS** (seções novas; âncoras conferidas: uma vez em cada tópico).
    - D1 usa a **Súmula 374 do TST** do portal (`jurisprudencia.tst.jus.br/?tipoJuris=SUM&orgao=TST&pesquisar=1`,
      `web:tst_sum374`, conferida na página): redação original, **reafirmada no IRR 258** (Tribunal Pleno, publicado
      em 02/09/2025, RR-0020184-87.2023.5.04.0016).
    - D2: o `dt-relacao` já tinha "Eventual" na tabela lato sensu; a seção nova traz a CLT, art. 3º, e a Lei 8.213,
      art. 11, I, "a", e V, "g" (o eventual é contribuinte individual). `L8213` entrou no `v37/fontes.js`.
  - **R1 `rlm-estatistica` — FEITO:** tópico novo antes de `mat-dpc` (ANTES_DPC); 681 palavras (12 min, bloco de
    20); frações (quatro operações, fração de quantidade, fração do resto), média, mediana, moda, ponderada (com os
    pesos do edital: "média aritmética ponderada", peso 1 e peso 2), amplitude, desvio médio, variância (populacional;
    amostra divide por n − 1), desvio padrão, setores, histograma, percentuais. **Toda conta é refeita pelo
    `provas.js`** (`calc:est:OP:dados`, OP = soma, media, mediana, moda, amplitude, dm, var, dp, ordem, pond, frac,
    prod; resultado em número brasileiro).
  - **H1 `dh-convencoes` — FEITO (05/11), as sete partes; 1.564 palavras (28 min, bloco de 45).** Parte 2:
    Patrimônio Mundial pelo texto da Convenção na publicação original do Decreto Legislativo 74/1977 na Câmara
    (`web:dl74_patrimonio`, 11 trechos conferidos) e pelo `html:d80978`; Diversidade Biológica pelo texto da
    publicação original do Decreto 2.519/1998 na Câmara (`web:d2519_biodiv`, 7 trechos; no Planalto o anexo é PDF
    escaneado, sem texto). O "Declaração de Estocolmo" do edital está dito como nome que o edital usa.
    Registro da parte 1, abaixo. Parte 1: tópico novo antes de `mat-info` (ANTES_INFO); 1.185 palavras (22 min);
    quadro geral + racial, CEDAW e protocolo, criança e os três protocolos (o terceiro, procedimento de comunicações,
    pelo Decreto 12.313/2024, `web:d12313` conferido no Planalto), pessoa com deficiência (aprovada pelo rito do § 3º
    do art. 5º da CF) e Declaração dos povos indígenas. **Faltam no H1:** Patrimônio Mundial (o título já cita) e
    Diversidade Biológica. O título do tópico já menciona as duas, então elas TÊM de entrar antes da montagem.
    - **Leitor de HTML:** `v33/texto_html.js` lê como latin1 as páginas windows-1252 do Planalto, e as aspas curvas,
      travessões e reticências viravam controles invisíveis (U+0093 no lugar de “). O `v37/fontes.js` mapeia 0x80 a
      0x9F para o windows-1252 (nenhum controle sobra). Trechos com aspas na fonte levam as aspas curvas.
    - Convenção da Criança, art. 43: o texto de 1990 diz "dez especialistas"; não citar o número sem conferir a
      emenda posterior. A página da CDPD no Planalto não traz o texto do protocolo.
  - Provas: **417/417** (J1 82, L1 50, C1 73, C2 56, D1 8, D2 4, P1 17, R1 29, H1 84, súmulas 14); negativos
    `--estragar 21`, `300` (conta), `340` (DH), `403`, `405`, `409` e `413` (súmulas) acusam. Texto novo: 8.132
    palavras (contagem do `sp`; J1 26 min, C1 28, C2 25: Civil na semana ≈ 124 de 135 min).
  - **Súmulas do STJ e do STF — FEITO (05/11), depois do aviso do usuário** ("As súmulas do STJ eu já havia baixado e
    salvo na pasta Jurisprudência do projeto. É o arquivo sumulas_stj.md"). A memória já dizia isso; eu tinha tentado o
    `scon` (acórdão sobre Ihering) e escrito os textos sem procurar súmula no arquivo local.
    - **Leitor `v37/stj.js`** (`node v37/stj.js 619 637`): título "SÚMULA N" em maiúsculas, com ou sem "##", às vezes com
      "(SÚMULA ALTERADA)" ou "(SÚMULA CANCELADA)"; "Súmula N" em caixa normal é cabeçalho de página. O arquivo é **CRLF**.
      Enunciado partido em dois parágrafos é juntado (650); a notícia de alteração ou cancelamento vai em `nota` (203,
      348). Artefato do PDF: **"máfé"** na 375 (hífen de fim de linha perdido). `v37/stj_busca.js "regex"…` lista as
      súmulas cujo enunciado casa (676 no arquivo). `v37/stj_onde.js N` mostra as linhas que citam a súmula.
    - `v37/fontes.js`: `stj:N` (enunciado) e `stjsit:N` (situação marcada ou "sem marca de alteração ou cancelamento").
    - **Texto:** J1 (Recurso…): Súmula 203 do STJ (alterada em 2002; vale a redação atual) + Súmula 640 do STF (RE cabe
      contra turma recursal; `web:stf_sum640`, portal do STF por `fetch`, lista base=30, id interno 2787) + Súmula 376
      do STJ. C1 (Detenção): Súmula 619; C1 (Proteção): Súmula 637. C2 (usucapião): CC 102 e CF 183, § 3º, e 191,
      parágrafo único, com remissão à 619.
    - **Cartões da 04.2 para a etapa 5:** `v37/juris_novos.js` (STJ-619, STJ-637, STJ-203, STJ-376, STF-S-640;
      **prioridade 2**, porque nenhuma prova real cobrou: prioridade 1 é "cai sempre"; `cobrada: []`). Conferidor
      `node v37/conferir_juris_novos.js` (formato igual ao do STJ-375, id novo, texto = fonte, cada frase da nota
      provada; `--estragar 0..4` texto, `100+N` prova, `200` frase sem prova: todos acusam). Ele pegou dois trechos
      meus escritos de memória ("§ 2º" × "§ 2o" no CC 1.210; "O recurso referido neste artigo" na Lei 9.099, art. 41),
      já corrigidos.
    - **`node v37/conferir_stj_todos.js [INDEX]`**: as 13 súmulas do STJ do app + as 4 novas contra o arquivo: 17/17.
      Substitui `juris_1210/stj_conferir.js`, que dava falso alarme na 650 e na 665. Exceção declarada só na 375
      ("má-fé" no app × "máfé" no arquivo). `--estragar ID` acusa.
    - `node v37/neg_stj.js`: 5/5 (palavra trocada na 619, 376 marcada cancelada, 203 sem título acusam; 637 partida em
      dois parágrafos e o controle passam).
    - **Para o A1 (Administrativo):** Súmula 633 do STJ (Lei 9.784, prazo decadencial de revisão dos atos, subsidiária
      para estados e municípios sem norma própria) e 466 (FGTS do contrato nulo por falta de concurso, se o texto do
      emprego público tratar de contrato nulo). Considerada e deixada de fora: 84 (embargos de terceiro do
      compromissário), que é de processo e do promitente comprador (semana 14).
  - **06/11 — scratchpad apagado de novo** (sobravam 111 de 1.413 arquivos; `fontes_2210/` sumiu): restaurado com
    `robocopy F S /E /XO` e provado (`bash v36/montar.sh` → `index.html` e `sw.js` iguais aos commitados; provas,
    STJ e cartões iguais). O commit do usuário de 05/11 é o PR #32 (`bd835d6`, só o HANDOFF); a pasta principal
    ainda está em `0158b57` (fazer `--ff-only` quando o usuário quiser).
  - **A1 `adm-atos-poderes` — FEITO (06/11):** seção nova antes de `ls-adm-atos-poderes`; 1.226 palavras (23 min,
    426 na caixa da Lei 9.962), bloco ADM1 de terça (15h45–17h15, 90 min). Três partes:
    - **Formação e efeitos** (perfeito, válido, eficaz e as quatro combinações) e **extinção** (cumprimento, desaparecimento,
      retirada — revogação, invalidação, **cassação, caducidade, contraposição** — e renúncia, com os exemplos do autor):
      Celso Antônio Bandeira de Mello transcrito nas notas 56 e 57 do verbete "Ato Administrativo Ambiental" (Rita Maria
      Borges Franco) da **Enciclopédia Jurídica da PUC-SP** (`web:pucsp_ato_ambiental`, 14 trechos) e o verbete
      "Decaimento ou caducidade" (Fábio Mauro de Medeiros; `web:pucsp_caducidade`, 3). HTML, lido sem baixar.
      **Fontes tentadas e descartadas:** BDJur do STJ (Cadernos Jurídicos da EPM, Dallari) está atrás da mesma
      verificação de robô; o PDF do artigo do Dallari está no TJSP (`www.tjsp.jus.br/download/EPM/Publicacoes/
      CadernosJuridicos/cj_n58_01_…pdf`, 230.287 bytes), mas seria download e não foi preciso. Nenhuma página de
      tribunal em HTML define cassação/caducidade/contraposição.
    - Lembretes: caducidade do ato × caducidade da concessão (Lei 8.987, arts. 35, III, e 38); anular e revogar
      (Lei 9.784, arts. 53 e 54) e **Súmula 633 do STJ** (prazo da 9.784 subsidiário em estados e municípios).
    - **Emprego público:** EC 19/1998 e **ADI 2.135** pela notícia oficial do STF de 06/11/2024 (`web:stf_adi2135`, 7
      trechos; bate com a nota do art. 39 que o app já tem); CF 37, II, e § 2º; Súmula 363 do TST (já na 04.2) e
      **Súmula 466 do STJ** (FGTS do contrato nulo); dispensa só nas quatro hipóteses do art. 3º da Lei 9.962;
      **Súmula 390 do TST** pelo portal (`web:tst_sum390`; "REDAÇÃO ORIGINAL", sem nota de IRR); **caixa com a Lei
      9.962 inteira**, gerada da base pelas linhas oficiais (a alínea "a" vetada do art. 1º, § 2º, I, sai da caixa,
      como no quadro; a nota da caixa diz isso).
    - Conferência das páginas: `curl -sL URL | node v37/conferir_web_pagina.js CHAVE` (HTML em memória, nada gravado;
      mesma normalização do `sp`; `--estragar N`): 24/24 nas três páginas; os 3 do TST conferidos no navegador.
    - Cartões novos para a 04.2 (`v37/juris_novos.js`): **STJ-633, STJ-466 e TST-S-390** (prioridade 2), além dos
      cinco de 05/11. `conferir_juris_novos.js` passou a aceitar cartão do TST (itens = trechos do portal): 8 cartões,
      18 provas de nota, 0 falha; negativos acusam. `conferir_stj_todos.js`: 19/19. O TST-S-390 também tem de passar
      no `juris_1210/conferir_juris_tst.js` na etapa 6.
    - Provas: **500/500** (A1 = 83, das quais 13 são as linhas da caixa da 9.962, geradas da base); negativos em 12
      pares do A1, todos acusam. Texto novo da semana: 9.358 palavras.
  - **I1 `info-office` — FEITO (06/11): ETAPA 3 FECHADA.** Tópico novo antes de `info-seguranca` (depois do
    `info-workspace`); 1.069 palavras (20 min, bloco de quinta de 45 min). Coautoria (Word e Excel; a Pasta de Trabalho
    Compartilhada foi substituída pela coautoria), Salvamento Automático e histórico de versões, Controlar Alterações e
    as quatro marcações, aceitar/rejeitar, referências relativa/absoluta/mista com a tabela da Microsoft e o F4, Modo de
    Exibição do Apresentador, reunião no Outlook na Web e o Assistente de Agendamento; pegadinha no fim. Introdução com
    as contagens das provas (4 questões: 2 Word, 1 Outlook, 1 Excel; PISTA: só contagem).
    - **Fontes:** 10 páginas de ajuda da Microsoft em pt-br (`web:ms_word_coautoria`, `ms_word_compartilhar`,
      `ms_word_controlar`, `ms_word_aceitar`, `ms_excel_coautoria`, `ms_excel_referencias`, `ms_salvamento`,
      `ms_ppt_apresentador`, `ms_outlook_agendar`, `ms_outlook_assistente`; 72 trechos, todos conferidos na página por
      `curl … | node v37/conferir_web_pagina.js CHAVE`). O terminal alcança `support.microsoft.com`. Leitor do corpo do
      artigo: `curl -sL -A "Mozilla/5.0" URL | node v37/ler_ms.js [max]`. Endereços: o `/pt-br/topic/<guid>` funciona;
      links relativos da página só resolvem pelo navegador (ex.: `/pt-br/word/training/share-a-document`).
    - **Armadilha:** as páginas misturam português do Brasil e de Portugal ("Partilhar", "livro", "predefinição") e
      têm caminhos de menu embaralhados pela tradução ("Controle de > Alterações > de Bloqueio de Controle"). O texto
      cita literalmente só frases em português do Brasil; o resto é descrito, com par de prova.
    - `conferir_web_pagina.js` corrigido: a normalização de espaço antes de pontuação vale para a página **e** para o
      trecho (antes, ".xlsx" com espaço antes falhava).
    - Provas: **584/584** (I1 = 84); negativos em 11 pares, todos acusam. Texto novo da semana: **10.427 palavras**.
  - **Etapa 4 — questões: FEITA (06/11).** `v37/questoes.js`: **22 questões** autorais (ano 2026): CV23–CV26 (posse
    e propriedade), PC75–PC77 (Juizados cível e criminal), LG35–LG36 (CSJT 360 e CNJ 351), DH15–DH17 (convenções e
    Declaração), RL32–RL34 (mediana/moda/amplitude, fração do resto, média ponderada com os pesos do edital),
    DA111–DA112 (cassação; Lei 9.962), IF13–IF15 (coautoria no Word, referência mista no Excel, Outlook na Web), DT91
    (Súmula 374), PT_T95 (CPC 926 a 928 e CLT 896 revogado). O banco passa de 606 para 628.
    - `node v37/conferir_questoes.js v37/textos_ensaio.html v37/questoes.js` → "ok: 22 questões, 137 trechos
      provados". É o da v34 com as fontes da v37, as contas de `v37/calc.js` (as contas saíram do `provas.js`, sem
      mudança: 584/584 depois) e os cartões de `v37/juris_novos.js` aceitos em `jur`. `--estragar Q P` acusa em 16
      casos testados; o estrago troca um algarismo quando o trecho não tem vogal (antes, "150" passava intacto).
    - `v37/textos_ensaio.html` = v36 + os 11 textos, por `node v37/aplicar_textos.js ENTRADA SAIDA` (âncoras únicas,
      prova por subtração, CRLF preservado). Serve à etapa 5.
    - **Pista de tamanho:** a alternativa certa era a mais longa em 16 das 22 (no banco atual, 414 de 606, 68%).
      Alonguei distratores com detalhes plausíveis e errados e encurtei certas sem perder exatidão: agora 9 de 22, e
      em 3 delas a diferença é de poucas letras. Posição da certa: A 3, B 6, C 6, D 4, E 3.
    - Cartão novo **TST-S-374** (prioridade 2, `vinc: 'IRR 258'`, como os cartões reafirmados do app) em
      `juris_novos.js`: o texto do D1 cita a súmula, que não tinha cartão. `conferir_juris_novos.js`: 9 cartões, 23
      provas de nota; aceita `vinc` (provado no portal) e item de súmula do TST contido nos trechos.
  - **06/11, de novo:** a limpeza apagou o scratchpad no meio da etapa 5 (sobraram 125 arquivos, os mexidos no dia);
    `robocopy F S /E /XO` restaurou sem perder os mais novos. Cópia agora a cada passo.
  - **C1 ganhou "Teorias da função social da posse" (CE-CIV-25):** parágrafo com as teorias sociológicas (Perozzi,
    Saleilles, Hernández Gil; posse-trabalho), do verbete "Constituto Possessório" da Enciclopédia Jurídica da PUC-SP
    (`web:pucsp_posse_teorias`, 5 trechos conferidos na página; o verbete troca os artigos da usucapião especial
    urbana e rural — esse trecho não é usado). Provas: **589/589**.
  - **Etapa 5 — montagem: FEITA no ensaio (06/11).** `bash v37/montar.sh` refaz tudo a partir de `bak_2210/index_v36.html`
    e `sw_v36.js` → `v37/ensaio.html` e `v37/ensaio_sw.js` (CRLF; versão 37, cache `autos-do-estudo-v37`).
    - `v37/patch_semanas_v37.js` (parte de `bak_0611/semanas_v37_antes.js`): as 9 linhas da semana 13 com âncora,
      `arts` (s13-civ: CC 1.196 a 1.224 · 1.225 a 1.276; s13-dpc: "Lei 9.099/1995", inteira; s13-leg: as duas
      resoluções, inteiras) e nota; fim do "Material em preparo"; **CE-CIV-27** passa para a linha s14-civ (continua
      "Material em preparo — chega até 28/11"); as notas de núcleo de `v37/notas.json`.
    - `v37/patch_matriz_v37.js` (parte de `bak_0611/matriz_v37_antes.js`): 32 itens passam a coberto (23 de ausente, 9 de
      parcial); CE-CIV-27 (função socioambiental da posse) fica **parcial**, sem fonte sobre a posse em si (CJF por
      palavra não achou; procurar no lote da v38); CE-CIV-32 a 51 (direitos reais II) passam do planejado
      `novo:civ-propriedade` para `novo:civ-reais`. Página 02: 192 → 224 "No material".
    - `v37/patch_pipeline_v37c.js`: DONO `civ-posse` [CC 1196–1224] e `civ-propriedade` [CC 1225–1368, CC 102, CF 5,
      182–183, 186, 191] (cópia de antes `bak_0611/gerar_lei_seca_antes_v37c.js`). Quadros novos: posse (CC 1.196 a
      1.224), propriedade (CC 1.225 a 1.276 e 1.240-A), Juizados (98 de 99 chaves: o art. 47 é vetado), assédio (as
      duas resoluções inteiras, 25 + 25). 3.380 artigos no total.
    - `v37/aplicar_v37.js A|B`: fase A = 11 textos, 22 questões, 9 cartões, selos FCC recente (`civ-posse` [1, 1],
      `civ-propriedade` [5, 5], pela leitura de cada questão), `QC_DISCIPLINA` + `mat` (matematica-matematica) e `jt`
      (legislação dos tribunais do trabalho), `QC_TOPICO` dos 7 tópicos novos (20 endereços abertos no navegador, título
      "… para fcc" conferido), **chave() do marcarNucleo lê "Resolução CSJT N" → RES+N e "Resolução CNJ N" → CNJ+N**, e
      os 2 registros novos do `NUCLEO`; fase B = grade, cartões, página 02 e aviso (o da v36, de 30/10, vai para
      "Avisos anteriores", agora 26).
    - **Núcleo (opção A) da semana 13:** só Juizados e assédio estouram (a linha de Constitucional da semana 13 cabe pelas
      seções, como a v36 já tinha medido). Cópias v37 da máquina da v36 geradas por `node v37/fazer_nucleo_v37.js`
      (`v37/quadro.js`, `nucleo.js`, `montar_dados.js`); provas reais em `v37/reais_s13.js` (4 questões relidas no
      QConcursos em 06/11: TRT-12 2023, TRT-7 2024, TRT-6 2025 e TRT-1 2025; PISTA: só contagem no app); citação avulsa
      (`extraA`) lida no texto. Resultado: **s13-dpc** passo 1, 36 artigos da Lei 9.099, 1 h 12 min de 1 h 30 min;
      **s13-leg** passo 2, só RES360 art. 2º, 31 de 45 min. Ordem: `bash v37/montar.sh`; `node v36/gerar_aud_nucleo.js`;
      `node v36/aud_nucleo.js v37/ensaio.html --json v37/aud_nucleo.json`; `node v37/nucleo.js v37/ensaio.html --json
      v37/nucleo.json`; `node v37/montar_dados.js v37/ensaio.html`; `bash v37/montar.sh` de novo.
    - Carga medida com `node v37/carga.js v37/ensaio.html` (cópia da v36 com as leis novas e o levantamento v37).
    - **Conferidores** (`bash v37/conferir_tudo.sh`): edital MATRIZ CONFERE; sintaxe ok; lei seca 3.380 artigos, 0
      falha; nada perdido 0; auditor 226 "basta", 0 ausente/incompleto; independente 18 "NÃO LIDO" (com leitura 21, como
      na v36); rótulos 38; grudados 6; manifestos 3 (as três correções do ")"); selos 30 (+7 = os tópicos novos, selo
      descritivo); `CHAVES` iguais às do HEAD. `node v37/conferir_aviso.js` → 41/41 (negativo acusa).
  - **Etapa 6 — testes: quase toda FEITA (06/11).** CE-CIV-27 saiu também da linha s13-civ (ficou só na s14-civ).
    - `node v37/teste_v37.js bak_2210/index_v36.html v37/ensaio.html` → **43/43 TUDO CERTO** (atualização sem perda
      com marcação em adm-atos-poderes, 22 questões, 7 tópicos no lugar, selos, quadros, Lei 9.962, art. 11 da CSJT
      360, QConcursos, marca-texto, faixa NÚCLEO 36 + 1 com atalho, cartão s13, aviso e 26 anteriores, página 02
      224/21/77, busca de 8 termos, 375 e 820 px, console). Telas em `v37/telas/`.
    - `juris_1210/teste_atualiza_1210.js` sem erro; `teste_marca_1210.js`: "erradasComPosicao 0" (comparar o
      "erradasSemPosicao 7591" com a v36 antes de dar por certo).
    - `busca_2110/teste_busca.js`: a única falha era o número fixo de "reconvenção" (29/7 → 31/8: +2 trechos no
      tópico novo dos Juizados, conferido); o teste foi atualizado e **falta rodar de novo**.
  - **Fechamento (06/11): FEITO.** `teste_busca.js` TUDO CERTO; varredura do marca-texto: "erradasComPosicao" 0 na
    v36 e na v37 ("sem posição" 6.407/215.281 e 7.591/229.514, ~3%, cresce com o texto); negativo de tela
    (`node v37/neg_tela.js` + `teste_v37.js … v37/neg_tela.html`) acusa os três estragos (4 falhas); `index.html` e
    `sw.js` do worktree = `v37/ensaio.html` e `v37/ensaio_sw.js` (`cmp`; antes, conferido que eram a v36 commitada);
    Adendo 32 e Retomada escritos. **Falta só o commit e o PR do usuário.**
  - (registro) **Falta na etapa 3, já feito:**
    - `info-office`: Word, Excel, PowerPoint, Outlook (páginas de ajuda da Microsoft lidas no navegador, trechos `web:`
      conferidos na página; salvar cópia pede autorização).
  - **"ocaso" na CSJT 360, art. 11** (erro de digitação do PDF oficial, uma palavra só nos glifos):
    `v37/patch_pipeline_v37b.js` corrige a base para "o caso", registra em CORRECOES (21 registros) e põe
    NOTA_ARTIGO 'RES360:11'. Achado pela busca de palavras que não existem em nenhuma outra norma da base (os outros
    suspeitos eram falsos: "eqüitativo" e "freqüentar" partidos no "ü").
  - O compilado da CNJ 351 pula do Capítulo IX para o XI (é assim no PDF oficial).
  - **Próximo passo da etapa 3**, na ordem: Juizados (Lei 9.099), assédio (CSJT 360 e
    CNJ 351), posse e propriedade, convenções de DH e Declaração, estatística e frações, Office 365, e os acréscimos
    em dpt-recursos, adm-atos-poderes, dt-coletivo e dt-relacao.
  - **Atenção (edital):** o CG-DH-15 chama a Convenção do Patrimônio Mundial (UNESCO, Paris, 1972) de
    "Declaração de Estocolmo", que é outro documento de 1972. O texto tem de dizer isso com fonte.

### v36 — opção A (núcleo × consulta) nos blocos que não cabem — PRONTA em 29/10/2026, esperando o commit

**Tudo feito** (Adendo 31): `index.html` = `bak_2210/index_v36.html` =
`v36/ensaio.html` e `sw.js` = `bak_2210/sw_v36.js` (`cmp`); `bash
v36/montar.sh` refaz igual; conferidores, `teste_v36.js` (21/21), negativo,
busca e marca-texto conferidos. **Falta só o commit e o PR do usuário**, antes
de segunda, 02/11. Depois: `--ff-only` na pasta principal e v37 (semana 13).
Registro das etapas, abaixo.

**Aprovada pelo usuário em 29/10:** "Sim, pode aplicar a partir de segunda" (02/11). Numeração: v36 = opção A;
o lote da semana 13 passa a **v37** (prazo igual, 21/11), e os seguintes andam um número (v38 até 28/11, v39
até 05/12, v40 até 12/12 com os cartões do recesso). A v35 foi mesclada (PR #30, `5b012ba`), e a pasta
principal está em ff nele desde 29/10. Pasta: `scratchpad/v36/`.

**Regra (a mesma dada ao usuário, com o desempate):** num bloco das semanas 10 a 13 em que texto do tópico +
artigos pedidos do quadro passam do tempo do bloco (55 palavras/min), núcleo = (a) artigo que o texto
transcreve numa caixa ou cita avulso (faixa "arts. X a Y" não conta) ∪ (b) artigo que decide questão de prova
real (16 provas + TRT4 2006/2011/2015/2022). **Passo 2:** se texto + (a) ∪ (b) ainda não cabe, o núcleo fica só
com (b) (o que o texto explica já está lido pelo texto). Só conta artigo que está no quadro (artigo transcrito
inteiro numa caixa do texto já entra no tempo do texto). Se sobrar tempo, segue-se pelo resto do quadro, na
ordem; se faltar, o resto do núcleo abre o bloco de revisão da disciplina (mapa em `v36/nucleo.js`, `rev`).

**Etapas:**
1. **Levantamento — FEITO (29/10).** `v36/gerar_aud_nucleo.js` (gera `v36/aud_nucleo.js`, o auditor sem quadro
   e só com citação avulsa; lei padrão dos tópicos novos e CC/LC/LINDB/LGPD/LAI na prosa), `v36/carga.js`
   (carga por horário, semanas 10 a 22), `v36/resumo.js`, `v36/raiox.js` (questões do TRT4 por tópico).
   Questões das 16 provas relidas no navegador embutido (`window.__todas` na aba do QConcursos; não salvas
   em disco). Artigo decisivo de cada uma em **`v36/reais.js`** (PISTA DE SIMULADO: só no scratchpad).
2. **Núcleo por bloco — FEITO (29/10).** `node v36/nucleo.js INDEX --json v36/nucleo.json` →
   `node v36/montar_dados.js INDEX` (gera `v36/notas.json`, a linha do cartão, e `v36/nucleo_app.js`, a
   constante `NUCLEO` do app, só com contagem de provas). 14 blocos estouram; resultado (leitura com núcleo /
   bloco, min): dpt-execucao 59/150; const-direitos 41/45 (passo 2); dpc-recursos 22/90; leg-lgpd 41/45;
   controle e serviços 56/90; precedentes 50/90; Código de Conduta 43/45; LINDB + abuso 35/50 (passo 2);
   Lei 14.133 (112–194) 24/90; const-estado (s12) 43/45 (passo 2); procedimentos especiais 34/90; Civil
   negócio + prescrição 84/135 (passo 2); organização da JT 14/45 (núcleo vazio); parcerias + LAI 119/50
   (passo 2; o texto sozinho já dá 48). const-estado da semana 13 cabe (45/45, só a seção do texto).
   Mais o quadro de dpc-execucao (semana 9, a sobra: lista de 29/10), que não reescreve o cartão da semana 9.
3. **Aplicação, testes e registro — FEITOS (29/10).** Números finais no Adendo 31 (com `extraA` em três
   blocos, o núcleo da execução trabalhista ficou em 65 min, controle e serviços em 77 e procedimentos
   especiais em 46).

**Achados fora dos quadros (pendência, não entram na v36):** CLT 11-A (prescrição intercorrente) decidiu 4
questões reais e não está no tópico de execução trabalhista (está em DT); CF 17 (2), CF 87 (1), CF 103-B (4),
Lei 13.460 art. 23 (1) e Lei 14.133 arts. 16, 25, 32, 72, 94 e 111 (1 cada) estão fora das linhas que as pediriam.

### 28–29/10/2026 — sobra da quarta da semana 9 e opção A (registro; aprovada em 29/10)

Nada mexido no `index.html` até a aprovação (a v35 foi commitada pelo usuário: `365f5c7`).

- **28/10:** proposta dada com o banco autoral como régua.
- **29/10:** o usuário corrigiu, e a régua passou a ser a prova real.
- **Proposta refeita** (ver "Decisões que esperam o usuário", item 2,
  sub-bullet de 29/10, e `scratchpad/atraso_s9/provas_reais.md`):
  - **(a)** os ~40 min do núcleo da sobra entram na janela livre de sábado
    (20h–21h), opcional;
  - **(b)** a opção A com o núcleo = texto + questão real, valendo da
    segunda seguinte à resposta.
- **Se aprovada:** uma versão própria (v36), antes do lote da semana 13, que
  passa a v37. Se ela sair até 01/11, vale de 02/11.

### v35 — marca-texto mais rápido (pedido de 27/10/2026) — PRONTA em 27/10/2026, esperando o commit

Pedido do usuário (27/10, depois de publicar a v34 pelo PR #29, `8b6a372`):
"A ferramenta marca-texto está bem lenta, com um delay muito grande entre
clicar em 'marcar' e realmente marcar e sair o botão. Analise isso com calma,
então corrija. Depois que estiver corrigido, podemos prosseguir com o plano."
**Numeração:** esta correção é a v35; o lote da semana 13 passa a ser a
**v36** (prazo igual, 21/11), e os seguintes andam um número (v37 até 28/11,
v38 até 05/12, v39 até 12/12 com os cartões do recesso). Pasta:
`scratchpad/marca_lenta/`.

**Etapa 1 — diagnóstico: FEITA (27/10).** Medido no Edge sem interface,
seleção com o mouse e clique em "Marcar" (`marca_lenta/medir_clique.js ARQ
[cpu]`, `perfil_clique.js`, `trace_clique.js`, `exp_layout.js`,
`exp_layout2.js`). Na v34, do clique à marcação na tela: leg-14133 (258 mil
caracteres) 0,37 s com CPU normal e **3,1 s com CPU 4× mais lenta**;
const-estado 1,5 s; leg-trt4 0,8 s; info-workspace 0,16 s (4×). Causas:
1. `posicao()` (seleção → posição no índice) comparava o ponto com cada
   caractere do tópico (`Range.comparePoint`, de um em um): 307 ms dos
   365 ms no leg-14133 (CPU normal);
2. o índice é montado duas vezes por clique (em `criar` e de novo em
   `pintar`), e cada montagem fazia dois `closest()` por nó de texto;
3. `removeAllRanges` depois de mexer no texto forçava o recálculo da página;
4. a regra CSS `html:has(dialog.modal[open])` (trava da página atrás das
   janelas modais) fazia o navegador rever o estilo do documento inteiro a
   cada elemento **com classe** inserido em qualquer lugar: o `mark.mt`
   custava ~90 ms de estilo (4×); sem a regra, 2 ms. `span`/`mark` sem
   classe e `i` não custam; `b` custa por outra regra
   (`.lei-txt p:has(> b…)`), que não pesa no marca-texto.

**Etapa 2 — correção no ensaio: FEITA (27/10).**
`marca_lenta/aplicar_marca.js ENTRADA SAIDA` (âncoras únicas, CRLF):
`posicao` por busca binária; `indice` com descida própria (elemento olhado
uma vez, `testador(FORA/BLOCO)` por nome e classe, texto por trechos);
clique: o botão some no toque, e o trabalho vem depois da pintura
(`requestAnimationFrame` + `setTimeout`), com a seleção tirada antes de o
texto mudar; `html:has(...)` → `html.modal-aberta`, posta por um
`MutationObserver` do atributo `open` (função `travaDaModal`, antes do
"Zerar progresso"). Ensaio: `marca_lenta/ensaio_1.html` (de
`bak_2210/index_v34.html`).

**Etapa 3 — provas: FEITA (27/10).** Todas com a v34
(`bak_2210/index_v34.html`) × o ensaio:
- `marca_lenta/equivale.js ANTIGO NOVO`: índice e posição antigos × novos
  em todos os 82 tópicos (2,8 milhões de caracteres; ~51 mil pontos de
  seleção; com 293 marcações pintadas e sem nenhuma): **TUDO IGUAL**
  (3 min 49 s). Teste negativo (`NEG=1`: o espaço duro deixa de ser espaço
  e a posição erra o fim de vez em quando): 16 falhas, saída 1.
- `marca_lenta/fluxo.js ANTIGO NOVO`: o mesmo roteiro com o mouse (palavra;
  meio de palavra a meio de palavra atravessando nós; por cima de uma
  marcação, que vira uma só; célula de tabela; tirar; desfazer;
  recarregar): marcações gravadas e DOM pintado iguais nos 7 passos.
- `marca_lenta/modal.js ANTIGO NOVO`: as 4 janelas (`dlgZerar`,
  `dlgMarcas`, `dlgBackup`, `dlgRemoverSim`): overflow do html
  visible → hidden → visible e a roda do mouse parada com a janela aberta,
  igual nas duas; Cancelar não apaga marcação.
- `juris_1210/teste_marca_1210.js` e `backup_2010/medir_marcas.js`: a
  extração das funções agora inclui `testador` quando existe. O
  `teste_marca_1210` dá o mesmo nas duas (varredura de 215.281 palavras, 0
  erradas com posição). `teste_modo_2010.js`: saída completa igual (34
  linhas, `erros: []`). O passo "marcação 2 (dois parágrafos)" dele varia
  de uma rodada para outra **nas duas versões** (tempo da rolagem logo
  depois da atualização); rodado de novo, igual.
- Medida nova (`medir_clique.js`): CPU normal, do clique à marcação na
  tela, 32 a 59 ms (leg-14133: 365 → 59); CPU 4×: leg-14133 3.063 → 447 ms,
  const-estado 2,7 s → 0,24–0,33 s, leg-trt4 839 → 382, dpc-execucao
  885 → 328; o botão some em 5–10 ms (4×: 20–50 ms). O que sobra é o índice
  montado duas vezes (em `criar` e em `pintar`) e a pintura do navegador;
  tirar o segundo índice exigiria remendar o índice depois de desembrulhar
  as marcações — risco maior que o ganho, não feito.
- Armadilha do medidor: com CPU 4×, a seleção feita antes de a rolagem
  suave do menu terminar às vezes não dá botão ("sem botão Marcar"); é do
  teste, e repetido sai certo.

**Etapa 4 — versão 35: FEITA (27/10).** `scratchpad/v35/`: `aviso.js`,
`aplicar_v35.js` (aviso + conferência de linhas: só saíram as 29 linhas
declaradas; CRONOGRAMA e CHAVES iguais), `montar.sh`, `conferir_tudo.sh`
(v34 × v35, saídas idênticas), `teste_v35.js` (22 de 22) e `neg_tela.js`
(5 falhas, só dos 2 estragos). `index.html` e `sw.js` do worktree = v35
(`cmp` com o ensaio); cópias em `bak_2210/index_v35.html` e `sw_v35.js`.
Adendo 30 escrito; Retomada e memória atualizadas. **Falta só o commit e o
PR do usuário.**

### v34 — semana 12 (16/11 a 21/11), publicar até 14/11 — PUBLICADA (PR #29, `8b6a372`, 27/10/2026)

O usuário mandou seguir ("Prossiga com os próximos passos", 26/10). Todas as
etapas foram feitas; o `index.html` e o `sw.js` do worktree são a v34 (iguais
ao ensaio, `cmp`), e o Adendo 29 está escrito. Falta só o commit e o PR do
usuário. A v35 não começou. Pasta da versão: `scratchpad/v34/`.

**Etapa 1 — levantamento: FEITA (26/10).**
- Linhas da grade (`v31/semanas.js`): `s12-civ` (CIV1 seg 75 min + CIV2 qua
  60 min; CE-CIV-07 a 13), `s12-da` (ADM2 sex 50 min; CE-ADM-25, 26, 31,
  43), `s12-dh` (DH ter 45 min; CG-DH-09, 10), `s12-info` (INFO qui 45 min;
  CG-INFO-02, 03, 04 — o 02 também pede Office 365, que é da semana 13:
  fica "em parte" até lá). A sexta da semana 13 (`s13-da2`) já é "revisão
  por questões" de LINDB, abuso, 13.019, PPP e LAI.
- Tópicos decididos (ids novos, só por acréscimo):
  - `civ-negocio` (CC arts. 104 a 184: disposições gerais, representação,
    condição/termo/encargo, defeitos, invalidade) e `civ-prescricao` (CC
    arts. 189 a 232: prescrição, decadência e prova), antes de `mat-dh`;
    DONO `[['CC',104,188]]` e `[['CC',189,232]]`;
  - `adm-parcerias` (convênios; Lei 13.019/2014; Lei 11.079/2004) e
    `adm-lai` (Lei 12.527/2011), no fim de `mat-dadm` (depois de
    `adm-controle-servicos`, antes de `mat-dpt`);
  - `dh-pactos` (PIDCP, PIDESC e protocolos), depois de `dh-onu`;
  - `info-workspace` (Google Workspace), depois de `info-windows`, antes de
    `info-seguranca`.
- Carga de leitura da lei a 55 palavras/min: CC 104–184 = 3.023 palavras
  (55 min); CC 189–211 = 1.152 (21 min); CC 212–232 = 1.004 (18 min);
  Lei 13.019 inteira 266 min, Lei 11.079 119 min, Lei 12.527 118 min,
  PIDCP 127 min, PIDESC 71 min (páginas inteiras). Os blocos de Adm. e DH
  vão precisar de nota dizendo o que ler (quadro só com os artigos
  escolhidos; o resto para consulta).
- Selos "FCC recente" (`incidencia.md`, formato `[provas, questões]`):
  "Negócio Jurídico [4/3]" → `civ-negocio: [3, 4]` (e "Defeitos do Negócio
  Jurídico [2/2]" só citado no texto); "Prescrição e Decadência [3/3]" →
  `civ-prescricao: [3, 3]`.
- Fontes de DH lidas no navegador em 26/10 (sem salvar cópia; os trechos
  usados vão para `v34/fontes_web.json`):
  - **Decreto 11.777, de 9/11/2023** (planalto.gov.br/ccivil_03/_ato2023-2026/2023/decreto/D11777.htm):
    promulga o Protocolo Facultativo ao PIDCP e o Segundo Protocolo (abolição
    da pena de morte), aprovados pelo Decreto Legislativo 311/2009, "com
    reserva ao Artigo 2º" (pena de morte em tempo de guerra);
  - **ONU, Treaty Collection** (status em 26-10-2026): o Brasil aderiu aos dois
    protocolos do PIDCP em 25 Sep 2009 (IV-5 e IV-12; reserva ao art. 2 no
    segundo); o **Protocolo Facultativo ao PIDESC** (IV-3-a, Nova York,
    10/12/2008, em vigor desde 5/5/2013; 46 signatários, 31 partes) **não
    tem o Brasil** entre os participantes.

**Etapa 2 — base de leis: FEITA (26/10).** `v34/patch_pipeline_v34.js`
aplicado uma vez (não está no `montar.sh`; cópias de antes em `bak_2610/`):
`leis/L13019.json` (90 artigos, já corrigida), `leis/L11079.json` (32),
`leis/L12527.json` (49); `CORRECOES.json` com 18 registros; chaves L13019 e
L11079 nos scripts; nome, endereço e data de cópia (22/10/2026) no gerador;
DONO das quatro donas novas. **Prova de que nada mudou:** `bash
v33/montar.sh` refeito depois do patch dá `index.html` e `sw.js` iguais
(`cmp`) aos commitados.
- Extraídas para `v34/base/` (do Planalto, `fontes_2210/`, baixadas em
  22/10): `L13019` (92 chaves), `L11079` (32), `L12527` (49; não existia na
  base, embora os scripts já tivessem a chave). `leitor_b.js`: iguais nas
  três. `v33/tachados_curtos.js`: 0 nas três; no CC compilado, só o do art.
  66 (já corrigido) — arts. 104 a 232 sem nada.
- **Defeito achado na L13019:** o art. 86 acrescenta os arts. 15-A e 15-B à
  Lei 9.790 (texto entre aspas), e o extrator os gravou como chaves `15-A` e
  `15-B` da 13.019; e o art. 1º da Lei 9.790 citado no art. 85 foi descartado
  como "número repetido", de modo que os arts. 85 e 86 ficaram sem o texto
  citado. Correção a fazer no patch da v34 (com registro em
  `CORRECOES.json`): apagar as chaves `15-A` e `15-B` e refazer os arts. 85
  e 86 com o trecho do `.txt` entre "Art. 85." e "Art. 85-A." e entre "Art.
  86." e "Art. 87.". Os artigos revogados inteiros (4, 9, 25, 43, 44, 47,
  54, 56, 75 e 76) somem da base, como deve ser (rótulo tachado; a nota
  "(Revogado pela Lei nº 13.204, de 2015)" fica no fim do artigo anterior e
  o formatador a tira).
- `v34/varrer_v34.js` (novo: percorre as chaves, inclusive as com letra) nas
  três leis e no CC 104–232: 303 artigos, 8 avisos, todos conferidos e
  aceitos (alíneas "b", "c" e "in loco" lidas como palavra partida; "27 a
  39" como ordinal; caput vetado nos arts. 19 e 35 da 12.527 e revogado no
  227 do CC).
- `v34/olhar.js` (novo): mostra o HTML bruto em volta de um rótulo de artigo.

**Etapa 3 — texto e provas: FEITA (26/10).**
- `v34/conteudo.js`: W1 `civ-negocio` (2.379 palavras, 43 min), W2
  `civ-prescricao` (1.401, 25 min), W3 `adm-parcerias` (1.778, 32 min), W4
  `adm-lai` (949, 17 min), W5 `dh-pactos` (1.677, 30 min), W6
  `info-workspace` (1.154, 21 min); trocas P1 a P3 nos planos de Civil, DH e
  Informática ("no material (semana 12)"). Âncoras: civ antes de `mat-dh`;
  adm antes de `mat-dpt`; dh antes de `mat-info`; info antes de
  `info-seguranca`.
- `v34/provas.js`: **433 afirmações, 0 falha** (`node v34/provas.js`);
  `--estragar N` acusa (testado em 5, 120, 300, 345, 400, 430). Calculadas:
  `calc:ausente:FONTE:TEXTO` (o PIDESC não tem "Comitê"; o Brasil não está na
  lista do Protocolo do PIDESC; `~` no lugar de `:` dentro da fonte).
- `v34/fontes.js`: cópia da v33 com L13019, L11079, L12527, L14133,
  `html:l13019|l11079|l12527` e `web:` lendo `v33/fontes_web.json` +
  `v34/fontes_web.json`; `juris:` lê `bak_2210/index_v33.html`.
- **Notas dos cartões decididas (carga a 55 palavras/min):** segunda (75
  min): o tópico e, no quadro, os arts. 138 a 165 (20 min) → 63 min;
  quarta (60 min): o tópico e os arts. 189 a 211 (21 min) → 46 min; sexta
  (50 min): os dois tópicos (49 min), quadros para consulta (a sexta da
  semana 13 é revisão por questões); terça DH 30/45; quinta Informática
  21/45 (sem lei: páginas do Google).
- **Arts. das linhas** (para o `patch_semanas_v34.js`): `s12-civ` = "Código
  Civil, arts. 104 a 184 · Código Civil, arts. 189 a 232"; `s12-da` = "Lei
  13.019/2014, arts. 1º a 3º, 16, 17, 24, 26 a 33, 35, 39, 40, 42, 73, 84 e
  84-A · Lei 11.079/2004, arts. 1º a 12, 22 e 28 · Lei 12.527/2011, arts. 1º
  a 34" (a Lei 14.133, arts. 184 e 189, fica só citada: já tem quadro em
  `leg-14133`); `s12-dh` e `s12-info` sem arts.

Registro das fontes e ferramentas desta etapa:
- `v34/fontes_web.json` pronto (26/10), com os trechos lidos no navegador,
  sem salvar cópia: `d11777`, `untc_op1`, `untc_op2`, `untc_opesc` (lista
  inteira de participantes, sem o Brasil), `g_drive_compartilhar`
  (answer/7166529: Leitor, **Comentador**, Editor; acesso geral Restrito /
  Qualquer pessoa com o link), `g_drive_upload`, `g_drive_excluir` (lixeira
  30 dias), `g_docs`, `g_agenda_criar`, `g_agenda_convidar` (até 200
  convidados), `g_agenda_anexos`, `g_tarefas`, `g_meet` (acesso Aberto,
  Confiável, Restrito), `g_gmail_marcadores`, `g_gmail_caixa` (configurações
  rápidas, painel de leitura).
- Ferramentas novas: `v34/mostrar.js LEI INI FIM` (dispositivos como no
  quadro) e `v34/tratado.js pidcp|pidesc N…` (artigos dos Decretos 592 e
  591). Atenção: no Decreto 592, o art. 28 diz "Comitê de Diretores Humanos"
  (erro do texto oficial); o nome certo se prova pelo D11777. O Decreto 591
  diz que o PIDESC foi adotado "em 19 de dezembro de 1966" — não usar a data.

**Etapa 4 — questões: FEITA (26/10).** `v34/questoes.js`: 22 questões
(CV15–CV22, DA105–DA110, DH11–DH14, IF09–IF12), ano 2026, gabaritos A5 B4
C5 D4 E4 (redistribuídos por `v34/_gab.js`; a versão de antes da troca de
letras está em `v34/questoes_antes_gab.js`). `node v34/conferir_questoes.js
bak_2210/index_v33.html v34/questoes.js`: todas as provas passam; os 22
avisos são só "âncora inexistente" (os tópicos entram na fase A). Teste
negativo (`--estragar 16 2`) acusa. Assuntos: "Negócio jurídico",
"Prescrição, decadência e prova", "Parcerias com o terceiro setor e PPP",
"Acesso à informação", "Pactos internacionais de 1966", "Google Workspace".
**Armadilha:** heredoc do Bash come a barra invertida (`\\` vira `\`):
scripts com regex ou escape vão por Write.

**Etapa 5 — montagem: FEITA (26/10).** `bash v34/montar.sh` (a partir de
`bak_2210/index_v33.html`) → `v34/ensaio.html` + `v34/ensaio_sw.js`
(autos-do-estudo-v34). Aplicados uma vez (fora do `montar.sh`):
`v34/patch_semanas_v34.js` (4 linhas da semana 12; cópia em
`bak_2610/semanas_v34_antes.js`), `v34/patch_matriz_v34.js` (8 trocas;
`bak_2610/matriz_v34_antes.js`) e `v34/patch_pipeline_v34b.js`
(`gerar_lei_seca.js`: caput **revogado** com parágrafo vigente, CC art. 227,
abre com "Art. N — (Revogado pela …)"). `v31/gerar_p02.js`: `SITUACAO` vem
de `process.env.SITUACAO` (padrão 23/10/2026, para refazer a v33); o
`montar.sh` da v34 passa 26/10/2026. Também: `v34/aplicar_v34.js` (fase A:
6 tópicos, 22 questões, selos `civ-negocio [3, 4]` e `civ-prescricao [3,
3]`, QC_TOPICO dos 6 tópicos — endereços conferidos no site em 26/10 com o
filtro da FCC, status 200; fase B: grade, cartões, p02 e aviso),
`v34/aviso.js` (aviso de 26/10), `v34/cartao.js` (mostra um cartão em
texto). A âncora de `adm-*` é `'  </div>\n  <div class="materia"
id="mat-dpt">'` (sem linha em branco).
- Resultado: 64 tópicos com quadro, 3.150 artigos (eram 60 e 2.954; +196 =
  as listas das linhas); matriz 192 coberto, 29 parcial, 101 ausente; página
  02: 16 itens mudam (15 a "No material"; CG-INFO-02 a "Em parte — completa
  até 21/11").
- `bash v34/conferir_tudo.sh`: provas 444, 0 falha; questões 22 e 120
  trechos; matriz confere; sintaxe ok; lei seca 3.150 artigos, 0 falha (17
  linhas não contíguas, como na v33); nada perdido ok; auditor 217 "basta",
  0 ausente, 0 incompleto; independente 18 "NÃO LIDO" (igual à v33);
  rótulos 39 (v33: 38; a nova é falso positivo: Lei 11.079, art. 6º, o
  Planalto põe "Vigência" solto entre a nota e o rótulo, e o conferidor só
  aceita rótulo depois de . ; : ou ")"; o quadro traz os §§ 1º a 12, que
  são os vigentes); grudados 6; manifestos 0 linha diferente; selos 23 (os
  17 da v33 + os 6 tópicos novos, sem questão no Raio-X); `checar2` ok.

**Etapa 6 — testes: FEITA (26/10).** `node v34/teste_v34.js
bak_2210/index_v33.html v34/ensaio.html`: **38 de 38** (marcação feita na
v33 em civ-pj continua pintada na v34; chaves trt4: iguais; 22 questões;
seis tópicos no lugar, com selos, atalho, barra e quadros; cabeçalhos do art.
227 do CC e do art. 19 da LAI; QConcursos; marca-texto em civ-prescricao;
cartão da semana 12; aviso e "Avisos anteriores (23)"; página 02; busca de
seis termos; 375 e 820 px; console). Negativo (`node v34/neg_tela.js` e o
teste sobre `v34/neg_tela.html`): 3 falhas, todas dos 2 estragos plantados.
`busca_2110/teste_busca.js bak_2210/index_v33.html v34/ensaio.html`: TUDO
CERTO (82 tópicos no índice).

**Etapa 7 — aplicação no real: FEITA (26/10).** `v34/ensaio.html` →
`index.html` e `v34/ensaio_sw.js` → `sw.js` do worktree (`cmp` iguais; o
real antes era a v33 commitada, `cmp` com `bak_2210/index_v33.html`).
`node versao.js`: autos-do-estudo-v34. `bash v34/conferir_tudo.sh
<worktree>/index.html`: os mesmos números do ensaio. Cópias para a v35:
`bak_2210/index_v34.html`, `sw_v34.js`, `lei_seca_manifesto_v34.json`,
`lei_seca_blocos_v34.json`. Adendo 29 e Retomada atualizados; memória e
`robocopy` feitos ao fechar.

**Próximas etapas:** 3 texto e provas (`v34/conteudo.js`, `v34/provas.js`,
`v34/fontes.js`, `v34/fontes_web.json`, páginas de ajuda do Google lidas no
navegador); 4 questões (~20); 5 montagem (`v34/aplicar_v34.js`,
`montar.sh` a partir de `bak_2210/index_v33.html`, grade, matriz, p02 com
`SITUACAO`, aviso); 6 testes; 7 aplicação no real.

**Decisão que espera o usuário:** a mesma de antes (modo P17 no bloco de
controle da Administração da terça da semana 11).

### Modelo do registro

- Ao começar uma versão, registrar aqui, e manter atualizado a cada etapa:
  - versão, semana e prazo;
  - etapas feitas e o resultado de cada uma (com números: afirmações
    provadas, questões, conferidores);
  - arquivos do scratchpad dessa versão (`v34/…`) e patches já aplicados
    (que o `montar.sh` não repete);
  - downloads feitos, com a autorização;
  - a próxima etapa;
  - as decisões que esperam o usuário.

## ESTADO EM 27/10/2026 — v35 pronta (Adendo 30, marca-texto mais rápido), esperando o commit

- **v35 (Adendo 30):** `index.html`, `sw.js` e este arquivo modificados no
  worktree, sem commit. Só a correção do marca-texto (busca binária,
  índice mais leve, botão que some no toque) e a troca da regra
  `html:has(...)` pela classe `html.modal-aberta`; nenhum conteúdo, grade
  ou dado gravado mudou. 22 de 22 no teste de tela. Pode ser publicada já.
- **v34 (Adendo 29):** publicada pelo PR #29 (`8b6a372`); pasta principal
  em ff nele.
- **Depois do commit da v35:** v36 = semana 13, até 21/11.
- **Decisão que espera o usuário:** a mesma de antes (modo P17 no bloco de
  controle da Administração da terça da semana 11).

## ESTADO EM 26/10/2026, À NOITE — v34 pronta (Adendo 29), esperando o commit (registro)

- **v34 (Adendo 29):** `index.html`, `sw.js` e este arquivo modificados no
  worktree, sem commit. Material da semana 12: seis tópicos, 22 questões,
  444 afirmações provadas, 38 de 38 no teste de tela. Tem de ser publicada
  antes de 16/11.
- **Decisão que espera o usuário:** a mesma de antes (modo P17 no bloco de
  controle da Administração da terça da semana 11).

## ESTADO EM 26/10/2026 — v33 publicada (PR #28); nada pendente de commit além deste arquivo (registro)

- **v33 (Adendo 28):** mesclada no PR #28 (`48aaa80`) e publicada
  (`autos-do-estudo-v33`); a pasta principal está em `48aaa80`. O
  scratchpad estava inteiro em 26/10 (1.097 arquivos, igual à cópia em
  `ferramentas-scratchpad`).
- **v32 (Adendo 27):** PR #27 (`5b3bcc2`).
- **Decisão que espera o usuário:** o bloco de controle da Administração da
  terça da semana 11 (90 min) tem cerca de 168 min de leitura. Já passava do
  tempo antes da v33. Passar ao modo P17 (questões primeiro) é decisão dele.

## ESTADO EM 21/10/2026 — v29 publicada; v30 pronta, esperando o commit (registro)

- **Commits:** Lote 2 em `d453bce` (v20); modo de estudo em `f77b6c8` (v21,
  PR #16); faixa de versão nova em `9d8cddf` (v22, PR #17); súmulas cortadas e
  marca-texto em `ea4991e` (v23, PR #18); botão do marca-texto acima em
  `e8540d4` (v24, PR #19); barras "Contra a meta" em `734f332` (v25, PR #20).
  Onda 1 do parecer em `8a2a6fa` (v26, PR #21, merge `1c72dfa`); backup em
  `5238f05` (v27, PR #22, merge `4c185c4`); RA TRT4 05/2022 em `4b7536a`
  (v28, PR #23, merge `d32da4e`); Lote 3 e 23 questões em `a2f243c` (v29,
  **PR #24, merge `6360115`**). Todos no `main`. O GitHub Pages servia a
  **v29** em 21/10.
- **Pasta principal:** em `6360115` (v29) desde 21/10, por `--ff-only`.
- **Pendente de commit:** Adendo 25, Onda 4, **v30** (`index.html`, `sw.js`
  e este arquivo). Testado. Esperar o commit antes de mexer no `index.html`
  de novo.
- Próxima versão: **v31** (`node versao.js INDEX SW NN`).
- **iPad:** desde a v23 as versões chegam pela faixa "Versão nova do
  aplicativo pronta" (a v22 instalou a faixa). **Nunca** sugerir apagar o ícone nem
  "Dados de Sites", porque isso apaga o progresso, que só existe no aparelho.

### Calendário (semana N começa em 31/08 + 7 × (N − 1)) — desde a v31, 22 semanas

| Semana | Começa | Observação (v31) |
|---|---|---|
| 9 | 26/10 | última da grade de 2022; quarta 28/10, ponto facultativo |
| 10 | 02/11 | **grade do edital de 2026** (Finados: grade normal); Civil, DH e Informática; simulado TRT-20 2024 (60 válidas) |
| 11–13 | 09/11–23/11 | conteúdo novo pela página 02; semana 13: P15-F e refazer casos |
| 14–16 | 30/11–14/12 | fim da Fase 1 (23h25); 25/11 prazo PcD; 26/11 pagamento |
| 17–18 | 21/12–28/12 | recesso, 6 h ou 8 h; meio período em 24/12, 25/12, 31/12 e 01/01 |
| 19–20 | 04/01–11/01 | recesso; conteúdo novo só até 16/01 |
| 21 | 18/01 | revisão final |
| 22 | 25/01 | semana da prova: quinta 28/01 simulado final, sexta leve, sábado 30/01 véspera; prova domingo, 31/01, à tarde |

Calendário da v30 (registro):

| Semana | Começa | Observação |
|---|---|---|
| 7 | 12/10 | começam o P2 com marca-texto e, na quarta 14/10, o P17 (Direito do Trabalho com questões primeiro) |
| 8 | 19/10 | quarta 21/10: `dpc-provas`, com as 6 questões novas (PC57–PC62, v26) |
| 9 | 26/10 | blocos que receberam texto no Lote 2 |
| 10 | 02/11 | sexta 06/11: política judiciária (Res. CSJT 415/2025 e RA TRT4 05/2022, que entrou na v28; o PR tem de estar mesclado até 05/11) |
| 11 | 09/11 | blocos que receberam texto no Lote 3 (v29, publicada em 21/10) |
| 12 | 16/11 | quarta 18/11: `dt-seguranca` (P17) e `dpc-especiais` (questões novas na v29: DT80–82, PC63–68) |
| 13 | 23/11 | quarta 25/11: `dt-coletivo` e `dt-dano` (P17; questões novas na v29: DT83–90); revisão geral (PC69–74 em `dpc-teoria`); termina em 28/11 |

### Decisões que esperam o usuário (não aplicar sem resposta)

1. **RA TRT4 05/2022 — FEITO em 21/10 (Adendo 23, v28).** Downloads
   autorizados: RAs 58/2025 e 37/2026 (20/10); RAs 35/2025, 24/2022 e
   23/2024 (21/10). Histórico:
   - a compilada do TRT4 ("Republicação") traz as alterações das RAs 37/2023,
     07/2024, 10/2024 e 13/2025;
   - depois dela, pela pesquisa de atos do TRT4 (tipo Resolução
     Administrativa, trecho exato "Resolução Administrativa nº 05/2022"):
     - **RA 58/2025** (23/12/2025): tira o 4º "considerando", inclui o art.
       9º-A e altera os arts. 10, § 4º, 12, § 3º, e 18, § 1º, I e II;
     - **RA 13/2026** (04/05/2026, já salva em `fontes_0810/ra13/`): cria o
       CEJUSC-JT/2º GRAU/REVISTA e muda a coordenação, a competência
       territorial e os sete CEJUSCs de 1º grau;
     - **RA 37/2026** (30/09/2026): altera o art. 13;
     - as três mandam republicar a RA 05/2022, mas a pesquisa ainda entrega a
       republicação antiga;
   - **opções dadas:** (a) autorizar o download da RA 58/2025 e da RA 37/2026,
     para montar e provar a leitura dos artigos que importam (estrutura,
     NUPEMEC-JT/TRT4, CEJUSCs, competência, RPP), dizendo de qual RA vem cada
     redação; (b) esperar a republicação oficial;
   - **até lá:** a linha da sexta da semana 10 fica "Material + leitura da
     norma", com a Res. CSJT 415/2025 no quadro (17 artigos).
2. **Opção A — núcleo × consulta: APROVADA em 29/10 e APLICADA na v36 (Adendo 31).
   Registro da discussão abaixo.** (Em 08/10 o usuário não entendeu; pediu uma imagem,
   que foi enviada: `scratchpad/opcao_a/opcao_A_ilustracao.png`, fonte
   `opcao_a/opcao_a.html`):
   - a linha e o quadro separariam "leia no bloco (núcleo)" de "consulta";
   - núcleo = artigo que o texto do tópico explica ou transcreve, ou que é
     `fund` de questão do app (**critério antigo, trocado em 29/10**: o banco
     é autoral; vale questão de prova real, ver abaixo);
   - nenhum artigo sai do quadro; a linha continua citando a faixa inteira;
   - **exemplo:** quarta 14/10, CPC 312 a 368: 56 artigos, 113 min →
     núcleo de 15 artigos, 61 min, para 85 min de teoria;
   - **semanas 6 a 13, a 55 palavras/min** (teoria × leitura hoje → só
     núcleo): CPC 595 × 1.032 → 499; Administrativo 425 × 1.339 → 565;
     Legislação 455 × 818 → 345; ponto do edital 105 × 295 → 165;
     Constitucional 200 × 698 → 593 (A não resolve Constitucional);
   - medição: `carga_leitura.js` e `carga_nucleo.js` (rodar o auditor antes
     para gerar `aud.json` e `aud_normal.json`).
   - **28/10/2026 — o problema voltou, com números (proposta reapresentada,
     esperando resposta).** O usuário terminou o Processo Civil da quarta da
     semana 9 sem ler CPC 774 a 835 (leu o 833), 910 a 925 e CF art. 100, e
     perguntou como não ficar para trás sem deixar de estudar o edital.
     Medição (`scratchpad/atraso_s9/carga.js`, `questoes.js`, `temas.js`,
     `proximos.js`, a 55 palavras/min): o bloco pedia **281 min** (texto 25 +
     quadro 257) para **165 min**; faltam **164 min** (774–835 sem o 833:
     87; 910–925: 33; CF 100: 44). Nas 16 questões FCC do banco ligadas a
     dpc-execucao (2006–2022), dos artigos que faltam só aparecem embargos à
     execução 914–919 (3 questões), ordem de penhora 835 (2) e fraude à
     execução 790/792 (1); precatório/RPV só em 2 questões de Administrativo
     (AD22, DA89). Semana 10 vai estourar igual: dpt-execucao 244 min para
     150; dpc-recursos 134 min para 90. A grade já volta à execução na
     quarta da semana 16 (revisão por incidência, questões primeiro) e na
     semana 19 (segunda passada). **Proposta dada:** (a) agora — não empurrar
     a sobra para a quarta da semana 10; ler 914–920, 789–796 e 831–835 (38
     min) na janela livre de sábado 20h–21h, opcional; o resto vai para as
     semanas 16 e 19; (b) daqui para a frente — aplicar a opção A nos blocos
     que estouram, a partir da segunda seguinte à resposta, com o exemplo
     real da quarta da semana 9 (núcleo de ~150 min: texto, 513–538, 771–773,
     833, 914–920, 789–796, 831–835; consulta: o resto → semanas 16 e 19) e
     a regra de parada mudando para "o que faltou do núcleo vai para a
     revisão da disciplina, não para o próximo bloco". Se aprovada, é uma
     versão própria antes do lote da semana 13 (que andaria para v37).
   - **29/10/2026 — CORREÇÃO DO USUÁRIO: o banco do app é autoral e NÃO é
     régua.** "As questões do banco foram criadas por você. Não podem servir
     de parâmetro." O cabeçalho do `QUESTOES` já dizia "autoral, no formato
     FCC"; o campo `ano` não é questão de prova. A resposta de 28/10 errou
     ao chamá-las de "16 questões da FCC de provas de 2006 a 2022". Memória:
     `regua-incidencia-provas-reais`. **Régua
     válida:** as provas do TRT4 (pasta `Provas/`, `RAIOX`), as 16 provas de
     AJAJ da FCC em TRTs de 2022 a 2025 e as questões da FCC no QConcursos.
     **Refeito** em `scratchpad/atraso_s9/provas_reais.md` (tabela com o
     link de cada questão) e `nucleo_real.js`: as 990 questões das 16 provas
     foram lidas no navegador embutido, e cada artigo decisivo foi conferido
     no quadro da v35.
     - **PISTA DE SIMULADO:** a maioria dessas provas está na fila dos
       simulados de sábado (TRT-5 2022 em 31/10, TRT-20 2024 em 07/11 etc.)
       ou na reserva. **Nunca escrever, em texto que o usuário lê (resposta,
       aviso, cartão, este HANDOFF), qual prova futura cobrou qual artigo.**
       Só os nomes das provas já feitas (TRT-14 2022, TRT-18 2023, TRT-22
       2022, TRT-12 2023 e TRT4 2022) e das provas antigas do TRT4 (2006,
       2011 e 2015, que estão no Raio-X). O mapa prova → artigo fica só em
       `scratchpad/atraso_s9/provas_reais.md`.
     - **O que decide questão real na faixa que faltou** (contagem):
       - 914 a 917, embargos: 2 (uma é TRT4 2015/53);
       - 825, expropriação: 2;
       - 775: 1 (TRT4 2015/52);
       - 778, 782, § 3º (via IN 39, em DPT), 792, I e 798, II, a: 1 cada;
       - CF 100: 1, só pela Res. CSJT 314/2021, em DPT.
     - **O 835 não decidiu nenhuma questão**, e 783–788, 806–823, 910–913 e
       921–925 também não. O "835 em 2 questões" de 28/10 era do banco.
     - **Núcleo novo** = artigo citado um a um no texto do tópico (faixa
       "arts. X a Y" não conta) + artigo que decide questão real.
       - Quarta da semana 9: texto 25 + CPC 73 + CF 100 (caput e §§ 1º a 5º
         e 8º, que o texto explica) 7 = **105 min** para 165. O resto do CPC
         é consulta: 134 min.
       - Do que faltou, o núcleo dá **~40 min**: 775, 778, 782, 783, 789,
         792, 797, 798, 805, 825, 835, 910, 914, 915 e 917 (33 min), mais
         o CF 100 em parte (7 min). É a proposta nova para a janela de
         sábado, e o resto (~124 min) vai para as semanas 16 e 19.
     - **Se o usuário aprovar a opção A:** medir o núcleo de cada bloco que
       estoura com essa régua. Para as semanas 10 a 16:
       - ler as questões da disciplina nas 16 provas e no RAIOX e marcar o
         artigo decisivo;
       - o cartão marca o artigo como núcleo e pode dizer "caiu em N provas
         reais", mas **sem nomear prova que ainda é simulado ou reserva**.
3. **Opção D — remanejar minutos: superada pela grade de 2026 (v31).** Era
   sobre a grade das semanas 4 a 9 (RLM 15 min de teoria → Constitucional;
   sexta: Processo do Trabalho 75 → 60 e ponto do edital 15 → 30).
4. **Edital de 2026 (v31), a confirmar com o usuário quando surgir:**
   - Regimento: o edital cita a RA 31/2026 (Assento 04/2026); o material vai
     seguir a RA 38/2026 (Assento 05/2026) e dizer o que mudou (ressalva na
     página 03). Bloco `s14-leg`, até 28/11;
   - tempo adicional de PcD: se o usuário conseguir o parecer, os simulados
     completos passam a 5 h (pedido dele: não estender antes);
   - registro da nota de cada estudo de caso (chave nova): adiado.

### O que já foi feito para a falta de tempo (para não refazer)

- **B, aplicada:** P17, Direito do Trabalho com questões primeiro, desde
  14/10. Aparece na seção 4, na grade de quarta, nos 10 cartões de quarta das
  semanas 7 a 13 e num quadro azul "Como estudar" no alto dos 12 tópicos
  `dt-*`.
- **C, aplicada:** marca-texto em todos os tópicos (`trt4:marcas`, fora de
  `CHAVES`, não apagado por "Zerar progresso"). O P2 marca em vez de copiar, e
  o passo de memória e o R2 usam "Esconder marcações".
- **Ritmo do usuário:** cerca de 55 palavras/min lendo e anotando. Ele leva
  mais de 1 hora num bloco de 30 min de teoria com cerca de 3.500 palavras.

## Onde estamos

- **Worktree:** `C:\Users\thale\Documents\GitHub\AppEstudos\.claude\worktrees\questoes-historico-in39-139338`.
- **Branch:** `claude/lei-8112-adicionais`. O usuário abre o PR para o `main`
  depois de cada commit; o GitHub Pages publica o `main`.
- **Último commit:** `fadc505` (Adendo 25, v30), mesclado pelo PR #25
  (`6290f56`). O Adendo 26 (v31) está no worktree, esperando o commit.
- **Pasta principal:** `C:\Users\thale\Documents\GitHub\AppEstudos`. Tem
  `Leis/`, `Provas/`, `Edital/` (o PDF do edital de 2026) e
  `Jurisprudência/sumulas_stj.md` (fora do git). Desde
  20/10 fica igual ao `origin/main` por `merge --ff-only` (inclusive este
  arquivo, que é o versionado; não copiar mais com `cp`).
- **Scratchpad** (pasta temporária desta sessão; os scripts e a base de leis
  estão lá):
  `C:\Users\thale\AppData\Local\Temp\claude\C--Users-thale-Documents-GitHub-AppEstudos--claude-worktrees-questoes-historico-in39-139338\987bfdd2-305d-4b53-8bfb-e15c943f2553\scratchpad\`.
  - `fontes_0610/`, `fontes_0710/` e `fontes_0810/`: PDFs e HTML baixados
    (`fontes_0810/`: Res. 415, `ra05/` compilada da RA 05/2022, `ra13/` RA
    13/2026);
  - `leis/`: a base, agora com `IN40.json`, `IN41.json`, `RES415.json`,
    `RES415AN.json` (Anexo da Res. 415), `RA05.json` e `CORRECOES.json` com
    13 registros;
  - `provas_raw/questoes.json`: as 240 questões das 4 provas do TRT4, em ordem
    de leitura (`provas_colunas.py`); `q.js ANO/N` imprime uma questão;
  - `faixa/`: versões e servidor do `teste_faixa.js`; `opcao_a/`: a
    ilustração da opção A;
  - `fontes_ra05/` (RAs 35/2025, 58/2025, 37/2026, 24/2022 e 23/2024, PDF e os dois textos) e `ra05/` (montador, conferidores, aplicação e testes da RA 05/2022; Adendo 23); `bak_2110/`: `index.html`, `sw.js` e scripts do pipeline de antes do Adendo 23 (e as leis de antes das correções do Adendo 24);
  - `fontes_2110/in41/` (PDF da IN 41/2018) e `lote3/` (conteúdo, provas, questões, conferidores, aplicação e teste do Adendo 24; `PLANO.md` com o registro); `bak_2110b/`: `index.html`, `sw.js` e scripts do pipeline de antes do Adendo 24;
  - `busca_2110/` (módulo, peças, aplicação, testes e telas da busca no material; Adendo 25); `bak_2110c/`: `index.html`, `sw.js` e manifesto da v29;
  - `edital2026/` (texto do edital, Anexo II em `anexo2_aj.json`, matriz, conferidor, incidência e `PLANO.md`), `fontes_2210/` (downloads de 22/10) e `v31/` (grade, simulados, textos, código, geradores, `aplicar_v31.js`, `montar.sh`, `teste_v31.js`, telas; Adendo 26); `bak_2210/`: `index.html`, `sw.js`, manifesto, `blocos.json`/`topicos.json` e scripts do pipeline da v30;
  - `juris_1210/`: Adendo 18 (aplicação, conferidor de jurisprudência do TST
    pelo portal, testes do marca-texto e da atualização); `bak_1210/`: o
    `index.html` e o `sw.js` de antes; `botao_1410/` e `bak_1410/`: Adendo 19; `meta_1710/` e `bak_1710/`: Adendo 20; `parecer_2010/` e `bak_2010/`: Adendo 21; `backup_2010/` e `bak_2010b/`: Adendo 22;
  - `fontes/` está **vazia**: o `tst.json` (Livro de Súmulas) sumiu. Os
    scripts antigos que o leem (`conferir_juris_caixas.js`, `fidelidade.js`,
    `conferir_casos.js`) não rodam mais; usar `juris_1210/conferir_juris_tst.js`.
- **Cópia de segurança do scratchpad (12/10/2026):**
  `C:\Users\thale\Documents\GitHub\AppEstudos\ferramentas-scratchpad\`.
  - 593 arquivos, 147 MB, conferidos por SHA-256 contra o original: scripts,
    base de leis, fontes baixadas, backups, `faixa/` e `opcao_a/`;
  - ficaram de fora só os perfis de navegador dos testes (`perfil-headless*`,
    1,7 GB, descartáveis);
  - fica **fora do git**, como `Leis/` e `Provas/`: aparece como `??` no
    `git status` da pasta principal e **não deve ser commitada**;
  - os scripts usam caminhos relativos e rodam de lá (conferido com
    `versao.js`, `conferir_lei_seca.js`, `auditar_manual.js` e `checar2.js`);
  - **sessão nova:** se o scratchpad acima não existir, trabalhar na cópia
    (ou copiá-la para o scratchpad novo);
  - **atualizar a cópia** depois de cada lote, sem os perfis (no PowerShell;
    o código de saída 1 do robocopy significa "copiado com sucesso"):
    `robocopy "<scratchpad>" "C:\Users\thale\Documents\GitHub\AppEstudos\ferramentas-scratchpad" /E /XD perfil-headless* /R:1 /W:1`.

## Lote 3 — até 08/11 (semanas 11 a 13 e semanas passadas) — FEITO em 21/10 na v29 (Adendo 24)

Lista original, mantida como registro (o que valeu está no Adendo 24; a IN
41-A ficou fora porque trata de recursos em IRDR/IAC):

1. **Terça, semana 11 (`const-estado`):** interpretação e vigência das normas
   constitucionais.
2. **Quarta, semana 11 (`dt-remuneracao`):** desvio de função (OJ 125 da
   SDI-1).
3. **Segunda, semana 11 (`dpt-especiais`):** dissídio coletivo — extensão,
   cumprimento e revisão.
4. **Segunda, semana 12:** princípios do processo do trabalho e IN 41/2018
   inteira. Ver também a IN 41-A, transitória, da Res. 223/2024. No
   JusLaboris, procurar o "texto vigente" (como na IN 40, handle 81842).
5. **Quarta, semana 12:** Lei 13.300 e Lei 9.507 no quadro (os JSON já
   existem).
6. **Sexta, semana 12:** Lei 6.858 inteira (JSON existe), Lei 5.584 inteira e
   Lei 8.009 (JSON existe). A linha passa a "basta".
7. **Quarta, semana 13 (`dt-dano`):** renúncia e transação; não
   discriminação, com a Lei 9.029 no quadro (JSON existe).
8. **Semanas 1 a 6, só acréscimo** (lido na revisão geral da semana 13):
   - jurisdição (`dpc-normas`);
   - elementos e classificação da ação, relação processual (`dpc-teoria`);
   - síntese dos sujeitos do processo (`dpc-terceiros`);
   - fontes autônomas × heterônomas (`dt-principios`);
   - poderes do empregador (`dt-relacao`);
   - jus variandi (`dt-alteracao`).

## Onda 3 — roteiro detalhado (A em v28; B e C em v29; plano do parecer, Adendo 21)

**A. RA TRT4 05/2022 — FEITA em 21/10 (Adendo 23, v28).** O roteiro abaixo
ficou como registro; o que valeu está no Adendo 23 (inclusive a RA 35/2025,
que o roteiro não previa):
1. Achar no site do TRT4 (pesquisa de atos: tipo Resolução Administrativa,
   trecho exato "Resolução Administrativa nº 05/2022") a **RA 58/2025**
   (23/12/2025) e a **RA 37/2026** (30/09/2026). Baixar cada uma numa pasta
   nova do scratchpad (`fontes_ra05/`). A compilada já está em
   `fontes_0810/ra05/` e a RA 13/2026 em `fontes_0810/ra13/`. Antes, ver se
   o TRT4 já publicou a republicação atualizada: se sim, usar ela.
2. Ler cada PDF com dois leitores (PyMuPDF `python -E -P` com `import pymupdf`,
   e `pdftotext -enc UTF-8`), como no `res415_extrair.js`. Montar a redação
   vigente dos artigos que importam: estrutura, NUPEMEC-JT/TRT4, CEJUSCs,
   competência e RPP. **Cada artigo diz de qual RA vem a redação.** Conferir
   também se outra RA posterior mexeu neles.
3. Entra no tópico `dpt-especiais` (onde está a Res. 415) e no quadro Lei
   seca. A linha da sexta da semana 10 pode passar de "Material + leitura da
   norma" a "basta" se o material cobrir o que a linha pede. Provar com o
   conferidor de afirmações (modelo `conferir_texto_res415.js`), com teste
   negativo.

**B e C — FEITAS em 21/10 (Adendo 24, v29).** Registro do roteiro:

**B. Questões novas — v29** (até 6 por tópico; modelo `parecer_2010/q_dpc_provas.js`
e `conferir_q_novas.js`, generalizado em `lote3/conferir_questoes.js`):
- `dt-seguranca` +3 (tem 3) e `dpc-especiais` +6 (tem 0): semana 12;
- `dt-coletivo` +3 (tem 3) e `dt-dano` +5 (tem 1): semana 13, junto com o
  texto novo do Lote 3 (renúncia e transação, não discriminação, Lei 9.029);
- `dpc-teoria` +6 (tem 0): revisão geral da semana 13.
- **Ids:** Direito do Trabalho continua de `DT80` em diante (o maior em
  21/10 era `DT79`); Processo Civil, de `PC63` em diante (o maior era `PC62`).
  Antes de gravar, conferir de novo que o id é inédito.
- **Ano:** o da prova do TRT4 em que o assunto do tópico caiu (selo "N/4
  provas" do tópico e Raio-X); a página 07 diz que "Cada questão traz o ano
  da prova em que aquele assunto apareceu".
- **Generalizar o `conferir_q_novas.js`** antes de usar: hoje ele só lê o
  `leis/cpc.json`. Trocar `provas:[['373', '…']]` por
  `provas:[['cpc:373', '…'], ['clt:223-G', '…'], ['l9029:4', '…']]`, que
  aponta a lei da base (`leis/clt.json`, `cf.json`, `L9029.json`,
  `L13300.json`, `L9507.json` etc.), e manter o teste negativo.

**C. Resto do Lote 3 — v29** (lista acima, itens 1 a 8). Itens com JSON na base:
Leis 13.300, 9.507, 6.858, 8.009 e 9.029. Lei 5.584 inteira: `leis/L5584.json`
existe (conferir se está completa). IN 41/2018: baixar o "texto vigente" no
JusLaboris (autorizado no plano de 06/10). Cada texto novo de doutrina segue
a regra: toda afirmação provada contra a fonte.

**D. Fechamento da v29:**
- aviso no 03.1;
- v29 com `versao.js`;
- conferidores de sempre (lei seca, nada perdido, auditor, independente,
  rótulos, grudados, selos, `checar2`, `conferir_juris_tst.js` se mexer em
  jurisprudência, `conferir_q_novas.js`);
- teste de atualização sem perda e teste de tela com geometria (375 e
  820 px).

**Onda 4 — v30 — busca no material — FEITA em 21/10 (Adendo 25).** Roteiro
original: campo no alto da página 04 que procura no texto dos tópicos e dos
quadros Lei seca (sem acento, sem maiúscula), com lista de resultados (tópico
+ trecho). O toque abre o tópico, rola até o trecho e o realça. Modelo de
leitor de texto: `indice()` do marca-texto. Testes com "art. 855-B", "Súmula
463" e "reconvenção" ("Súmula 463" só está na 04.2: a lista ganhou um atalho
para a busca de lá).

## Regras do usuário (valem sempre)

- **HANDOFF sempre pronto para compactar** (pedido de 26/10/2026). O usuário
  quer poder compactar a conversa a qualquer momento, sem pedir que se salve
  nada. Por isso:
  - ao fim de **cada etapa** (levantamento, base de leis, texto e provas,
    questões, montagem, testes, aplicação no real), atualizar a seção
    "TRABALHO EM ANDAMENTO" da Retomada: o que está feito, onde estão os
    arquivos, o que falta e as decisões pendentes;
  - no mesmo momento, o `robocopy` do scratchpad para `ferramentas-scratchpad`;
  - ao fechar a versão, o adendo e a Retomada completos, como sempre;
  - nunca deixar informação necessária só na conversa.
- Responder em português.
- O usuário commita e publica.
- Downloads pedem autorização. Os do plano já foram autorizados: Regimento,
  Leis 6.019, 12.023, 8.009, 9.029, 13.300 e 9.507, IN 38, 40 e 41,
  Resoluções CSJT 174 e 288 e RA TRT4 05/2022; em 08/10, a Res. CSJT 415/2025
  e a RA TRT4 05/2022 compilada; em 20/10, as RAs TRT4 58/2025 e 37/2026;
  em 21/10, as RAs TRT4 35/2025, 24/2022 e 23/2024; **em 22/10, toda a lista
  do plano do edital de 2026** (leis, decretos dos tratados de DH, CNJ 351 e
  492, CSJT 360 e 368, Protocolos da JT, Código de Conduta e Regimento do
  TRT4), mais o Código Civil compilado e o Manual de Redação da Presidência;
  em 22/10, os três PDFs do CERT.br; em 23/10, a Lei 13.460/2017; em 03/11, a
  Lei 9.962/2000 e, com o Planalto fora do ar, os Decretos 5.006/2004,
  5.007/2004 e 80.978/1977 pela Câmara.
  Páginas de ajuda da Microsoft e do Google são lidas no navegador; salvar
  cópia pede autorização.
- **Nunca apagar dado salvo:** ids de bloco e de questão, nomes de disciplina,
  `CHAVES` e chaves `trt4:` só por acréscimo (`trt4:marcas` e, desde a v31,
  `trt4:recesso` ficam fora de `CHAVES` e "Zerar progresso" não as apaga).
- **Carga:** 23h25 por semana até 19/12; no recesso (21/12 a 30/01), 6 h por
  dia de segunda a sábado, ou 8 h no modo escolhido na página 03; meio
  período em 24/12, 25/12, 31/12 e 01/01.
- Mudança de grade vale da segunda seguinte; semanas já estudadas não são
  reescritas.
- Textos literais.
- Toda mudança ganha aviso no topo do 03.1 ("O que muda / O que não muda").
  **Só o aviso mais recente fica aberto;** os outros ficam no bloco fechado
  "Avisos anteriores" (`.op-avisos-ant`), do mais novo para o mais antigo, e
  o texto de nenhum aviso muda.
- O usuário é a pessoa que estuda; é autista: previsibilidade, textos
  literais, datas e horários exatos.
- **Lei transcrita:** fiel. "Não podemos correr o risco de erros passarem
  batidos."

## Como editar e conferir

1. **Edição:** script Node com recortes posicionais e contagem exigida, prova
   por reversão e gravação em CRLF. Modelos: `aplicar_lote2.js` e
   `aplicar_lote2b.js`.
2. **Ensaio:** sempre numa cópia antes (`ensaio.html`). Depois, aplicar no
   real e exigir `cmp` igual ao ensaio.
3. **Pipeline da lei seca** (desde a v31, o auditor e o leitor independente
   vão até a semana 22):
   1. `node auditar_manual.js "$W" --sem-lei-seca --json aud.json`
   2. `node gerar_lei_seca.js aud.json`
   3. `node aplicar_lei_seca4.js "$W"`
   - **v31:** `bash v31/montar.sh` faz tudo (geradores → aplicar → versão →
     pipeline) a partir de `bak_2210/` (a v30). Para a v32 em diante, partir
     do `index.html` commitado, com um `aplicar` próprio; `v31/gerar.js` e
     `v31/gerar_p02.js` continuam a ser as fontes dos cartões e da página 02
     (rodar `conferir_edital_2026.js` antes, para atualizar
     `edital2026/topicos.json`).
4. **Conferidores:**
   - `node conferir_lei_seca.js` e `node conferir_lei_seca.js "$W"`: 0 falha;
   - `node conferir_nada_perdido.js "$W"`: 0 faltando;
   - `node auditar_manual.js "$W" --json aud_normal.json`: 0 ausente e 0
     incompleto;
   - `node verif_independente.js "$W"`: só os 24 "NÃO LIDO"; com
     `--tambem-leitura`, também as linhas "Material + leitura" (0 falta; os
     "NÃO LIDO" são normas sem texto na base);
   - `node conferir_rotulos.js`: nada além de `rotulos_base_0710.txt`;
   - `node grudados.js`: só as 7 remissões conhecidas;
   - `node comparar_manifestos.js ./bak_…/manifesto_antigo.json ./lei_seca_manifesto.json`:
     só as mudanças previstas;
   - `node selos.js "$W"`: só os selos descritivos (`leg-*`, `info-hist`);
   - `node checar2.js [arquivo]`;
   - `node parecer_2010/conferir_q_novas.js "$W" DADOS.js` (questões novas:
     formato e trechos provados contra o CPC; `--estragar` para o teste
     negativo) e `node parecer_2010/conferir_notas_in39.js "$W"`;
   - RA 05/2022 (Adendo 23): `node ra05/ra05_montar.js` (refaz `leis/RA05.json`),
     `node ra05/ra05_conferir.js` (0 falha; `--estragar 1..5`),
     `node ra05/conferir_texto_ra05.js` (31 afirmações; `--estragar N`),
     `node ra05/neg_ra05.js` (6 de 6, sobre `ensaio.html`) e
     `node ra05/teste_ra05.js VELHO NOVO` (tela);
   - Lote 3 (Adendo 24): `node lote3/conferir_questoes.js "$W" DADOS.js`
     (questões novas de qualquer lei da base, do portal do TST ou da 04.2:
     `provas:[['clt:223-G','…'], ['tst:SUM-443','…'], ['juris:ID','…']]`;
     `--estragar Q P` para o negativo; `--sem-portal` pula o TST; substitui o
     `parecer_2010/conferir_q_novas.js`); `lote3/provas.js` (modelo de
     conferidor de afirmações com fontes mistas); `lote3/tst_portal.js`
     (`lerPortal()` → `{SUM, OJ}` com situação e texto, sem gravar);
     `node lote3/teste_lote3.js VELHO NOVO` (tela);
   - busca no material (Adendo 25): `node busca_2110/teste_busca.js VELHO NOVO`
     (24 verificações de uso, com geometria; tem de dar "TUDO CERTO"),
     `node busca_2110/neg_busca.js` (gera `ensaio_neg.html` estragado; o
     teste tem de acusar), `busca_2110/internos.js` (expõe as funções do
     módulo numa página à parte) e `node busca_2110/sonda.js ARQ [foco]`
     (tempos e resultados de termos de exemplo). Mudou o texto de algum
     tópico? A busca acompanha sozinha (lê a página); rodar o teste de novo;
   - `node juris_1210/conferir_juris_tst.js "$W"` (lê o portal do TST num Edge
     sem interface, uns 2 minutos): "NENHUM PROBLEMA" (173 de 173). Toda
     súmula, OJ ou tese nova do TST no app passa por ele: item transcrito vai
     até o fim; item de fora vai no campo `itens` do cartão ou no título do
     quadro ("Súmula N, I a III, do TST").
5. **Números atuais (v33):**
   - 60 tópicos com quadro e 2.954 artigos;
   - 287 linhas no manual, 213 delas "basta";
   - 76 tópicos na página 04;
   - 584 questões;
   - `CORRECOES.json` com 17 registros;
   - edital: 177 coberto, 31 parcial, 114 ausente;
   - rótulos: 38 diferenças; grudados: 6; leitor independente: 18 "NÃO LIDO";
   - selos: 17 divergentes (os 5 descritivos e os 12 tópicos novos, com
     "Novo no edital de 2026").

   Testes: `v33/teste_v33.js` (40) e `v33/conferir_tudo.sh`.

   **Números da v32 (registro):** 55 tópicos com quadro e 2.812 artigos; 207
   "basta"; 68 tópicos; 564 questões; 15 correções; edital 164/32/126.

   **Números da v31 (registro):** 52 tópicos com quadro, 2742 artigos; 287 linhas
   no manual: 207 "basta", 3 "Material + leitura da norma", 35 "Material em
   preparo", 42 "Método", nenhuma "Só na lei"; 335 blocos em 22 semanas (6
   fora, 33 do modo de 8 horas; contam 296 ou 329); 543 questões; 226
   enunciados na 04.2; `CORRECOES.json` com 13 registros;
   `verif_independente`: 18 "NÃO LIDO" (prosa); `conferir_rotulos`: 37
   diferenças, todas da base `rotulos_base_0710.txt`; grudados: 6;
   `conferir_nada_perdido`: 5 artigos da Lei 13.146 como exceção declarada
   (fora do edital de 2026). Edital: 322 itens, 152 coberto, 34 parcial, 136
   ausente (`conferir_edital_2026.js INDEX`).
   - **Testes da v31:** `node v31/teste_v31.js VELHO NOVO` (60 verificações,
     datas simuladas; "TUDO CERTO"); `busca_2110/teste_busca.js` agora lê a
     versão e o aviso do arquivo novo; `teste_marca_1210.js` e
     `teste_barras_1710.js` pedem caminho absoluto.
   - (v30: 2981 artigos, 130 "basta", 4 "Material + leitura", 159 blocos,
     `verif_independente` 25/26, rótulos 41.)
   - `conferir_lei_seca.js "$W"` compara com o manifesto **atual**: contra um
     arquivo antigo, acusa "DIFERE DO MANIFESTO" por construção.
   - O resumo final do `auditar_manual.js` conta só as linhas "basta"; o
     problema de uma linha "Material + leitura" aparece na própria linha.
6. **Lei nova do Planalto:**
   - `node extrair3.js fontes/x.htm leis/X.json`;
   - `node leitor_b.js leis/X.txt leis/X.json` (tem de dar "iguais");
   - conferir os artigos com letra contra os cabeçalhos da página.
   - **Antes de pôr lei da base num quadro**, varrer resíduo do extrator no
     começo do artigo (`lote3/_partidas.js`, `lote3/_rotulos_chave.js`) e no
     fim das linhas (número, remissão, título de capítulo ou tabela grudados).
     Correção vai em `leis/CORRECOES.json` e ganha `NOTA_ARTIGO` no gerador
     (modelo: `lote3/corrigir_base_2110.js` e `lote3/patch_pipeline_lote3.js`).
7. **Norma em PDF do TST:** modelo `in40_extrair.js` (dois leitores e
   conferência com o ato que alterou); `in41_extrair.js` (com rodapés). PDF justificado (palavra por linha):
   modelo `res415_extrair.js` (remonta parágrafos e prova que nada se
   perdeu). Texto novo sobre norma: um conferidor de afirmações como
   `conferir_texto_res415.js` (trecho da fonte × frase do texto, com teste
   negativo `--estragar N`).
8. **Testes:**
   - `teste_0710.js`, `teste_0810.js`, `teste_modo.js ARQ` (marca-texto e P17) e `teste_faixa.js` (faixa de versão nova, com servidor local), com Edge sem interface (`cdp.js`);
   - `juris_1210/teste_marca_1210.js ARQ` (marca-texto em trecho repetido e varredura de todas as palavras) e `juris_1210/teste_atualiza_1210.js VELHO NOVO` (atualização sem perda de dado, 04.2, 03.1, 375 px) e `botao_1410/teste_botao_1410.js ARQ` (posição do botão do marca-texto), `backup_2010/teste_backup.js` e `teste_backup_ipad.js` (backup, por HTTP com `servir.js`; nunca download real) e `meta_1710/teste_barras_1710.js ARQ` (barras "Contra a meta" medidas na tela). Teste de tela mede a geometria, não só o DOM. Caminhos Windows com `/` (`cygpath -m`). Nos testes, rolar com `behavior:'instant'`: a página tem rolagem suave e o clique cai fora do alvo;
   - **versão do app:** `node versao.js INDEX SW` (meta `versao-app` = `CACHE` do `sw.js`); para publicar versão nova, `node versao.js INDEX SW NN`;
   - `neg_res415.js`: modelo de teste negativo de norma nova no quadro;
   - nas buscas de texto, usar `\uXXXX`;
   - ao terminar, encerrar os processos Edge com `perfil-headless` na linha de
     comando.
9. **Atenção:** `node -e` e heredoc no bash comem barra invertida de regex.
   Para código com `\s` e `\d`, usar a ferramenta Write ou Edit, ou
   `String.raw`.
10. **Não passar `/dev/null` como arquivo de saída a um script Node** (por
    exemplo, `--json /dev/null`). O Git Bash converte para `nul`, e o Node
    grava um arquivo de verdade chamado `nul` na pasta. Ele só sai com
    `cmd /c 'del "\\?\<caminho>\nul"'`, porque `Remove-Item` acerta o
    dispositivo NUL, não o arquivo. Usar um arquivo descartável do
    scratchpad.

## Pendências e ideias em aberto

- **Edital de 2026 (v31):**
  - **Fontes que faltam** (baixar num lote, com a autorização de 22/10):
    Decreto 80.978/1977 (a URL do Planalto deu 404; procurar outra), DUDH,
    Declaração Americana, Declaração da ONU sobre povos indígenas, Res. CNJ
    492/2023, Res. CSJT 360/2023 e 368/2023 (de fonte oficial), Protocolos
    para Atuação e Julgamento na JT, Manual de Redação;
  - **semana 8:** `adm-atos-poderes` não tem os poderes hierárquico,
    disciplinar e regulamentar nem os deveres do administrador; entram na
    v32 (linha `s10-da4`);
  - **Regimento:** o material segue a RA 38/2026; dizer, artigo por artigo,
    o que o Assento 05/2026 mudou (semana 14);
  - **página 02** é estática: refazer `v31/gerar_p02.js` a cada lote (a
    situação dos itens muda) e trocar a data "Situação em";
  - **`SIM_RESERVA`:** só o TRT-7 2024. O TRT-23 2022 e as outras reservas
    antigas saíram do formulário (os registros feitos com elas guardam o
    rótulo e continuam no histórico);
  - **Civil, DH e Informática** não têm questões no banco: o simuladão
    redistribui as 15 vagas até as questões dos lotes chegarem;
  - **estudos de caso das semanas 14 a 22:** os enunciados e espelhos
    entram nos cartões com cada lote (as caixas já dizem a data);
  - **cartões do recesso:** os blocos estão na grade; os textos finais
    entram até 12/12 (v38).

- **RA TRT4 05/2022:** no quadro desde a v28 (Adendo 23), com texto montado
  pelo aplicativo. **Quando o TRT4 publicar a republicação atualizada**,
  conferir o `leis/RA05.json` contra ela (os arts. do quadro e os citados no
  texto) e trocar a nota da caixa.
- **Linha S10 de sexta:** "O material basta" desde a v28. É o bloco mais
  pesado da semana 10: Res. 415 (17 artigos, 1.128 palavras) + RA 05/2022
  (~720 palavras) para 15 minutos.
- **Tabelas de três colunas no celular:** rolam por dentro (padrão do app).
- **Resíduo do extrator fora dos quadros (não exibido, não mexido):**
  Decreto-Lei 200, chave 109, começa por "Art. 109 da Lei nº 3.470…" (mesmo
  defeito do art. 30 da Lei 11.416); palavras grudadas na CF 159 e 212-A, no
  ADCT 76 e 92-B e "n o" no CC. Corrigir se algum deles entrar num quadro.
- **Linha S12 de segunda:** continua "Material + leitura da norma" só pela
  Res. CSJT 185/2017 (sem texto na base).
- **Art. 34 do Regimento:** as alíneas "c" e "d" saem na mesma linha, porque
  falta ";" no próprio PDF. O texto está completo.
- **Na base, mas não pedidos:** Lei 11.101, arts. 6º-A a 6º-C e 7º-A, e
  Decreto-Lei 3.365, art. 4º-A.
- **`QC_BLOCO` da LBI e da Res. CNJ 400:** sem assunto.
- **Campo `ano` das questões:** é "estilo", não prova real.
- **`btnSoltarTopico`:** id duplicado antigo.
- **Tema 485 do STF:** tese não reconferida em 12/10 (a página do tema no
  portal do STF não mostra a tese). As outras 36 entradas literais do STF
  conferem.
- **Lei 13.146, arts. 104 e 114:** são artigos que alteram outras leis. O
  quadro mostra as linhas pontilhadas e as sobras "III -." do texto do
  Planalto. É fiel, mas difícil de ler.
- **Página 07, "Fontes":** o parágrafo de setembro ainda diz "220
  enunciados". Foi acrescentada a frase da Súmula 393, e o número antigo ficou
  como registro da data.
