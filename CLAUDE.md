# Meu Painel de Gestão

Painel pessoal de gestão do John (Marketing Manager, JBS). É só dele: separado do Painel de Pautas
(`ojohnmf-glitch/pauta_mkt`, que o time acompanha) e do Farol. Idioma da interface e das respostas: português.

## O que é

Um único `index.html` (HTML, CSS e JS inline, sem build e sem dependências). Cinco abas:
Visão geral (painel de pautas: listas de tarefas em modo lista ou quadro kanban, com a coluna Anotações e ideias à direita),
Áreas, a aba da gestora (nome configurável; pontos de atenção dela e projetos para o 1:1), Time, Desenvolvimento.
A aba Prioridades foi removida: o tipo `prioridade` ficou oculto do menu Novo e as que existem ainda aparecem nos cartões de área.

## Como o código está organizado

- `TIPOS`: esquema de cada tipo de registro (`area`, `atencao`, `projeto`, `prioridade`, `pessoa`, `avaliacao`, `devponto`,
  `acaodev`, que é o plano de ação da aba Desenvolvimento, desenhado em `planoAcao()` como tabela que vira cards no celular,
  e `iniciativa`, projeto simples de uma área com título, prazo e descrição, listado dentro do cartão da área).
  Projetos da área (`iniRow`, `iniAddBox`): criados pelo campo "+ Adicionar projeto" no próprio cartão (Enter cria e
  mantém o foco), nome e descrição editados no lugar (`textoVivo`), prazo pelo menu de data (`popOpcoes` com `soData`),
  arrastar e excluir em dois cliques. Sem gaveta.
  Projetos para o 1:1 na aba da gestora (`projItem`, `projAddBox`, `projPainel`): mesmo padrão, em dois painéis
  ("No próximo 1:1" e "Fora desta pauta", cada um com seu campo de adicionar). Saúde e área por `selChip`, botão
  "Levar ao 1:1" alterna o painel; Andamento, Próximo passo e "Preciso da gestora" são campos de texto no lugar.
  Pontos de atenção (`atItem`, `atAddBox`, `atPainel`): mesmo padrão; caixa de marcar = endereçado (vai para o painel
  "Endereçados"), área por `selChip`, data em que foi levantado pelo menu de data, Contexto e "O que estou fazendo" no lugar.
  A gaveta de edição (`openDrawer`) é gerada a partir dele. Campo novo = uma linha em `campos`.
- Painel de pautas (`pautas()`): tipos `lista` (bloco ou coluna, título editável no lugar, `cor` de fundo escolhida pela
  bolinha do cabeçalho entre `CORES_LISTA`, tons claros das cores de área) e `tarefa` (texto editável no
  lugar, `feito`, `prazo`, `prioridade` alta/media/baixa). O modo (`lista` ou `quadro`) fica em `config.visaoModo`.
  Menu flutuante `openPop` + `popOpcoes` (pela setinha para baixo) para data (Hoje, Amanhã, +7 dias, Escolher abre `calendario()`
  desenhado no próprio menu), prioridade, Arquivar e Excluir; clicar de novo na opção marcada desmarca. Tarefas arrastam
  dentro e entre blocos (`sortable` com `group`), blocos arrastam entre si. Concluídas vão para o fim do bloco;
  arquivadas (`arquivada: true`) somem e voltam pelo rodapé "Mostrar n arquivadas".
- Anotações e ideias (`notas()`): tipo `nota` (`texto`, `trechos`, `cor`, `criadoEm`), coluna à direita da Visão geral
  (abaixo das listas no celular). "+ Adicionar" cria no topo e já foca. O texto é um editor `contenteditable` com barra
  oculta que aparece ao editar: negrito, itálico, sublinhado (também Ctrl+B/I/U) e cor de fundo (`CORES_NOTA`).
  A formatação é guardada como trechos `{t, b, i, u}` (`trechosDoEditor`) e redesenhada com nós de texto dentro de
  b/i/u (`nosDosTrechos`); nunca guardar nem inserir HTML. Colar entra como texto simples. `texto` guarda a versão
  sem formatação. Arrastar pelo ⋮⋮ e excluir em dois cliques.
- Texto da tarefa: `textarea` de uma linha que cresce (`ajustarAltura`), para mostrar o texto inteiro; Enter sai do campo.
- `config`: registro único de ajustes (id fixo `config`, item "Ajustes…" no fim do menu Novo, sem excluir). Guarda o nome da
  gestora; `G()` devolve esse nome e os rótulos que o citam em `TIPOS` são funções, resolvidas por `tx()`.
  Padrão quando vazio: "Gestora". Nunca escrever o nome real no código. Guarda também `gaps` (um por linha):
  `gapsOpts()` junta os quatro padrão, os de Ajustes e qualquer valor já usado nas ações.
