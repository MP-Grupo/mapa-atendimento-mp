# Revisão da tela Tarefas (06/12/2026)

Só leitura. Nada foi alterado no código, no banco nem publicado. Lido no ramo `pacote-rodada-f-telas` (último commit `0efd779`, Pacote L) e na cópia dos dados de 30/11/2026, 19h42 (`Dropbox/backup/Mapa/2026-11-30-1942.json`). Clientes não aparecem aqui.

Pedido do Gabriel: (1) atribuir uma tarefa a mais de uma pessoa; (2) restringir quem vê uma tarefa (esconder da Ellen ou de qualquer outro); (3) revisar a tela inteira para otimizar. O Gabriel vai usar a tela e trazer mais pontos; esta revisão é a base para a Ficha de Pedido.

---

## 1. Resumo para o Gabriel

**Hoje uma tarefa tem um dono só** (campo `resp`: Gabriel, Alan, Evaldo, Ellen ou "Sócios"). O Mapa inteiro parte disso: a fila da Hoje, a Caixa rápida, a Semana, a Equipe, o Calendário, o Encaminhar, o Delegar em lote. São **29 pontos do código** que perguntam "o dono é fulano?".

**Hoje qualquer tarefa é vista por todos.** A tela Tarefas, a Hoje, o Calendário e os números da Equipe não escondem nada de ninguém. Existe uma exceção já pronta: no **histórico do caso** (Andamentos), cada registro e cada tarefa tem o campo **"quem vê"** (`ve`: Todos / Só sócios / Só eu), e lá a regra funciona. Esse mesmo campo já está gravado em 217 das 259 tarefas (vieram dos lotes do Claude), 3 delas como "só sócios"; mas **a tela Tarefas ignora o campo**: a Ellen vê essas 3 normalmente. Ou seja, a restrição já existe pela metade; falta aplicá-la em todas as telas.

**Mais de uma pessoa já existe pela metade também.** No histórico do caso, "Atribuir tarefa" aceita marcar várias pessoas e cria **uma tarefa para cada uma**, ligadas por um número de grupo. Funciona, mas cada cópia é independente (duas linhas no Por cliente, concluir uma não conclui a outra, editar uma não edita a outra).

### O que proponho (resumo)

| Nº | Mudança | Como fica para a equipe | Tamanho |
|---|---|---|---|
| M1 | **Vários responsáveis numa tarefa só** | Na janela da tarefa, em vez de uma lista com um nome, caixinhas: marca quem quiser. A tarefa aparece na Hoje de cada um, com as iniciais de todos no cartão. Quem concluir, conclui para todos; os outros recebem o post-it verde (o mesmo do "fulano concluiu a tarefa que você criou"). O primeiro marcado continua sendo "quem responde" (é o nome que os relatórios antigos usam até serem atualizados). | médio |
| M2 | **Quem vê a tarefa** | Na mesma janela, campo "Quem vê": Todos · Só sócios · Só eu · Escolher pessoas. Quem não está na lista não vê a tarefa em lugar nenhum (Tarefas, Hoje, Calendário, Semana, Equipe, busca, exportar). O responsável e quem criou sempre veem; o Gabriel (master) sempre vê tudo. Nada é apagado, só escondido para aquela pessoa. | pequeno a médio, porque entra num ponto só (`tfLista`) |
| M3 | **Arrumações da tela** (ver seção 3) | Uma regra só para "atrasada", uma regra só para "pode excluir", botões de cima agrupados, filtro de Área escondido enquanto ninguém usa área, botão da Plataforma antiga some. | pequeno, em partes |

**Nenhuma seção nova, nenhum campo apagado ou renomeado** (Trava 2). Campos novos, só dentro de `tarefas[]`: `resps` (lista de nomes) e `veQuem` (lista de nomes), mais um valor novo `"lista"` no campo `ve` que já existe.

### Decisões tomadas pelo Gabriel em 06/12/2026 (no chat, após a revisão)

1. **Feito:** um Feito para todos. Quem fizer, fez; os outros donos recebem o post-it verde.
2. **"Atribuir tarefa" do caso:** passa a criar uma tarefa só com várias pessoas. As cópias antigas com `grupo` ficam como estão.
3. **Quem muda o "Quem vê":** quem criou a tarefa e os sócios. A Ellen pode marcar "Só eu" nas que ela criar; o master vê tudo.
4. **Contador do escondido:** nenhum sinal para quem não vê.
5. **"Sócios" como dono:** sai da lista para tarefas novas (marca-se os três); as antigas continuam funcionando, nada é convertido.
6. **Números da Equipe e da Semana:** a tarefa compartilhada conta 1 para cada dono, com a marca "compartilhada" no cartão.

O Gabriel aprovou a direção de M1, M2 e M3 ("gostei, dá para ter todas essas opções"). A Ficha de Pedido sai depois dos pontos que ele trouxer do uso da tela.

### Decisões que eram do Gabriel (texto original da revisão, mantido para histórico)

1. **Tarefa compartilhada: um "Feito" para todos ou um para cada?** Proponho **um para todos** (é uma tarefa só; quem fez, fez). A alternativa "cada um dá o seu Feito" é possível, mas vira outra coisa (lista de presença) e complica a Hoje.
2. **"Atribuir tarefa" do histórico do caso**: passa a criar **uma tarefa com várias pessoas** (igual ao M1) ou continua criando uma por pessoa? Proponho **uma só**, para o Mapa ter uma regra. As antigas com `grupo` ficam como estão.
3. **Quem pode mudar o "Quem vê"?** Proponho: **quem criou a tarefa e os sócios**. A Ellen pode marcar "Só eu" nas tarefas que ela mesma criar (o Gabriel vê mesmo assim, por ser master). Se preferir, só sócios.
4. **A pessoa escondida deve saber que existe algo escondido?** Proponho **não** (tom delicado: a Ellen não vê contador de "N tarefas que você não pode ver").
5. **O "Sócios" como dono continua?** Hoje "Sócios" é um nome a mais na lista de donos. Com o M1 ele vira redundante (marca Gabriel + Alan + Evaldo). Proponho **manter o valor antigo funcionando** nas tarefas que já existem e **tirar da lista** para tarefas novas. Nada é convertido.
6. **Os números da Equipe e da Semana** contam a tarefa compartilhada **para cada pessoa** (uma tarefa com 2 nomes conta 1 para cada um)? Proponho sim, com a nota "compartilhada" no cartão.

---

## 2. Como a tela está hoje (mapa técnico)

### 2.1 Dados (`estado.dados.tarefas`, cópia de 30/11: 259 tarefas, 194 abertas)

Campos presentes em todas: `id, t, quem, txt, obs, area, resp, data (fatal), dataComp (compromisso), done, status (pendente/andamento/concluida), prio, pessoa, caso`. Presentes em parte: `origem` (230: claude 217, anotar 9, caixa 3, decisao 1), `ve` (217: todos 214, socios 3), `lote` (217), `doneBy/doneEm` (67), `triar` (12), `edits` (3), `enc` (1). Previstos no código e ainda sem uso nos dados: `arq, arqBy, arqEm, notas[], recId, modeloId, grupo, p79Avisado`.

Distribuição: dono Gabriel 114 (82 abertas), Alan 76 (69), Ellen 67 (41), Evaldo 2 (2); criadas pelo Gabriel 228 e pela Ellen 31. `area` vazia em 246 de 259; `prio` vazia em 256; `status` "andamento" em 1. `docs/CONTAGEM-BASE.md` ainda marca 152 tarefas (desatualizado; atualizar antes de qualquer publicação).

Seção auxiliar: `tfExcluidas` (lixeira do Por cliente, com justificativa).

### 2.2 Camadas de código (todas no `index.html`)

A tela é montada por `viewTarefas2` (linha 3366) e depois **seis camadas** redesenham o HTML por cima, cada uma trocando um trecho por texto (`replace`/`indexOf`):