- Ordenação por arrasto: `sortable(container, onDrop, {group, horizontal, zone})` arrasta pelo `.grip` (ponteiro, serve
  para mouse e toque); `onDrop(ids, destino)`. `reordenar(ids)` grava `ordem` sequencial; `moverTarefas` troca também a lista. Os dois aplicam a nova ordem de uma vez
  (gravações silenciosas e um único `render()`), sem esperar a rede entre um item e outro. Edição direto na tabela: `inlineTexto` e `inlineData`.
- `VIEWS`: uma função por aba, que devolve o DOM da tela. `render()` redesenha tudo a cada mudança.
- `h(tag, attrs, ...filhos)`: único jeito de criar DOM. Texto do usuário entra sempre como nó de texto, nunca como HTML.
- Dados: todos os registros ficam numa coleção `itens`, um documento por registro, com o campo `tipo`.
  `put` / `patch` / `del` gravam; `init()` escolhe o armazenamento. No Supabase a gravação é otimista: a tela muda na
  hora e a rede grava em fila por registro (`enfileirar`), desfazendo se falhar. Só a gravação mais recente de cada
  registro vai à rede (`versoes`): as que ficaram para trás na fila são puladas. `patch(id, campos, { silent: true })`
  grava sem redesenhar; textos editados no lugar usam `textoVivo()` (grava ao digitar e ao sair do campo).
  `render()` preserva o campo em foco que tenha `data-foco` (texto e cursor; no editor de anotação, devolve o próprio cartão). Nunca gravar só depois da resposta da rede
  e redesenhar: isso apagava o que estava sendo digitado.

## Armazenamento

- Como artifact no claude.ai: banco do artifact (`claude.use("db")`), regra de leitura e escrita só do dono.
- Hospedado (GitHub Pages): Supabase, projeto `painel-gestao` (ref `dyugezzehsewxjwhpqnw`, região sa-east-1), separado
  do `pauta_mkt`. Tabela `public.itens` (`id`, `user_id`, `tipo`, `dados` jsonb, `ordem`) com RLS por usuário.
  Login por link mágico (`signInWithOtp`); um trigger em `auth.users` só deixa criar conta para e-mails listados em
  `privado.emails_permitidos`. A biblioteca `supabase-js` é carregada do jsDelivr só neste modo; a chave publicável
  no `index.html` é pública por desenho. Não repetir o modelo do `pauta_mkt` (aberto para quem tem o link).
- `file://` ou falha ao carregar a biblioteca: `localStorage` (chave `painel-gestao-v1`). Na primeira entrada com a
  conta e a nuvem vazia, o conteúdo local é importado e a chave apagada.
- Dados iniciais do plano de ação ficam só no banco (`privado.plano_inicial`): um trigger em `auth.users` os copia
  para `itens` quando a conta é criada. Nada de seed no código.
- Configuração manual no painel do Supabase (Authentication → URL Configuration): Site URL e Redirect URL apontando
  para a URL do GitHub Pages, senão o link do e-mail volta para localhost.

## Regras

- O painel guarda avaliações e comentários sobre pessoas do time. Nunca colocar dados reais no repositório
  (ele é público): nada de seeds com conteúdo, nada de dados em commits, issues ou exemplos.
- Visual: mesma linguagem do Painel de Pautas. Tokens no `:root`; faixas de cor por área (`.c-lime`, `.c-mint`,
  `.c-lav`, `.c-forest`, `.c-sand`, `.c-gray`); cartões de raio 22px; um único verde de ação; tema claro apenas.
- Sem `alert` / `confirm` / `prompt`: exclusão é em dois cliques no próprio botão.
- Sem textos explicativos na interface: nada de subtítulos de seção, ajudas em campos ou frases de instrução.
  Só títulos, rótulos curtos e mensagens de estado (ex.: "Nenhum ponto em aberto.").

## Testar

Abrir `index.html` direto no navegador (cai no modo local). Checagem rápida de sintaxe:
extrair o `<script>` e rodar `node --check`.

## Fluxo

Depois de testar, fazer merge em `main` e publicar direto, sem pedir confirmação (autorizado pelo John).
Acompanhar o deploy do GitHub Pages até concluir; se falhar por erro do GitHub, refazer.