| Ordem | Linha | O que faz |
|---|---|---|
| base | 3366 `viewTarefas2`, 3379 `tfModal2`, 5223 `tfLi2`, 5229 `tfCard` | Quadro e Lista, janela da tarefa, linha e cartão |
| Pacote 16 | 7962 | janela: texto só quem criou ou o Gabriel edita (`cxPode`) |
| Por cliente (tc) | 13192 view, 13216 `tcItem`, 13281 janela | visão Por cliente (padrão), lixeira `tfExcluidas`, Excluir com justificativa |
| Pacote 38 | 15328 | barra "Selecionar várias para delegar ou dar nova data" |
| Pacote 66 | 17888 | janela: caminho de volta ao caso e à pessoa |
| Pacote 70 | 18246 | botão Exportar (.csv) |
| Pacote 69 | 18273 | chip Atrasadas; duas datas na Lista; aviso a quem criou (`ACT.tfDone2`, 18292); lápis no cartão |
| Pacote 64 | 18612 | esqueleto único (caminho › título › busca, Filtrar/Ordenar) |
| Pacote I | 20626 em diante | botões Editar e + Nota em cada linha; janela mostra notas; equipe sem ✕ |

Código da primeira geração ainda no arquivo e, pelo que vi, **sem caminho de chegada**: `viewCentral` (2972), `viewTarefas` (3003), `tfModal` (3014), `tfLi` (2998), `ACT.tfEdit` (3126). O roteador (linha 927) usa só `viewTarefas2` e `viewPainel`. Não remover sem ficha; só anotar.

### 2.3 Quem lê o dono (`t.resp`) como pessoa única

29 linhas: 2949 (`tfMinha`), 3004, 3017, 3368, 3385, 5318 a 5320 (`agNumeros`, Semana), 6457 e 6460 (Anotar), 6771, 6807, 7242, 7536, 7776 (`cxMinhas`, fila da Hoje), 7796 (Encaminhar), 13552, 14438, 15612 (`p44Stats`, Equipe), 16559 (`p49Semana`), 16678, 17296, 17303, 18219 (Exportar), 18485, 19023, 19423, 20383, 20761. Mais o filtro "Todas as pessoas" da tela (`f.resp===t.resp`), o `meuFiltro` (3208) e a regra "Sócios" repetida em 5 lugares (`resp==="Sócios" && isApprover() && me!=="Ellen"`).

Quem **grava** dono: 23 `tfAll().push(...)` (janela, Anotar, Caixa, recorrentes 5115, modelos 5190 e 18509, esteira 5517 a 5638, histórico do caso 11408, pacotes 15438, 16327, 16507, etc.), o Encaminhar (`cxFwEnviar`), o lote do Pacote 38 (`p38Aplicar`), o Delegar das decisões (`p36Delegar`, 15066) e o arrastar no Quadro (3509, muda só `status`).

### 2.4 Regras de permissão hoje (três lugares, três regras)

- Excluir na janela: `isApprover() || t.quem===ui.me` (3393); Por cliente: ✕ some para papel equipe (20646) e `tcExcluir` pede justificativa; guarda genérica `permPode("excluir")` por perfil (4044). Três regras para a mesma ação.
- Editar texto: só quem criou ou o Gabriel (`cxPode`, 7771); os demais mudam dono, datas e situação. A Ellen pode passar qualquer tarefa para qualquer pessoa.
- Ver: ninguém filtra. `adPodeVer` (11271) só vale dentro do histórico do caso.

### 2.5 "Atrasada" tem quatro definições

`tfAtrasada` (2950) e `p44Stats` (15612) olham só a data fatal; `p69Atrasada` (18271) olha fatal, senão compromisso; `cxMinhas`/`hjAtrasadas` (7775, 13514) olham compromisso, senão fatal. A mesma tarefa pode contar como atrasada na Hoje e não contar no chip Atrasadas ou na Equipe.

---

## 3. Achados e sugestões, item por item

| # | Achado | Sugestão | Risco de mexer |
|---|---|---|---|
| 1 | Dono único em 29 pontos (2.3). | M1: campo novo `resps[]`; `resp` continua sendo o primeiro da lista. Função única `tfDe(t, nome)` (dono principal, ou está em `resps`, ou regra "Sócios") e trocar os 29 pontos para ela, começando pelos que a equipe sente: Hoje/Caixa (7776), Anotar (6457), filtro da tela (3368), Semana (5318), Equipe (15612, 16559), Calendário (`agFiltra`, 5257), Exportar (18219). | médio: muitos pontos, mas cada troca é de uma linha |
| 2 | `ve` existe em 217 tarefas e só vale no histórico do caso. | M2: função única `tfPodeVer(t)` aplicada dentro de `tfLista()` (5079), que é o funil de 40+ leitores. Master vê tudo; `resp`/`resps`/`quem` sempre veem; `socios` → papel socio/master; `eu` → quem criou; `lista` → `veQuem` inclui a pessoa. `tfAll()` continua sem filtro (gravação e contagens do master). | pequeno; conferir os leitores que usam `tfAll()` direto (3108 bolinha do menu, 5318 concluídas da Semana, p69) |
| 3 | "Atribuir tarefa" do caso cria N tarefas com `grupo`. | Com M1, criar uma só com `resps`. Linha do tempo do caso (11287) já agrupa por `grupo`; passa a mostrar a tarefa única com os nomes. Decisão 2. | pequeno |
| 4 | Quatro definições de atrasada (2.5). | Uma função `tfVencida(t)`: fatal passada, ou (sem fatal) compromisso passado. Usar nas quatro. Antes, mostrar ao Gabriel quantas tarefas mudam de lado (dá para contar na cópia). | pequeno; muda números da Equipe |
| 5 | Três regras de excluir (2.4). | Uma função `tfPodeExcluir(t)`: master; sócio com `permPode("excluir")`; quem criou. Janela e Por cliente usam a mesma. | pequeno |
| 6 | Barra de cima com até 9 botões (Recorrentes, Modelos, Revisar antigas, Arquivadas, Exportar, Excluídas, Nova tarefa, chip Atrasadas, barra do lote); a revisão de 01/12 já anotou que a 2ª linha quebra. | Agrupar Recorrentes, Modelos, Arquivadas, Excluídas e Exportar num "Mais ▾"; deixar à vista só busca, Pessoa, Atrasadas, visão e Nova tarefa. Só HTML/CSS. | pequeno |
| 7 | Filtro "Área" (6 áreas antigas) com 246 de 259 tarefas sem área; `prio` quase sem uso; `status` "andamento" com 1 uso. | Esconder o filtro de Área enquanto não houver tarefa com área no filtro atual (dados ficam). Prioridade e Em andamento ficam, mas discutir se a coluna "Em andamento" do Quadro faz sentido para a equipe. | nenhum nos dados |
| 8 | Botão "Trazer da Plataforma antiga" ainda aparece para o master (`!S.legadoImportado`). | Esconder (já se passou da migração). | nenhum |
| 9 | Ninguém é avisado quando recebe uma tarefa nova ou encaminhada (só quem criou é avisado quando outro conclui). | Com M1: post-it verde "Fulano te colocou na tarefa …" para cada pessoa adicionada (mesmo mecanismo do Pacote 69, com marca `p?Avisado` para não repetir). | pequeno |
| 10 | Edição: a Ellen pode mudar dono e datas de qualquer tarefa (regra do Pacote 16). | Manter (Encaminhar é parte do trabalho dela), mas registrar em `edits` quem mudou o dono, como já se faz com o texto. | pequeno |
| 11 | "Sócios" como dono: regra repetida em 5 lugares e exclui a Ellen no código (`me!=="Ellen"`). | Com M1, `tfDe` concentra a regra; para tarefas novas, tirar "Sócios" da lista (Decisão 5). | nenhum nos dados |
| 12 | Seis camadas sobrepondo HTML por `replace` (2.2): cada pacote novo que mexe na barra pode quebrar o `replace` do pacote seguinte (o Pacote 38 já procura 4 âncoras diferentes). | Não reestruturar agora (precisa de ficha própria). Regra para a Ficha: M1 e M2 entram como **camada nova no fim do arquivo**, pelo padrão das anteriores, e **só** o `tfModal2`, `tfLi2`, `tfCard`, `tcItem`, `respInic` e `tfLista` são embrulhados. | médio se reestruturar; pequeno se seguir o padrão |
| 13 | `docs/CONTAGEM-BASE.md` com 152 tarefas; cópia de 30/11 tem 259. | Atualizar a contagem-base com a cópia nova antes da próxima publicação (Trava 4). | nenhum |
| 14 | Código da primeira geração sem uso (2.2). | Anotar como limpeza futura, com ficha própria. Não mexer agora. | nenhum agora |

---

## 4. Desenho do M1 e do M2 (para a Ficha)

### Campos (todos dentro de `tarefas[]`; nenhum existente muda de nome ou formato)

- `resps`: lista de nomes, ex.: `["Gabriel","Ellen"]`. Quando ausente ou vazia, vale só `resp` (todas as 259 de hoje continuam exatamente como estão).
- `resp`: continua obrigatório e igual ao primeiro de `resps` ("quem responde").
- `ve`: já existe (`"todos" | "socios" | "eu"`); ganha o valor `"lista"`.
- `veQuem`: lista de nomes, só lida quando `ve==="lista"`.
- `pAvisados` (nome a definir pelo nº do pacote): lista de quem já recebeu o post-it de "te colocaram na tarefa", para não repetir.

### Funções únicas (uma camada nova no fim do `index.html`)

- `tfResps(t)` → lista de donos: `resps` se houver, senão `[resp]`; `"Sócios"` vira `["Gabriel","Alan","Evaldo"]` só na leitura.
- `tfDe(t, nome)` → `tfResps(t).includes(nome)`.
- `tfPodeVer(t)` → regra do item 2 da seção 3.
- `tfLista()` passa a devolver só o que `tfPodeVer` permite (embrulho sobre a atual).
- `respInic(r)` passa a aceitar lista e desenhar até 3 iniciais (o quarto vira "+1").
- Janela (`tfModal2`): o `select` de Responsável vira caixinhas das 4 pessoas; campo novo "Quem vê" com as 4 opções e caixinhas quando "Escolher pessoas". Ao salvar: `resps` = marcados (na ordem Gabriel, Alan, Evaldo, Ellen, com quem já era `resp` primeiro), `resp` = primeiro, `ve`/`veQuem`.
- Encaminhar (Hoje/Caixa) ganha a escolha "passar para" (troca) ou "chamar junto" (acrescenta a `resps`).
- Pacote 38 (lote): "Delegar para" troca o dono principal, como hoje; opção "acrescentar" fica para depois.
- Concluir (`tfDone2`): uma só; o aviso do Pacote 69 vai para quem criou **e** para os outros de `resps` que não concluíram.

### Onde a equipe vê a diferença

Tarefas (Por cliente, Quadro, Lista): iniciais de todos; filtro "Pessoa" acha a tarefa por qualquer dono. Hoje e Caixa rápida de cada pessoa: a tarefa aparece para todos os donos. Calendário: idem (filtro por pessoa). Semana e Equipe: conta para cada dono. Janela: caixinhas e "Quem vê". Histórico do caso: "Atribuir tarefa" cria uma só (Decisão 2). Quem está fora do "Quem vê" não vê a tarefa em nenhuma dessas telas, sem aviso.

### Teste (Trava 5)

Cópia de estudo sem banco (`C:\Users\gabri\mapa-estudo`), com a cópia mais nova do Dropbox; entrar como Gabriel, Ellen, Alan e Evaldo (`?como=`) e conferir: tarefa com 2 donos na Hoje dos dois; tarefa "só sócios" invisível para a Ellen em Tarefas, Hoje, Calendário, Semana, Equipe, busca e Exportar; tarefa "escolher pessoas" visível só para os escolhidos, o criador e o Gabriel; contagem de `tarefas` igual antes e depois (nada criado nem apagado pelo teste).

### Desfazer (Trava 6)

Reverter o commit da camada no `main`. Os campos novos ficam gravados nas tarefas que os receberam e são ignorados pela versão antiga (que lê só `resp` e não lê `ve` na tela Tarefas). Nenhuma perda.

---

## 5. O que ainda não está nesta revisão

- Os pontos que o Gabriel vai trazer depois de usar a tela.
- Recorrentes e Modelos (Pacote 67) continuam com dono único; dá para abrir para lista depois.
- A reorganização das seis camadas (item 12) e a limpeza do código antigo (item 14): fichas próprias.
- Prints: esta revisão foi feita lendo o código e a cópia; os prints vêm com a prévia do pacote, na cópia de estudo.
